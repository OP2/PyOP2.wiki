# Installation

## Dependencies

```
wajig install cython
```
For the sequential backend:
```
sudo pip install petsc4py
```
For the CUDA backend:
```
sudo pip install pycuda
```
For the OpenCL backend:
```
wajig install python-antlr
sudo pip install stringtemplate3 pycparser pyopencl
```

## Building the Cython interface

```
export OP2_DIR=/path/to/op2/repo/op2
python cython-setup.py build_ext --inplace
```