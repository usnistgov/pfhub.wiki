!-- Output copied to clipboard! -->

<!-----

Yay, no errors, warnings, or alerts!

Conversion time: 0.602 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β33
* Fri Jun 10 2022 10:48:24 GMT-0700 (PDT)
* Source doc: Including Best Practices on PFHub
----->


**Phase Field Best Practices (cont. discussion from PFXII) **

**Schedule (Times in CT)**



* 2:15 PM – Review list of itemized best practices from our last meeting
* 2:30 PM – Discussion: How do we best utilize PFHub as a resource for best practices?
* 3:00 PM – Discussion: Plan collective writing of best practices and assign teams with a lead
* 3:20 PM – Set tentative procedure and dates for getting PF Best Practices on the PFHub website.

**Phase Field Best Practices (cleaned up and itemized list)**



* **Model formulation** - **Nana Ofori-Opuku, Jim Warren, Pierre-Clement Simon**
    * Review the literature
        * Start with a careful lit review and see what others have done.
        * Take the time to understand the derivations from the literature.
        * Consider good examples from the literature (Can we list these on PFHub?)
    * Clearly define the equations, parameters, initial conditions, and boundary conditions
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
* **Numerical implementation -** **Alex Chadwick, Steve Dewitt**
    * Carefully consider your spatial discretization scheme (FFT, FD, FV, FEM)
    * Consider your temporal discretization scheme and use temporal error estimation when possible (implicit, explicit, etc.)
    * Identify relevant conservation laws and symmetries for your model and carefully ensure they are respected even after long times
    * Start small and add complexity. Add pieces to the model one part at a time during debugging. Check to see if it is working, then add more, then test again.
    * Have an expectation going in (back of the envelope, consider basic physics) and if it doesn’t do that, figure out why.
* **Data generation and curation **- **Trevor Keller, Daniel Wheeler**
    * Save the data from your published work as much as possible, with meta data
    * Save the inputs used to produce the results from all your published work
* **Software** - **Jon Guyer, Daniel Schwen**
    * Start small and ensure quality before getting bigger
    * Follow good coding practices – Commenting, metadata, documentation!!!, version control
    * Include regression testing (simple tests); use existing tools or build simple scripts. Tests can be run on multiple architectures.
    * Apply code verification - Connection of your model to a sharp interface model/asymptotics and analytical or known solutions.
* **Problem setup** - **Larry Aagesen, David Montiel, Sourabh Kadambi, Sudipta Biswas**
    * Check domain size and dimension issues
        * Don’t assume 1D, 2D, and 3D results will be the same
    * Try different boundary conditions and check their impact
    * Carry out convergence studies
        * Carry out time step convergence studies. Try higher-order schemes, adaptive time stepping, etc. For explicit time integration, know your stability limit
        * Carry out a convergence study on the interfacial width. Include impact on all coupled physics. (Demonstrate how to do it on PFHub).
        * Carry out mesh convergence study AFTER you have finalized your interfacial width
    * Assume your results are wrong until you prove to yourself they are right
        * Test rotations, translations, etc.; Purposely misalign problem with the mesh and see impact of result
        * Understand the kinetic behavior you are modeling. Have something to compare against.
* **Result Dissemination** -** Mike Tonks, Damien Tourret**
    * For postprocessing and plotting:
        * If you nondimensionalize your model, dimensionalize your results before plotting
        * Use automated scripts as much as feasible, or use a well-defined and documented reproducible protocol, reducing the amount of "manual" operations to a minimum.
    * In your papers:
        * Provide all of the information needed for someone else to reproduce your results
        * Clearly state all assumptions, including for equations you take from the literature
        * Prove that your new models solve correctly using simple problems before doing large demonstration problems



**How do we best utilize PFHub as a resource for best practices?**

**_Ideas from last time_**



* Have list of best practices on the site
    * List them in a logical order, in terms of steps to walk through** **
* Have annotated examples illustrating WHY the BPs are so important. **Demonstrate, don’t just state it**. Show what goes wrong when you don’t do it.
* Troubleshooting section?
    * Ideas on model
    * Ideas on specific discretizations (FEM, FD, FFT, FV, etc.)

**_Current plans_**



1. How
    1. Built-in wiki on PFHub
    2. Migrate a wiki to Github
2. What
    3. Mandatory: Start with the items we have above
    4. Mandatory: Examples of it working and examples of it going wrong
    5. Optional: Use the benchmark problems whenever possible
    6. Optional: References to books and papers
    7. Optional: Links to other online resources
    8. Optional: Lessons learned from in-process problems/gold standards
3. Structure
    9. Top level best practices page
    10. Separate page for each high-level topic

**_Due Dates_**



* Wiki Migration, with some instructions on how to add equations -
* First edits -
* Monthly meetings of writing team
* Ready for next meeting by
