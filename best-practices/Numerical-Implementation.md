When writing your own phase-field simulation code or when choosing among existing codes, the numerical implementation of the model is an important consideration. This section of Phase-Field Best Practices Guide is split into two subsections -- one focused on choosing appropriate numerical methods and one focused on choosing whether to code your own solvers or use existing libraries (and how to choose between existing libraries. Although these subsections are presented sequentially, these choices are more iterative than sequential. For example, you may start out deciding that a certain set of numerical methods are promising, but then switch to others after considering the availability of libraries.

# Choosing an appropriate numerical method
There is no consensus on what the "best" numerical methods for phase-field modeling are. In fact, given the diversity of the models and settings under the phase field umbrella, it is unlikely that any single collection of methods would be optimal for all phase-field modeling. Instead, a wide variety of numerical methods are used in the literature. For most problems of interest there are multiple numerical methods that can be used to obtain a solution to the model equations (and perhaps some methods that _cannot_ obtain a solution). Several factors to consider when choosing between numerical methods are: general computational performance, appropriateness for the planned computing hardware (e.g. GPUs), scalability, ease of implementation, and availability of libraries. Each researcher may have their own unique balance of these factors that leads them to choose a numerical approach. 

These choices can be very important. The performance of different methods for a given problem can vary by orders of magnitudes. Likewise the complexity to implement the methods can vary by orders of magnitude -- some solvers can be written in a few tens of lines of code, some may take tens of thousands of lines. The path-dependency of the choices are also variable. Transitioning from a spectral code to a finite element code might necessitate an entire rewrite. Transitioning from one implicit time integration method to another may take a few hours.

A phase-field code involves a few different types of numerical methods. Different choices for each type are possible, but not all combinations are possible or advisable. In the end, to determine the numerical implementation for your phase-field model you will need to decide on a collection of numerical methods and approaches that are suitable for your problem and work well together. 

Before deciding on a strategy for a numerical implementation, we strongly recommend that you put thought into your problem(s) of interest. Understanding the governing equations, boundary conditions, initial conditions, coupled physics, expected symmetries and other factors discussed in the [Model Formulation section](https://github.com/usnistgov/pfhub/wiki/Model-Formulation) will aid you in deciding on how to implement your model numerically.

## Start simple, then selectively move to more complex methods
In general, we recommend that you start with a simple method and then add complexity selectively where justified. There are a few benefits to this approach. 
1. Simpler methods are usually easier to implement, decreasing the time from starting to running your first test simulation. This gives your an earlier opportunity to identify unexpected issues in your model formulation that you didn't catch before implementing it. Part of what makes a simpler method easier to implement is that a simpler method is often easier to debug and/or there are fewer ways to for it to fail.
2. The simpler implementation can be a backup option if the development of a more complex option takes longer than expected. Even following the [best practices for software development](https://github.com/usnistgov/pfhub/wiki/Software-Development), code development times can be unpredictable. A suboptimal backup implementation might get you through your first milestones while you're debugging a more advanced method.
3. You may learn that the simpler option fulfills your needs. Complex methods aren't always better; the problem of interest might not need or justify investment in more complex methods.
4. Even if the simpler method doesn't fulfill your needs, it may illuminate where added complexity is worth investigating ("these small explicit time steps are bogging me down, I should try an implicit time integrator", "I'm wasting so many resources in this area where nothing happens, I should try adaptive meshing").
5. Solutions obtained with the simpler method can be used as reference solutions as part of your [code verification strategy](https://github.com/usnistgov/pfhub/wiki/Software-Development). Obtaining the same solution with two methods is no guarantee that both are correct, but it is an encouraging sign. And certainly if two methods yield different solutions, the implementations require attention.

This all said, there may be some compelling reasons to start with more complex methods. One such reason is if the method is already implemented in an off-the-shelf package. Other numerical considerations could come into play: an unpreconditioned Krylov solver is _simpler_ than a preconditioned one, but the preconditioner stabilizes the solution and may be more forgiving for non-optimized simulation parameters in an initial exploratory phase for a project and may be _simpler to use_.

## Choosing a spatial discretization
Four main types of spatial discretizations are used for phase-field modeling: finite difference, finite volume, finite element, and Fourier pseudospectral. Each of these methods has been used for simulation results uploaded to PFHub. Examples for each method are: finite difference - [Memphis](https://github.com/memphis-snl/memphis), finite volume - [FiPy](https://github.com/usnistgov/fipy), finite element - [MOOSE](https://github.com/idaholab/moose), [PRISMS-PF](https://github.com/prisms-center/phaseField), [Fenics](https://github.com/FEniCS), Fourier pseudospectral - [MEUMAPPS](https://code.ornl.gov/meumapps/meumapps)).

Here we give a brief overview of the strengths and weaknesses of each of these spatial discretization approaches. Aiming for brevity over completeness, this discussion skips over the considerable nuance in the capabilities of these methods.

### Finite difference
Finite difference discretizations are one of the most common spatial discretizations for phase-field codes. The field data is stored on the vertices of the mesh and derivatives are approximated using variable values at the point of interest and/or neighboring points. See the [Wikipedia page](https://en.wikipedia.org/wiki/Finite_difference_method) for a general introduction. While many flavors of finite difference methods exist, most finite difference phase-field codes use structured, uniform grids. 

Strengths:
- Simple to code
- Minimal computational overhead
- Adaptive meshing is possible

Weaknesses:
- Conservation is not guaranteed depending on the stencil 
- Difficult to use on complex geometries (much more complicated on structured, non-uniform grids and much, much more complicated (impossible?) on unstructured grids)
- Adaptive meshing is constrained by need for a structured mesh
- Increased order of accuracy requires a wider stencil (i.e. points further away from the point of interest), which can be difficult for treating boundaries

### Finite volume
With finite volume methods, the field data is stored for each element in the mesh (i.e., the "finite volume") and changes to the field data is calculated by summing the fluxes through the faces of the element. Therefore, finite volume methods are inherently conservative. Because the flux calculations are done on the faces, finite volume methods can be used on unstructured meshes. Also as a result of the emphasis on fluxes, finite volume methods solve the weak form of a PDE. See the [Wikipedia page](https://en.wikipedia.org/wiki/Finite_volume_method) for a general introduction.

Strengths:
- Naturally conservative
- Can be used for arbitrary geometries (via unstructured meshes)
- Simpler to implement than finite element methods

Weaknesses:
- More complicated to implement than finite difference or Fourier-pseudospectral
- Orders of accuracy higher than two substantially increase complexity

### Finite element
Finite element methods are the most complex of the common spatial discretization methods for phase-field codes. In a finite element method, field values are stored on pre-defined places of each element (the "degrees of freedom"). 

### Fourier Pseudospectral
Strengths:
- (list)

Weaknesses: 
- (list)

(Add a discussion on adaptive meshing)
(Add a discussion on SBM, IIM, etc)

## Choosing a Time Integration Method

If your model is time dependent, you will need to choose a scheme for integrating in time (or time stepping).
A time integrator is typically described in terms of its order of accuracy and whether it is explicit or implicit.
Classic examples include:

- Forward Euler (FE) method, a first-order explicit method
- Backward Euler (BE) method, a first-order implicit method
- Crank-Nicolson (CN) method, a second-order semi-implicit method

These methods often serve as prototypes for other families of general purpose time integrators that have successfully been employed in phase-field codes.
**Many of the community codes that participate in PFHub already offer selections of time integrators; the documentation of those packages will often include suggestions on what to choose for your model.**

If you are using a code that does not provide its own time integrators or you are writing your own code, there are many factors to consider when picking a scheme.
**The "best" time integrator for your model will depend upon your governing equations, the spatial discretization, any required linear and nonlinear solvers, and even the computational hardware you have available.
You may need to experiment with different schemes to find the right balance of performance and accuracy for your needs.**
This last step can require significant amounts of time and coding.

If you need to implement your own time integrator, we provide a brief overview of integration schemes and their strengths and weaknesses, but the discussion serves as a relatively high-level overview.
Time integration is an active area of research across the phase-field, applied math, and computational science communities, and it is impossible to cover every consideration.

### General Guidelines

1. For initial development, it is best to start with simpler schemes like Forward Euler. This will allow you to gain understanding of your model's behavior, check for bugs in the basic mechanics of the code, and start estimating the cost of simulations. If the model is inexpensive or you don't plan to use the code more than a few times, a basic integrator may be all you need.
1. If you are forced to use small time steps on the scale of time you want to simulate, you might consider an implicit integrator (again, start with simpler schemes like BE or CN).
1. If your model contains varying time scales (e.g. from coupled physics, concentration-dependent mobility) and you have difficulty maintaining a stable time step or find that the convergence is unpredictable, adaptive time stepping will likely be helpful. If your using explicit schemes, consider trying an embedded Runge-Kutta method. For implicit schemes, you might try a higher-order BDF method if your right-hand-side function is expensive to compute or a diagonally implicit Runge-Kutta method.
1. If you need to solve an elliptic governing equation simultaneously ([as in Benchmark 6](https://pages.nist.gov/pfhub/benchmarks/benchmark6-hackathon.ipynb/)), the resulting system of differential-algebraic equations (DAEs) is likely to be very stiff. Even if the time-dependent portion is not expensive to evaluate, the cost of constantly performing the elliptic solve can be significant with explicit methods. Consider BDF methods, diagonally implicit or additive Runge-Kutta methods, or Rosenbrock methods.
1. For coupled physics, carefully examine how each equation is related. Some time dependent terms may be less strongly coupled then others or be more costly to evaluate in a fully implicit scheme, so you might consider a semi-implicit or ImEx scheme such as an additive Runge-Kutta method.

Many families of time integrators have variants that can choose the time step size adapatively.
Additionally, the Adams and BDF methods have implementations with variable order of accuracy.
**If your code does not already provide time integration, many packages exist for various flavors of time steppers**, including but not limited to [SUNDIALS](https://github.com/LLNL/sundials), [PETSc TS](https://petsc.org/release/docs/manualpages/TS/index.html), [Tempus](https://trilinos.github.io/tempus.html), and [DifferentialEquations.jl](https://github.com/SciML/DifferentialEquations.jl).



### Explicit vs. Implicit Methods

In explicit methods, the solution at a future time step is only a function of previous time steps.
By comparison, for implicit methods, the solution at a future time step is a function of the future and previous time steps.
Forward Euler, for example, has the form $(u^{n+1} - u^n) / \Delta t = f(u^n)$, and Backward Euler has the form $(u^{n+1} - u^n) / \Delta t = f(u^{n+1})$.
Broadly, we can summarize the strengths (+) and weaknesses (-) as follows:

| | Explicit | Implicit |
| --- | :---: | :---: |
| Code complexity | + | - |
| Time step cost | +  | - |
| Time step size | - | + |
| Memory usage | + | - |

However, there are notable exceptions for each row.
Additionally, choices that influence each row of the above table also affect the overall consistency of a scheme.

**Complexity:**
In general, explicit solvers do not require nonlinear solvers for the time-dependent portions of the model, and linear solvers are either not required (finite difference methods, many finite volume methods) or only require the inversion of the mass matrix (finite element methods).
This reduction in necessary solver components can reduce overall development time (less code, less debugging), which may allow you to start running simulations sooner.
Additionally, from a working FE code, it is straightforward to implement either explicit/embedded Runge-Kutta methods, Adams-Bashforth methods, or Predictor-Corrector (e.g., Milne) methods.

By comparison, fully implicit methods will usually require the implementation of nonlinear and linear solvers.
Some methods might allow for one of these eliminated: for example, the linearly implicit Rosenbrock Methods do not require a nonlinear solver.
However, most codes will adopt a modified Newton method where a linear solve is required at each nonlinear iteration.
The BE method can be a prototype for various flavors of implicit Runge-Kutta methods (IRK, DIRK, SDIRK, ESDIRK, etc.), Adams-Moulton methods, or Backward Differentiation Formula (BDF) methods, but there is less similarity between these methods than there is between the explicit methods.

**Time step cost and size:**
Due to the need to solve a (non-)linear system of equations, one time step of an implicit method can orders of magnitude more expensive than one time step of an explicit method.
If iterative solvers are employed, the cost of each step will also with the overall conditioning of the system from one time step to the next.

However, it is well-known that explicit solvers often have strict requirements for the stable time step size (e.g., $\Delta t \propto \Delta x^2$ for FE discretization of heat equation).
By comparison, most implicit methods are either unconditionally stable or have much wider stability regions
For a given time interval and similar order of accuracy, an explicit method will usually take many more time steps than an implicit method, which can dramatically increase the accumulated truncation error.
Also, if the increase in stable step size is large enough, the implicit method may end up requiring less walltime to solve the entire model.

**Memory usage:**
Explicit and implicit schemes can have different requirements on the amount of RAM that is needed for the same overall problem size.
If we consider the FE and BE methods, both can be implemented with two vectors: one for $u^n$ and one for $u^{n+1}$.
For the explicit method, this places no restrictions on the resulting solver algorithm: you can solve for $u^{n+1}$ and then either copy it to $u^n$ or swap the associated pointers in the code.
However, economizing memory in the implicit scheme limits your method to classical iterative methods like Newton-Gauss-Seidel, which may not offer satisfactory performance in your overall code.
More powerful solvers like Newton-Krylov methods will require more memory, but will allow the implicit method to converge quickly.

While not universally true, this leads to a rule of thumb that for equal numbers of stages or steps, an explicit scheme will require less memory than an implicit scheme.
However, low-order implicit schemes may be able to take significantly larger time steps than even high-order explicit schemes, which can equalize the overall cost.

### Semi-Implicit and ImEx Methods

In semi-implicit and implicit-explicit (ImEx) methods, different terms in the governing equations are approximated by different implicit or explicit schemes.
These methods have a long history in the phase-field community and, as suggested by their name, behave "in between" explicit and implicit schemes.
For example, convex splitting methods for the Cahn-Hilliard equation naturally result in implicit and explicit terms.
Semi-implicit methods are also the default choice in Fourier pseudospectral methods.
In more general models, physics with "fast" time scales may be solved implicitly, while physics with "slow" time scales may be solved explicitly.

The resulting schemes are usually much cheaper than fully implicit methods.
The largest stable or accurate time step size will typically be reduced compared to an implicit scheme, but is usually much larger than an explicit scheme.

### Time Step Adaptivity

When choosing the time step size of an integrator, there is a need to balance computational cost (i.e., larger step size, fewer time steps, lower cost) and the numerical accuracy (smaller step size, better approximation of time derivatives, lower error and improved solvability).
Just as we can adaptively refine and coarsen the mesh of a spatial discretization to improve accuracy or reduce computational cost, we can also employ adaptive methods when choosing a time step.
In many Runge-Kutta and Rosenbrock methods, the scheme provides an embedded estimate of the error in the solution.
A weighted norm of this error can be compared to a specified tolerance, which decides if the time step is accepted or rejected, and then the step size can be adjusted by a PID controller or some other filter.
In multistep methods, we can derive estimates of the leading truncation error, which then allows us to check the accuracy of a step.
However, different methods will have different rules about how to change step size: Runge-Kutta methods can usually change the step size by large amounts every time step, but multistep methods often have to change by smaller amounts or only every few time steps.

When properly implemented, adaptive time stepping improves confidence in solution quality, minimizes the chance of your solution "exploding" from too large of a time step, and can save time with expensive schemes by reducing step size in fast-changing regions of time and increasing it when the dynamics are slower.

## Choosing Linear and Nonlinear Solvers (If Needed)

Depending on your spatial/temporal discretizations and whether you need to solve any elliptic governing equations, you may need to implement or choose a set of appropriate linear and nonlinear solvers.
**Many codes will already provide solvers that work well for their packages.**
For example, if you were implementing a model in FEniCS, the developers have already exposed options from PETSC's nonlinear and linear solver interfaces and you can easily switch between different dense, sparse, and iterative methods.
Even if you are implementing your own code, **solvers may already be available from the libraries you link to and you may not need to write your own.**
For example, SUNDIALS leverages Jacobian-free Newton-Krylov (JFNK) methods for most of its time stepper modules and also provides a general nonlinear solver with several varieties of inexact Newton and fixed-point methods, and all a user needs to get started is their right-hand-side or residual functions.

If you need to write your own solvers, we provide some general guidelines below.

For nonlinear systems of equations, you will likely employ a modified or inexact Newton method (likely JFNK) that performs a linear solve at each step or a Full Approximation Scheme (FAS) multigrid solver.
These are powerful methods with extensive histories in the literature that can solve large numbers of unknowns and can scale across computational resources.
When properly implemented, both can have similar levels of performance, but Newton methods are very sensitive to the linear solver and the globalization of the solve, while FAS is sensitive to the employed relaxation and prolongation/restriction schemes.

It is not trivial to switch between nonlinear solvers.

For linear systems (either from the governing equations or within a Newton method), the choice will depend on the size of your simulation and whether you can easily evaluate a Jacobian matrix of your system.
Up to a few thousand unknowns, direct linear solvers (e.g. LAPACK, UMFPACK, cuSolver, SuperLU) that offer dense or sparse variants of typical methods like LU decomposition and QR factorization will often be efficient, provided it is easy to provide the Jacobian matrix.

Remember that dense direct solvers typically scale O(n^2) for required memory and O(n^3) for the number of operations and quickly become unsolvable.
Sparse direct solvers have much different scaling requirements and will depend on the particular method or library.

For millions or billions of unknowns across large numbers of CPUs or GPUs, iterative solvers are usually necessary.
Here, a wide range of options exist; in particular, relaxation, multigrid, and Krylov methods can all parallelize well.
Stationary relaxation methods like the Jacobi, Gauss-Seidel, and SOR methods are attractive in that they consume very little memory, but they converge slowly and require the diagonal of the Jacobian matrix.
However, these methods underpin many Geometric Multigrid solver methods, which can converge very rapidly on regular structured grids.

With Krylov methods (e.g. Conjugate Gradient, GMRES, BiCGSTAB, TFQMR), at a minimum the user needs to evaluate Jacobian-vector products.
For well-conditioned systems, convergence is generally much faster than relaxation methods, but quite often you will also need to supply a preconditioner, which contains an approximate inverse to the overall Jacobian.
Many options are available for preconditioners, for example a single iteration of a relaxation or multigrid method, incomplete LU and Cholesky factorizations, or sparse approximate inverses.
The goal is that the preconditioner should be much less expensive to assemble and invert than the actual Jacobian and should reduce the number of iterations of the Krylov solver.

It is not trivial to switch from a relaxation or multigrid solver to a Krylov solver (or vice versa), although the former methods can be used as preconditioners for the latter.
Changing from one Krylov method to another can be relatively straightforward, but some are restricted to systems that are symmetric positive definite.
Modifying the preconditioner can have varying difficulty: switching from a Jacobi to a Gauss-Seidel preconditioner is trivial, but switching to an ILU preconditioner would require much more effort.

# Choosing appropriate numerical libraries and/or what to write yourself (Steve)

## Investigate existing solutions before writing your own

### Consider how existing libraries interact

### Consider local expertise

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










