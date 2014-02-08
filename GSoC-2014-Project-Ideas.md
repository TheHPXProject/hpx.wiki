***Table of Contents:***

1. ***[Introduction](#introduction)***
2. ***[Requirements](#requirements)***
3. ***[Project Ideas](#project-ideas)***
 * [Create an HPX backend for the ISPC Compiler](#create-an-hpx-backend-for-the-ispc-compiler)
 * [Create an HPX  backend for Thrust](#create-an-hpx-backend-for-thrust)
 * [Create an HPX backend for OpenMP](#create-an-hpx-backend-for-openmp)
 * [Implement a Map/Reduce Framework](#implement-a-mapreduce-framework)
 * [Implement a Plugin Mechanism for Thread schedulers](#implement-a-plugin-mechanism-for-thread-schedulers)
 * [Create parcelport based on websockets](#create-parcelport-based-on-websockets)
 * [Scripting language bindings](#scripting-language-bindings)
 * [All to All Communications](#all-to-all-communications)
 * [Distributed Component Placement](#distributed-component-placement)
 * [A C++ Runtime Replacement](#a-c-runtime-replacement)
 * [A Free Resumable functions implementation](#a-free-resumable-functions-implementation)
 * [Coroutine like Interface](#coroutine-like-interface)
 * [Bug Hunter](#bug-hunter)
 * [Project Template](#project-template)

## Introduction
Welcome to the HPX home page for Google Summer of Code (GSoC). This page provides information about student projects, proposal submission templates, advice on writing good proposals, and links to information on getting started writing with HPX. This page is also used to collect project ideas for the Google Summer of Code 2014. [The STE||AR Group](http://stellar.cct.lsu.edu) will apply as an organization and our goal is to get at least two students funded.

We are looking to fund work on a number of different kinds of proposals (for more details about concrete project ideas, see below):
* extensions to existing library features,
* new distributed data structures and algorithms, and
* multiple competing proposals for the same project.

## Requirements

Students must submit a proposal. A template for the proposal can be found [here](https://github.com/STEllAR-GROUP/hpx/wiki/GSoC-Submission-Template). Hints for writing a good proposal can be found [here](https://github.com/STEllAR-GROUP/hpx/wiki/Hints-for-Successful-Proposals).

We strongly suggest that students interested in developing a proposal for HPX discuss their ideas on the mailing list in order to help refine the requirements and goals. Students who actively discuss projects on the mailing list are also ranked before those that do not.

If the descriptions of these projects seem a little vague... Well, that's intentional. We are looking for students to develop requirements for their proposals by doing initial background research on the topic, and interacting with the community on the HPX mailing list (hpx-users@stellar.cct.lsu.edu) to help identify expectations.

## Project Ideas

* [Create an HPX backend for the ISPC Compiler](#create-an-hpx-backend-for-the-ispc-compiler)
* [Create an HPX backend for Thrust](#create-an-hpx-backend-for-thrust)
* [Create an HPX backend for OpenMP](#create-an-hpx-backend-for-openmp)
* [Implement a Map/Reduce Framework](#implement-a-mapreduce-framework)
* [Implement a Plugin Mechanism for Thread schedulers](#implement-a-plugin-mechanism-for-thread-schedulers)
* [Create parcelport based on websockets](#create-parcelport-based-on-websockets)
* [Script language bindings](#script-language-bindings)
* [All to All Communications](#all-to-all-communications)
* [Distributed Component Placement](#distributed-component-placement)
* [A C++ Runtime Replacement](#a-c-runtime-replacement)
* [A Free Resumable functions implementation](#a-free-resumable-functions-implementation)
* [Coroutine like Interface](#coroutine-like-interface)
* [Bug Hunter](#bug-hunter)
* [Project Template](#project-template)

### Create an HPX backend for the ISPC Compiler
* **Abstract:** The [Intel ISPC (SPMD) compiler](http://ispc.github.com/) is a compiler for a variant of the C programming language with extensions for "single program, multiple data" (SPMD) programming. The language follows a similar programming model than CUDA or OpenCL but is solely targeted at SIMD capable CPUs. It uses clang as a frontend and therefore LLVM as the backend to generate code. One important feature of the language is the availability to spawn asynchronous tasks. Those asynchronous tasks align very well with the HPX programming model. Fortunately, the API that ISPC uses to invoke new asynchronous tasks is well documented ([more information here](http://ispc.github.io/ispc.html#task-parallelism-runtime-requirements)). To leverage the possiblities provided by this compiler, the purpose of this project is to provide an implementation of that API using HPX functionalities. Moreover, we'd be interested in utilizing HPX's capabilities for distributed applications.
* **Difficulty:** Easy-Medium
* **Expected result:** The minimal expectations for that project is to have a functional HPX backend for ISPC. Benchmark results need to be presented showing the impact of the proposed backend.
* **Knowledge Prerequisite:** C++
* **Mentor:** Thomas Heller (thom.heller at gmail.com)

### Create an HPX backend for Thrust
* **Abstract:** [Thrust](http://thrust.github.com/) is a library resembling the C++ Standard Template Library (STL). It provides an abstraction of C++ containers and parallel algorithms over different backend implementations (such as CUDA, OpenMP, and CPU). HPX sorely misses a parallel and distrbuted container and algorithm module. This project should use Thrust to implement such a module on top of HPX.
* **Difficulty:** Medium-Hard
* **Expected result:** A proof of concept backend for Thrust with benchmark results
* **Knowledge Prerequisite:** C++, CUDA or STL
* **Mentor:** Hartmut Kaiser (hartmut.kaiser at gmail.com) and Thomas Heller (thom.heller at gmail.com)

### Create an HPX backend for OpenMP
* **Abstract:** Create a backend for Intels OpenMP clang library
* **Difficulty:** Medium-Hard
* **Expected result:** A proof of concept backend for OpenMP with benchmark results
* **Knowledge Prerequisite:** C++, preferrably some knowledge about OpenMP
* **Mentor:** Hartmut Kaiser (hartmut.kaiser at gmail.com) and Thomas Heller (thom.heller at gmail.com)

### Implement a Map/Reduce Framework
* **Abstract:** [Map/Reduce](http://en.wikipedia.org/wiki/MapReduce) frameworks are getting more and more popular for big data processing (for example [Hadoop](http://hadoop.apache.org/)). By utilizing the unified and standards conforming API of the HPX runtime system, we believe to be able to perfectly repesent the Map/Reduce programming model. Many applications would benefit from direct support in HPX. This might include adding [Hypertable](http://hypertable.org/) or similar libraries to the mix to handle the large data sets Map/Reduce is usually used with.
* **Difficulty:** Medium-Hard
* **Expected result:** A propotypical implementation running on an order of 1000 compute nodes
* **Knowledge Prerequisite:** C++
* **Mentor:** Hartmut Kaiser (hartmut.kaiser at gmail.com)

### Implement a Plugin Mechanism for Thread schedulers
* **Abstract:** Revise the thread scheduling subsystem of HPX such that it is more pluggable and allows for more fine grain control over what scheduler to use for the execution of a particular section of the user code. The proposal to the C++ Standards committee proposing work executors (see [N3562](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2013/n3562.pdf)) seems to provide a good starting point for a possible interface. Also, some initial work has been done on the [executors](https://github.com/STEllAR-GROUP/hpx/tree/executors) branch.
* **Difficulty:**
* **Expected result:**
* **Knowledge Prerequisite:** C++
* **Mentor:** Bryce Lelbach and Patricia Grubel

### Create parcelport based on websockets
* **Abstract:** Create a new parcelport which is based on websockets. The [Websockets++](http://www.zaphoyd.com/websocketpp) library seems to be a perfect starting point to avoid having to dig into the websocket protocol too deeply.
* **Difficulty:** Medium-Hard
* **Expected result:** A proof of concept parcelport based on websockets with benchmark results
* **Knowledge Prerequisite:** C++
* **Mentor:** Hartmut Kaiser (hartmut.kaiser at gmail.com) and Thomas Heller (thom.heller at gmail.com)

### Script language bindings
* **Abstract:** Design and implement Python bindings for HPX exposing all or parts of the HPX functionality with a 'Pythonic' API. This should be possible as Python has a much more dynamic type system than C++. Using [Boost.Python](http://www.boost.org/doc/libs/1_55_0/libs/python/doc/) seems to be a good choice for this. A similar thing could be done for [Lua](http://www.lua.org/). We'd suggest to base the Lua bindings on [LuaBind](https://github.com/luabind/luabind.git), which is very similar to Boost.Python.
* **Difficulty:** Medium
* **Expected result:** Demonstrate functioning bindings by implementing small example scripts for different simple use cases
* **Knowledge Prerequisite:** C++, Python or Lua
* **Mentor:** Hartmut Kaiser (hartmut.kaiser @gmail.com)

### All to All Communications
* **Abstract:** Design and implement efficient all-to-all communication LCOs. While MPI provides mechanisms for [broadcasting](http://www.mpi-forum.org/docs/mpi22-report/node93.htm#Node93), [scattering](http://www.mpi-forum.org/docs/mpi22-report/node97.htm#Node97) and [gathering](http://www.mpi-forum.org/docs/mpi22-report/node95.htm#Node95) with all MPI processes inside a communicator, HPX currently misses this feature. It should be possible to exploit the Active Global Address Space to mimic global all-to-all communications without the need to actually communicate with every participating locality. Different strategies should be implemented and tested.
* **Difficulty:**
* **Expected result:**
* **Knowledge Prerequisite:** C++
* **Mentor:** Thomas Heller (thom.heller at gmail.com)

### Distributed Component Placement
* **Abstract:** Implement a EDSL to specify the placement policies for components. This could be done similar to [Chapels Domain Maps] (http://chapel.cray.com/tutorials/SC12/SC12-6-DomainMaps.pdf). In Addition, allocators can be built on top of those domain maps to use with C++ standard library containers.
* **Difficulty:**
* **Expected result:**
* **Knowledge Prerequisite:** C++
* **Mentor:** Thomas Heller (thom.heller at gmail.com) and Bryce Lelbach

### A C++ Runtime Replacement
* **Abstract:** Turn HPX into a replacement for the C++ runtime. We currently need to manually "lift" regular functions to HPX threads in order to have all the information for user-level threading available. This project should research the steps that need to be taken to implement a HPX C++ runtime replacement and provide a first proof of concept implementation for a platform of choice.
* **Difficulty:**
* **Expected result:**
* **Knowledge Prerequisite:** C++
* **Mentor:** Hartmut Kaiser (hartmut.kaiser at gmail.com) and Thomas Heller (thom.heller at gmail.com)

### A Free Resumable functions implementation
* **Abstract:** Implement resumable functions either in g++ or clang. This should be based on the corresponding proposal to the C++ standardization committee (see [N3858](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2014/n3858.pdf). While this is not a project which directly related HPX, having resumable functions available and integrated with `hpx::future` would allow to improve the performance and readability of asynchronous code. This project sounds to be huge - but it actually shouldn't be too difficult to realize.
* **Difficulty:** Medium-Hard
* **Expected result:** Demonstrating the `__resumable`/`__await` functionality with appropriate tests
* **Knowledge Prerequisite:** C++, knowledge of how to extend clang or gcc is clearly advantageous
* **Mentor:** Bryce Adelstein-Lelbach (blelbach at cct.lsu.edu)

### Coroutine like Interface
* **Abstract:** Implement a generator/yield constructor allowing to easily implement coroutines-like generator constructs in HPX.
* **Difficulty:**
* **Expected result:**
* **Knowledge Prerequisite:** C++
* **Mentor:** Hartmut Kaiser (hartmut.kaiser at gmail.com)

### Bug Hunter
* **Abstract:** In addition to that, there are several active tickets listed in our [issue tracker](https://github.com/STEllAR-GROUP/hpx/issues) which are worth tackling as a separate project. Feel free to talk to us if you find something which is interesting to you.
* **Difficulty:**
* **Expected result:**
* **Knowledge Prerequisite:** C++
* **Mentor:** Hartmut Kaiser (hartmut.kaiser at gmail.com) and Thomas Heller (thom.heller at gmail.com)

### Project: Template
* **Abstract:**
* **Difficulty:**
* **Expected result:**
* **Knowledge Prerequisite:**
* **Mentor:**

