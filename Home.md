Welcome to the FluidMechanicsProjects wiki!

The idea behind this project is to create a sort of numerical "portfolio" of some stuff I've been working on (mostly as assignments when I was a student). I searched through some old (academic) projects of Fluid Mechanics, re-compiled them, made them look better and eventually pushed them to GitHub.

These different solvers are coded in C++ 

This project could also be seen as a general help for students who happen to be learning the different numerical techniques for solving fluid mechanics problems (it can be very tough at forst!). People could eventually clone the repositery on their machines, run the solver(s), check the details of the code (spot bugs and report them :)) and... maybe even come up with something better...

Any comments are welcome!!! 

***

# Radial Equilibrium Equation (REE) solver

## Theoretical Background 

## TODOs 
1. implement analysis mode 
2. implement matrix solver to replace the not-fancy-at-all time relaxation technique
4. The 1D meanline design/analysis solver should be external to REE project
4. implement basic GUI (Qt?)
5. Make FluidMechanicsProjects a library (dll) from which functions can be called by UnitTester (console window project)

# 1D-meanline design solver for axial compressors 

Use of velocity triangle and simple thermodynamic relationship at meanline. Ideally, loss models should be implemented to reach more accurate results.

# 2D-Laplace Equation Solver

In fluid mechanics, the Laplace equation can be used for solving non-viscous irrotational incompressible flows over airfoils (within the small-disturbance approx. limits)

## Theoretical background

## TODOs

0. implement
