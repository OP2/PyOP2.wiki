14:55 < dham1> OK, so the story is as follows. 
14:56 < dham1> Fluidity mesh objects contain face objects
14:56 < dham1> which in turn contain a list of boundary_ids
14:57 < dham1> boundary_ids are (in FEniCS terms) a MeshFunction over facets, associating each facet with exactly one boundary ID.
14:57 < dham1> For interior facets and for exterior facets to which no other ID has been associated, this ID is 0
14:58 < dham1> (Boundary ID is always an integer)
14:58 < dham1> Now at Field level, there are boundary condition objects
14:59 < dham1> these associate a boundary condition with one or more boundary ids
15:00 < op2-bot> build #207 of pyop2-testing is complete: Success [build successful]  Build details are at http://buildbot-ocean.ese.ic.ac.uk:8080/builders/pyop2-testing/builds/207
15:00 < dham1> among other things, the boundary condition objects contain a list of the surface facets to which they apply.
15:00 < dham1> so that's your list of surface elements
15:01 < dham1> Now I need to go read some FEniCS documentation to remind myself of how FEniCS thinks about this.
15:01 < gmarkall> does that mean that the easiest thing is to associate any boundary condition with a boundary, then retrieve the list of surface elements through the mechanism you just described?
15:02 < gmarkall> since I imagine we want to be able to write in the "UFL" box in diamond something like: DirichletBC(mesh, bdry_id, condition)
15:03 < gmarkall> and not actually use the fluidity infrastructure for computing boundary conditions
15:18 < dham1> I think that's correct
15:18 < dham1> And actually we can eventually unify the two by that route
15:19 < gmarkall> is there any danger that i'll end up overwriting some other boundary condition specified in the flml that the user wanted by inserting my own "dummy" BC?
15:19 < dham1> If we have a FEniCS-compatible way of doing it, then we could eventually call our routines driven by the flml to cause the fluidity interface. 
15:20 < dham1> I think for the moment, the rule is that UFL equations do not honour flml boundary conditions so there is no conflict
15:20 < gmarkall> ah, that would be the "unified" case, and there would be no conflict
15:20 < gmarkall> ok
15:21 < dham1> The weak BCs way of doing this is described at: http://fenicsproject.org/documentation/dolfin/1.0.0/python/demo/pde/subdomains-poisson/python/documentation.html
15:22 < gmarkall> if i understand correctly, fluidity has already created boundaries and assigned them IDs based on the input mesh - is that right?
15:26 < gmarkall> however, that doesn't preclude us from supporting the fenics way of doing it, since we could always compute the subdomain specified anyway
