Nana Ofori-Opuku, Jim Warren, Pierre-Clement Simon

* Review the literature
  * Start with a careful lit review and see what others have done.
  * Take the time to understand the derivations from the literature.
  * Consider good examples from the literature (Can we list these on PFHub?)
* Clearly define the equations, parameters, initial conditions, and boundary conditions
Perhaps the most critical aspect of creating a phase field model is the care that needs to taken when formulating the model.  Specifically, all of the variables need to be clearly defined, and ideally should be either parameters that can be traced to thermodynamic variables or other physical constraints. Typically a phase field model is written as an integral  of an energy, and in this case we consider the energy to be free energy
$$F=\int dV\left[w(variables\quad and\quad their\quad gradients)\right].$$
So we need to determine a (free) energy _density_ $w$, that is, a free energy per unit volume.  In bulk thermodynamics, a free energy is usually thought of $F=F(T,V, N_i)$ where $V$ and $N_i$ are volume and particle numbers. If we decide we don't want to consider elasticity, then we can compute the bulk density $f=f(T,n_i)$, with $n_i=N_i/V$. It is then usually postulated that in addition to the thermodynamic variables there are any number of _phase fields_ $\phi_j$ and the total density is written $$w=w(T,n_i,\phi_j, \nabla\n_i, \nabla\phi_j)$$

  * Think through the definition of every variable. Determine the best independent variable.
  * Clearly define and pose your physical problem before solving (Show example)
  * Complete dimensional analysis and understanding relevant scales; state the reference frame
  * Plot your free energy before implementing it
  * Consider the impact of interpolation functions, barrier functions, etc.
  * Consider every boundary term and make sure you aren’t eliminating important terms. Check the fluxes (add benchmark problem or discussion to Poisson problem?)
  * (Show examples on PFHub, possibly benchmark problems?)
* Be mindful of your assumptions and approximations
  * If possible, run a small test problem with and without approximations and to quantify their impact
  * Consider how approximations change in different dimensions and symmetries
  * If possible, avoid assuming symmetry to reduce the complexity of your problem
* Carefully consider your length and time scales
  * Identify the smallest feature size of interest in your problem
  * Identify the smallest length scales of interest for all physics and consider how they interact
  * Identify the smallest time scale of interest in your problem
* Non-dimensionalization
  * It gets MUCH harder with coupled physics, so be careful