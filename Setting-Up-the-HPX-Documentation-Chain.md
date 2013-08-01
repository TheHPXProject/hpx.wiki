This document is aims to assist anyone trying to set up the HPX Documentation chain.  Currently it is still a work in progress.

1. Download and install the proper programs <br />
&nbsp;&nbsp;Download Doxygen <br />
&nbsp;&nbsp;Setup Quickbook <br />
&nbsp;&nbsp;&nbsp;&nbsp;From the Boost directory: <br />
&nbsp;&nbsp;&nbsp;&nbsp;`cd tools/quickbook` <br /> 
&nbsp;&nbsp;&nbsp;&nbsp;Run `Jamfile.v2` <br />
&nbsp;&nbsp;&nbsp;&nbsp;Setup Auto_index <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;From the Boost directory: <br />
         `cd tools/auto_index/build` <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Run `Jamfile.v2` <br />
&nbsp;&nbsp;Download xsltproc <br />
&nbsp;&nbsp;&nbsp;&nbsp;Place in a directory called "tools" <br />
&nbsp;&nbsp;Download docbook_dtd <br />
&nbsp;&nbsp;&nbsp;&nbsp;Place in a directory called "dockbook_dtd" <br />
&nbsp;&nbsp;Download dockbook_xsl <br />
&nbsp;&nbsp;&nbsp;&nbsp;Place in a directory called "docbook_xsl" <br />
2. Point CMake to the roots of Doxygen, Quickbook, Auto_index, xsltproc, docbook_dtd, and docbook_xsl <br />
3. Raise the `HPX_BUILD_DOCUMENTATION` flag <br />
4. Configure and generate CMake <br />
5. Build the documentation with the command `make docs` <br />
6. Copy `docs/html/images` and `docs/html/src` from the hpx source folder to `share/hpx-X.XX/docs/html` 
   in the HPX build directory (note: the "X.XX" stands for the HPX version number)