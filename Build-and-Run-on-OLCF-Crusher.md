## Download

```
git clone -b clang13_rocm452 git@github.com:SCOREC/omega_h.git
```

Create `envCrusherRocm452.sh` with the following contents:

```
module load PrgEnv-cray
module load cmake/3.21.3
module load craype-accel-amd-gfx90a
module load rocm/4.5.2

## HIP and ROCm env
hipcc=`which hipcc`
rocm=${hipcc%%bin/hipcc}
export HIP_PATH=$rocm/hip
export CMAKE_PREFIX_PATH=$rocm:$CMAKE_PREFIX_PATH
```

## Build for MI250x GPUs using hipcc

```
srcpath=/path/to/omegah/source
source envCrusherRocm452.sh
mkdir build-omega-rocm452
cd !$
hipcc=`which hipcc`
rocm=${hipcc%%bin/hipcc}
cmake $srcpath \
  -DCMAKE_INSTALL_PREFIX=$PWD/install \
  -DBUILD_SHARED_LIBS=OFF \
  -DOmega_h_USE_HIP=ON \
  -DOmega_h_USE_Kokkos=OFF \
  -DCMAKE_CXX_FLAGS="-O2" \
  -DHIP_PATH=${rocm}/hip \
  -DOmega_h_USE_MPI=OFF \
  -DCMAKE_CXX_COMPILER=hipcc \
  -DOmega_h_CXX_WARNINGS=OFF \
  -DBUILD_TESTING=ON \
  -DOmega_h_USE_libMeshb=ON

make -j4
```

Run tests

```
salloc -N 1 -t 10  -A <ProjectId>
# wait for node to be allocated
source envCrusherRocm452.sh
cd /path/to/build-omega-rocm452
ctest  # all tests should pass
```


## Profiling

To run the fun3d delta case omega_h needs to rebuilt with `libmeshb` support.

`libmeshb` is here:

https://github.com/LoicMarechal/libMeshb

Installation requires CMake and a C (and Fortran) compiler.  

HERE

### Libmeshb install

```
...
```

After installing `libmeshb`:

- append the path to the `libmeshb` install directory to your `CMAKE_PREFIX_PATH`,
- checkout the `run_ugawg_delta` branch, and 
- rebuild Omega_h with `-DOmega_h_USE_libMeshb=on` passed to `cmake`.

Clone the repo with the fun3d delta case.  The repo is 527MB.

```
module load git-lfs
git lfs install
git clone git@github.com:UGAWG/parallel-adapt-results.git
```

### Using rocProf

Create a file named `rocProf.txt` with the following contents:

```
pmc : Wavefronts VALUInsts SALUInsts SFetchInsts
# Perf counters group 2
pmc : TCC_HIT[0], TCC_MISS[0]
# Filter by dispatches range, GPU index and kernel names
# supported range formats: "3:9", "3:", "3"
gpu : 0
```

Create a file named `runDeltaProf.sh` with the following contents; edit the paths for `bin` and `delta`.

```
#!/bin/bash -ex
bin=/path/to/omegah/build/directory
delta=/path/to/parallel-adapt/delta-wing/fun3d-fv-lp2
mesh=$delta/delta50k.meshb
mach=$delta/delta50k-mach.solb 
prof="rocprof --hip-trace -i rocProf.txt"
$prof $bin/ugawg_hsc $mesh $mach $delta/delta50k-metric.solb 50k &> 50k.log
#uncomment the following line to run a larger case
#$prof $bin/ugawg_hsc $mesh $mach $delta/scaled-metric/delta500k-metric.solb 500k &> 500k.log
```

Make it executable:

```
chmod +x runDeltaProf.sh
```

Allocate an mi60 node and run:

```
salloc -N 1 -p mi60 -t 30
cd /path/to/run/dir
./runDeltaProf.sh
```

This should produce `rocProf.json` which can be viewed in a Chome based browser following the instructions here:

https://aras-p.info/blog/2017/01/23/Chrome-Tracing-as-Profiler-Frontend/

### Using --osh-time

Create a file named `runDeltaOshTime.sh` with the following contents; edit the paths for `bin` and `delta`.

```
#!/bin/bash
bin=/path/to/omegah/build/directory
delta=/path/to/parallel-adapt/delta-wing/fun3d-fv-lp2
mesh=$delta/delta50k.meshb
mach=$delta/delta50k-mach.solb 
for case in 50k 500k; do
  metric=$delta/scaled-metric/delta${case}-metric.solb
  [ "$case" == "50k" ] && metric=$delta/delta${case}-metric.solb
  for opt in time pool timePool; do
    arg=""
    [ "$opt" == "time" ] && arg="--osh-time" && export HIP_LAUNCH_BLOCKING=1
    [ "$opt" == "pool" ] && arg="--osh-pool" && unset HIP_LAUNCH_BLOCKING
    [ "$opt" == "timePool" ] && arg="--osh-time --osh-pool" && export HIP_LAUNCH_BLOCKING=1 
    echo $case $arg
    $bin/ugawg_hsc $arg $mesh $mach $metric $case &> ${case}-${opt}.log
  done
done
```

Make it executable:

```
chmod +x runDeltaOshTime.sh
```

Allocate an mi60 node and run:

```
salloc -N 1 -p mi60 -t 30
cd /path/to/run/dir
./runDeltaOshTime.sh
```

Appended to the end of the runs using `--osh-time` will be a top-down and bottom-up tree of functions sorted by time in descending order.

The `--osh-pool` argument enables use of an internal memory pool instead of device runtime allocation calls.

## resolved issues

https://github.com/RadeonOpenCompute/ROCm/issues/1212 was resolved with rocm 3.9