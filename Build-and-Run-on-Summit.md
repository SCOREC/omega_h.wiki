## Profiling

### Install libmeshb 

To run the fun3d delta case Omega_h needs to rebuilt with `libmeshb` support.

`libmeshb` is here:

https://github.com/LoicMarechal/libMeshb

Installation requires Cmake and a C (and Fortran) compiler.  

### Download the input data

Clone the repo with the fun3d delta case.  The repo is 527MB.

```
module load git-lsf
git lsf install
git clone git@github.com:UGAWG/parallel-adapt-results.git
```

### Build Omega_h

```
git clone git@github.com:SCOREC/omega_h.git
cd omega_h
git checkout run_ugawg_delta_cuda
```

Create `envSummitGcc7Cuda10.sh` with the following contents:

```
module swap xl gcc/7.4.0
module load cmake
module load cuda/10.1.243
libmeshb=/gpfs/alpine/phy122/scratch/cwsmith/build-libmeshb-gcc7-summit/install
export CMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH:$libmeshb
```

Build

```
source envSummitGcc7Cuda10.sh
mkdir build-omegah-gcc7cuda10-summit
cd $_

cmake /path/to/omegah/source \
-DCMAKE_INSTALL_PREFIX=$PWD/install \
-DOmega_h_USE_MPI=on \
-DOmega_h_USE_CUDA=on \
-DOmega_h_USE_libMeshb=on \
-DCMAKE_CUDA_COMPILER=nvcc \
-DCMAKE_CUDA_HOST_COMPILER=g++ \
-DCMAKE_CUDA_ARCHITECTURES=70 \
-DBUILD_TESTING=ON

make -j ugawg_hsc
```

### Run

Create a file named `runDeltaProf.sh` with the following contents; edit the paths for `bin` and `delta`.

```
#!/bin/bash -x
#BSUB -P <projectId>
#BSUB -W 0:30
#BSUB -nnodes 1
#BSUB -alloc_flags "smt1"
#BSUB -J delta
#BSUB -o delta.%J
#BSUB -e delta.%J

source /path/to/envSummitGcc7Cuda10.sh
module load nsight-systems
bin=/path/to/build-omegah-gcc7cuda10-summit/src
dir=/path/to/parallel-adapt-results/delta-wing/fun3d-fv-lp2
mesh=$dir/delta50k.meshb
mach=$dir/delta50k-mach.solb 
run="jsrun -n 1 -a 1 -c 1 -g 1 nsys profile --stats=true" 
$run -o delta50k_cuda10 $bin/ugawg_hsc $mesh $mach $dir/delta50k-metric.solb 50k &> 50k.log
#uncomment the following to run a larger case
#$run -o delta500k_cuda10 $bin/ugawg_hsc $mesh $mach $dir/scaled-metric/delta500k-metric.solb 500k &> 500k.log
```

Make it executable:

```
chmod +x runDeltaProf.sh
```

Submit the job:

```
bsub ./runDeltaProf.sh
```

This should produce `50k.qdrep` which can be viewed in the NVIDIA Nsight Systems tool:

https://developer.nvidia.com/nsight-systems




## resolved issues

https://github.com/RadeonOpenCompute/ROCm/issues/1212 was resolved with rocm 3.9