This page is created for notes/potential improvements to the guidelines without disturbing Fabio's original notes.

### ICC

Need to compile things with icc.

### Compiling python

Download and compile python 2.7.3, install to home dir.

Needs bzip2 available:

```
wget http://bzip.org/1.0.6/bzip2-1.0.6.tar.gz
tar xpzf bzip2-1.0.6.tar.gz
cd bzip2-1.0.6
make
make -f Makefile_libbz2_so
```

Make sure the .so and .h files are found by Python configure.

### Using pip

In order to install pip on CX1, you can use:

```
curl -O http://python-distribute.org/distribute_setup.py
python distribute_setup.py
curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
python get-pip.py
cd build/pip
python setup.py build
python setup.py install --user
```

Installing dependencies:

```
pip install cython decorator pyyaml pytest codepy ply jinja2 mako numpy --user
pip install https://launchpad.net/instant/1.0.x/1.0.0/+download/instant-1.0.0.tar.gz
pip install hg+https://bitbucket.org/fr710/pycparser#egg=pycparser-2.08
```

### PyOpenCL

you need to

```
module load opencl
```

Clone the PyOpenCL repo and edit setup.py lines:

```
        IncludeDir("CL", []),
        LibraryDir("CL", []),
```

to

```
        IncludeDir("CL", ['/apps/opencl/2.0/usr/include']),
        LibraryDir("CL", ['/apps/opencl/2.0/usr/lib64']),
```

Then install with 

```
python setup.py build
python setup.py install --user
```

# OP2-Common

Installation as per the README

# PyCUDA

```
git clone http://git.tiker.net/trees/pycuda.git
cd pycuda
git submodule init
git submodule update
python configure.py
python setup.py build
python setup.py install --user
```

# PETSC

As per the usual guidelines, but add `--download-f-blas-lapack=1`
Petsc4py as per usual guidelines.

# FEniCS bits and bobs

## Bzip2

**Problem:** Need libbz2 and rebuild Python with bz2 module. Argh.

Get from `http://bzip.org/1.0.6/bzip2-1.0.6.tar.gz` and build.

## FEniCS packages

```
pip install bzr+http://bazaar.launchpad.net/~florian-rathgeber/ufc/python-setup#egg=ufc_utils
pip install https://sourcesup.renater.fr/frs/download.php/2309/ScientificPython-2.8.tar.gz
pip install bzr+http://bazaar.launchpad.net/~fiat-core/fiat/main#egg=fiat
```