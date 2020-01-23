# To Does 

## Initial 
* **create API**
* Create modules and only retain subroutines that work/are utilised by the code
* Write derived types 
* Add assert module with preprocessing 
* Add cmake 
* Add some form of unit testing framework
* Write an API such that it works with Alex's DPhil tight-binding code and other codes: Once data is read in, then put into objects of derived types 
* Wrap some MPI calls, in the same way Alex has done with DL_POLY. Also would like to make it compatible with DFTB+'s MPIFX library/wrappings. 
* Set up CI and build testing 

## Extending Functionality and Improving the Physics
* Look at a general way of obtaining basis functions and/or two-centre integrals
* Use an approximation for when r=r' 
* Implement Ohno-like formula for Coulomb integral approximation 
* Implement Scalapack or some MPI solver to diagonalise the 2-particle Hamiltonian: Excitation energies and 2-particle wave functions. 
* Replace bi-CG with something faster/more stable 
* Look at implementing the multi-shift solver for increased speed 