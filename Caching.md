This page discusses caching of plan objects and generated code regarding the OpenCL backend.

# plan object caching
## plan characterisation
The main characteristics of a plan object are the following:
* partitioning of the iteration space, _ie_, number of partitions / partition size.
* an execution scheme for the staging of data in local memory, _ie_, `ind` and `loc` maps.
* an execution scheme for the par_loop, _ie_, `blockmap`, and block and thread colouring.

These depends on the characteristics of `ParLoopCall` objects:

1. Iteration space size: affect the number of partitions.
2. Global reduction arguments' datatype size: affect the partition size because of the storage required for the on device reduction part.
3. Global read and direct Dat arguments' datatype size. affect the partition size because of extra kernel stub arguments that are passed through local memory.
4. Indirect Dat arguments' datatype size and dim: affect the partition size because of the local memory space required for staging.
5. Indirect Dat arguments' mapping values and indices: affect the content of `ind` and `loc` maps.
6. Indirect reduction Dat arguments' mapping values: affect the colouring scheme.
7. The order of appearance of the first occurrence of a (Dat, Map) pair for Indirect Dat arguments: affect the content of the `ind` map.
8. The order of Indirect Dat arguments; indices for a given (Dat, Map) pair: affect the content of the `loc` maps.

## parloop characterisation
In order to cache plan object in the OpenCL backend; `ParLoopCall` indirect Dat arguments are sorted by (Dat, Map) (7. and 8.), and provide a canonical representation of its arguments wrt plan caching (method `_plan_key`), that representation includes:

* The size of the iteration space (1.)
* The partition size (2., 3., and 4.)
* For (5.), for each mapping, a tuple of the map values' md5 digest and of a the list of indices appearing in the args.
* For (6.), for each Dat that is indirectly reduced, the list of tuple of map values' md5 digest and of indices through which Dat is reduced.

This canonical representation is laid as follows:
```
(iteraction_space_size, partition_size, [(map.md5digest, [idx])], [[(map.md5digest, [idx])]])
```

### notes
* do we actually need to digest entire mapping values ? can we digest only the elements that are actually indexed ?

# generated code caching

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis auctor auctor consectetur. Mauris in nisi at velit dignissim sodales. Quisque accumsan, nulla in suscipit venenatis, magna magna tempor mi, eu pulvinar augue mi sed orci. Phasellus mollis facilisis neque sit amet iaculis. Sed dolor tellus, iaculis vitae fringilla eget, hendrerit non metus. Etiam rhoncus tempor nisl non tincidunt. In fermentum dapibus justo a accumsan. Mauris feugiat, sapien a varius tempus, nulla nibh suscipit ante, ac rutrum tortor purus vehicula mauris. Nulla facilisi.