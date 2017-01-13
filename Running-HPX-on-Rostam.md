## Introduction

Rostam is a heterogeneous cluster with a wide variety of machine architectures and has a total of 47 computing nodes.  Rostam uses [SLURM](https://computing.llnl.gov/linux/slurm/) for job scheduling. Rostam's compute nodes are partitioned into the following groups:

  * **Rostam**: All compute nodes
  * **Tycho**: Special purpose node with a K20 and Intel Xeon Phi 7120P accelerator
  * **Ariel**: Two nodes with two Intel Xeon CPU E5-2690s (16 cores in total) with 64 GB of RAM each
  * **Beowulf**: 15 nodes with two Intel Xeon CPU X3430s (4 cores in total) with 12 GB of RAM each
  * **Lyra**: Two nodes with eight AMD Opteron Processor 8431s (48 cores in total) with 96 GB of RAM each
  * **Trillian**: Two nodes with four AMD Opteron Processor 6272s (64 cores in total) with 128 GB of RAM each
  * **Phi**: Two nodes (**Carson** and **Reno**) with two 10-core Intel Ivybridge CPUs with 128 GB of RAM each. Reno has a NVidia K40 and an Intel Xeon Phi 7120P. Carson has 2 Intel Xeon Phi 7120P accelerators installed. Hyper-threading is on for the reno and off for carson.
  * **Cuda**: Three nodes (**Bahram**, **Reno**, **Tycho**)
  * **Bahram**: A node with two Intel Haswell CPUs (20 cores in total) with 128 GB of memory; Bahram has two NVidia K80s. Hyper-threading is off on this node.
  * **Leo**: 5 nodes from old QueenBee cluster, each node with two  Intel Xeon E5345 (8 cores in total) with 16 GB of memory.
  * **Marvin**: 16 nodes
      * **Marvin_HT**: 8 nodes from Marvin nodes that have Hyperthreading enabled.
      * **Marvin_NoHT**: 8 nodes from Marvin nodes that have Hyperthreading disabled.

>**Note**
>
>This information can also be queried from the machine itself using `sinfo`.

---

## Software

Rostam comes with a set of preinstalled software that can be used with HPX. Different compilers and libraries are available on Rostam by using the modules system to configure the environment.

### Modules System
**Usage**

* `module avail` - List all available modules
* `module load gcc/5.4` - Loads GCC 5.4 compiler in this terminal
* `module unload gcc/5.4` - Unload GCC 5.4 compiler in this terminal
* `module list` - Lists all loaded module in this session
* `module purge` - Unload all loaded module in this session

### Software Versions

In many cases Rostam has multiple versions of some software installed (e.g. GCC, Boost). When a `-debug` extension is present at the end of a module name, it indicates that the package is a debug version of the software (was compiled with debug symbols). Most software has been compiled with GCC 4.8.5, which is RedHat Enterprise Linux 7's default compiler. In cases where a different compiler was used the compiler name and version is included in the package name. If the software comes by RedHat but it is not the default version of the software letter `s` appears at the end of the module name.

### Default Modules

RedHat Enterprise Linux comes with many pre-compiled libraries, which all installed in `/usr`. These default packages have the PATH and everything set up, so there is no need for loading a module or specify the path for these packages. These default packages are what you get when loading no modules. All these default packages are compiler with GCC 4.8, therefor the only support the old ABI. 

### Compiler Modules

* GCC
    * `gcc/4.8.5s` - The default compiler, comes with RedHat Enterprise Linux 7 itself
    * `gcc/4.9.2s`
    * `gcc/4.9.3`
    * `gcc/4.9.4`
    * `gcc/5.3.1s` - Provided by RedHat, uses GCC 4 compatible ABI
    * `gcc/5.4.0`
    * `gcc/6.1.0`
    * `gcc/6.2.0`
    * `gcc/6.2.1s` - Provided by RedHat, uses GCC 4 compatible ABI
    * `gcc/6.3.0`
* Clang
    * `clang/3.6.2`
    * `clang/3.7.1`
    * `clang/3.8.1`
    * `clang/3.9.0`
    * `clang/3.9.1`
    * `clang/trunk` -  clang version 4.0.0

### Boost

Boost from v 1.56 and upward are installed in `/opt/boost`, the newer version are compiled with several compilers. Boost v 1.53 is the pre-compiled default package, this is what you get when loading no modules.

>**Note**
>
>There is a problem when users try to compile HPX when using Boost modules, which is linker cannot find Boost. As a workaround please unload the Boost module and instead when running CMake provide it with `BOOST_ROOT` and `BOOST_LIBRARYDIR` flags.
>```sh
module unload boost # Use this to unload Boost if you have it loaded
>```
>```sh
cmake -DBOOST_ROOT=/root/of/boost/installation \
      -DBOOST_LIBRARYDIR=/root/of/boost/installation/lib \
      <other flags>
>```
>For applications that do not use CMake the Boost module works fine.

#### Example: HPX with GCC 6.1.0 and Boost 1.61.0
Load CMake 3.3.1 and GCC 6.1.0:
```sh
module load cmake/3.3.1 gcc/6.1.0
```
Run CMake (note that we do not use the the Boost module):
```sh
cmake -DBOOST_ROOT=/opt/boost/1.61.0-gcc6/release \
      -DBOOST_LIBRARYDIR=/opt/boost/1.61.0-gcc6/release/lib /path/to/source/tree
```

Installed Boost versions:

Version | Compiler | Module | Path
--- | --- | --- | ---
1.56.0 | GCC 4.8.5 | `boost/1.56.0`<br />`boost/1.56.0-debug` | `/opt/boost/1.56.0/release`<br />`/opt/boost/1.56.0/debug`
1.57.0 | GCC 4.8.5 | `boost/1.57.0`<br />`boost/1.57.0-debug` | `/opt/boost/1.57.0/release`<br />`/opt/boost/1.57.0/debug`
1.58.0 | GCC 4.8.5 | `boost/1.58.0`<br />`boost/1.58.0-debug` | `/opt/boost/1.58.0/release`<br />`/opt/boost/1.58.0/debug`
1.59.0 | GCC 4.8.5 | `boost/1.59.0`<br />`boost/1.59.0-debug` | `/opt/boost/1.59.0/release`<br />`/opt/boost/1.59.0/debug`
1.60.0 | GCC 4.8.5 | `boost/1.60.0`<br />`boost/1.60.0-debug` | `/opt/boost/1.60.0/release`<br />`/opt/boost/1.60.0/debug`
1.60.0 | GCC 5.4.0 | `boost/1.60.0-gcc5.4.0`<br />`boost/1.60.0-gcc5.4.0-debug` | `/opt/boost/1.60.0-gcc5.4.0/release`<br />`/opt/boost/1.60.0-gcc5.4.0/debug`
1.60.0 | GCC 6.2.0 | `boost/1.60.0-gcc6.2.0`<br />`boost/1.60.0-gcc6.2.0-debug` | `/opt/boost/1.60.0-gcc6.2.0/release`<br />`/opt/boost/1.60.0-gcc6.2.0/debug`
1.60.0 | Clang 3.8.1 | `boost/1.60.0-clang3.8.1`<br />`boost/1.60.0-clang3.8.1-debug` | `/opt/boost/1.60.0-clang3.8.1/release`<br />`/opt/boost/1.60.0-clang3.8.1/debug`
1.60.0 | Clang 3.9.0 | `boost/1.60.0-clang3.9.0`<br />`boost/1.60.0-clang3.9.0-debug` | `/opt/boost/1.60.0-clang3.9.0/release`<br />`/opt/boost/1.60.0-clang3.9.0/debug`
1.61.0 | GCC 4.8.5 | `boost/1.61.0`<br />`boost/1.61.0-debug` | `/opt/boost/1.61.0/release`<br />`/opt/boost/1.61.0/debug`
1.61.0 | GCC 5.4.0 | `boost/1.61.0-gcc5.4.0`<br />`boost/1.61.0-gcc5.4.0-debug` | `/opt/boost/1.61.0-gcc5.4.0/release`<br />`/opt/boost/1.61.0-gcc5.4.0/debug`
1.61.0 | GCC 6.2.0 | `boost/1.61.0-gcc6.2.0`<br />`boost/1.61.0-gcc6.2.0-debug` | `/opt/boost/1.61.0-gcc6.2.0/release`<br />`/opt/boost/1.61.0-gcc6.2.0/debug`
1.61.0 | Clang 3.8.1 | `boost/1.61.0-clang3.8.1`<br />`boost/1.61.0-clang3.8.1-debug` | `/opt/boost/1.61.0-clang3.8.1/release`<br />`/opt/boost/1.61.0-clang3.8.1/debug`
1.61.0 | Clang 3.9.0 | `boost/1.61.0-clang3.9.0`<br />`boost/1.61.0-clang3.9.0-debug` | `/opt/boost/1.61.0-clang3.9.0/release`<br />`/opt/boost/1.61.0-clang3.9.0/debug`
1.62.0 | GCC 4.8.5 | `boost/1.62.0`<br />`boost/1.62.0-debug` | `/opt/boost/1.62.0/release`<br />`/opt/boost/1.62.0/debug`
1.62.0 | GCC 5.4.0 | `boost/1.62.0-gcc5.4.0`<br />`boost/1.62.0-gcc5.4.0-debug` | `/opt/boost/1.62.0-gcc5.4.0/release`<br />`/opt/boost/1.62.0-gcc5.4.0/debug`
1.62.0 | GCC 6.2.0 | `boost/1.62.0-gcc6.2.0`<br />`boost/1.62.0-gcc6.2.0-debug` | `/opt/boost/1.62.0-gcc6.2.0/release`<br />`/opt/boost/1.62.0-gcc6.2.0/debug`
1.62.0 | Clang 3.8.1 | `boost/1.62.0-clang3.8.1`<br />`boost/1.62.0-clang3.8.1-debug` | `/opt/boost/1.62.0-clang3.8.1/release`<br />`/opt/boost/1.62.0-clang3.8.1/debug`
1.62.0 | Clang 3.9.0 | `boost/1.62.0-clang3.9.0`<br />`boost/1.62.0-clang3.9.0-debug` | `/opt/boost/1.62.0-clang3.9.0/release`<br />`/opt/boost/1.62.0-clang3.9.0/debug`
1.63.0 | GCC 4.8.5 | `boost/1.63.0`<br />`boost/1.63.0-debug` | `/opt/boost/1.63.0/release`<br />`/opt/boost/1.63.0/debug`
1.63.0 | GCC 6.3.0 | `boost/1.63.0-gcc6.3.0`<br />`boost/1.63.0-gcc6.3.0-debug` | `/opt/boost/1.63.0-gcc6.3.0/release`<br />`/opt/boost/1.63.0-gcc6.3.0/debug`
1.63.0 | Clang 3.9.1 | `boost/1.63.0-clang3.9.1`<br />`boost/1.63.0-clang3.9.1-debug` | `/opt/boost/1.63.0-clang3.9.1/release`<br />`/opt/boost/1.63.0-clang3.9.1/debug`

### MPI

* No  MPI module is loaded by default and MPI library module of your choice needs be loaded for MPI applications.
* For GCC 4 ABI compatible compilers (Clang, Intel and GCC 4 itself) use one of the following modules:
    * `mpi/compat-openmpi16-x86_64`
    * `mpi/mpich-x86_64` - Loads the `mpich-3.0`
    * `mpi/mpich-3.0-x86_64`
    * `mpi/mpich-3.2-x86_64`
    * `mpi/openmpi-x86_64`
    * `openmpi/1.10.4`
* For GCC 5 and 6 use one of the following modules.
    * `openmpi/1.10.4-gcc5.4.0`
    * `openmpi/1.10.4-gcc6.2.0`
    * `openmpi/1.10.5-gcc6.3.0`

### CMake Modules
* `2.8.12` - default
* `cmake/3.3.1`
* `cmake/3.5.2`
* `cmake/3.6.2`

### hwloc
* `1.11.2` - default
* `hwloc/1.11.3`

### PAPI

PAPI 5.2.0 is installed on the machine itself.

---

### Running HPX applications on compute nodes

Running HPX applications on Rostam can be done by using the [srun](https://computing.llnl.gov/linux/slurm/srun.html) command. In order to run a HPX application you can use the following command:
```sh
srun -p <partition> -N <number-of-nodes> <path-hpx-application> [-n <number-of-processes>] [-c <number-of-cores-per-process>]
```

* `<partition>`: One of the partitions (see [Introduction](#introduction)).
* `<number-of-nodes>`: Number of compute nodes. Default is 1.
* `<number-of-processes>`: Overall number of processes. Number of processes per node will be `<number-of-processes>/<number-of-nodes>`. Optional.
* `<number-of-cores-per-processor>`: Number of cores SLURM will tell each process to use. Optional.

>Note:
>
>You can change the number of localities per node by specifying the `-n` option.
>We recommend always supplying `-n <number-of-instances>`, even when the number of instances is `1`. The number of cores per locality can be set with `-c`.


#### Example:

The following examples assume that you successfully built HPX on Hermione and the your current working directory is the HPX install directory.

Running `hello_world` on one of Trillian nodes on all cores:
```sh
srun -p trillian -N 1 ./bin/hello_world
```
Running `hello_world` on two Marvin nodes on all cores:
```sh
srun -p marvin -N 2 ./bin/hello_world
```
Running `hello_world` on two Marvin nodes, using one locality per NUMA domain:
```sh
srun -p marvin -N 2 -n 4 -c 8 ./bin/hello_world
```
Running the MPI version of `hello_world` on four Marvin nodes, using two localities per NUMA domain:
```sh
salloc -p marvin -N 4 -n 8 -c 8 mpirun ./bin/hello_world
```
### Interactive Sessions

To acquire an interactive session on one of the compute nodes you can issue the following command:
```sh
srun -p <partition> -N <number-of-nodes> --pty /bin/bash -l
```
After a job is acquired, you can run your HPX application. By default, it will use all available cores. Note that if you requested one node, you do not need to do `srun` again. However, if you requested more than one nodes, and want to run your distributed application, use `srun` to start the HPX application which will use the resources that have been requested for the interactive shell.

>**Note**
>
>Do not use the command above for MPI applications. If you need to test something use:
> ```sh
salloc -p <partition> -N <number-of-nodes> bash -l
>```
>
>This command does not create a session and commands will continue to run on the login node until `srun` or `mpirun` are issued. Therefore, consider using the following to run applications.
>```sh
salloc <slurm-args> mpirun <application-path> # for MPI applications
salloc <slurm-args> srun <application-path>   # for non-MPI applications
>```

### Scheduling Batch Jobs

The above mentioned method of running HPX applications is fine for development purposes. However, `srun`'s disadvantage is that it's lifetime depends on the user's session. This may not be appropriate for longer running applications (for example benchmarks or larger scale simulations). In order to cope with that limitation you can use the [sbatch](https://computing.llnl.gov/linux/slurm/sbatch.html) command.

`sbatch` expects a script that it can run once the requested resources are available. In order to request resources you need to add `#SBATCH` comments in your script or provide the necessary parameters to `sbatch` directly. The parameters are the same as with srun. The commands you can execute are the same command you can execute in interactive shells.

#### Example batch job:
We have a script named `example.sbatch` which runs the `hello_world` HPX application. It contains the following:
```sh
#!/usr/bin/env bash

#SBATCH -o hostname_%j.out
#SBATCH -t 0-00:02
#SBATCH -p marvin
#SBATCH -N 2

srun ~/demo_hpx/bin/hello_world
```
Submit the job:
```sh
sbatch example.sbatch
```