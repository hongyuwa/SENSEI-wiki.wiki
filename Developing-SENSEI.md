## Coding Standard
NB: If you push a commit that has lines longer than 80 characters or that have trailing whitespace, the commit will be rejected and you will have to rewrite your history to get your commits pushed.
This is a huge pain.  Therefore, avoid having to do it by following the coding standard.

* No tabs in C or Fortran code!
* No trailing whitespace!
* [80 column line limit in Fortran].
* All code should be in modules except for included functions from the functions directory.
* File names match module names.
* Name all Fortran files with a .f90 file extension to indicate free format files.

h2 80 Column Line Limit 

Don't commit lines longer than 80 characters... you will regret it.
To prevent it from happening, put the following file in SENSEI/.git/hooks/

https://scholar.vt.edu/access/content/group/f9a9704d-b645-4bee-82c0-a5e4d1d6c753/Scripts/pre-commit

## Monitoring CI Build

SENSEI uses Jenkins ( a fork of Hudson ) as its Continuous Integration Server.
To view the current status of SENSEI, open a web browser and go to:

columbia.aoe.vt.edu:8080

NB: You must ask Steve for access to Columbia, and it will only be from within the CFD Lab!

Currently, Jenkins clones SENSEI and does a complete clean build from scratch.
It then builds the documentation and places a time stamped copy of the reference manual into
roycfd.
As long as these tasks complete succesfully, it runs the unit tests.

In the future, further tests will be added, such as order of accuracy tests and regression tests.

## Adding Directories and Files to SENSEI

Since SENSEI uses Autotools to build, you need to be familiar with the configure.ac file and Makefile.am files.

The configure.ac file is at the top level of the SENSEI directory and tells Autotools what directories exist that contain a Makefile.am file.  Take a look at SENSEI's configure.ac file to see how this works.

A Makefile.am file contains information on what source files need to be built and if they are going to be turned into a library or a program.  Once again, take some time to look at SENSEI's Makefile.am files.

When you're ready to add a new directory, create a Makefile.am for it.  For the most part, it's safe (and probably easiest) to copy a Makefile.am file from one directory to a new directory and modify it to suit your needs.  Then, edit the Makefile.am which is at the same level as your directory and add the directory name to the SUBDIRS line so that Make can properly make its build tree.  Finally, go to the configure.ac file and add the correct path to your new directory.

Now you can reconfigure and rebuild your code.  Make sure that you commit the new and modified Makefile.am's and the modified configure.ac so that other people can build your new stuff.

Remember, take a look through the source code to figure out how to do this if you get confused, you should be able to figure it out with a little trial and error.