### Buildbot queues

[MAPDES Buildbot status page](http://buildbot-ocean.ese.ic.ac.uk:8080/waterfall?category=mapdes)

We have two buildbot queues - pyop2-master and pyop2-testing.

* [pyop2-master](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-master) builds whenever a change is applied to the master branch. 
* [pyop2-testing](http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-testing) has to be scheduled manually: enter the name of your branch in "Branch to build", and press "Force Build".

### Rules to strive for

* The pyop2-master builder should ALWAYS BE GREEN - TESTS SHOULD ALWAYS PASS.
* If the Pyop2 builder is not green, the person who made the change that turned it from green to red should fix it.
* Pull requests should only be merged if the revision of the branch to be merged has passed (force a build for that particular branch on the pyop2-testing builder)
