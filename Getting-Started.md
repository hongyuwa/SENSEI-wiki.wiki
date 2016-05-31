On this Page: Jump to: [Prerequisites](#prerequisites) - [Installing](#installing) - [Using](#using) - [Modifying](#modifying)

- [Prerequisites](#prerequisites)

## Prerequisites
- Git installed on your system
- [[GCC|GCC]] >= 4.7.4, 4.8.3, 4.9.0 ( previous versions may have ICE's ) or [ifort] >= 14.0
- A text editor, Vim, gVim, Emacs, etc...
- [pFunit]

For more information on using Git, see [Joe's Guide to Git]
## Setting up your .bashrc

### Additions to your .bashrc file. 
Since the AOE CFD lab computers default to a bash environment,
we'll set up some environment variables and aliases in the .bashrc file:

1. Open up a terminal and open .bashrc with a text editor.
2. Prepend our custom built GCC (4.7.4) compiler collection and its libraries to our path:

```js
source /aoe/bin/compilervars.sh intel64
export PATH=/home/roycfd/Software/gcc/gcc.4.7.4/bin:$PATH
export LD_LIBRARY_PATH=/home/roycfd/Software/gcc/gcc.4.7.4/lib64/:$LD_LIBRARY_PATH
```

3. Prepend our custom built Doxygen to our path:

```js
export PATH=/home/roycfd/Software/doxygen-1.8.3.1/bin:$PATH
```


.  In addition, the location of the pFUnit directory must be known.





export PFUNIT=/home/roycfd/Software/pfunit;

Once you've added these, run 'source .bashrc' to activate them.  Run 'gcc --version' and make sure it says 4.7.4, otherwise you may have a typo.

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