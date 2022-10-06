# Overview (Steve)
When writing your own phase-field simulation code or when choosing among existing codes, the numerical implementation of the model an important consideration. This section of Phase-Field Best Practices Guide is split into two subsections -- one focused on choosing appropriate numerical methods and one focused on the implementation of those methods.

(This isn't a sequential choice)

# Choosing an appropriate numerical method (Steve)
There is no consensus on what the "best" numerical methods for phase-field modeling are. In fact, given the diversity of the models and settings under the phase field umbrella, it is unlikely that any single collection of methods would be optimal for all phase-field modeling. Instead, a wide variety of numerical methods are used in the literature. For most problems of interest there are multiple numerical methods that can be used to obtain a solution to the model equations (and perhaps some methods that _cannot_ obtain a solution). Several factors to consider when choosing between numerical methods are: general computational performance, appropriateness for the planned computing hardware (e.g. GPUs), scalability, ease of implementation, and availability of libraries. Each researcher may have their own unique balance of these factors that leads them to choose a numerical approach. 

These choices can be very important. The performance of different methods for a given problem can vary by orders of magnitudes. Likewise the complexity to implement the methods can vary by orders of magnitude -- some solvers can be written in a few tens of lines of code, some may take tens of thousands of lines. The path-dependency of the choices are also variable. Transitioning from a spectral code to a finite element code might necessitate an entire rewrite. Transitioning from one implicit time integration method to another may take a few hours.

A phase-field code involves a few different types of numerical methods. Different choices for each type are possible, but not all combinations are possible or advisable. In the end, to determine the numerical implementation for your phase-field model you will need to decide on a collection of numerical methods and approaches that are suitable for your problem and work well together. 


(Add discussion of conservation laws, symmetries, etc., refer to model formulation section)

## Start simple, then selectively move to more complex methods (Steve)

## Choosing a spatial discretization (Steve)
Four main types of spatial discretizations are used for phase-field modeling: finite difference, finite volume, finite element, and Fourier pseudospectral. Each of these methods has been used for simulation results uploaded to PFHub. Examples for each method are: finite difference - [Memphis](https://github.com/memphis-snl/memphis), finite volume - [FiPy](https://github.com/usnistgov/fipy), [Fenics](https://github.com/FEniCS), finite element - [MOOSE](https://github.com/idaholab/moose), [PRISMS-PF](https://github.com/prisms-center/phaseField), Fourier pseudospectral - [MEUMAPPS](https://code.ornl.gov/meumapps/meumapps)).

Here we give a brief overview of the strengths and weaknesses of each of these spatial discretization approaches. Aiming for brevity over completeness, this discussion skips over the considerable nuance in the capabilities of these methods.

### Finite difference

### Finite volume

### Finite element

### Fourier Pseudospectral
Strengths:
- (list)

Weaknesses: 
- (list)

(Add a discussion on adaptive meshing)
(Add a discussion on SBM, IIM, etc)

## Choosing a time integration methods (Alex)

## Choosing linear and nonlinear solvers (if needed) (Alex)

# Choosing appropriate numerical libraries and/or what to write yourself (Steve)

## Investigate existing solutions before writing your own

### Consider how existing libraries interact

## Consider licensing

# Further reading (TBD)

***

Topics we want to move to other sections:
- Conservation laws and symmetries (Model Formulation)
- Have an expectation going in (Model Formulation)
- Add pieces of the model one part at a time during debugging (Software Development)
- Ensure physical expectations are respected (Software Development)

***

OLD TEXT


Contributors: Stephen DeWitt, Alex Chadwick

Alex Chadwick, Steve Dewitt
* Carefully consider your spatial discretization scheme (FFT, FD, FV, FEM)
* Consider your temporal discretization scheme and use temporal error estimation when possible (implicit, explicit, etc.)
* Identify relevant conservation laws and symmetries for your model and carefully ensure they are respected even after long times
* Start small and add complexity. Add pieces to the model one part at a time during debugging. Check to see if it is working, then add more, then test again.
* Have an expectation going in (back of the envelope, consider basic physics) and if it doesn’t do that, figure out why.










