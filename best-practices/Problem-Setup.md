Larry Aagesen, David Montiel, Sourabh Kadambi, Sudipta Biswas

* Check domain size and dimension issues
    * Don’t assume 1D, 2D, and 3D results will be the same
* Try different boundary conditions and check their impact
* Carry out convergence studies
    * Carry out time step convergence studies. Try higher-order schemes, adaptive time stepping, etc. For explicit time integration, know your stability limit.
    * Carry out a convergence study on the interfacial width. Include impact on all coupled physics. (Demonstrate how to do it on PFHub).
    * Carry out mesh convergence study AFTER you have finalized your interfacial width.
* Assume your results are wrong until you prove to yourself they are right
    * Test rotations, translations, etc.; Purposely misalign problem with the mesh and see impact of result
    * Understand the kinetic behavior you are modeling. Have something to compare against.