As discussed in Issue #68 we should provide an interface to solvers that meets the
following constraints:

x. The interface should allow the use of different solver backends
x. There must be a way to pass options to the solver.
x. The interface should be exposed to Fluidity users using a similar interface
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

# Planned implementation

```python
class ksp_solver:
    cdef void * _ksp
    cdef void * _pc

    def __cinit__(self):
        self._ksp = core.op_create_ksp()
        self._pc = core.op_ksp_get_pc(self._ksp)

    def __dealloc__(self):
        core.op_destroy_ksp(self._ksp)

    def set_parameters(self, parameters):
        ksptype = parameters['linear_solver']
        pctype  = parameters['preconditioner']
        rtol    = parameters['relative_tolerance']
        atol    = parameters['absolute_tolerance']
        dtol    = parameters['divergence_tolerance']
        maxits  = parameters['maximum_iterations']

        core.op_ksp_set_type(self._ksp, ksptype)
        core.op_pc_set_type(self._pc, pctype)
        core.op_ksp_set_tolerances(self._ksp, rtol, atol, dtol, maxits)

    def solve(self, A, x, b):
        cdef op_mat cA
        cdef op_dat cx, cb
        cA = A._c_handle
        cx = x._c_handle
        cb = b._c_handle
        core.op_ksp_solve(self._ksp, cA._handle, cx._handle, cb._handle)

    def get_converged_reason(self):
        return core.op_get_converged_reason(self._ksp)

    def get_iteration_number(self):
        return core.op_ksp_get_iteration_number(self._ksp)
```
