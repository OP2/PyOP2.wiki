```
bzr branch lp:~fluidity-core/fluidity/floppy_gn
cd floppy_gn
# This MUST be the same PETSc you've used to build PyOP2
export PETSC_DIR=/path/to/petsc
./configure --without-adjoint --enable-shared --enable-2d-adaptivity
make -j12
make -j12 fltools
```