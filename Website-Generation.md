# Part 1: Dependencies

1. [32 bit ghostscript](https://www.ghostscript.com/doc/9.23/Install.htm#Install_Windows)

2. [doxygen-1.8.10 (must be 1.8.10)](http://www.doxygen.nl/manual/install.html)

3. [graphviz](https://bobswift.atlassian.net/wiki/spaces/GVIZ/pages/20971549/How+to+install+Graphviz+software)

4. [Miketex (and all packages)](https://miktex.org/howto/install-miktex)

5. [Perl](https://learn.perl.org/installing/windows.html)

# Part 2: Steps

1. Checkout the current master branch of biogears

2. In the Solution Explorer in Visual Studio, search for gen-website-docs

* Open core/projects/java/biogears/CmakeLists.txt and uncomment any lines corresponding to gen-website-docs. If you find it, move on to step 3. If it's not present:

* Additionally, Open CMake and ensure that the options to build Biogears_BUILD_JAVATOOLS and Biogears_BUILD_DOCUMENTATION are enabled, then configure and generate

3. Run cmd_bio several times with the arguments 'GENSTATES', 'VALIDATE all' (this one will likely take a few hours), 'GENTABLES'. You should know these have run correctly if the folder 'validation' inside of the 'runtime' folder has a number of newly generated tables inside of it.

4. Execute the Visual Studio targets 'docs-stage', 'docs-prepare', and 'docs-doxygen'.

## Common Issues

1. If the in text citations aren't producing links, check the following things.

* The Doxyfile in the directory from which "doxygen Doxyfile" is called (this should be biogears/core/build/runtime/doc/doxygen, however you can verify this by checking biogears/core/projects/java/biogears/CMakeLists.txt) has the variable CITE_BIB_FILES set to the name of the .bib file being used (BioGears.bib).

* Additionally Bibtex and Perl must be in your path, you can verify that they are simply by entering "bibtex" and "perl --version"

2. If the equations are not rendering correctly, check 'core/build/runtime/doc/doxygen/Doxyfile' and make sure that the setting 'USE_MATHJAX' is set to 'YES'.