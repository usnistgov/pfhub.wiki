Larry Aagesen, David Montiel, Sourabh Kadambi, Sudipta Biswas

* Check domain size and dimension issues
    * Don’t assume 1D, 2D, and 3D results will be the same

# Boundary Conditions
### Try different boundary conditions and check their impact

We used the results form Benchmark problems 1a and 1b to analyze the effect of boundary conditions. In addition, we solved for Cahn-Hilliard dynamics under the same initial condition and simulation parameters as problem 1 but using mixed boundary conditions, i.e., different boundary conditions for each boundary. We compare the results for each case at simulation time _t_ = 1000. The simulations were carried out in the PRISMS-PF framework using a uniform square mesh with _nx_ = _ny_ = 128 linear elements and a time step, $\Delta t$ = 0.005. The results are shown in the figure below.

![BCs](https://user-images.githubusercontent.com/16142451/197026932-c6602fcb-9da7-4f85-8b71-b8eb1d5154fb.png)

As can be seen in the figure above, for periodic boundary boundaries the $\alpha$ - $\beta$ domains are **continuous** on opposite sides of the system. For No-flux boundaries, the $\alpha$ - $\beta$ interfaces are **normal** to the boundary. For Dirichlet boundaries (bottom boundary of the right panel), the value of _c_ is **fixed** along the boundary. 
 
# Convergence studies
### Carry out time step convergence studies. Try higher-order schemes, adaptive time stepping, etc. For explicit time integration, know your stability limit.

### Carry out a convergence study on the interfacial width. Include impact on all coupled physics. (Demonstrate how to do it on PFHub).

### Carry out grid/mesh convergence study AFTER you have finalized your interfacial width.

As an example of a mesh convergence study, we can consider [Benchmark Problem 1](https://pages.nist.gov/pfhub/benchmarks/benchmark1.ipynb/) from the Phase-Field Community Hub. In this problem, which models spinodal decomposition using the Cahn-Hilliard equation, the width of the diffuse interface is 4.47, as defined by the Cahn-Hilliard equation and physical parameters in the problem statement. Given this interface width, we need to ensure there are a sufficient number of grid points (for finite difference schemes) or mesh elements (for finite element or finite volume schemes) through the diffuse interface to adequately resolve the variation of the composition order parameter. 

In [Problem 1b](https://pages.nist.gov/pfhub/benchmarks/benchmark1.ipynb/#(b)-Square-no-flux), a square domain with dimensions 200 x 200 and no-flux boundary conditions is considered. An example of a mesh convergence study for this problem using the MOOSE framework phase-field module (a finite element code) is described. The 200 x 200 domain is discretized using increasing numbers of elements nx in the x direction and ny in the y direction, maintaining nx = ny for square elements (using linear Lagrange shape functions). The simulations with varying numbers of elements are run until a significant amount of microstructural evolution has occurred. We need to increase the number of elements until the microstructure at a fixed time no longer changes with further increases in the number of elements; at this point the simulation is converged with respect to the mesh resolution.

The simulation initial conditions and the microstructures at t = 10,000 are shown in the figure below.

<img width="817" alt="problem1b_summary" src="https://user-images.githubusercontent.com/3810555/196849208-c2f56eca-5433-4a0b-ba8f-360d36d631a7.png">

As the number of elements in each direction is increased from 40 to 80 to 160, changes in the microstructure are observed. However, once the number of elements increases to 320, no further changes are observed in the microstructure. Therefore, the problem is converged with respect to mesh resolution at nx = ny = 160. For this number of elements, each element has size $\Delta x = \Delta y$ = 200 / 160 = 1.25. Therefore, the number of elements through the diffuse interface width is 4.47 / 1.25 = 3.6. Practical experience in the phase-field community has shown that somewhere between 3 to 5 elements through the interface are usually required to obtain mesh convergence; however, the appropriate resolution is problem-specific, and convergence should be tested for the specific physics and parameters at hand.

* Assume your results are wrong until you prove to yourself they are right
    * Test rotations, translations, etc.; Purposely misalign problem with the mesh and see impact of result
    * Understand the kinetic behavior you are modeling. Have something to compare against.