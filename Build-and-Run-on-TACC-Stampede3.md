## Intel PVC GPUs 

The following script will build Kokkos and Omega_h on a Stampede3 compute node.
```
#!/bin/bash
 
git clone -b develop https://github.com/Kokkos/kokkos.git
 
module use /soft/modulefiles
module load spack-pe-gcc cmake \
oneapi/eng-compiler/2023.12.15.002 \

#use explicit scaling
export EnableImplicitScaling=0
export ZE_AFFINITY_MASK=0.0
 
bdir=$PWD/buildKokkosSycl
 
cmake -S kokkos -B $bdir \
 -DCMAKE_BUILD_TYPE=Release\
 -DCMAKE_CXX_COMPILER=icpx\
 -DCMAKE_CXX_EXTENSIONS=OFF\
 -DCMAKE_CXX_STANDARD=17\
 -DKokkos_ENABLE_TESTS=OFF\
 -DKokkos_ENABLE_SERIAL=ON\
 -DKokkos_ENABLE_OPENMP=OFF\
 -DKokkos_ENABLE_SYCL=ON\
 -DKokkos_ARCH_INTEL_GEN=ON\
 -DBUILD_SHARED_LIBS=OFF\
 -DKokkos_ENABLE_DEBUG=OFF\
 -DKokkos_ENABLE_EXAMPLES=OFF\
 -DCMAKE_CXX_FLAGS="-Wno-deprecated-declarations -Wno-tautological-constant-compare"\
 -DCMAKE_EXE_LINKER_FLAGS="-fsycl-max-parallel-link-jobs=48" \
 -DCMAKE_VERBOSE_MAKEFILE=OFF\
 -DCMAKE_INSTALL_PREFIX=$bdir/install
 
cmake --build $bdir --target install -j32

git clone https://github.com/SCOREC/omega_h.git

bdir=$PWD/buildOmegah

cmake -S omega_h -B $bdir \
-DCMAKE_INSTALL_PREFIX=$bdir/install \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_CXX_COMPILER=icpx \
-DCMAKE_EXE_LINKER_FLAGS="-fsycl-max-parallel-link-jobs=48" \
-DBUILD_SHARED_LIBS=OFF \
-DOmega_h_USE_CUDA=OFF \
-DOmega_h_USE_OpenMP=OFF \
-DOmega_h_USE_MPI=ON \
-DOmega_h_USE_Kokkos=ON \
-DKokkos_PREFIX=$PWD/buildKokkosSycl/install \
-DBUILD_TESTING=ON

cmake --build $bdir -j32 --target ugawg_hsc_oshmeshload
```

## Delta Wing Benchmark
Download the Omega_h delta wing meshes: https://zenodo.org/records/10672130

Use the following job script to run the Delta Wing Benchmark, taking care to replace the `binary` and `mesh` variables with the path to the appropriate binary.
```
unset ZE_AFFINITY_MASK
unset EnableImplicitScaling
binary=/path/to/OmegaHBuild/src/ugawg_hsc_oshmeshload
mesh=/path/to/deltaWing_500kMetric.osh
srun -n 1 -c 1 ./${binary} --osh-pool $mesh
```