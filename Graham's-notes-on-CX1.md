This page is created for notes/potential improvements to the guidelines without disturbing Fabio's original notes.

### Using pip

In order to install pip on CX1, you can use:

```
curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
python get-pip.py
cd build/pip
python setup.py build
python setup.py install --user
```

You then need to add the folder to your path:

```
export PATH=/home/<username>/.local/bin:$PATH
```

Installing dependencies:

```
pip install cython decorator pyyaml pytest codepy pycuda pyopencl ply jinja2 mako --user
```