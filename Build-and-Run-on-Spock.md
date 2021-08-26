Spock Reference: https://docs.olcf.ornl.gov/systems/spock_quick_start_guide.html

CMake and RoCM: https://rocmdocs.amd.com/en/latest/Installation_Guide/Using-CMake-with-AMD-ROCm.html

## Download

```
git clone -b clang12_rocm410 git@github.com:SCOREC/omega_h.git
```

Create `envSpockRocm.sh` with the following contents:

```
module load craype-accel-amd-gfx908
module load PrgEnv-cray
module load rocm/4.1.0
module load cmake/3.20.2

## HIP and ROCm env
hipcc=`which hipcc`
rocm=${hipcc%%bin/hipcc}
export HIP_PATH=$rocm/hip
export CMAKE_PREFIX_PATH=$rocm:$CMAKE_PREFIX_PATH

## These must be set before running
export MPIR_CVAR_GPU_EAGER_DEVICE_MEM=0
export MPICH_GPU_SUPPORT_ENABLED=1
```

## Build for GPUs using hipcc


```
source envSpockRocm.sh
mkdir build-omega-rocm41
cd $_
hipcc=`which hipcc`
rocm=${hipcc%%bin/hipcc}
srcpath=/path/to/omegah/source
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
  -DBUILD_TESTING=ON

make -j8
```

Run tests
```
ctest
```

## resolved/understood issues


## Rocm 4.3.0 and Thrust compilation failure

