## Cloning on Windows with TortoiseGit 

If you try to clone the repository using TortoiseGit for Windows, the default settings will screw up the line endings. To fix this, do the following:
* From the start menu, go to Git, then select Git Bash
* In the terminal, type the following:

$ git config --global core.autocrlf input
