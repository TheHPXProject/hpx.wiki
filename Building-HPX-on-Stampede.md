mkdir $HOME/local_install

### load modules

module swap intel/15.0.2 gcc/4.9.1

module load boost/1.55.0

module load cmake/3.1.0

### install hwloc

wget https://www.open-mpi.org/software/hwloc/v1.11/downloads/hwloc-1.11.2.tar.gz

tar -xzvf hwloc-1.11.2.tar.gz

cd hwloc-1.11.2

./configure --prefix=$HOME/local_install

make

make install


### install jemalloc
download https://gist.github.com/zbyerly/596ab1296426bc93f53c

chmod +x jemalloc-3.6.0.sh

./jemalloc-3.6.0.sh $HOME/local_install


### clone HPX

git clone https://github.com/STEllAR-GROUP/hpx.git

### Build HPX
https://gist.github.com/zbyerly/792436eb0bf00bd9f945230f94b03a0b

