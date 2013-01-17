# Profiling Python programs

Profiling a PyOP2 program is as simple as profiling any other Python code. Let's use the advection-diffusion demo in the PyOP2 `demo` folder:
```
python -m cProfile -o adv_diff.dat adv_diff.py -m meshes/large
```
This will run the entire program under [cProfile](python -m cProfile -o adv_diff.dat adv_diff.py -m meshes/large) and write the profiling data to `adv_diff.dat`. Omitting `-o` will print a summary to stdout, which is not very helpful in most cases.

# Create a graph

Luckily there's a much better way of representing the profiling data using the excellent [gprof2dot](https://code.google.com/p/jrfonseca/wiki/Gprof2Dot) to generated a graph. Install from [PyPI](http://pypi.python.org/pypi/gprof2dot/) with `sudo pip install gprof2dot`.

Use as follows to create a PDF:
```
gprof2dot -f pstats -n 1 adv_diff.dat | dot -Tpdf -o adv_diff.pdf
```
`-f pstats` tells `gprof2dot` that it's dealing with Python cProfile data (and not actual *gprof* data) and `-n 1` ignores everything that makes up less than 1% of the total runtime - most likely you're not interested in that (the default is 0.5).