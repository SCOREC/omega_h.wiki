## Setup

Create a top level directory and run all of the following commands from it (unless otherwise noted).

## Environment

Create a file named `envFrontier.sh` with the following contents:

```
module load PrgEnv-gnu
module load amd-mixed
export CRAYPE_LINK_TYPE=dynamic #kokkos configure warns about this
```

Source the file each time you start a new session:

```
source envFrontier.sh
```

## Build Kokkos

Create a file named `installKokkos.sh` with the following contents:

```
git clone -b 4.0.01 git@github.com:Kokkos/kokkos.git

bdir=$PWD/buildKokkosVega90a
 
cmake -S kokkos -B $bdir \
 -DCMAKE_BUILD_TYPE=RelWithDebInfo\
 -DCMAKE_CXX_COMPILER=hipcc\
 -DCMAKE_CXX_EXTENSIONS=OFF\
 -DKokkos_ENABLE_TESTS=OFF\
 -DKokkos_ENABLE_EXAMPLES=OFF\
 -DKokkos_ENABLE_SERIAL=ON\
 -DKokkos_ENABLE_OPENMP=OFF\
 -DKokkos_ENABLE_HIP=ON\
 -DKokkos_ARCH_VEGA90A=ON\
 -DKokkos_ENABLE_DEBUG=OFF\
 -DCMAKE_INSTALL_PREFIX=$bdir/install

cmake --build $bdir -j8 --target install
```

Make it executable:

```
chmod +x installKokkos.sh
```

Run it:

```
./installKokkos.sh
```

## Build Omega_h

The following was tested with reducedThrust@75d6fa36.

Create a file named `doConfigOmegah.sh` with the following contents:

```
git clone -b reducedThrust git@github.com:SCOREC/omega_h.git

bdir=$PWD/buildOmegahVega90a
 
cmake -S omega_h -B $bdir \
-DCMAKE_INSTALL_PREFIX=$bdir/install \
-DCMAKE_BUILD_TYPE=Debug \
-DBUILD_SHARED_LIBS=OFF \
-DOmega_h_USE_CUDA=OFF \
-DOmega_h_USE_MPI=OFF \
-DOmega_h_USE_OpenMP=OFF \
-DCMAKE_CXX_COMPILER=hipcc \
-DOmega_h_USE_Kokkos=ON \
-DKokkos_PREFIX=$PWD/buildKokkosVega90a/install \
-DBUILD_TESTING=ON
```

Make it executable:

```
chmod +x doConfigOmegah.sh
```

Run it:

```
./doConfigOmegah.sh
```

Build:

```
cmake --build buildOmegahVega90a -j8
```

## Test

```
cd buildOmegahVega90a
srun -A CSC262 -t 00:02:00 -q debug -N 1 -n 1 -c1 --gpus-per-task=1 ctest #this will block until the allocation is available
```

All tests should pass.