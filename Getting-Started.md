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