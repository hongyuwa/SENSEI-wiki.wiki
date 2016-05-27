## Additions to your .bashrc file. 
Since the AOE CFD lab computers default to a bash environment,
we'll set up some environment variables and aliases in .bashrc.
( The . in front of the filename indicates it is a hidden file )

Open up a terminal and open .bashrc with a text editor.

We need to prepend our custom built GCC (4.7.4) compiler collection and its libraries to our PATH as well our custom built Doxygen.  In addition, the location of the pFUnit directory must be known.

source /aoe/bin/compilervars.sh intel64

export PATH=/home/roycfd/Software/gcc/gcc.4.7.4/bin:$PATH

export LD_LIBRARY_PATH=/home/roycfd/Software/gcc/gcc.4.7.4/lib64/:$LD_LIBRARY_PATH

export PATH=/home/roycfd/Software/doxygen-1.8.3.1/bin:$PATH

export PFUNIT=/home/roycfd/Software/pfunit;

Once you've added these, run 'source .bashrc' to activate them.  Run 'gcc --version' and make sure it says 4.7.4, otherwise you may have a typo.