h2 Building SENSEI after updates

Sometimes extra directories, files, or macros are added to SENSEI and you will
find that 'make' will no longer just work.
You need to reset some stuff in autotools to update everything so that the new
stuff will be seen by the build change.

The first thing to do is in the top level of the SENSEI directory.
Run ./bootstrap to update the missing stuff. NOTE: if you are using PUTTY from Windows or if you have checked the code out using Windows, you may need to change the bootstrap file's permission to executable (i.e., "chmod +x bootstrap").

Then move to the build directory (usually ./opt or ./debug) and execute './config.status' to reconfigure everything.

After this completes, just run 'make' as you normally would.  If that doesn't work, try 'make clean' followed by 'make' or you may have to remove all the *.mod files since they may be stale.