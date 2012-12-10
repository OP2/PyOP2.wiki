**NOTE: This is, at present, design documentation, not documentation of implemented functionality.**

# Declaring a Sparsity of a Mixed Space

Sparsities for mixed spaces are declared as a block sparsity, using the following syntax:

````language=python
# Weird spacing due to square brackets getting interpreted as Markdown
sparsity = Sparsity([ [block_11, block_12],
                      [block_21, block_22] ],
                      [ [dim_11, dim_12],
                      [dim_21, dim_22] ],
                      "sparsity")
````

Since we special-cased mixed spaces where all the bases are the same by providing a dimension argument to the sparsity, (e.g. for vector fields), we need to now pass a matrix of dimensions.

## Declaration of individual blocks

For a single block, a tuple of pairs of maps represents the sparsity:

````language=python
maps = ((rmap[0], cmap[0]), (rmap[1], cmap[1]), ...)
````

For a valid sparsity, the following must hold:

````language=python
r = len(maps)
for i in xrange(r):
    assert rmap[i].iterset == cmap[i].iterset

for i in xrange(r):
    for j in xrange(r):
        assert rmap[i].dataset == rmap[j].dataset
````

## Declaration of dimensions

The dimensions of an individual block is a pair of integers specifying the number of elements in the row- and column-directions. For example, the dimensions of a vector-vector block in 2D would be:

````language=python
(2,2)
````

and a vector-pressure block would be:

````language=python
(2,1)
````

## Matrix instantiation

A matrix for a block sparsity is instantiated similarly to a matrix for a normal sparsity:

````language=python
m = Mat(sparsity, valuetype, name)
````

# Assembly into a matrix block

Matrix assembly into a blocked matrix is performed by assembling into an individual block that is selected by subscripting the matrix, e.g.:

````language=python
par_loop(kernel, it_space,
         m[i,j](map_pair, op2.INC))
````