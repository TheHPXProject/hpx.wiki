# Improve discoverability of content

Technical writers interested in this project see [contact](#contact).

## About STE||AR Group and HPX

The goal of the STE||AR Group is to promote the development of scalable parallel
applications by providing a community for ideas, a framework for collaboration,
and a platform for communicating these concepts to the broader community.

HPX, developed by the STE||AR Group, is a C++ library for concurrency and
parallelism. It implements APIs defined in the C++ Standard Library and extends
them to work in a distributed memory space. In this way HPX exposes a unified
programming model which transparently utilizes available resources. Our work is
closely aligned with the C++ Standard and the ongoing C++ standardization
process. HPX receives contributions from a diverse range of academic and
volunteer developers. The project was started over 10 years ago and is used in
[many open-source projects](https://hpx.stellar-group.org/hpx-users/). New users
often require significant help in getting started, in part due to the difficulty
of the concepts, but in part also due to lack of discoverability of content that
already exists. Presenting our documentation in a more approachable and easily
discoverable way would help the project expand its user base and allow focusing
on helping users directly with more difficult topics.

## About the project

### The problem

The [HPX
documentation](https://hpx-docs.stellar-group.org/latest/html/index.html) has
evolved over the life of the project to be extensive, but hard to navigate. It
contains information about many parts of the project, but users regularly
struggle to find relevant information, as evidenced by the questions and
requests we see on our IRC channel. In addition to content being hard to find,
some information, especially build instructions, is also outdated.

### Project scope

The aim of the project is to:

- Collect feedback from the core developers, former GSoC students (of which
  there are several who are still active within the project), and users on
  difficult to discover or navigate parts of the documentation. As an example,
  build instructions are either [very
  basic](https://hpx-docs.stellar-group.org/latest/html/quickstart.html#building-hpx)
  [very
  detailed](https://hpx-docs.stellar-group.org/latest/html/manual/building_hpx.html#building-hpx),
  but they are found in different parts of the documentation and the
  relationship between the two sections is not obvious (previous feedback from a
  GSoC student). From our experience users often struggle already at the first
  step of building/getting HPX. We would recommend focusing on 2-3
  sections/chapters of the documentation that users find most important or
  confusing.
- Based on the feedback from the previous step evaluate if the top-level
  structure of the documentation would benefit from changes, and if yes,
  appropriately rearrange the chapters of the documentation. If not, focus on
  restructuring individual sections to make sure that they can be followed
  easily by new users.
- Create a "design document" containing guidelines for how to add new content to the documentation: tips on how to structure new sections, general guidelines on what sort of content should be presented in what chapters, etc.

The scope of the project is flexible as it can easily be divided into
sub-projects, each focusing on a particular chapter or section. However,
considering the time to get started and acquainted with the project, and leaving
enough time for the project to have a significant impact we estimate 3 months of
work.

Out of scope:

- Create new content. We welcome new content but it needs to be thought of in
  the context of the full documentation before being added, to avoid making the
  problem this project is trying to solve worse.

### Measuring your project’s success

We will collect direct responses from the users who give us feedback on what
parts of the documentation could be made more discoverable, which will tell us
immediately if the documentation is improving. This will likely be an ongoing
process during the project. In addition, we will conduct a new user survey at
the end of the project to collect feedback from a wider range of users. We
previously conducted a survey in the beginning of 2020 which we can use to
evaluate improvements to the documentation. Finally, if developers who
previously contributed documentation have a clear guideline by the end of the
project on how to structure new content and where to place it we will be able to
keep the quality of the documentation stable even if a technical writer is no
longer involved. Of course, we hope to be able to keep the technical writer
involved in the project past the end of the project as well.

## Project budget

| Item                                        | Amount |
|---------------------------------------------|--------|
| Technical writer restructures documentation | 5000   |
| Swag for volunteer proof-reading            | 200    |
| TOTAL                                       | 5200   |


HPX's existing documentation can be found [here](https://stellar-group.github.io/hpx-docs/branches/master/html/index.html). While it's already quite extensive, it has grown organically and needs restructuring and heavy editing. We recently moved our documentation to Sphinx for better navigation, but the content remained mostly unchanged. One problem is that the documentation contains *a lot* of information, which means that beginners can often struggle to find what they're looking for. At the same time, we don't want more advanced users to feel like they can't find what they're looking for.

The HPX documentation is written using [reStructuredText](http://docutils.sourceforge.net/rst.html) and rendered using [Sphinx](http://www.sphinx-doc.org/en/master/). Familiarity with these is helpful but not required as reStructuredText is easy to pick up. In addition, since HPX is mostly implemented in C++, at least a basic level of familiarity with C++ will be helpful in understanding code examples and concepts explained in the documentation.

## Additional information

We participated in Google Season of Docs 2019 where the technical writer worked
on the project [Edit and streamline the content of the existing HPX
documentation](https://github.com/STEllAR-GROUP/hpx/wiki/GSoD-2019-Project-Ideas#edit-and-streamline-the-content-of-the-existing-hpx-documentation).
She was supposed to work on only a few of sections of the documentation, but was
able to go through all of our existing documentation and even continued her
contributions after the GSoD period. She contributed 22 pull requests in total
during and after Season of Docs. She focused mostly on language on correcting
and improving language in our documentation which is why we are now proposing
this project to focus on structure instead.

We had an amazing learning experience improving our documentation during Season
of Docs 2019, and we are applying again based on this positive experience. We
believe that the technical writer improves their skills by working on a
completely new project/codebase, while we benefit from the improvements in our
documentation. Furthermore, our open-source contributors learn to write cogent
documentation from the technical know-how that the writer brings to the table.

Our organization has also taken part in Google Summer of Code six times
mentoring around 25 students in total, which has given the organization
significant experience in helping people get going with the project, and in
making sure they achieve their goals during the project.

## Contact

If you're a technical writer interested in working with the STE||AR Group on improving HPX's documentation [get in contact with us](https://hpx.stellar-group.org/contact/). IRC and Matrix are recommended since those see the most activity. Please be patient if you do not receive a reply immediately as we are all spread across different timezones and it may take some time for a Season of Docs admin/mentor to see your message.

# Projects

## Document standard facilities

- **Abstract:** HPX is largely modeled on existing or proposed C++ standard library functionality. While it's often enough to point users to standard library documentation (e.g., [cppreference](https://en.cppreference.com/w/)) as the HPX implementations usually follow the standard, it makes for a less than ideal experience for users as they have to jump between two different sites to learn about the HPX APIs. In some cases, the HPX APIs extend the standard facilities, and the standard documentation is not sufficient for users. This project aims to document such functionality within HPX for easier access for users. Examples of such un- or underdocumented features are `future`, `async`, `tuple`, `optional`, `any`. Presenting our API documentation in a better way can be combined with this project.
- **Deliverable:** New and/or corrected documentation for facilities corresponding to standard facilities.
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))

## Present API in a more structured and user-friendly way

- **Abstract:** As part of the move to Sphinx as a documentation system, the quality of presentation of our API documentation was reduced. As we're also planning a new major release of HPX and intend to specify the public API, a more curated presentation of the API may be a better experience for users. This project aims to take our current API documentation and present it in a more user-friendly way, either through the existing tools (Doxygen and Sphinx), through Sphinx extensions (Breathe), or tools completely outside of Sphinx (standalone Doxygen). The current API documentation is presented [here](https://stellar-group.github.io/hpx-docs/latest/html/api.html) in a largely unstructured way.
- **Deliverable:** Restructured API documentation.
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))


## Write tutorials based on existing tutorials presentation material

- **Abstract:** There are several HPX tutorials (e.g., [HPX Workshop at HLRS - 2019](https://github.com/STEllAR-GROUP/tutorials/tree/master/hlrs2019)) that implement example applications that are useful beginners. Some of these examples (e.g., Fibonacci, 1D Stencil) are included in the HPX documentation, and some are not. The objective of this project is to add these tutorials to the HPX documentation.
- **Deliverable:** New tutorials in HPX documentation based on existing code and other presentation material
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))

## Extend contributor's guide and consolidate content from wiki

- **Abstract:** We always appreciate volunteer contributions to HPX but think that the process could be made easier to encourage new contributors. Our contributor's guide should be as straightforward as possible and contain the necessary steps for a new contributor to go from building to testing and submitting a pull request. Currently, there is only a minimal amount of information in the "Developer documentation" section of our documentation. In addition, there is scattered information for contributors in this wiki.
- **Deliverable:** A new contributor's guide in our documentation to consolidates the existing information in the documentation and this wiki and expands it if needed with missing information.
- **Mentors:** Parsa Amini (![parsa%20amini](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/parsa%20amini.png)), Mikael Simberg (![mikael%20simberg](https://raw.githubusercontent.com/wiki/STEllAR-GROUP/hpx/pics/mikael%20simberg.png))

## Restructure headings within the current documentation

- **Abstract:** The [HPX documentation](https://hpx-docs.stellar-group.org/latest/html/index.html) currently contains headers that can be re-organized to enable quicker lookup and generate more intuitive documentation. Consider, for instance, comprehensive build instructions for HPX are found hidden under the [manual header](https://hpx-docs.stellar-group.org/latest/html/manual/building_hpx.html#building-hpx). While basic build instructions exist under [quick start](https://hpx-docs.stellar-group.org/latest/html/quickstart.html#building-hpx), a better alternative would be to have a "build instructions" header that takes you through the quick install and a step-by-step guide for cases when the former method throws CMake or compiler errors. The project aims at improving the visibility of certain headers through re-organizations.
- **Deliverable:** Restructured documentation layout with more intuitive headers and general sentence improvements.
- **Mentors:** Nikunj Gupta (gnikunj@cct.lsu.edu), Giannis Gonidelis (gonidelis@hotmail.com)

