[MAPDES Buildbot status page](http://buildbot-ocean.ese.ic.ac.uk:8080/waterfall?category=mapdes)

## Buildbot queues

### PyOP2
We have four main PyOP2 Buildbot queues: **pyop2-master** and **pyop2-testing**.

* [pyop2-master](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-master) builds the *master* branch nightly and on every merge.
* [pyop2-testing](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-testing) is built on every push to any branch but *master* and *gh-pages*. Can also be scheduled manually: enter the name of your branch in "Branch to build", and press "Force Build".
* [pyop2-tox](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-tox) builds with different Python interpreters using [tox](http://tox.testrun.org) on every push to any branch. Can also be scheduled manually: enter the name of your branch in "Branch to build", and press "Force Build".
* [pyop2-vagrant](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-vagrant) builds in a VM using [vagrant](http://vagrantup.com)  on every push to any branch. Can also be scheduled manually: enter the name of your branch in "Branch to build", and press "Force Build".

### Firedrake
We have two main Firedrake Buildbot queues: **firedrake-master** and **firedrake-testing**.

* [firedrake-master](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/firedrake-master) builds the *master* branch nightly and on every merge.
* [firedrake-testing](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/firedrake-testing) is built on every push to any branch but *master* and *gh-pages*. Can also be scheduled manually: enter the name of your branch in "Branch to build", and press "Force Build".

### COFFEE
We have one COFFEE Buildbot queue: **coffee**

### FFC, UFL, FIAT
There are further queues for nightly builds of the FEniCS components we depend on:

* [ffc](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/ffc) builds the *master* branch of the [MAPDES FFC fork](https://bitbucket.org/mapdes/ffc) nightly and on every merge.
* [ffc-testing](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/ffc-testing) builds any branch but *master* of the [MAPDES FFC fork](https://bitbucket.org/mapdes/ffc) on every push.
* [fiat](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/fiat) builds the *master* branch of the [MAPDES FIAT fork](https://bitbucket.org/mapdes/fiat) nightly and on every merge.
* [fiat-testing](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/fiat-testing) builds any branch but *master* of the [MAPDES FIAT fork](https://bitbucket.org/mapdes/fiat) on every push.
* [ufl](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/ufl) builds the *master* branch of the [MAPDES UFL fork](https://bitbucket.org/mapdes/ufl) nightly and on every merge.
* [ufl-testing](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/ufl-testing) builds any branch but *master* of the [MAPDES UFL fork](https://bitbucket.org/mapdes/ufl) on every push.
The side effect is that we detect whenever a change in one of these dependencies breaks our master branch.

## Rules to strive for

* The *master* builders should ALWAYS BE GREEN - TESTS SHOULD ALWAYS PASS.
* If a *master* builder is not green, the person who made the change that turned it from green to red should fix it.
* Pull requests should only be merged if the revision of the branch to be merged has passed

## Build slaves

The build slave running all the MAPDES build queues is `buildbot-1.ese.ic.ac.uk`.

### Updating PETSc
1. If you haven't yet, clone [petsc](https://bitbucket.org/petsc/petsc) and [petsc4py](https://bitbucket.org/petsc/petsc4py).
2. Load the PETSc module: `module load petsc-gcc4/plex`
3. From within the `petsc` directory, run `build_petsc`
4. From within the `petsc4py` directory, run `build_petsc4py`

### Using the build environment interactively
For each builder, there is an environment module loading the build environment to be used interactively:
* ffc/master
* ffc/testing
* fiat/master
* fiat/testing
* firedrake-fluids
* firedrake/master
* firedrake/testing
* pyop2/master
* pyop2/testing
* ufl/master
* ufl/testing

## Rebooting buildbot-1

1. Start the buildslave: become `buildbot`, `cd` to `/var/lib/buildbot/slaves/mapdes_dev` and run `buildslave start`
2. Make sure VirtualBox is running: as a user with `sudo`, run `sudo service vboxdrv setup`
3. Make sure the Nvidia driver is set up properly: run `nvidia-smi`