See [below](https://github.com/SCOREC/omega_h/wiki/Build-and-Run-on-Spock#rocm-420-and-thrust-1100-regression) for a few more details.

Code `scan.cpp`:

```
#include <thrust/transform_scan.h>

template <typename T>
struct simple_identity : public thrust::unary_function<T,T> {
  __host__ __device__
  T operator()(T x) {   
    return x;
  }
};

int main() {
  int data_h[6] = {1, 0, 2, 2, 1, 3};
  int ldata_h[6] = {1, 0, 2, 2, 1, 3};
  int *data;
  hipMalloc(&data, sizeof(int)*6);
  hipMemcpyHtoD(data,data_h, sizeof(int)*6);
  int *ldata;
  hipMalloc(&ldata, sizeof(int)*6);
  hipMemcpyHtoD(ldata,ldata_h, sizeof(int)*6);
  simple_identity<int> unary_op; //compiles
  //thrust::identity<int> unary_op; //does not compile
  //thrust::negate<int> unary_op; //compiles
  thrust::plus<int> binary_op;
  thrust::transform_inclusive_scan(thrust::device, data, data + 6, ldata, unary_op, binary_op); // in-place scan
  hipMemcpyDtoH(ldata_h,ldata,sizeof(int)*6);
  int gold[6] = {1, 1, 3, 5, 6, 9};
  for(int i = 0; i < 6; i++) {
    printf("%d %d\n", ldata_h[i], gold[i]);
    assert(ldata_h[i]==gold[i]);
  }
}
```

Environment:

```
module load craype-accel-amd-gfx908
module load PrgEnv-cray
module load rocm/4.3.0

## HIP and ROCm env
hipcc=`which hipcc`
rocm=${hipcc%%bin/hipcc}
export HIP_PATH=$rocm/hip

## These must be set before running
export MPIR_CVAR_GPU_EAGER_DEVICE_MEM=0
export MPICH_GPU_SUPPORT_ENABLED=1
```

Compile

```
hipcc -O2 -std=c++11 -c scan.cpp -o scanOrig430.o
```

results in

```
In file included from scanOrig.cpp:1:
In file included from /opt/rocm-4.3.0/include/thrust/transform_scan.h:323:
In file included from /opt/rocm-4.3.0/include/thrust/detail/transform_scan.inl:22:
In file included from /opt/rocm-4.3.0/include/thrust/scan.h:1563:
In file included from /opt/rocm-4.3.0/include/thrust/detail/scan.inl:28:
In file included from /opt/rocm-4.3.0/include/thrust/system/detail/adl/scan.h:26:
/opt/rocm-4.3.0/include/thrust/system/detail/sequential/scan.h:72:21: error: cannot assign to variable 'sum' with const-qualified type 'ValueType' (aka 'const int')
      *result = sum = wrapped_binary_op(sum,*first);
                ~~~ ^
/opt/rocm-4.3.0/include/thrust/detail/scan.inl:63:10: note: in instantiation of function template specialization 'thrust::system::detail::sequential::inclusive_scan<thrust::detail::seq_t, thrust::hip_rocprim::transform_input_iterator_t<const int, int *, thrust::identity<int>>, double *, thrust::plus<int>>' requested here
  return inclusive_scan(thrust::detail::derived_cast(thrust::detail::strip_const(exec)), first, last, result, binary_op);
         ^
/opt/rocm-4.3.0/include/thrust/system/hip/detail/scan.h:214:24: note: in instantiation of function template specialization 'thrust::inclusive_scan<thrust::detail::seq_t, thrust::hip_rocprim::transform_input_iterator_t<const int, int *, thrust::identity<int>>, double *, thrust::plus<int>>' requested here
        return thrust::inclusive_scan( cvt_to_seq(derived_cast(policy)), input_it, input_it + num_items, result, scan_op );
                       ^
/opt/rocm-4.3.0/include/thrust/system/hip/detail/scan.h:190:10: note: in instantiation of member function 'thrust::hip_rocprim::inclusive_scan_n(execution_policy<thrust::hip_rocprim::par_t> &, thrust::hip_rocprim::transform_input_iterator_t<const int, int *, thrust::identity<int>>, long, double *, thrust::plus<int>)::workaround::seq' requested here
  struct workaround
         ^
/opt/rocm-4.3.0/include/thrust/system/hip/detail/transform_scan.h:70:25: note: in instantiation of function template specialization 'thrust::hip_rocprim::inclusive_scan_n<thrust::hip_rocprim::par_t, thrust::hip_rocprim::transform_input_iterator_t<const int, int *, thrust::identity<int>>, long, double *, thrust::plus<int>>' requested here
    return hip_rocprim::inclusive_scan_n(
                        ^
/opt/rocm-4.3.0/include/thrust/detail/transform_scan.inl:47:10: note: in instantiation of function template specialization 'thrust::hip_rocprim::transform_inclusive_scan<thrust::hip_rocprim::par_t, int *, double *, thrust::identity<int>, thrust::plus<int>>' requested here
  return transform_inclusive_scan(thrust::detail::derived_cast(thrust::detail::strip_const(exec)), first, last, result, unary_op, binary_op);
         ^
scanOrig.cpp:8:11: note: in instantiation of function template specialization 'thrust::transform_inclusive_scan<thrust::hip_rocprim::par_t, int *, double *, thrust::identity<int>, thrust::plus<int>>' requested here
  thrust::transform_inclusive_scan(thrust::device, data, data + 6, ldata, unary_op, binary_op); // in-place scan
          ^
/opt/rocm-4.3.0/include/thrust/system/detail/sequential/scan.h:67:15: note: variable 'sum' declared const here
    ValueType sum = *first;
    ~~~~~~~~~~^~~~~~~~~~~~
1 error generated when compiling for gfx908.
```




## Rocm 4.2.0 and Thrust 1.10.0 regression

This is the same bug as seen in Cuda 11.2: https://github.com/SCOREC/omega_h/issues/14

This regression has been fixed in Thrust 1.11.0.  See: 
> #1337: Fix compile-time regression in transform_inclusive_scan and transform_exclusive_scan.
in the release notes https://github.com/NVIDIA/thrust/releases/tag/1.11.0 .

Building with the `rocm/4.2.0` module loaded results in the following compile error:

```
/autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/cmake-3.20.2-72d3n4vvyfrzgxvj5gzq7lbjuogy6bul/bin/cmake -S/ccs/home/cwsmith/develop/omega_h -B/ccs/home/cwsmith/develop/build-spock-rocm420 --check-build-system CMakeFiles/Makefile.cmake 0
/autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/cmake-3.20.2-72d3n4vvyfrzgxvj5gzq7lbjuogy6bul/bin/cmake -E cmake_progress_start /ccs/home/cwsmith/develop/build-spock-rocm420/CMakeFiles /ccs/home/cwsmith/develop/build-spock-rocm420//CMakeFiles/progress.marks
make  -f CMakeFiles/Makefile2 all 
make[1]: Entering directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-rocm420'
make  -f src/CMakeFiles/omega_h.dir/build.make src/CMakeFiles/omega_h.dir/depend
make[2]: Entering directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-rocm420'
cd /ccs/home/cwsmith/develop/build-spock-rocm420 && /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/cmake-3.20.2-72d3n4vvyfrzgxvj5gzq7lbjuogy6bul/bin/cmake -E cmake_depends "Unix Makefiles" /ccs/home/cwsmith/develop/omega_h /ccs/home/cwsmith/develop/omega_h/src /ccs/home/cwsmith/develop/build-spock-rocm420 /ccs/home/cwsmith/develop/build-spock-rocm420/src /ccs/home/cwsmith/develop/build-spock-rocm420/src/CMakeFiles/omega_h.dir/DependInfo.cmake --color=
Dependencies file "src/CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o.d" is newer than depends file "/ccs/home/cwsmith/develop/build-spock-rocm420/src/CMakeFiles/omega_h.dir/compiler_depend.internal".
Consolidate compiler generated dependencies of target omega_h
make[2]: Leaving directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-rocm420'
make  -f src/CMakeFiles/omega_h.dir/build.make src/CMakeFiles/omega_h.dir/build
make[2]: Entering directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-rocm420'
[  1%] Building CXX object src/CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o
cd /ccs/home/cwsmith/develop/build-spock-rocm420/src && /sw/spock/spack-envs/views/rocm-4.2.0/bin/hipcc  -I/ccs/home/cwsmith/develop/omega_h/src -I/ccs/home/cwsmith/develop/build-spock-rocm420/src -I/ccs/home/cwsmith/develop/omega_h/tpl -O2 -std=c++11 -MD -MT src/CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o -MF CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o.d -o CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o -c /ccs/home/cwsmith/develop/omega_h/src/Omega_h_int_scan.cpp
HIP_PATH=/sw/spock/spack-envs/views/rocm-4.2.0//hip
HIP_PLATFORM=amd
HIP_COMPILER=clang
HIP_RUNTIME=rocclr
ROCM_PATH=/sw/spock/spack-envs/views/rocm-4.2.0
HIP_ROCCLR_HOME=/sw/spock/spack-envs/views/rocm-4.2.0//hip
HIP_CLANG_PATH=/sw/spock/spack-envs/views/rocm-4.2.0/llvm/bin
HIP_CLANG_INCLUDE_PATH=/autofs/nccs-svm1_sw/spock/spack-envs/views/rocm-4.2.0/llvm/lib/clang/12.0.0/include
HIP_INCLUDE_PATH=/sw/spock/spack-envs/views/rocm-4.2.0//hip/include
HIP_LIB_PATH=/sw/spock/spack-envs/views/rocm-4.2.0//hip/lib
DEVICE_LIB_PATH=/sw/spock/spack-envs/views/rocm-4.2.0/amdgcn/bitcode
hipcc-cmd: "/sw/spock/spack-envs/views/rocm-4.2.0/llvm/bin/clang"  -std=c++11 -isystem "/autofs/nccs-svm1_sw/spock/spack-envs/views/rocm-4.2.0/llvm/lib/clang/12.0.0/include/.." -isystem /sw/spock/spack-envs/views/rocm-4.2.0/include -isystem "/sw/spock/spack-envs/views/rocm-4.2.0//hip/include" --offload-arch=gfx908 -mllvm -amdgpu-early-inline-all=true -mllvm -amdgpu-function-calls=false -fhip-new-launch-api --rocm-path=/sw/spock/spack-envs/views/rocm-4.2.0  -I/ccs/home/cwsmith/develop/omega_h/src -I/ccs/home/cwsmith/develop/build-spock-rocm420/src -I/ccs/home/cwsmith/develop/omega_h/tpl -O2 -std=c++11 -MD -MT src/CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o -MF CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o.d -o CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o -c -x hip /ccs/home/cwsmith/develop/omega_h/src/Omega_h_int_scan.cpp
In file included from /ccs/home/cwsmith/develop/omega_h/src/Omega_h_int_scan.cpp:6:
In file included from /ccs/home/cwsmith/develop/omega_h/src/Omega_h_scan.hpp:17:
In file included from /ccs/home/cwsmith/develop/omega_h/src/Omega_h_reduce.hpp:16:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/transform_reduce.h:197:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/detail/transform_reduce.inl:25:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/detail/generic/transform_reduce.h:52:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/detail/generic/transform_reduce.inl:19:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/reduce.h:784:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/detail/reduce.inl:26:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/detail/generic/reduce_by_key.h:88:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/detail/generic/reduce_by_key.inl:35:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/scan.h:1563:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/detail/scan.inl:29:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/detail/adl/scan_by_key.h:44:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/hip/detail/scan_by_key.h:36:
In file included from /sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/hip/execution_policy.h:62:
/sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/hip/detail/transform_scan.h:67:87: error: type alias redefinition with different types ('typename thrust::detail::eval_if<thrust::detail::has_result_type<identity<int>>::value, thrust::detail::result_type<identity<int>>, thrust::detail::eval_if<thrust::detail::is_output_iterator<int *>::value, iterator_value<int *>, iterator_value<int *>>>::type' (aka 'int') vs 'typename std::result_of<identity<int> (input_type)>::type' (aka 'const int &'))
                                                     iterator_value<OutputIt>>>::type result_type;
                                                                                      ^   
/sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/detail/transform_scan.inl:47:10: note: in instantiation of function template specialization 'thrust::hip_rocprim::transform_inclusive_scan<thrust::hip_rocprim::par_t, int *, int *, thrust::identity<int>, thrust::maximum<int>>' requested here
  return transform_inclusive_scan(thrust::detail::derived_cast(thrust::detail::strip_const(exec)), first, last, result, unary_op, binary_op);
         ^   
/ccs/home/cwsmith/develop/omega_h/src/Omega_h_scan.hpp:79:18: note: in instantiation of function template specialization 'thrust::transform_inclusive_scan<thrust::hip_rocprim::par_t, int *, int *, thrust::identity<int>, thrust::maximum<int>>' requested here
  return thrust::transform_inclusive_scan(thrust::device, first, last, result,
                 ^   
/ccs/home/cwsmith/develop/omega_h/src/Omega_h_int_scan.cpp:32:3: note: in instantiation of function template specialization 'Omega_h::transform_inclusive_scan<int *, int *, Omega_h::maximum<int>, Omega_h::identity<int>>' requested here
  transform_inclusive_scan(first, last, result, op, std::move(transform));
  ^
/sw/spock/spack-envs/views/rocm-4.2.0/include/thrust/system/hip/detail/transform_scan.h:58:9: note: previous definition is here
  using result_type = typename std::result_of<TransformOp(input_type)>::type;
        ^   
1 error generated when compiling for gfx908.
make[2]: *** [src/CMakeFiles/omega_h.dir/build.make:804: src/CMakeFiles/omega_h.dir/Omega_h_int_scan.cpp.o] Error 1
make[2]: Leaving directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-rocm420'
make[1]: *** [CMakeFiles/Makefile2:1494: src/CMakeFiles/omega_h.dir/all] Error 2
make[1]: Leaving directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-rocm420'
make: *** [Makefile:146: all] Error 2
~                                                      
```



The following code reproduces the error:

```
#include <thrust/transform_scan.h>
int main() {
  int data[6] = {1, 0, 2, 2, 1, 3}; 
  double ldata[6] = {1, 0, 2, 2, 1, 3}; 
  thrust::identity<int> unary_op; //does not compile
  //thrust::negate<int> unary_op; //compiles
  thrust::plus<int> binary_op;
  thrust::transform_inclusive_scan(thrust::device, data, data + 6, ldata, unary_op, binary_op); // in-place scan
  // data is now {-1, -1, -3, -5, -6, -9}}
}
```

setup the environment as described above, using the rocm 4.2.0 module, then compile with:


```
hipcc -O2 -std=c++11 -c scan.cpp -o scan.o
```

The Rocm 4.2.0 release notes reference the drop of support for heterogeneous types here:

https://github.com/RadeonOpenCompute/ROCm#issue-with-inputoutput-types-for-scan-algorithms-in-rocthrust

Fixed one of the thrust errors here:

https://github.com/SCOREC/omega_h/commit/c31488bc24524a2328f803a0062159c2b1d060e5

## unresolved issues

### Compiler Failure

The following commit:

https://github.com/SCOREC/omega_h/commit/602e8a9ee528775a54353bc713b87141cbc91a13

resolved the compiler error below, but there are test failures. One test calling that function passes (run_unit_mesh) and two others fail (warp_test_serial,run_aniso_test).  There are no other test failures. 

The test failures are the result of this assertion failing:

https://github.com/SCOREC/omega_h/blob/602e8a9ee528775a54353bc713b87141cbc91a13/src/Omega_h_swap3d_loop.hpp#L77

Adding a few debug prints indicates that `j==loop.size` for the failed assertions.

ID10T error... here is the fix: https://github.com/SCOREC/omega_h/commit/12b559e96250f3021fe054d67038b70da2eb07ff

which results in the compiler error appearing again.


With `HIPCC_VERBOSE=3`

```
[ 61%] Building CXX object src/CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o
cd /ccs/home/cwsmith/develop/build-spock-hip/src && /sw/spock/spack-envs/views/rocm-4.1.0/bin/hipcc -D__HIP_PLATFORM_HCC__=1 -D__HIP_ROCclr__=1 -I/ccs/home/cwsmith/develop/omega_h/src -I/ccs/home/cwsmith/develop/build-spock-hip/src -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/rocthrust/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/rocprim/include -O2 -xhip --offload-arch=gfx908 -std=c++11 -MD -MT src/CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -MF CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o.d -o CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -c /ccs/home/cwsmith/develop/omega_h/src/unit_mesh.cpp
HIP_PATH=/sw/spock/spack-envs/views/rocm-4.1.0//hip
HIP_PLATFORM=amd
HIP_COMPILER=clang
HIP_RUNTIME=rocclr
ROCM_PATH=/sw/spock/spack-envs/views/rocm-4.1.0
HIP_ROCCLR_HOME=/sw/spock/spack-envs/views/rocm-4.1.0//hip
HIP_CLANG_PATH=/sw/spock/spack-envs/views/rocm-4.1.0/llvm/bin
HIP_CLANG_INCLUDE_PATH=/autofs/nccs-svm1_sw/spock/spack-envs/views/rocm-4.1.0/llvm/lib/clang/12.0.0/include
HIP_INCLUDE_PATH=/sw/spock/spack-envs/views/rocm-4.1.0//hip/include
HIP_LIB_PATH=/sw/spock/spack-envs/views/rocm-4.1.0//hip/lib
DEVICE_LIB_PATH=/sw/spock/spack-envs/views/rocm-4.1.0/amdgcn/bitcode
hipcc-cmd: /sw/spock/spack-envs/views/rocm-4.1.0/llvm/bin/clang++ -D__HIP_ROCclr__ -std=c++11 -isystem /autofs/nccs-svm1_sw/spock/spack-envs/views/rocm-4.1.0/llvm/lib/clang/12.0.0/include/.. -isystem /sw/spock/spack-envs/views/rocm-4.1.0/include -D__HIP_ROCclr__ -isystem /sw/spock/spack-envs/views/rocm-4.1.0//hip/include --offload-arch=gfx908 -mllvm -amdgpu-early-inline-all=true -mllvm -amdgpu-function-calls=false -fhip-new-launch-api --rocm-path=/sw/spock/spack-envs/views/rocm-4.1.0  -D__HIP_PLATFORM_HCC__=1 -D__HIP_ROCclr__=1 -I/ccs/home/cwsmith/develop/omega_h/src -I/ccs/home/cwsmith/develop/build-spock-hip/src -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/rocthrust/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/rocprim/include -O2 -xhip -std=c++11 -MD -MT src/CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -MF CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o.d -o CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -c -x hip /ccs/home/cwsmith/develop/omega_h/src/unit_mesh.cpp
Instruction does not dominate all uses!
  %324 = extractvalue { i1, i64 } %322, 1
  call void @llvm.amdgcn.end.cf.i64(i64 %324)
Instruction does not dominate all uses!
  %309 = extractvalue { i1, i64 } %307, 1
  call void @llvm.amdgcn.end.cf.i64(i64 %309)
in function _ZN6thrust11hip_rocprim14__parallel_for6kernelILj256ELj1ENS0_10for_each_fIN7Omega_h11IntIteratorENS_6detail16wrapped_functionIZ16test_swap3d_loopPNS4_7LibraryEEUliE_vEEEEiEEvT1_T2_
fatal error: error in backend: Broken function found, compilation aborted!
clang-12: error: clang frontend command failed with exit code 70 (use -v to see invocation)
clang version 12.0.0
Target: x86_64-unknown-linux-gnu
Thread model: posix
InstalledDir: /sw/spock/spack-envs/views/rocm-4.1.0/llvm/bin
clang-12: note: diagnostic msg: Error generating preprocessed source(s).
make[2]: *** [src/CMakeFiles/unit_mesh.dir/build.make:76: src/CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o] Error 70
make[2]: Leaving directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-hip'
make[1]: *** [CMakeFiles/Makefile2:1072: src/CMakeFiles/unit_mesh.dir/all] Error 2
make[1]: Leaving directory '/autofs/nccs-svm1_home1/cwsmith/develop/build-spock-hip'
make: *** [Makefile:146: all] Error 2
```

The problematic function

```
echo _ZN6thrust11hip_rocprim14__parallel_for6kernelILj256ELj1ENS0_10for_each_fIN7Omega_h11IntIteratorENS_6detail16wrapped_functionIZ16test_swap3d_loopPNS4_7LibraryEEUliE_vEEEEiEEvT1_T2_ | c++filt
void thrust::hip_rocprim::__parallel_for::kernel<(unsigned int)256, (unsigned int)1, thrust::hip_rocprim::for_each_f<Omega_h::IntIterator, thrust::detail::wrapped_function<test_swap3d_loop(Omega_h::Library *)::[lambda(int) (instance 1)], void>>, int>(T3, T4)
```


return of the error:

```
+ cd /ccs/home/cwsmith/develop/build-spock-hip2/src
+ /sw/spock/spack-envs/views/rocm-4.1.0/bin/hipcc -D__HIP_PLATFORM_HCC__=1 -D__HIP_ROCclr__=1 -I/ccs/home/cwsmith/develop/omega_h/src -I/ccs/home/cwsmith/develop/build-spock-hip2/src -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/rocthrust/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/rocprim/include -O2 --amdgpu-target=gfx908 -xhip --offload-arch=gfx908 -std=c++11 -MD -MT src/CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -MF CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o.d -o CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -c /ccs/home/cwsmith/develop/omega_h/src/unit_mesh.cpp
HIP_PATH=/sw/spock/spack-envs/views/rocm-4.1.0//hip
HIP_PLATFORM=amd
HIP_COMPILER=clang
HIP_RUNTIME=rocclr
ROCM_PATH=/sw/spock/spack-envs/views/rocm-4.1.0
HIP_ROCCLR_HOME=/sw/spock/spack-envs/views/rocm-4.1.0//hip
HIP_CLANG_PATH=/sw/spock/spack-envs/views/rocm-4.1.0/llvm/bin
HIP_CLANG_INCLUDE_PATH=/autofs/nccs-svm1_sw/spock/spack-envs/views/rocm-4.1.0/llvm/lib/clang/12.0.0/include
HIP_INCLUDE_PATH=/sw/spock/spack-envs/views/rocm-4.1.0//hip/include
HIP_LIB_PATH=/sw/spock/spack-envs/views/rocm-4.1.0//hip/lib
DEVICE_LIB_PATH=/sw/spock/spack-envs/views/rocm-4.1.0/amdgcn/bitcode
hipcc-cmd: /sw/spock/spack-envs/views/rocm-4.1.0/llvm/bin/clang++ -D__HIP_ROCclr__ -std=c++11 -isystem /autofs/nccs-svm1_sw/spock/spack-envs/views/rocm-4.1.0/llvm/lib/clang/12.0.0/include/.. -isystem /sw/spock/spack-envs/views/rocm-4.1.0/include -D__HIP_ROCclr__ -isystem /sw/spock/spack-envs/views/rocm-4.1.0//hip/include --offload-arch=gfx908 --offload-arch=gfx908 -mllvm -amdgpu-early-inline-all=true -mllvm -amdgpu-function-calls=false -fhip-new-launch-api --rocm-path=/sw/spock/spack-envs/views/rocm-4.1.0  -D__HIP_PLATFORM_HCC__=1 -D__HIP_ROCclr__=1 -I/ccs/home/cwsmith/develop/omega_h/src -I/ccs/home/cwsmith/develop/build-spock-hip2/src -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/rocthrust/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocthrust-4.1.0-k5lfiomzt7fsp2fo3sknnubnauh7it3y/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/include -isystem /autofs/nccs-svm1_sw/spock/spack-envs/base/opt/linux-sles15-x86_64/gcc-7.5.0/rocprim-4.1.0-b3tfxw3s64xx36xezys5ptc46o2zmtkp/rocprim/include -O2 -xhip -std=c++11 -MD -MT src/CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -MF CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o.d -o CMakeFiles/unit_mesh.dir/unit_mesh.cpp.o -c -x hip /ccs/home/cwsmith/develop/omega_h/src/unit_mesh.cpp
Instruction does not dominate all uses!
  %337 = extractvalue { i1, i64 } %335, 1
  call void @llvm.amdgcn.end.cf.i64(i64 %337)
Instruction does not dominate all uses!
  %328 = extractvalue { i1, i64 } %326, 1
  call void @llvm.amdgcn.end.cf.i64(i64 %328)
in function _ZN6thrust11hip_rocprim14__parallel_for6kernelILj256ELj1ENS0_10for_each_fIN7Omega_h11IntIteratorENS_6detail16wrapped_functionIZ16test_swap3d_loopPNS4_7LibraryEEUliE_vEEEEiEEvT1_T2_
fatal error: error in backend: Broken function found, compilation aborted!
clang-12: error: clang frontend command failed with exit code 70 (use -v to see invocation)
clang version 12.0.0
Target: x86_64-unknown-linux-gnu
Thread model: posix
InstalledDir: /sw/spock/spack-envs/views/rocm-4.1.0/llvm/bin
clang-12: note: diagnostic msg: Error generating preprocessed source(s).
$ echo _ZN6thrust11hip_rocprim14__parallel_for6kernelILj256ELj1ENS0_10for_each_fIN7Omega_h11IntIteratorENS_6detail16wrapped_functionIZ16test_swap3d_loopPNS4_7LibraryEEUliE_vEEEEiEEvT1_T2_ | c++filt 
void thrust::hip_rocprim::__parallel_for::kernel<(unsigned int)256, (unsigned int)1, thrust::hip_rocprim::for_each_f<Omega_h::IntIterator, thrust::detail::wrapped_function<test_swap3d_loop(Omega_h::Library *)::[lambda(int) (instance 1)], void>>, int>(T3, T4)
```
