HPX's existing documentation can be found [here](https://stellar-group.github.io/hpx-docs/branches/master/html/index.html). While it's already quite extensive, it has grown organically and is in need of restructuring and heavy editing. We recently moved our documentation to Sphinx for better navigation, but the content remained mostly unchanged. One problem is that the documentation contains *a lot* of information, which means that beginners can often struggle to find what they're looking for. At the same time, we don't want more advanced users to feel like they can't find what they're looking for.

The HPX documentation is written using [reStructuredText](http://docutils.sourceforge.net/rst.html) and rendered using [Sphinx](http://www.sphinx-doc.org/en/master/). Familiarity with these is helpful, but not required as reStructuredText is easy to pick up. In addition, since most of HPX is implemented in C++, at least a basic level of familiarity with C++ will be helpful in understanding code examples and concepts explained in the documentation.

# Projects

## Document standard facilities

- **Abstract:** HPX is largely modeled on existing or proposed C++ standard library functionality. While it's often enough to point users to standard library documentation (e.g. [cppreference](https://en.cppreference.com/w/)) as the HPX implementations usually follow the standard, it makes for a less than ideal experience for users as they have to jump between two different sites to learn about the HPX APIs. In some cases the HPX APIs extend the standard facilities and the standard documentation is not sufficient for users. This project aims to document such functionality within HPX for easier access for users. Examples of such un- or underdocumented features are `future`, `async`, `tuple`, `optional`, `any`. Presenting our API documentation in a better way can be combined with this project.
- **Deliverable:** New and/or corrected documentation for facilities corresponding to standard facilities.
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))

## Present API in a more structured and user-friendly way

- **Abstract:** As part of the move to Sphinx as a documentation system, the quality of presentation of our API documentation was reduced. As we're also planning a new major release of HPX and intend to specify the public API a more curated presentation of the API may be a better experience for users. This project aims to take our current API documentation and present it in a more user-friendly way, either through the existing tools (Doxygen and Sphinx), through Sphinx extensions (Breathe), or tools completely outside of Sphinx (standalone Doxygen). The current API documentation is presented [here](https://stellar-group.github.io/hpx-docs/latest/html/api.html) in a largely unstructured way.
- **Deliverable:** Restructured API documentation.
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))


## Write tutorials based on existing tutorials presentation material

- **Abstract:** There are several HPX tutorials (e.g. [HPX Workshop at HLRS - 2019](https://github.com/STEllAR-GROUP/tutorials/tree/master/hlrs2019)) that implement example applications that are useful beginners. Some of these examples (e.g. Fibonacci, 1D Stencil) are included in the HPX documentation, some are not. The objective of this project is to add these tutorials to the HPX documentation.
- **Deliverable:** New tutorials in HPX documentation based on existing code and other presentation material
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))

## Extend contributor's guide and consolidate content from wiki

- **Abstract:** We always appreciate volunteer contributions to HPX but think that the process could be made easier to encourage new contributors. Our contributor's guide should be as straightforward as possible and contain the necessary steps for a new contributor to go from building to testing and submitting a pull request. Currently there exists only minimal information in the "Developer documentation" section of our documentation. In addition, there is scattered information for contributor's in this wiki.
- **Deliverable:** A new contributor's guide in our documentation that consolidates the existing information in the documentation and this wiki, as well as expands it if needed with missing information.
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))

## Restructure headings within the current documentation

- **Abstract:** The [HPX documentation](https://hpx-docs.stellar-group.org/latest/html/index.html) currently contains headers that can be re-organized to enable quicker lookup and to generate more intuitive documentation. Consider, for instance, comprehensive build instructions for HPX are found hidden under the [manual header](https://hpx-docs.stellar-group.org/latest/html/manual/building_hpx.html#building-hpx) while basic build instruction can be found under [quick start](https://hpx-docs.stellar-group.org/latest/html/quickstart.html#building-hpx). A better alternative would be to have a "build instructions" header that takes you through the quick install, and also a step-by-step guide for cases when the former method throws cmake/compiler errors. The project aims at improving the visibility of certain headers through re-organizations.
- **Deliverable:** Restructured documentation layout with more intuitive headers and general sentence improvements.
- **Mentors:** Nikunj Gupta (gnikunj@cct.lsu.edu), Giannis Gonidelis (gonidelis@hotmail.com)