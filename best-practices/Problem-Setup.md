Larry Aagesen, David Montiel, Sourabh Kadambi, Sudipta Biswas

* Check domain size and dimension issues
    * Don’t assume 1D, 2D, and 3D results will be the same
* Try different boundary conditions and check their impact
# Convergence studies
### Carry out time step convergence studies. Try higher-order schemes, adaptive time stepping, etc. For explicit time integration, know your stability limit.

### Carry out a convergence study on the interfacial width. Include impact on all coupled physics. (Demonstrate how to do it on PFHub).

### Carry out mesh convergence study AFTER you have finalized your interfacial width.

As an example of a mesh convergence study, we can consider [Benchmark Problem 1](https://pages.nist.gov/pfhub/benchmarks/benchmark1.ipynb/) from the Phase-Field Community Hub. In this problem, which models spinodal decomposition using the Cahn-Hilliard equation, the width of the diffuse interface is 4.47, as defined by the Cahn-Hilliard equation and physical parameters in the problem statement. Given this interface width, we need to ensure there are a sufficient number of grid points (for finite difference schemes) or mesh elements (for finite element or finite volume schemes) to resolve the variation of the composition order parameter through the diffuse interface region.
    
* Assume your results are wrong until you prove to yourself they are right
    * Test rotations, translations, etc.; Purposely misalign problem with the mesh and see impact of result
    * Understand the kinetic behavior you are modeling. Have something to compare against.