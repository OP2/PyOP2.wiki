As discussed in Issue #68 we should provide an interface to solvers that meets the
following constraints:

1. The interface should allow the use of different solver backends
2. There must be a way to pass options to the solver.
3. The interface should be exposed to Fluidity users using a similar interface
to that provided by Dolfin

# Planned user interface

The user instantiates a PyOP2 solver object as:

```python
solver = Solver()
```

The `Solver` object instantiates an instance of the backend library solver in
its constructor. For now we only have PETSc, but we should ensure that it is
easy to add other linear algebra backends. It is expected that the solver
library may either be chosen in the OP2 Config, although the choice of OP2
backend may restrict the choice of linear algebra backends.

Solver options can be set by updating the parameters, for example:

```python
solver.parameters.update({'type' : 'cg', 'preconditioner' : ..., ...})
```

When it comes to solving a system, the user uses:

```python
# A is an op2.Mat object, x and b are op2.Dat objects
solver.solve(A, x, b)
```

Subsequently, the user might enquire about the solve:

```python
solver.get_iteration_number() # Return the number of iterations executed
solver.get_converged_reason() # Return the reason the iteration stopped
```

These are modelled on PETSc's convergence reasons, which is probably adequate for now, but could be revisited in the future.

# Planned implementation

For each solver backend, a Python class will be created. The correct class for the chosen backend will be instantiated by the `op2.Solver` class when it is constructed. The interface for the backend objects involves defining the following methods:

* `__init__(self)`: Performs any backend-specific initialisation
* `__dealloc__(self)`: Performs backend-specific cleanup
* `set_parameters(self, parameters)`: Takes a dict of parameters and sets these parameters in the linear algebra backend accordingly. Parameters include `'linear_solver'` (the solver algorithm, e.g. `'cg'` or `'gmres'`), `'preconditioner'` (the preconditioner, e.g. `'jacobi'` or `'ilu'`), tolerances including `'relative_tolerance'`, `'absolute_tolerance'`, and `'divergence_tolerance'`, and `'maximum_iterations'`, the number of iterations to stop at if convergence is not achieved.
*`solve(self, A, x, b)`: Solves the system `Ax = b` using the backend.
*`get_converged_reason(self)`: Returns the reason the iteration terminated in the previous solve. It is an error to call this method if there was no previous solve.
*`get_iteration_number(self)`: Returns the number of iterations executed in the previous solve. It is an error to call this method if there was no previous solve.

## PETSc backend example

The class `ksp_solver` is an example implementation of a backend that uses the PETSc KSP libraries. It is implemented as a Cython interface over a C glue layer that abstracts away a lot of the data types used in PETSc. The C layer shields the Cython implementation from having to be aware of the structure of PETSc data structures, which would otherwise need duplicating into a Cython header file.

A bare minimum C interface would contain the following functions:

```c
void* create_ksp()
{
  KSP ksp;
  KSPCreate(PETSC_COMM_WORLD,&ksp);
  KSPSetFromOptions(ksp);
  return (void*)ksp;
}

void destroy_ksp(void *ksp)
{
#if (PETSC_VERSION_MAJOR == 3 && PETSC_VERSION_MINOR >= 2)
  KSPDestroy((KSP*)(&ksp));
#else
  KSPDestroy((KSP)ksp);
#endif
}

int get_converged_reason(void *ksp)
{
  KSPConvergedReason reason;
  KSPGetConvergedReason((KSP)ksp, &reason);
  return (int)reason;
}

int ksp_get_iteration_number(void *ksp)
{
  int its;
  KSPGetIterationNumber((KSP)ksp, &its);
  return its;
}

void ksp_set_type(void *ksp, const char *type)
{
  KSPSetType((KSP)ksp, type);
}

void* ksp_get_pc(void *ksp)
{
  PC pc;
  KSPGetPC((KSP)ksp, &pc);
  return (void*)pc;
}

void pc_set_type(void *pc, const char *type)
{
  PCSetType((PC)pc, type);
}

void ksp_set_tolerances(void *ksp, double rtol, double atol, double dtol, int maxits)
{
  KSPSetTolerances((KSP)ksp, rtol, atol, dtol, maxits);
}

void ksp_solve(void *ksp, op_mat mat, op_dat x, op_dat b)
{
  assert( mat && b && x );

  Vec p_b = op_create_vec(b);
  Vec p_x = op_create_vec(x);
  Mat A = (Mat) mat->mat;

  KSPSetOperators((KSP)ksp,A,A,DIFFERENT_NONZERO_PATTERN);
  KSPSolve((KSP)ksp,p_b,p_x);

  op_destroy_vec(p_b, b);
  op_destroy_vec(p_x, x);
}
```

Assuming we then create a Cython header file called `_op_lib_petsc.pxd` for all these functions, we can then implement the `ksp_solver` object as:

```python
cimport _op_lib_petsc as petsc

class ksp_solver:
    cdef void * _ksp
    cdef void * _pc

    def __cinit__(self):
        self._ksp = petsc.create_ksp()
        self._pc = petsc.ksp_get_pc(self._ksp)

    def __dealloc__(self):
        petsc.destroy_ksp(self._ksp)

    def set_parameters(self, parameters):
        ksptype = parameters['linear_solver']
        pctype  = parameters['preconditioner']
        rtol    = parameters['relative_tolerance']
        atol    = parameters['absolute_tolerance']
        dtol    = parameters['divergence_tolerance']
        maxits  = parameters['maximum_iterations']

        petsc.ksp_set_type(self._ksp, ksptype)
        petsc.pc_set_type(self._pc, pctype)
        petsc.ksp_set_tolerances(self._ksp, rtol, atol, dtol, maxits)

    def solve(self, A, x, b):
        cdef op_mat cA
        cdef op_dat cx, cb
        cA = A._c_handle
        cx = x._c_handle
        cb = b._c_handle
        petsc.ksp_solve(self._ksp, cA._handle, cx._handle, cb._handle)

    def get_converged_reason(self):
        return petsc.get_converged_reason(self._ksp)

    def get_iteration_number(self):
        return petsc.ksp_get_iteration_number(self._ksp)
```

An `op2.Solver` object that makes use of the `ksp_solver` class would look like the following (noting that this doesn't include a method for configuring different backends, but illustrates how the `Solver` object would interface with the backend solver object): 

```python
_DEFAULT_SOLVER_PARAMETERS = {'linear_solver':      'cg',
                              'preconditioner':     'jacobi',
                              'relative_tolerance': 1.0e-5,
                              'absolute_tolerance': 1.0e-50,
                              'divergence_tolerance': 1.0e+4,
                              'maximum_iterations': 10000 }

class Solver(object):
    def __init__(self, parameters=None):
        self.parameters = parameters or _DEFAULT_SOLVER_PARAMETERS.copy()
        self._ksp_solver = core.ksp_solver()

    def solve(self, A, x, b):
        self._ksp_solver.set_parameters(self.parameters)
        self._ksp_solver.solve(A, x, b)
        reason = self._ksp_solver.get_converged_reason()
        its = self._ksp_solver.get_iteration_number()
        print "Converged reason", reason
        print "Iterations", its

```

### Demo implementation

TBC

### Why not PETSc4py?

TBC

# Implementation using master branch of OP2-Common

TBC