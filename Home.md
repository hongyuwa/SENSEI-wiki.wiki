# SENSEI
(NOTE: UNDER CONSTRUCTION)

**SENSEI**: **S**tructured, **E**uler / **N**avier-**S**tokes, **E**xplicit / **I**mplicit, Finite Volume Solver  

Jump to: [Discretization](#discretization) - [Installing](#installing) - [Using](#using) - [Modifying](#modifying)

## Discretization
- Grids:
    - 2D / 3D
    - Structured
    - Single-Block / Multi-Block
- Governing Equations:
    - Euler / Navier-Stokes Equations
- Assumptions:
    - Perfect Gas, Negligible Body Forces
- Inviscid Fluxes:
    - Roe
    - Van Leer
    - Steger-Warming
    - Steger-Warming + Buning SP Fix
    - AUSM
    - AUSM+
- Slope Limiters:
    - OSPRE
    - Van Albada
    - Van Leer
    - minmod
    - superbee
    - Michalak
- Viscous Fluxes:
    - Green-Gauss Gradients


### Prerequisites
You must have:
* Git installed on your system
* [[GCC|GCC]] >= 4.7.4, 4.8.3, 4.9.0 ( previous versions may have ICE's ) or [ifort] >= 14.0
* A text editor, Vim, gVim, Emacs, etc...
* [pFunit]

For more information on using Git, see [Setting up Git]

### [Building SENSEI]

### [Building SENSEI after updates]

### [Building Doxygen Documentation]

### [Monitoring CI Builds]

### [Adding Directories and Files to SENSEI]

### Coding Standard
NB: If you push a commit that has lines longer than 80 characters or that have trailing whitespace, the commit will be rejected and you will have to rewrite your history to get your commits pushed.
This is a huge pain.  Therefore, avoid having to do it by following the coding standard.

* No tabs in C or Fortran code!
* No trailing whitespace!
* [80 column line limit in Fortran].
* All code should be in modules except for included functions from the functions directory.
* File names match module names.
* Name all Fortran files with a .f90 file extension to indicate free format files.

### [TODO's]

### [Indexing Documentation]