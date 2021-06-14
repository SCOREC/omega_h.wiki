## With CUDA Enabled and Kokkos Disabled

The following was tested with [tag:kokkos3100](https://github.com/SCOREC/omega_h/releases/tag/kokkos3100).

The following instructions assume that the environment variable `root` is set to the directory where all the source code and builds will be located.

### Environment setup

First, `cd` into the directory you will use as `root` (see comment above).

```
cd /path/to/the/directory/you/picked/for/root
```

Then, run the following commands to setup your environment:

```
module use /opt/scorec/spack/dev/lmod/linux-rhel7-x86_64/Core
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
module load gcc/7.4.0-c5aaloy cuda/10.2
module load mpich/3.3.1-bfezl2l
module load cmake
```

### Omega_h

Note, this assumes that the system has an NVIDIA Turing GPU; change `Omega_h_CUDA_ARCH=75` as needed (https://cmake.org/cmake/help/v3.20/prop_tgt/CUDA_ARCHITECTURES.html).

```
cd $root
git clone git@github.com:SCOREC/omega_h.git
mkdir build-gcc74-cuda-omegah
cd $_
cmake ../omega_h \
  -DCMAKE_INSTALL_PREFIX=$PWD/install \
  -DBUILD_TESTING=on  \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_CUDA_ARCH=75 \
  -DOmega_h_USE_MPI=on  \
  -DBUILD_SHARED_LIBS=ON
make VERBOSE=1 -j8 install
ctest -E warp_test_parallel # see https://github.com/SCOREC/pumi-pic/pull/65#issuecomment-824335130
```


## With CUDA and Kokkos Enabled 

Kokkos 3.1.0, or newer, is required.

The following was tested with [tag:kokkos3100](https://github.com/SCOREC/omega_h/releases/tag/kokkos3100).

The following instructions assume that the environment variable `root` is set to the directory where all the source code and builds will be located.

### Environment setup

First, `cd` into the directory you will use as `root` (see comment above).

```
cd /path/to/the/directory/you/picked/for/root
```

Then, run the following commands to setup your environment:

```
export root=$PWD
export kk=$root/build-kokkos310/install
export oh=$root/build-omegah/install
module use /opt/scorec/spack/dev/lmod/linux-rhel7-x86_64/Core
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
module load gcc/7.4.0-c5aaloy cuda/10.2
module load mpich/3.3.1-bfezl2l
module load cmake
```

### Kokkos 

Download and install Kokkos.  

Note, this assumes that the system has an NVIDIA Turing GPU; change `Kokkos_ARCH_TURING75` as needed (https://github.com/kokkos/kokkos/wiki/Compiling#architecture-keywords).

```
cd $root
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 3.1.00
cd -
mkdir -p $kk
cd $_/..
cmake ../kokkos \
  -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DKokkos_ARCH_TURING75=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_OPENMP=off \
  -DKokkos_ENABLE_CUDA=on \
  -DKokkos_ENABLE_CUDA_LAMBDA=on \
  -DKokkos_ENABLE_DEBUG=on \
  -DKokkos_ENABLE_PROFILING=on \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make -j 24 install
```

### Omega_h

Note, this assumes that the system has an NVIDIA Turing GPU; change `Omega_h_CUDA_ARCH=75` as needed (https://cmake.org/cmake/help/v3.20/prop_tgt/CUDA_ARCHITECTURES.html).

```
cd $root
git clone git@github.com:SCOREC/omega_h.git
cd omega_h
[ -d $oh ] && rm -rf ${oh%%install}
mkdir -p $oh 
cd ${oh%%install}
cmake ../omega_h \
  -DCMAKE_INSTALL_PREFIX=$oh \
  -DBUILD_SHARED_LIBS=OFF \
  -DOmega_h_USE_Kokkos=ON \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_CUDA_ARCH=75 \
  -DOmega_h_USE_MPI=on  \
  -DBUILD_TESTING=on  \
  -DCMAKE_CXX_COMPILER=`which mpicxx` \
  -DKokkos_PREFIX=$kk/lib64/cmake
make VERBOSE=1 -j8 install
ctest -E warp_test_parallel # see https://github.com/SCOREC/pumi-pic/pull/65#issuecomment-824335130
```

## Build and run all the variants for testing a branch

Create a file `buildAllOmegah.sh` with the following contents.  Note this
assumes a Turing 75 GPU exists and github access via ssh.

```
#!/bin/bash -e
ohRepo=$1
ohBranch=$2
[[ $# -ne 2 ]] && echo "Usage: $0 <omegah repo> <omegah branch>" && exit 1
ohSrcDir=${ohRepo/\//_}_${ohBranch/\//_}
echo $ohSrcDir

export root=$PWD
cd $root

#fail right away if the repo or branch does not exist
set -x
git clone -b $ohBranch git@github.com:$ohRepo $ohSrcDir
set +x

export kk=$root/build-kokkos310/install
module use /opt/scorec/spack/dev/lmod/linux-rhel7-x86_64/Core
module unuse /opt/scorec/spack/lmod/linux-rhel7-x86_64/Core
module load gcc/7.4.0-c5aaloy cuda/11.1
module load mpich/3.3.1-bfezl2l
module load cmake
module load simmetrix-simmodsuite/15.0-200110dev-ookt3bw

set -x
git clone git@github.com:kokkos/kokkos.git
cd kokkos
git checkout 3.1.00
cd -
mkdir -p $kk
cd $_/..
cmake ../kokkos \
  -DCMAKE_CXX_COMPILER=$root/kokkos/bin/nvcc_wrapper \
  -DKokkos_ARCH_TURING75=ON \
  -DKokkos_ENABLE_SERIAL=ON \
  -DKokkos_ENABLE_OPENMP=off \
  -DKokkos_ENABLE_CUDA=on \
  -DKokkos_ENABLE_CUDA_LAMBDA=on \
  -DKokkos_ENABLE_DEBUG=on \
  -DKokkos_ENABLE_PROFILING=on \
  -DCMAKE_INSTALL_PREFIX=$PWD/install
make -j8 install

## omega with kokkos
cd $root
bdir=$root/build-omegah-kokkosOn
[ -d $bdir ] && rm -rf $bdir
mkdir -p $bdir 
cd $bdir
cmake ../$ohSrcDir \
  -DCMAKE_INSTALL_PREFIX=$bdir/install \
  -DBUILD_SHARED_LIBS=OFF \
  -DOmega_h_USE_Kokkos=ON \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_CUDA_ARCH=75 \
  -DOmega_h_USE_MPI=on  \
  -DBUILD_TESTING=on  \
  -DCMAKE_CXX_COMPILER=`which mpicxx` \
  -DKokkos_PREFIX=$kk/lib64/cmake
make -j8 install
ctest --output-on-failure -E warp_test_parallel # see https://github.com/SCOREC/pumi-pic/pull/65#issuecomment-824335130

## omega without kokkos
cd $root
bdir=$root/build-omegah-kokkosOff
[ -d $bdir ] && rm -rf $bdir
mkdir -p $bdir 
cd $bdir
cmake ../$ohSrcDir \
  -DCMAKE_INSTALL_PREFIX=$bdir/install \
  -DBUILD_SHARED_LIBS=ON \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_CUDA_ARCH=75 \
  -DOmega_h_USE_MPI=on \
  -DBUILD_TESTING=on
make -j8 install
ctest --output-on-failure -E warp_test_parallel # see https://github.com/SCOREC/pumi-pic/pull/65#issuecomment-824335130

## omega with simmetrix on and cuda off
cd $root
cd omega_h
bdir=$root/build-omegah-kokkosOff-cudaOff-simOn
[ -d $bdir ] && rm -rf $bdir
mkdir -p $bdir 
cd $bdir
cmake ../$ohSrcDir \
  -DCMAKE_INSTALL_PREFIX=$bdir/install \
  -DBUILD_SHARED_LIBS=ON \
  -DOmega_h_USE_CUDA=OFF \
  -DOmega_h_USE_MPI=on \
  -DBUILD_TESTING=on \
  -DOmega_h_USE_SimModSuite=on \
  -DSIM_MPI=mpich3.3.1
make -j8 install
ctest --output-on-failure

set +x
```

Make it executable:

```
chmod +x buildAllOmegah.sh
```

Run it for the `master` branch of the SCOREC repo.  I strongly suggest doing
this in `/space/<yourUserName>` on a given system to reduce the build time and
since the source and builds are not needed after the testing.

```
./buildAllOmegah.sh SCOREC/omega_h master
```
