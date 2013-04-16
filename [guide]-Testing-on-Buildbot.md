[MAPDES Buildbot status page](http://buildbot-ocean.ese.ic.ac.uk:8080/waterfall?category=mapdes)

## Buildbot queues

### PyOP2
We have two main PyOP2 Buildbot queues: pyop2-master and pyop2-testing.

* [pyop2-master](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-master) builds the master branch nightly.
* [pyop2-testing](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-testing) has to be scheduled manually: enter the name of your branch in "Branch to build", and press "Force Build".

### FFC, UFL
There are further queues for nightly builds of the FEniCS components we depend on:

* [ffc](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/ffc) builds the [pyop2 branch of FFC](https://bitbucket.org/mapdes/ffc/src/?at=pyop2)
* [ufl](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/ufl) builds the [UFL trunk](https://bitbucket.org/fenics-project/ufl)

The side effect is that we detect whenever a change in one of these dependencies breaks our master branch.

### Fluidity
There are additional queues for the PyOP2 branches of Fluidity:

* [fluidity-pyop2](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/fluidity-pyop2) runs the short tests for [lp:~fluidity-core/fluidity/pyop2](https://code.launchpad.net/~fluidity-core/fluidity/pyop2)
* [fl-pyop2-medium](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/fl-pyop2-medium) runs the medium tests for [lp:~fluidity-core/fluidity/pyop2](https://code.launchpad.net/~fluidity-core/fluidity/pyop2)

## Rules to strive for

* The pyop2-master builder should ALWAYS BE GREEN - TESTS SHOULD ALWAYS PASS.
* If the Pyop2 builder is not green, the person who made the change that turned it from green to red should fix it.
* Pull requests should only be merged if the revision of the branch to be merged has passed (force a build for that particular branch on the pyop2-testing builder)