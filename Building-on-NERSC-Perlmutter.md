The following was tested with master@eac504c0.

## environment setup

Using the default `cuda/11.3` module results in a hang during compilation of `Omega_h_adj.cpp`; `cuda/11.1.1` does not have this problem.  Note, there is a [regression in cuda 11.2 that prevents us from using it to build Omega_h](https://github.com/SCOREC/omega_h/issues/14).

```
module load cmake/3.20.5
module load PrgEnv-gnu
module load cpe-cuda
module swap cuda cuda/11.1.1
```

## build and test

```
cmake ../omega_h \
  -DCMAKE_INSTALL_PREFIX=$PWD/install \
  -DBUILD_SHARED_LIBS=off \
  -DOmega_h_USE_Kokkos=off \
  -DOmega_h_USE_CUDA=on \
  -DOmega_h_CUDA_ARCH=80 \
  -DOmega_h_USE_MPI=off \
  -DBUILD_TESTING=on \
  -DCMAKE_CXX_COMPILER=CC
```

```
make -j8
ctest
```