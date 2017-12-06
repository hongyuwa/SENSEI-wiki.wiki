## Contents

- [Cloning on Linux](#cloning-on-linux)
- [Cloning on Windows](#cloning-on-windows)
- [Building SENSEI](#building-sensei)
- [Building SENSEI after updates](#building-sensei-after-updates)
- [Building Doxygen Documentation](#building-doxygen-documentation)

## Cloning on Linux

SENSEI uses the Git distributed version control system ( DVCS ).
With Subversion (SVN), you 'check out' a repository.
With Git, you 'clone' your repository.
The difference is that SVN uses one central repository that everyone commits to while in Git,
each clone is it's own repository.
This means that you can commit to your local repository before pushing to the global repository, allowing you
to check your work and only push information when you're ready.

To clone SENSEI, open a terminal and run the following:

```js
git clone git@github.com:/cjroy/SENSEI.git
```

This will create a directory called SENSEI within your 'path-to-local-repository'.
If you leave <path-to-local-repository> blank, Git will create the SENSEI directory in your current working directory.

## Cloning on Windows

If you try to clone the repository using TortoiseGit for Windows, the default settings will screw up the line endings. To fix this, do the following:
* From the start menu, go to Git, then select Git Bash
* In the terminal, type the following:

```js
git config --global core.autocrlf input
```

## Building SENSEI
### CMake system
SENSEI now uses a CMake build system. It requires CMake version >= 3.6 (TODO: this could potentially be relaxed after some testing).
This is installed on roycfd and should be included in your path.

You will really want to build in another folder!
There is no distclean so you can really dirty up your source directory if you build there.
See [this](https://cmake.org/Wiki/CMake_FAQ#Out-of-source_build_trees) for more details.
It is suggested to have a directory for your optimized build and a directory for the debug build.
These are typically `release` (or `opt`) and `debug` in the top level of the SENSEI directory.

There are two steps for building SENSEI with CMake.
In the build directory run the following:
```sh
cmake /path/to/SENSEI/  # the path can be relative (typically ../)
make
```

The first step is the configuration or setup step which you should only ever have to do once.
In this step you will want to set all the options that you want.
The first option to set is `-DCMAKE_BUILD_TYPE`, which chooses the type of build that will be performed.
There are currently two options `Release` and `Debug`.
Setting this option will enable the correct respective flags for gfortran (TODO: enable flags for other compilers).
If you want to enable profiling you can add -DPROFILE=ON (default is OFF).
If you want to enable more flags you can set them with the `-DCMAKE_Fortran_FLAGS_DEBUG` or `-DCMAKE_Fortran_FLAGS_RELEASE` (not sure this still works... might be `-DUSER_DEBUG_FLAGS` and `-DUSER_RELEASE_FLAGS`).
Another option that you may or may not have to set, depending on the defaults for cmake, is `-DCMAKE_Fortran_COMPILER=gfortran` (assuming you have set your path correctly so gfortran points to a version >= 5.2.0).

Currently CMake does not search library paths for LAPACK used so those have to be set by hand.
This is done by building LAPACK in a folder (or using the version on roycfd).
This folder needs to contain `liblapack.a` and `librefblas.a`, these should be created by doing a default build of LAPACK.
Then tell CMake about this folder by specifying `-DLAPACK=/path/to/LAPACK`.

The final option that you may want to set is whether or not you want to have unit testing compiled.
This should be compiled with the debug build so give some extra testing capability (check array bounds, etc).
Testing can be enabled with `-DPFUNIT=/path/to/pfunit` (this must be the precompiled install directory for pfunit version >= 3.2.7).
If you are compiling with pFUnit make sure to use mpifort to compile.
There are a lot more options that you can set but that is up to you to figure out if you want them.
Once these are set you should not have to set them again since they are saved in `CMakeCache.txt` and you can just run `cmake ../` again if you want (but you shouldn't have to since make will do this if necessary).

The setup step will create the Makefiles necessary to build SENSEI.
SENSEI can then be built by running `make`.
Note: cmake will enable the use of parallel compilation with dependency checks so you can perform a parallel build with `make -jN` where N is the number of threads you want to use.
If you have made changes to the files (including CMakeLists.txt) you should `make clean` and then recompile with `make`.
It is especially important to `make clean` before you do anything else if you have moved a file or removed a file (otherwise the .o and .mod files will still be there to find but build will fail on linking).
If necessary then the `make` command will re-run `cmake` for you and regenerate the makefiles.
`make` will put libraries in a lib folder inside the build directory and will put the executables in a bin folder inside the build directory.


Below is an example of a full debug build:
```sh
cd /path/to/SENSEI
mkdir debug
cd debug
cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_Fortran_COMPILER=gfortran -DLAPACK=/path/to/LAPACK -DPFUNIT=$PFUNIT ../
make -j16
```

Then SENSEI can be run through the command `/path/to/SENSEI/debug/bin/SENSEI`.

### Old autotools system
SENSEI uses a standard GNU autotools build system

The first thing to do is in the top level of the SENSEI directory.
Run ./bootstrap to add some missing things. NOTE: if you are using PUTTY from Windows or if you have checked the code out using Windows, you may need to change the bootstrap file's permission to executable (i.e., `chmod +x bootstrap`).

Now choose/create a directory to build SENSEI in.
Normally, you will want a `debug` and `opt` directory.
Create these and cd into debug, then run the following:

```sh
<path-to-SENSEI-top-level>/configure prefix=`pwd` FC=gfortran FCFLAGS="-O1 -g -pg -fopenmp -Wall -Wextra -Wconversion-extra -fimplicit-none -fcheck=all -fbacktrace -ffpe-trap=zero,underflow,overflow,invalid"
```

NOTE: if you haven't properly set up your .bashrc file, you may need to specify the gfortran location by replacing "FC=gfortran" with "FC=/home/roycfd/Software/gcc/gcc.4.7.2/bin/gfortran"

This goes into the main source directory and runs the configure executable for your currently working directory,
in this case, the 'debug' directory.
The prefix command tells configure that if you run 'make install' later on,
SENSEI will get installed to the current working directory, in this case, debug.
FC sets the compiler as gfortran, and the FCFLAGS give all the compiler options.
Note that these are in quotes to protect the spaces from the shell.

If you want to enable and compile the unit testing for SENSEI you can add the option `--enable-pfunit=/path/to/pfunit` to the line above. It is recommended to perform the unit tests in this debug build as opposed to the optimized build to catch other unexpected errors as the corner cases are tested. NOTE: if compiling with this option must have $PFUNIT defined (see [[Getting Started]]) FIXME: should use the given path.

If you make a mistake while configuring, run `make distclean` to clean everything up.
If you accidentally configure in the top level of SENSEI, you'll end up getting errors later on along the lines of
the directory is already configured.  Go to the SENSEI top level and run 'make distclean' there to fix the problem.

Once the code has been succesfully configured, run 'make' to actually build the code.
You can run `make -jX`, where X is some number of processors to do a parallel make.
Currently, `-j4` seems to work well, but you may run into a case where the code compiles too quickly
and the build fails.
Just rerun with fewer processors.
Once this is done, you can run `make install` which should allow you to access the executable from any location.

Now cd out of debug, into opt, and run the following:

```sh
<path-to-SENSEI-top-level>/configure prefix=`pwd` FC=gfortran FCFLAGS="-O3 -fopenmp -march=core2"
```

The `-march` option sets optimizations for different processor architectures.

Use `core2` for Callisto, Europa, Titan, and Triton.

Use `corei7` for Charon.

Use `k8` for Tethys.

Now, run `make`, and then if you want, `make install` to allow you to access the executable from any location.

## Building SENSEI after updates
### New CMake system
If something has gone wrong with the build (very uncommon) or you just want to do a clean build you can run `make clean`.
This will remove all of the build files and executables so you can do a clean build.
If something has really gone wrong you can delete all of the files and folders in your build directory (except CMakeCache.txt if you want to keep settings) and rerun `cmake ../`.
This is another reason to not build in the SENSEI directory since the full clean can be performed by deleting the build directory.

### Old autotools system
Sometimes extra directories, files, or macros are added to SENSEI and you will
find that `make` will no longer just work.
You need to reset some stuff in autotools to update everything so that the new
stuff will be seen by the build change.

This can be done by running `make distclean`. This will remove all of the stale build and .mod files.
Then in the top level of the SENSEI directory, run `./bootstrap` to remake the configure script to include the missing stuff. NOTE: if you are using PUTTY from Windows or if you have checked the code out using Windows, you may need to change the bootstrap file's permission to executable (i.e., `chmod +x bootstrap`).

Then move to the build directory (usually ./opt or ./debug) and build as you would above.

## Building Doxygen Documentation

First, make sure you've added Doxygen 1.8.X to the PATH variable in your .bashrc file.

- In the top level of your SENSEI repository, run `doxygen Doxyfile`.
- cd into doxygen/latex and run <make>, followed by `pdflatex refman.tex`
- Open refman.pdf to view the current source code reference.

You can also go into the doxygen/html folder and open index.html to view a web version.