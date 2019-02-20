### General LONESTAR 5 Info

[Lonestar 5 User Guide](https://portal.tacc.utexas.edu/user-guides/lonestar5)

Interactive session: `idev`


### Load Modules

Load the following modules:

`module swap intel/16.0.1 gcc/4.9.3`

`module load boost/1.59`

`module load hwloc/1.11.1`

`module load cmake/3.4.1`

### jemalloc

Download this jemalloc build script: [jemalloc-3.6.0.sh](https://gist.github.com/zbyerly/596ab1296426bc93f53c)

`chmod +x jemalloc-3.6.0.sh`

`mkdir local_install`

`./jemalloc-3.6.0.sh $HOME/local_install`

### Clone and build HPX

`git clone https://github.com/STEllAR-GROUP/hpx.git`

HPX build script: [build_lgd_release_ls5.sh](https://gist.github.com/zbyerly/521d468765b9290a6cdc)
