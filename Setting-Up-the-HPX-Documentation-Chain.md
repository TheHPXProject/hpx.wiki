This document is aims to assist anyone trying to set up the HPX Documentation chain.  Currently it is still a work in progress.

1) Download and install the proper programs <br />
* Download Doxygen <br />
* Setup Quickbook <br />
  * From the Boost directory: <br />
    `cd tools/quickbook` <br /> 
  * Run `Jamfile.v2` <br />
* Setup Auto_index <br />
  * From the Boost directory: <br />
       `cd tools/auto_index/build` <br />
  * Run `Jamfile.v2` <br />
* Download xsltproc <br />
  * *WINDOWS:* Download iconv, libxml2 and libxslt packages from [here] (ftp://ftp.zlatkovic.com/libxml/).  Use the 32 bit version.  These libraries require zlib which can be downloaded [here] (http://gnuwin32.sourceforge.net/packages/zlib.htm).
  * Place all files in a directory called "tools" <br />
* Download docbook_dtd <br />
  * *WINDOWS:* Download docbook_dtd [here] (http://www.docbook.org/xml/4.2/docbook-xml-4.2.zip).
  * Place in a directory called "dockbook_dtd" <br />
* Download dockbook_xsl <br />
  * *WINDOWS:* Download docbook_xsl [here] (http://sourceforge.net/project/showfiles.php?group_id=21935).
  * Place in a directory called "docbook_xsl" <br />

2) Point CMake to the roots of Doxygen, Quickbook, Auto_index, xsltproc, docbook_dtd, and docbook_xsl <br />
3) Raise the `HPX_BUILD_DOCUMENTATION` flag <br />
4) Configure and generate CMake <br />
5) Build the documentation with the command `make docs` <br />
6) Copy `docs/html/images` and `docs/html/src` from the hpx source folder to `share/hpx-X.XX/docs/html` 
   in the HPX build directory <br />
  (note: the "X.XX" stands for the HPX version number)