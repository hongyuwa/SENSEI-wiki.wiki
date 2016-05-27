## Building Doxygen Documentation

First, make sure you've added Doxygen 1.8.X to the PATH variable in your .bashrc file.

- In the top level of your SENSEI repository, run <doxygen Doxyfile>.
- cd into doxygen/latex and run <make>, followed by <pdflatex refman.tex>
- Open refman.pdf to view the current source code reference.

You can also go into the doxygen/html folder and open index.html to view a web version.