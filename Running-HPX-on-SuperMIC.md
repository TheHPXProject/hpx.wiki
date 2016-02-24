## About
> SuperMIC contains a total of 382 nodes, each with two 10-core 2.8GHz Intel Ivy Bridge-EP processors. 380 compute nodes each have 64 GB of memory and 500 GB of local HDD storage. 360 of the compute nodes have 2 Intel Xeon Phi 7120P  (Knights Corner a.k.a KnC) coprocessors. 20 of the compute nodes have 1 Intel Xeon Phi 7120P coprocessor and 1 NVIDIA Tesla K20X.

SuperMIC uses [Torque](http://www.adaptivecomputing.com/products/open-source/torque/) 3.0.6 as its batch scheduler. The official documentation for SuperMIC can be viewed at http://www.hpc.lsu.edu/resources/hpc/system.php?system=SuperMIC.

## Software

SuperMIC uses [modules](http://modules.sourceforge.net/) to manage the available software.

You can find the list of available modules by doing a `module avail` or you can also check the cluster's software [documentation](http://www.hpc.lsu.edu/docs/guides/index.php#name).

You can load any module you wish with `module load <package-name>`.

### Compilers

* [Intel](http://www.hpc.lsu.edu/docs/guides/software.php?software=intel), [PGI](http://www.hpc.lsu.edu/docs/guides/software.php?software=pgi) and [GCC](http://www.hpc.lsu.edu/docs/guides/software.php?software=gcc) compilers are available on SuperMIC, with Intel 14 being the default compiler.

* Intel 15 compiler is also installed on SuperMIC, but is not available as a module yet, thus if you want to use it, run the following or add them to your ~/.bashrc:

```bash
source /usr/local/packages/compilers/Intel/parallel_studio_xe_2015/composer_xe_2015.0.090/bin/compilervars.sh intel64
source /usr/local/packages/compilers/Intel/parallel_studio_xe_2015/composer_xe_2015.0.090/bin/debuggervars.sh intel64
```

* You can load GCC 4.9 with `module load gcc/4.9.0`, but note that Intel compilers have issues with GCC 4.9's headers, so you will have to unload GCC if it's loaded (e.g.: `module unload gcc/4.9.0`) should you need to use Intel compilers.

### [Boost](http://www.boost.org/) libraries

[Boost 1.55](http://www.boost.org/users/history/version_1_55_0.html) can be loaded with: `module load boost/1.55.0/INTEL-14.0.2`. If you need another version of Boost, you need to [download](http://www.boost.org/users/download/) and [compile](http://www.boost.org/build/doc/html/) it yourself.

### HPX prerequisite libraries

* [HDF 5](http://www.hdfgroup.org/HDF5/) 1.8.12 is available and can be loaded with: `module load hdf5/1.8.12/INTEL-140-MVAPICH2-2.0`.
* [libunwind](http://www.nongnu.org/libunwind/), [jemalloc](http://www.canonware.com/jemalloc/), [gperftools](https://code.google.com/p/gperftools/), and [hwloc](http://www.open-mpi.org/projects/hwloc/) are not currently available as modules and have to be downloaded and compiled from their respective developers web pages.

### Other software

* [CMake](http://www.cmake.org/) 2.8.12 is available and can be loaded with: `module load cmake/2.8.12/INTEL-14.0.2`
* [Python](https://www.python.org/) 2.7.7 is available and can be loaded with: `module load python/2.7.7-anaconda`. This module is the [Anaconda Python distribution](http://continuum.io/downloads) and comes with [many scientific packages](http://docs.continuum.io/anaconda/pkg-docs.html). For more information about Anaconda Python, visit http://docs.continuum.io/anaconda/index.html.

### Debugging Tools

* [Valgrind](http://valgrind.org/) 3.9.0 is available and can be loaded with `module load valgrind/3.9.0/GCC-4.9.0`.
* [DDT](http://www.allinea.com/knowledge-center/tutorials) 4.2.1 is available and can be loaded with `module load ddt/4.2.1`.
* [TotalView](https://computing.llnl.gov/tutorials/totalview/) 8.12.1 is available and can be loaded with `module load totalview/8.12.1`.

## Compilation

For information about the compilation process take a look at the [HPX Manual](http://stellar-group.github.io/hpx/docs/html/hpx/manual.html) and [Build recipes](http://stellar-group.github.io/hpx/docs/html/hpx/manual/build_system/building_hpx/build_recipes.html) in [HPX Documentation](http://stellar-group.github.io/hpx/docs/html).

## Running

### Interactive Shells

To get an interactive development shell on one of the nodes you can issue the following command:

    $ qsub -A <allocation-id> -I -q <desired-queue> -l nodes=<number-of-nodes>:ppn=20 -l walltime=wall-time

Where `allocation-id` is your allocation name,  `number-of-nodes` is the number of nodes you would like, `-q desired-partition` is to specify the partition you would want to use, and wall time is the maximum session time in HH:MM:SS format. `ppn=20` cannot be changed, because each node on SuperMIC has 20 cores and the cluster's policy is that you have to specify that number to allocate the whole node. After the shell has been acquired, you can run your HPX application. By default, it uses all available cores. Note that if you requested one node, you don't need to do `mpirun` or `pbsdsh`.

### Scheduling Batch Jobs

The above mentioned method of running HPX applications is fine for development purposes. The disadvantage that comes with interactive sessions is that it only returns once the application is finished. This might not be appropriate for longer running applications (for example benchmarks or larger scale simulations). In order to cope with that limitation we use batch jobs.

For a batch job you need to have a script that it can run once the requested resources are available. In order to request resources you need to add `#PBS ` comments in your script or provide the necessary parameters to `qsub` directly. The commands you need to execute are the same you would need to start your application as if you were in an interactive shell.

#### Example batch script:

The following example script runs `hello_world` on 2 nodes and schedules it in the `workq` queue.

example.pbs:

```bash
#!/bin/bash

#PBS -q workq
#PBS -l nodes=2:ppn=20
#PBS -l walltime=00:05:00
#PBS -o example.out
#PBS -e example.err
#PBS -j oe
#PBS -N ExampleJob

uniq $PBS_NODEFILE >actual.nodes
export HPX_NODEFILE=actual.nodes
unset PBS_NODEFILE

mpirun -f $HPX_NODEFILE ./build/bin/hello_world
```

To schedule the script, run the following:

    $ qsub example.pbs

### Running HPX applications with TCP selected as the parcelport

Running TCP HPX applications on SuperMIC can be done by using the `pbsdsh` command. Since `pbsdsh` does not pass some of the environment variables, most notably `LD_LIBRARY_PATH`, to the application, you need to use an additional script that prepares the environment before the actual run. For example, your script might look like this:

env.sh:
```bash
#!/bin/bash

export LD_LIBRARY_PATH="/usr/local/packages/mvapich2/2.0/INTEL-14.0.2/lib:/usr/local/compilers/Intel/cluster_studio_xe_2013.1.046/composer_xe_2013_sp1.2.144/compiler/lib/intel64:/usr/local/compilers/Intel/cluster_studio_xe_2013.1.046/composer_xe_2013_sp1.2.144/mkl/lib/intel64"
"$@"
```

This script needs to have execution permission, which can be done with `chmod +x <setup-script>`. Note that `"$@"` in the last line executes the parameter that is passed to the script. To run a TCP application, you can use the following command:

```bash
$ pbsdsh -u <setup-script> <hpx-application> --hpx:nodes=`cat $PBS_NODEFILE` --hpx:endnodes <hpx-application-arguments>
```

Where `setup-script` is the absolute path to the setup script, `hpx-application` is your application, `hpx-application-arguments` are the arguments you would like to pass to your application. To convert your relative path to absolute you can use $PBS_O_WORKDIR variable if you prefer.

#### Example:

```bash
$ pbsdsh -u $HOME/hpx/env.sh $HOME/hpx/tcp/bin/hello_world --hpx:nodes=`cat $PBS_NODEFILE` --hpx:endnodes
```

### Running HPX applications with MPI selected as the parcelport

To run MPI HPX applications on SuperMIC you have to make a few adjustments to your environment for every job:

```bash
$ export HPX_ALL_NODEFILE=$PBS_NODEFILE
$ uniq $PBS_NODEFILE >actual.nodes
$ export HPX_NODEFILE=actual.nodes
$ unset PBS_NODEFILE
```

Running MPI HPX applications can be done on SuperMIC with `mpirun` command. In order to run a HPX application you can use the following command:

```bash
$ mpirun -f $HPX_NODEFILE <hpx-application>
```

#### Example:

```bash
$ mpirun -f $HPX_NODEFILE ./build/bin/hello_world
```

### Alternate method of running HPX applications with MPI selected as the parcelport

The following command can be used to run HPX applications with MPI parcelport:

```
mpirun_rsh -ssh -np $PBS_NUM_NODES $(uniq $PBS_NODEFILE) <hpx-application>
```

## Queues

The following queues are available on SuperMIC:

Queue | Walltime (hh:mm:ss) | Nodes | Max Allocation Allowed | Comment
--- | --- | --- | --- | ---
workq | 72:00:00 | 128 | 128 | Regular Queue. Nodes have 2×Xeon Phi 7120P
checkpt | 72:00:00 | 360 | 160 | Nodes have 2×Xeon Phi 7120P
hybrid | 72:00:00 | 20 | - | Nodes have 1×Xeon Phi 7120P and 1×NVIDIA Tesla K20X. Not available through XSEDE.
priority | 168:00:00 | 128 | - | Does not seem to be available for regular users

### Viewing Queue Job Information

Use `qstat` to check the status of a job. This returns a status report including CPU, memory, and wall-time usage of all jobs that are either queued or running.

To view from a particular user: `qstat -u <user-name>` e.g. To view your own jobs: ``qstat -u `whoami` ``.

To see queue information: `qstat -q`.

If `-f` flag is used `qstat` will show resources used, with statistics aggregated across the nodes the job is running on. `-a` flag will show wall-time in hours and minutes.

### Checking Resource Utilization

Use `qshow` to check resource utilization on nodes allocated to a job.
Example:

    $ qshow 11111
    PBS job: 11111, nodes: 20
    Hostname  Days Load CPU U# (User:Process:VirtualMemory:Memory:Hours)
    smic001      9 0.11 609 26 parsa:1d_stencil_8:12.3G:11G parsa:pbs_demux:13M:1M parsa:mpirun:95M:7M parsa:hydra_pmi_proxy:94M:7M
    smic002      9 0.06 493  4 parsa:1d_stencil_8:10.9G:10G parsa:hydra_pmi_proxy:96M:7M
    smic003      9 1.45 490  4 parsa:1d_stencil_8:11.8G:11G parsa:hydra_pmi_proxy:96M:7M
    smic004      9 0.00 482  4 parsa:1d_stencil_8:12.0G:11G parsa:hydra_pmi_proxy:96M:7M
    smic005      9 0.00 489  4 parsa:1d_stencil_8:12.2G:11G parsa:hydra_pmi_proxy:96M:7M
    smic006      9 1.30 490  4 parsa:1d_stencil_8:11.4G:11G parsa:hydra_pmi_proxy:96M:7M
    smic007      9 1.27 490  4 parsa:1d_stencil_8:11.8G:11G parsa:hydra_pmi_proxy:96M:7M
    smic008      9 3.07 169  4 parsa:1d_stencil_8:7.3G:6.8G parsa:hydra_pmi_proxy:96M:7M
    smic009      9 1.44 509  4 parsa:1d_stencil_8:11.4G:10G parsa:hydra_pmi_proxy:96M:7M
    smic010      9 1.37 481  4 parsa:1d_stencil_8:11.4G:10G parsa:hydra_pmi_proxy:96M:7M
    smic011      9 1.47 485  4 parsa:1d_stencil_8:11.9G:11G parsa:hydra_pmi_proxy:96M:7M
    smic012      9 1.26 489  4 parsa:1d_stencil_8:12.5G:12G parsa:hydra_pmi_proxy:96M:7M
    smic013      9 1.30 479  4 parsa:1d_stencil_8:11.6G:11G parsa:hydra_pmi_proxy:96M:7M
    smic014      9 1.25 486  4 parsa:1d_stencil_8:10.8G:10G parsa:hydra_pmi_proxy:96M:7M
    smic015      9 1.15 493  4 parsa:1d_stencil_8:10.5G:10G parsa:hydra_pmi_proxy:96M:7M
    smic016      9 0.40 485  4 parsa:1d_stencil_8:11.7G:11G parsa:hydra_pmi_proxy:96M:7M
    smic017      9 1.19 473  4 parsa:1d_stencil_8:11.4G:11G parsa:hydra_pmi_proxy:96M:7M
    smic018      9 0.00 457  4 parsa:1d_stencil_8:11.4G:10G parsa:hydra_pmi_proxy:96M:7M
    smic019      9 0.00 480  4 parsa:1d_stencil_8:11.3G:10G parsa:hydra_pmi_proxy:96M:7M
    smic020      9 1.09 480  4 parsa:1d_stencil_8:12.2G:11G parsa:hydra_pmi_proxy:96M:7M
    PBS_job=11111 user=parsa allocation=hpc_supermic01 queue=workq total_load=19.18 cpu_hours=0.46 wall_hours=0.06 unused_nodes=0 total_nodes=20 ppn=20 avg_load=0.95 avg_cpu=475% avg_mem=10760mb avg_vmem=12171mb top_proc=parsa:1d_stencil_8:smic001:12.3G:11G:0.0hr:607% toppm=cchukw1:test38:smic001:229M:140M node_processes=4


### Alter a Queued Job
If your job has not started yet you can edit some attributes of your job until it starts using the `qalter` command. This is useful when SuperMIC is busy and your job will lose its' place in the queue if you cancel and enqueue another one. The script you passed as the argument however, cannot be changed with this command. The syntax is:

    $ qalter [options ...] jobid

For instance, if you want to change the wall-time limit on job 11111 to 5 hours:

    $ qalter -l walltime=5:00:00 11111

### Estimate Job Start Time
When you submit a job it will be queued and depending on the current status of the queues your job might spend some time in the queue until the resources are granted to it. `showstart` will give you a rough estimate which could be completely off. For instance if it shows exactly the midnight two or three days later in the future it's meaningless.
Example:

    $ showstart 11111

### Cancelling a job

To cancel a job do: `qdel <job-id>` where `job-id` is the id of the task.

For more information about job scheduling, take a look at the [How to Use HPX Applications with PBS](http://stellar-group.github.io/hpx/docs/html/hpx/tutorial/getting_started/unix_pbs.html) in [HPX Documentation](http://stellar-group.github.io/hpx/docs/html/) or visit http://www.hpc.lsu.edu/docs/pbs.php.