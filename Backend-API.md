This is an attempt to standardise a backend API for PyOP2. The design objectives are:

1. To increase the level of standardisation between backends.
1. To separate code generation from execution. This allows for the possibility of using the backend code generator in a static compilation mode.

Currently, this structure follows the OpenCL backend more closely than the sequential backend, since I think the OpenCL backend is closer to allowing for the clean separation required.

## ParLoop

~~~~{.python}
backend.ParLoop(kernel, it_space, *args)
~~~~

A ParLoop object records the kernel, iteration space and arguments of a kernel. We should have a base ParLoop class and then each backend should subclass ParLoop to implement its own generation routines. The backend ParLoop must implement the following methods:

~~~~{.python}
generate(self)
~~~~

Perform code generation using the kernel, iteration space and argument list. The generated code is returned as a string. Any caching of generated code is handled inside this method, so it is an internal implementation detail whether generation occurs in any given case or a cached version is returned.

* *Do we want an options dictionary to pass generation options in at this layer?*
* *Currently we don't have an API for the generated Kernel. This is probably required to make interoperability between runtime and static compiled systems work.*

~~~~{.python}
compute(self)
~~~~

execute the ParLoop. Code generation is performed inside the compute call. 

##Minimal static data types.



##Runtime implementation.

For a runtime implementation, the wrapping of ParLoop in a par_loop call might be as simple as:

~~~~{.python}
def par_loop(kernel, it_space, *args):
    ParLoop(kernel, it_space, *args).compute()
~~~~

Instantiating the ParLoop object has the advantage that it facilitates lazy evaluation, since we don't actually *have* to make the `compute()` method call at this point: the backend implementation is free to do something far smarter.



Responsibilities:

* validating/parsing arguments
* direct/indirect loop
* matrix assembly
* reductions