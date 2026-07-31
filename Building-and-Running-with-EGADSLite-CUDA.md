## environment

For SCOREC RHEL7 systems

```
module load gcc mpich cmake cuda/10.2
```

## build libmeshb

```
git clone git@github.com:LoicMarechal/libMeshb.git
cmake -S ./libMeshb -B buildLibMeshb -DCMAKE_C_COMPILER=gcc -DCMAKE_Fortran_COMPILER=gfortran -DCMAKE_INSTALL_PREFIX=$PWD/buildLibMeshb/install
cmake --build buildLibMeshb --target install -j8
```

## build egadslite-cuda

```
git clone git@github.com:SCOREC/egadsliteCuda.git 
cmake -S ./egadsliteCuda -B buildEGLcuda -DCMAKE_CUDA_ARCHITECTURES=75 -DCMAKE_INSTALL_PREFIX=$PWD/buildEGLcuda/install
cmake --build buildEGLcuda --target install -j8
```

## build omega_h

```
git clone -b cws/coneConeEGLcuda git@github.com:SCOREC/omega_h.git
cmake -S omega_h -B buildOmegah \
-DCMAKE_INSTALL_PREFIX=$PWD/buildOmegah/install \
-DCMAKE_PREFIX_PATH="$PWD/buildLibMeshb/install;$PWD/buildEGLcuda/install" \
-DBUILD_SHARED_LIBS=off \
-DOmega_h_USE_MPI=off \
-DOmega_h_USE_CUDA=on \
-DCMAKE_CUDA_HOST_COMPILER=g++ \
-DCMAKE_CUDA_ARCHITECTURES=75 \
-DOmega_h_USE_libMeshb=on \
-DBUILD_TESTING=ON \
-DOmega_h_USE_EGADSlite=on
cmake --build buildOmegah -j8
```

## run cone-cone case

```
git clone git@github.com:UGAWG/adapt-benchmarks.git
cd adapt-benchmarks/cone-cone
../../buildOmegah/src/egads_lite_adapt_test --model cone-cone.lite cone-cone.meshb out.meshb
```

Using a egads lite file here, make sure to save as .lite file after downloading:

https://github.com/user-attachments/assets/fdc7dd38-0e05-49c8-8cd9-527648e01330

### output 

update coming soon...