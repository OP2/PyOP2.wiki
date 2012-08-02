### Buildbot queues

MAPDES Buildbot status page: http://buildbot-ocean.ese.ic.ac.uk:8080/waterfall?category=mapdes

We have two buildbot queues - pyop2 and pyop2-testing.

* Pyop2 builds whenever a change is applied to the master branch. 
* Pyop2-testing has to be scheduled manually. Go to the [Builder status page](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-testing), enter the name of your branch in "Branch to build", and press "Force Build".

### Rules to strive for

* The Pyop2 builder should ALWAYS BE GREEN - TESTS SHOULD ALWAYS PASS.
* If the Pyop2 builder is not green, the person who made the change that turned it from green to red should fix it.
