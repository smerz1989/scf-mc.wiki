# **Welcome to the scf-mc wiki!**

## Principle
Polymers are grown as 2D SAW's from a nanoparticle surface.  A hexagonal lattice is used in order to better look at the effects of faceting of the nanoparticle surface.

## Code

The code is written in python and uses numpy.  Occupied lattice sites are kept track of in the lattice array.  The various SAW's are saved as individual numpy arrays containing the [x,y] coordinates of each step listed in order.  SAW's are created using the hex_Saw function which takes has an option to specify where the initial step is located.