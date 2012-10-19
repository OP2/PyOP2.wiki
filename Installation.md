# Installation

## Dependencies

### Common
```
sudo pip install cython pyyaml
sudo pip install argparse (python < 2.7)
```
### CUDA backend:
You need a version of `pycuda` revision a6c9b40 or newer:

Make sure `nvcc` is in your `$PATH` and `libcuda.so` in your `$LIBRARY_PATH` if in a non-standard location.
```
sudo -E su -
cd /tmp
git clone http://git.tiker.net/trees/pycuda.git
cd pycuda
git submodule init
git submodule update
sudo pip install --updgrade .
```
### OpenCL backend:
```
sudo pip install pyopencl pycparser ply jinja2 mako
```

If you want to be able to use `switch`/`case` statements in your kernels, you need to apply this patch to your pycparser: http://code.google.com/p/pycparser/issues/detail?id=79

Installing the Intel OpenCL toolkit:

```
cd /tmp
# install alien to convert the rpm to a deb package
sudo apt-get install alien fakeroot
wget http://registrationcenter.intel.com/irc_nas/2563/intel_sdk_for_ocl_applications_2012_x64.tgz
tar xzf intel_sdk_for_ocl_applications_2012_x64.tgz
fakeroot alien *.rpm
sudo dpkg -i *.deb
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