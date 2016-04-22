Because the $HOME directory quotas on Stampede are so small (5GB), we recommend installing HPX in the $WORK directory.

### Create Install Directory

`mkdir $WORK/local_install`

### Load Modules

`module swap intel/15.0.2 gcc/4.9.1`

`module load boost/1.55.0`

`module load cmake/3.1.0`

### Install hwloc

`wget https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.2.tar.gz`

`tar -xzvf hwloc-1.11.2.tar.gz`

`cd hwloc-1.11.2`

`./configure --prefix=$WORK/local_install`

`make`

`make install`


### Install jemalloc
download [jemalloc-3.6.0.sh](https://gist.github.com/zbyerly/596ab1296426bc93f53c)

`chmod +x jemalloc-3.6.0.sh`

`./jemalloc-3.6.0.sh $WORK/local_install`

### Clone HPX from GitHub

`git clone https://github.com/STEllAR-GROUP/hpx.git`

### Build HPX

Download this build script:
[build_hpx_release_stampede.sh](https://gist.github.com/zbyerly/792436eb0bf00bd9f945230f94b03a0b)

`chmod +x build_hpx_release_stampede.sh`
`./build_hpx_release_stampede.sh`
