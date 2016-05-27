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

### Setting up your [bashrc]

### Setting up on [NCSU ARC]

### Setting up your text editor
By default, the AOE CFD lab computers should have Vim/gVim 7.2 and Emacs 23.1.
See the following for helpful configuration files.

[Setting up gVim]

[Setting up Emacs]

You could also use gedit or any other text editor you wish.
Do note that the current version of gedit has a bug where tabs don't automatically get turned into spaces.

### Checking out SENSEI

SENSEI uses the Git distributed version control system ( DVCS ).
With Subversion, you 'check out' a repository, with Git, you 'clone' your repository.
The difference is that Subversion uses one central repository that everyone commits to while in Git,
each clone is it's own repository.
This means that you can commit to your local repository before pushing to the global repository, allowing you
to check your work and only push information when you're ready.

To clone SENSEI, open a terminal and run the following, you must be connected to the AOE domain!

git clone file:///home/roycfd/Repository/SENSEI.git/ <path-to-local-repository>

This will create a directory called SENSEI within your <path-to-local-repository>.
If you leave <path-to-local-repository> blank, Git will create the SENSEI directory in your current working directory.

[Cloning on Windows w/ TortoiseGit]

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