This document is aims to assist anyone trying to set up the HPX Documentation chain.  Currently it is still a work in progress.

1. Download and install the proper programs
  * Download Doxygen
  * Setup Quickbook
    1. From the Boost directory: <br />
         `cd tools/quickbook` 
    2. Run `Jamfile.v2`
  * Setup Auto_index
    1. From the Boost directory: <br />
         `cd tools/auto_index/build`
    2. Run `Jamfile.v2`
  * Download xsltproc
    * Place in a directory called "tools"
  * Download docbook_dtd
    * Place in a directory called "dockbook_dtd"
  * Download dockbook_xsl
    * Place in a directory called "docbook_xsl"
2. Point CMake to the roots of Doxygen, Quickbook, Auto_index, xsltproc, docbook_dtd, and docbook_xsl
3. Raise the `HPX_BUILD_DOCUMENTATION` flag
4. Configure and generate CMake
5. Build the documentation with the command `make docs`
6. Copy docs/html/images and docs/html/src from the hpx source folder to share/hpx-X.XX/docs/html 
   in the HPX build directory (note: the "X.XX" stands for the HPX version number)