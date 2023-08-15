Nana Ofori-Opuku, Jim Warren, Pierre-Clement Simon

* Review the literature
  * Start with a careful lit review and see what others have done.
  * Take the time to understand the derivations from the literature.
  * Consider good examples from the literature (Can we list these on PFHub?)
## Clearly define the equations, parameters, initial conditions, and boundary conditions
Perhaps the most critical aspect of creating a phase field model is the care that needs to taken when formulating the model.  Specifically, all of the variables need to be clearly defined, and ideally should be either parameters that can be traced to thermodynamic variables or other physical constraints. 
 
At this point we need to think through the definition of every variable and determine the best independent variable.  Often one can attack this by thinking about what is being held _fixed_.  For example you may be considering a system at fixed temperature and volume (as is often convenient for computations). In that case, one would probably start with a Helmholtz free energy.  We consider this below, although one can make similar arguments in other situations!

Elaborating, typically a phase field model is written as an integral of an energy density, and in this case we consider the energy to be free energy  We then write
$$F=\int dV\left[w(variables\quad and\quad their\quad gradients)\right].$$

So we need to determine a (free) energy _density_ $w$, that is, a free energy per unit volume.  In bulk thermodynamics, a free energy is usually thought of $F=F(T,V, N_i)$ where $V$ and $N_i$ are volume and particle numbers. If we decide we don't want to consider elasticity, then we can divide through by the volume and compute the bulk density $f=f(T,n_i)$, with $n_i=N_i/V$. It is then usually postulated that in addition to the thermodynamic variables there are any number of _phase fields_ $\phi_j$ and the total density is written $$w=w(T,n_i,\phi_j, \nabla n_i, \nabla\phi_j)$$

Once one has decided on the thermodynamic picture. It is best to get a bit more specific in posing your physical problem. We already decided to formulate things in terms of a free energy (so we're at fixed temperature).  Now lets say we want to consider a binary solution where there are just two phases (say liquid and solid).  We could have considered three components $c_1, c_2, c_3$, or five phases $\phi_1 ...\phi_5$
 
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