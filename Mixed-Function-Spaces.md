# Declaring a Sparsity of a Mixed Space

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