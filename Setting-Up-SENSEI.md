## Contents

- [Cloning on Linux](#cloning-on-linux)
- [Cloning on Windows](#cloning-on-windows)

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

$ git config --global core.autocrlf input