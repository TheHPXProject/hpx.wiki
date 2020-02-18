## Introduction

Rostam is a heterogeneous cluster with a wide variety of machine architectures and has a total of 26 computing nodes.  Rostam uses [SLURM](https://computing.llnl.gov/linux/slurm/) for job scheduling. Rostam's compute nodes are grouped into the following partitions:

  * **rostam**: All compute nodes
  * **k20**: **tycho**, Special purpose node with a K20
  * **ariel**: One node with two Intel Xeon CPU E5-2690s (16 cores in total) with 64 GB of RAM
  * **lyra**: Two nodes with eight AMD Opteron Processor 8431s (48 cores in total) with 96 GB of RAM each
  * **trillian**: Two nodes with four AMD Opteron Processor 6272s (64 cores in total) with 128 GB of RAM each
  * **sc13**: Two nodes (**carson** and **reno**) with two 10-core Intel *Ivybridge* CPUs with 128 GB of RAM each. reno has a NVidia K40. Hyper-threading is on for the reno and off for carson.
  * **k40**: **reno**, A node with NVidia K40.
  * **cuda**: Nodes with Nvidia GPUs (**diablo**, **bahram**, **geev**, **reno**, **tycho**)
  * **4xV100**: **diablo**, A node with two Intel *Skylake* CPUs (40 cores in total) with 384 GB of memory; diablo has four NVidia V100s. Hyper-threading is off on this node.
  * **K80**: **bahram**, A node with two Intel *Haswell* CPUs (20 cores in total) with 128 GB of memory; Bahram has two NVidia K80s. Hyper-threading is off on this node.
  * **V100**: **geev**, A node with two Intel *Haswell* CPUs (20 cores in total) with 128 GB of memory; geev has two NVidia v100s., otherwise the node is identical to **bahram**
  * **sc15**: Two nodes: **bahram** and **geev**
  * **marvin**: 16 nodes, each with 16 cores *Sandy Bridge* CPUs sand 48GB memory.
  * **medusa**: 16 nodes, each with 40 cores *Skylake* CPUs and 96GB memory.

> **Note**
>
> This information can also be queried from the machine itself using `sinfo`.

---

## Software

Rostam comes with a set of pre-installed software that can be used with HPX. Different compilers and libraries are available on Rostam by using the modules system to configure the environment.

### Modules System
**Usage**

* `module avail` - List all available modules
* `module load gcc/8.3.0` - Loads GCC 8.3.0 compiler in this terminal
* `module unload gcc/8.3.0` - Unload GCC 8.3.0 compiler in this terminal
* `module list` - Lists all loaded module in this session
* `module purge` - Unload all loaded module in this session

### Software Versions

In many cases Rostam has multiple versions of some software installed (e.g. GCC, Boost). When a `-debug` extension is present at the end of a module name, it indicates that the package is a debug version of the software (was compiled with debug symbols). Most software has been compiled with GCC 4.8.5, which is Red Hat Enterprise Linux 7's default compiler. In cases where a different compiler was used the compiler name and version is included in the package name. If the software comes by Red Hat but it is not the default version of the software letter `s` appears at the end of the module name.

### Default Modules

Red Hat Enterprise Linux comes with many pre-compiled libraries that are installed in `/usr`. These software can be used directly, without the users needing to load modules or manually alter the environment variables. All of these default packages are compiled with GCC 4.8, and therefore they only support the old C++ ABI. 

### Compiler Modules

* GCC
    * `gcc/4.8.5s` - The default compiler, comes with Red Hat Enterprise Linux 7 itself
    * `gcc/4.9.2s` - Provided by Red Hat, uses GCC 4 compatible ABI
    * `gcc/4.9.3`
    * `gcc/4.9.4`
    * `gcc/5.3.1s` - Provided by Red Hat, uses GCC 4 compatible ABI
    * `gcc/5.4.0`
    * `gcc/5.5.0`
    * `gcc/6.1.0`
    * `gcc/6.2.0`
    * `gcc/6.3.0`
    * `gcc/6.3.1s` - Provided by Red Hat, uses GCC 4 compatible ABI
    * `gcc/6.4.0`
    * `gcc/6.5.0`
    * `gcc/7.1.0`
    * `gcc/7.2.0`
    * `gcc/7.3.0`
    * `gcc/7.3.1s` - Provided by Red Hat, uses GCC 4 compatible ABI
    * `gcc/7.4.0`
    * `gcc/8.1.0`
    * `gcc/8.2.0`
    * `gcc/8.3.0`
    * `gcc/8.3.1s` - Provided by Red Hat, uses GCC 4 compatible ABI
    * `gcc/9.1.0`
    * `gcc/10.0.1`
* Clang
    * `clang/3.7.1`
    * `clang/3.8.1`
    * `clang/3.9.0`
    * `clang/3.9.1`
    * `clang/4.0.0`
    * `clang/4.0.1`
    * `clang/5.0.0`
    * `clang/5.0.1`
    * `clang/6.0.0`
    * `clang/6.0.1`
    * `clang/7.0.0`
    * `clang/7.0.1`
    * `clang/8.0.0`

### Boost

Boost versions 1.58.0 and upward are installed in `/opt/boost`, the newer version are compiled with several compilers. Boost v 1.53 is the pre-compiled default package, this is what you get when loading no modules.


#### Example: HPX with GCC 6.3.0 and Boost 1.63.0
Load CMake 3.14.2, GCC 8.3.0 and Boost 1.70.0 compiled in Debug mode:
```sh
module load cmake/3.14.2 gcc/8.3.0 boost/1.70.0-gcc8.3.0-release
```
Run CMake:
```sh
cmake /path/to/source/tree
```

Installed Boost versions:

Version | Compiler | Module | Path
--- | --- | --- | ---
1.58.0 | GCC 4.8.5 | `boost/1.58.0`<br />`boost/1.58.0-debug` | `/opt/boost/1.58.0/release`<br />`/opt/boost/1.58.0/debug`
1.59.0 | GCC 4.8.5 | `boost/1.59.0`<br />`boost/1.59.0-debug` | `/opt/boost/1.59.0/release`<br />`/opt/boost/1.59.0/debug`
1.60.0 | GCC 4.8.5 | `boost/1.60.0`<br />`boost/1.60.0-debug` | `/opt/boost/1.60.0/release`<br />`/opt/boost/1.60.0/debug`
1.60.0 | Clang 3.8.1 | `boost/1.60.0-clang3.8.1`<br />`boost/1.60.0-clang3.8.1-debug` | `/opt/boost/1.60.0-clang3.8.1/release`<br />`/opt/boost/1.60.0-clang3.8.1/debug`
1.61.0 | GCC 5.4.0 | `boost/1.61.0-gcc5.4.0`<br />`boost/1.61.0-gcc5.4.0-debug` | `/opt/boost/1.61.0-gcc5.4.0/release`<br />`/opt/boost/1.61.0-gcc5.4.0/debug`
1.61.0 | Clang 3.9.1 | `boost/1.61.0-clang3.9.1`<br />`boost/1.61.0-clang3.9.1-debug` | `/opt/boost/1.61.0-clang3.9.1/release`<br />`/opt/boost/1.61.0-clang3.9.1/debug`
1.62.0 | GCC 5.4.0 | `boost/1.62.0-gcc5.4.0`<br />`boost/1.62.0-gcc5.4.0-debug` | `/opt/boost/1.62.0-gcc5.4.0/release`<br />`/opt/boost/1.62.0-gcc5.4.0/debug`
1.62.0 | Clang 3.9.0 | `boost/1.62.0-clang3.9.0`<br />`boost/1.62.0-clang3.9.0-debug` | `/opt/boost/1.62.0-clang3.9.0/release`<br />`/opt/boost/1.62.0-clang3.9.0/debug`
1.63.0 | GCC 6.4.0 | `boost/1.63.0-gcc6.4.0`<br />`boost/1.63.0-gcc6.4.0-debug` | `/opt/boost/1.63.0-gcc6.4.0/release`<br />`/opt/boost/1.63.0-gcc6.4.0/debug`
1.63.0 | Clang 4.0.1 | `boost/1.63.0-clang4.0.1`<br />`boost/1.63.0-clang4.0.1-debug` | `/opt/boost/1.63.0-clang4.0.1/release`<br />`/opt/boost/1.63.0-clang4.0.1/debug`
1.64.0 | GCC 6.4.0 | `boost/1.64.0-gcc6.4.0`<br />`boost/1.64.0-gcc6.4.0-debug` | `/opt/boost/1.64.0-gcc6.4.0/release`<br />`/opt/boost/1.64.0-gcc6.4.0/debug`
1.64.0 | Clang 4.0.1 | `boost/1.64.0-clang4.0.1`<br />`boost/1.64.0-clang4.0.1-debug` | `/opt/boost/1.64.0-clang4.0.1/release`<br />`/opt/boost/1.64.0-clang4.0.1/debug`
1.65.0 | GCC 7.2.0 | `boost/1.65.0-gcc7.2.0`<br />`boost/1.65.0-gcc7.2.0-debug` | `/opt/boost/1.65.0-gcc7.2.0/release`<br />`/opt/boost/1.65.0-gcc7.2.0/debug`
1.65.0 | Clang 5.0.0 | `boost/1.65.0-clang5.0.0`<br />`boost/1.65.0-clang5.0.0-debug` | `/opt/boost/1.65.0-clang5.0.0/release`<br />`/opt/boost/1.65.0-clang5.0.0/debug`
1.65.1 | GCC 7.2.0 | `boost/1.65.1-gcc7.2.0`<br />`boost/1.65.1-gcc7.2.0-debug` | `/opt/boost/1.65.1-gcc7.2.0/release`<br />`/opt/boost/1.65.1-gcc7.2.0/debug`
1.65.1 | Clang 5.0.0 | `boost/1.65.1-clang5.0.0`<br />`boost/1.65.1-clang5.0.0-debug` | `/opt/boost/1.65.1-clang5.0.0/release`<br />`/opt/boost/1.65.1-clang5.0.0/debug`
1.66.0 | GCC 7.3.0 | `boost/1.66.0-gcc7.3.0-release`<br />`boost/1.66.0-gcc7.3.0-debug` | `/opt/boost/1.66.0-gcc7.3.0/release`<br />`/opt/boost/1.66.0-gcc7.3.0/debug`
1.66.0 | Clang 5.0.1 | `boost/1.66.0-clang5.0.1-release`<br />`boost/1.66.0-clang5.0.1-debug` | `/opt/boost/1.66.0-clang5.0.1/release`<br />`/opt/boost/1.66.0-clang5.0.1/debug`
1.67.0 | GCC 8.1.0 | `boost/1.67.0-gcc8.1.0-release`<br />`boost/1.67.0-gcc8.1.0-debug` | `/opt/boost/1.67.0-gcc8.1.0/release`<br />`/opt/boost/1.67.0-gcc8.1.0/debug`
1.67.0 | Clang 6.0.0 | `boost/1.67.0-clang6.0.0-release`<br />`boost/1.67.0-clang6.0.0-debug` | `/opt/boost/1.67.0-clang6.0.0/release`<br />`/opt/boost/1.67.0-clang6.0.0/debug`

### MPI

* No  MPI module is loaded by default and MPI library module of your choice needs be loaded for MPI applications.
* Following modules are available:
    * `mpi/compat-openmpi16-x86_64`
    * `mpi/mpich-x86_64` - Loads the `mpich-3.0`
    * `mpi/mpich-3.0-x86_64`
    * `mpi/mpich-3.2-x86_64`
    * `mpi/openmpi-x86_64` - verson 1.10.7
    * `mpi/mvapich2-2.2-x86_64`
    * `impi/2017.2.174`
    * `impi/2017.3.196`

### CMake Modules
* `2.8.12` - default: too old for HPX
* `cmake/3.9.0`
* `cmake/3.10.2`


### hwloc
* `1.11.2` - default
* `hwloc/1.11.3`
* `hwloc/2.0.0`

### PAPI
* `5.2.0` - default - has some problem after patches for Meltdown and Spectre.
* `papi/5.6.0`

### binutils
* `2.27` - default
* `binutils/2.28`
* `binutils/2.30`
>**Note:**
> The newer compiler require newer version on binutils, loading those compilers module will load binutils automatically.

### tcmalloc
* `2.6.1` - default
* `gperftools/2.7`
>**Note:**
> There is a problem with system provided tcmalloc which causes `Attempt to free invalid pointer` error in gcc 7 and 8, to be safe load newer version.

### debugger
* gdb:
  * `7.6.1` - default
  * `gdb/8.1`
* lldb: since version 6.0.0 llvm/clang is compiled with lldb, you can use lldb by loading clang module
  * `3.4.2`  - default
  * `clang/6.0.0`

---

## Running HPX applications on compute nodes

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

> **Note**
>
> Do not use the command above for MPI applications. If you need to test something use:
> ```sh
> salloc -p <partition> -N <number-of-nodes> bash -l
> ```
>
> This command does not create a session and commands will continue to run on the login node until `srun` or `mpirun` are issued. Therefore, consider using the following to run applications.
>```sh
> salloc <slurm-args> mpirun <application-path> # for MPI applications
> salloc <slurm-args> srun <application-path>   # for non-MPI applications
> ```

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