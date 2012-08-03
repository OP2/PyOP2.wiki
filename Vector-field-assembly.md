## The Plan

* Matrix sparsities will take a dimension. When the sparsity pattern is constructed, it is replicated for each dimension. For example, a sparsity given dimension 2 will have 2x2 blocks for each entry in the cartesion product of its maps, and one with dimension 3 will have 3x3 blocks for each entry.
* The arity of maps will be the same as the size of the iteration space when doing matrix assembly. It is not multiplied by the dimension of the sparsity.
* The user kernel must therefore generate a dense block of dim1 * dim2 (where dim1 and dim2 are the dimension of the dats being mapped on to). 

### FFC generated interface changes in the near-term

The function prototype for matrix assembly will be:
```
void kernel(double A[dim1][dim2], double *x[mesh_dim], double **w0, ... , double **wX)
```
The function prototype for vector assembly will be:
```
void kernel(double **A, double *x[mesh_dim], double **w0, ... , double **wX)
```

