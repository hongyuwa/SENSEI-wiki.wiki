## Setting up on NCSU ARC

Once you've gotten an account on the ARC cluster, use their website to add the PGI compiler and any other software you need to your PATH.

SENSEI requires newer versions of the autoconf and automake utilities than what is available on ARC.  Run this script: https://scholar.vt.edu/access/content/group/f9a9704d-b645-4bee-82c0-a5e4d1d6c753/Scripts/ncsu_arc_setup.sh to download, install, and add autoconf, automake, and pFUnit to your PATH.  If nothing happens when you run the script, make sure it is executable by running 'chmod u+x setup_ncsu_arc.sh'.  Once the script is complete ( it will take a few minutes ), either log out and back in or run 'source ~/.bashrc' to load all the new settings.  You will then be able to build SENSEI.