# Installation

## Dependencies

### Common
```
wajig install cython
```
### Sequential backend:
```
sudo pip install petsc4py
```
### CUDA backend:
```
sudo pip install pycuda
```
### OpenCL backend:
```
wajig install python-antlr
sudo pip install stringtemplate3 pycparser pyopencl
```
### HDF5
```
wajig install libhdf5-mpi-dev python-h5py
```

## Building the Cython interface

```
export OP2_DIR=/path/to/op2/repo/op2
python cython-setup.py build_ext --inplace
```