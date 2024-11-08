# Project Proposal

1. Name of Project

HPX 

2. Project Description

HPX is an open-source, modern asynchronous many-task
(AMT) runtime system designed to tackle the scalability and resource utilization
challenges of large-scale distributed computing. Built to extend the C++
Standard Library, HPX unifies the syntax and semantics of local and remote
operations, enabling developers to write portable, scalable applications with
familiar C++ syntax.

HPX leverages C++ *futures* and *coroutines* to enable seamless overlap of
computation and communication, optimizing system utilization with minimal
overhead. Its threading subsystem implements lightweight user-level threads that
support rapid context switching, minimizing synchronization delays and enhancing
parallel efficiency. With its Active Global Address Space (AGAS), HPX
facilitates flexible object migration and load balancing across distributed
environments. Its parcel transport layer supports asynchronous communication and
integrates with multiple communication interfaces, such as MPI and LCI.
Furthermore, HPX offers interoperability with a wide range of accelerators and
performance portability libraries, making it versatile for diverse
high-performance computing needs. Finally, HPX resiliency APIs provide fault
tolerance and error recovery, enhancing the reliability of distributed
applications. Together, these features make HPX a powerful, portable tool for
developing high-performance, scalable applications.


3. Statement on Alignment with High Performance Software Foundation's Mission

HPX is an open-source, meritocratic, and consensus-driven community project, and
part of the Extreme-scale Scientific Software Stack (E4S). Designed to address
exascale computing challenges, HPX provides comprehensive APIs for various
programming models, making it suitable for a wide range of HPC applications,
including AI/ML and irregular scientific computing.

HPX integrates with widely used HPC tools and libraries, acting as a backend or
interoperability layer. Its threading system supports performance portability
frameworks like Kokkos and FleCSI, along with language and compiler solutions
such as OpenMP, Chapel, and Halide. Additionally, HPX includes essential
performance measurement, profiling, and analysis tools like APEX and Traveler,
supporting the building, maintenance, and optimization of HPC software.

With backend support for libraries such as Blaze (math), BLIS (linear algebra),
NWGraph (graph computing), Phylanx (distributed arrays), and DataFrame
(statistical analysis), HPX is positioned to serve as the runtime system for the
high-performance software ecosystem.

4. Project Website (please provide a link)

- [Website](https://hpx.stellar-group.org/)
- [GitHub](https://github.com/stellar-group/hpx)
- [Documentation](https://hpx-docs.stellar-group.org)

5. Code of Conduct (please provide a link)

- [Code of Conduct](https://hpx.stellar-group.org/community-resources/)

6. Governance Practices (please provide a link)

- [Project Governance](https://hpx.stellar-group.org/governance/)

7. Two Sponsors from the High Performance Software Foundation's Technical Advisory Committee

Christian Trott and Daniel Katz

8. What is the project's solution for source control?

GitHub: https://github.com/stellar-group/hpx

9. What is the project's solution for issue tracking?

GitHub Issues: https://github.com/stellar-group/hpx/issues

10. Please list all external dependencies and their license

- HWLOC: [BSD-2-Clause](https://opensource.org/license/BSD-2-Clause)
- Boost: [Boost Software License](https://opensource.org/licenses/BSL-1.0)

11. Please describe your release methodology and mechanics

We aim to produce two releases per year: one in March-April and another in
September-October. Details of the release process are documented in the link
below:

https://hpx-docs.stellar-group.org/latest/html/contributing/release_procedure.html

12. Please describe Software Quality efforts (CI, security, auditing)

All development happens on feature branches and are presented to the development team as GitHub pull requests. Every pull request must pass the extensive set of contiguous integration steps that (on each commit) compile and run more than 1500 unit- and regression tests that verify HPX’s functionalities. Pull requests that add new features are required to also add tests that verify the new functionalities. Pull requests that fix a particular problem are required to include a regression test that verifies the fix. 

Every pull request must be reviewed and approved by at least one developer before being merged. 

We run the contiguous integration pipelines on several platforms: GitHub actions, CircleCI, and on our own computing resources (using a Jenkins setup). Additionally, each commit triggers static analysis builders like address sanitizer builds, code coverage, Github CodeQL, Github PREfast, Codacy checks, spell checkers, our own inspect tool, clang-format verification, etc. 

The CI builders run on a wide array of environments (Windows, Linux, MaxOS), utilizing different compilers and their versions (Clang, gcc, MSVC, nvcc, CUDA-clang, HIP-clang), and on different architectures (x86, ARM, RISC-V). 

We follow [OpenSSF](https://www.bestpractices.dev/en/projects/6093) best practices, and our security policy is available at [Security Policy](https://github.com/STEllAR-GROUP/hpx/blob/master/.github/SECURITY.md).

13. Please list the project's leadership team

- Hartmut Kaiser (@hkaiser) (PMC Chair)
- Mikael Simberg (@msimberg)
- Panagiotis Syskakis (@Pansysk75)
- Christopher Taylor (@ct-clmsn)
- Mohammad (Rod) Tohid (@rtohid)

14. Please list the project members with access to commit to the mainline of the project

- Hartmut Kaiser (@hkaiser)
- Mikael Simberg (@msimberg)
- Panagiotis Syskakis (@Pansysk75) 
- Srinivas Yadav (@srinivasyadav18) 

15. Please describe the project's decision-making process

[Decision Making Process](https://hpx.stellar-group.org/governance/)
** **THIS JUST LINKS TO THE PAGE, NOT THE CORRECT SECTION** **

16. What is the maturity level of your project?

We expect to join at the “Established” level.

** **[HERE](https://github.com/hpsfoundation/tac/blob/2c4762530bae92393123d2509aef5c29644d6332/lifecycle_policy.md?plain=1#L51) YOU CAN READ MORE ABOUT MATURITY LEVELS** **

17. Please list the project's official communication channels

https://hpx.stellar-group.org/contact/

18. Please list the project's social media accounts

N/A

19. Please describe any existing financial sponsorships

- Louisiana State University, some of HPX core contributors are full-time employees at LSU's Center for  Computation and Technology. 
- [NSF Award 2347449](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2347449&HistoricalAwards=false)

20. Please describe the project's infrastructure needs or requests

- CI support, particularly for emerging RISC-V architectures
- Broadening community engagement, publishing and promoting content, organizing workshops, hackathons, and tutorials
