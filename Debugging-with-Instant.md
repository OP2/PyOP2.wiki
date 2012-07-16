* If you want instant to leave the code as a module in the current directory pass `modulename="somename"` to `inline_with_numpy`
* Add debug symbols by passing cppargs=['-g', '-O0'] to the `inline_with_numpy`. You can then debug with `gdb --args python foo.py` and break on `wrap_kernelname__`.

(Thanks Lawrence)