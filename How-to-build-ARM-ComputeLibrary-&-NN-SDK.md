#### Environment
- ComputeLibrary: v 18.05
  - https://github.com/ARM-software/ComputeLibrary
  - https://arm-software.github.io/ComputeLibrary/v18.05/


#### Build boost

```bash
$ ./bootstrap.sh

# Replace the line in project-config.jam:
#     using gcc ; 
# with
#     using gcc : arm : arm-linux-gnueabihf-g++ ;
$ nano project-config.jam 

$ ./bjam install toolset=gcc-arm \
> --prefix=<lib output dir> \
> -j`nproc` link=static cxxflags=-fPIC \
> --with-filesystem --with-test --with-log --with-program_options \
> install
```

***
#### Build ARM ComputeLibrary

```bash
$ scons -j`nproc` \
> extra_cxx_flags="-fPIC" \
> benchmark_tests=1 validation_tests=1 \
> neon=1 opencl=0
```


#### Run AlexNet example
- Reference: https://community.arm.com/processors/b/blog/posts/running-alexnet-on-raspberry-pi-with-compute-library

```
```


#### Build ARM NN SDK

- Edit cmake/GlobalConfig.cmake like below if necessary

```text
# find_package(Boost 1.59 REQUIRED COMPONENTS unit_test_framework system filesystem log program_options)
find_package(Boost 1.59 REQUIRED COMPONENTS unit_test_framework system filesystem log thread program_options)
```

- Start build
```bash
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=~/toolchain.make \
-DCMAKE_INSTALL_PREFIX=`pwd`/_install \
-DARMCOMPUTE_ROOT=~/arm/ComputeLibrary-18.05/ \
-DARMCOMPUTE_BUILD_DIR=~/arm/ComputeLibrary-18.05/build \
-DBOOST_ROOT=~/arm/_boost \
-DCAFFE_GENERATED_SOURCES=~/work/caffe-1.0/.build_release/src \
-DBUILD_CAFFE_PARSER=1 \
-DARMCOMPUTENEON=1 -DARMCOMPUTECL=0 \
-DPROTOBUF_ROOT=~/git_repo/zynq-library/dl-framework/caffe-dependency/
```


#### Run UnitTest
```bash
$ LD_LIBRARY_PATH=. ./UnitTests
Running 398 test cases...

*** No errors detected
```


***
#### Reference
- [Configuring the Arm NN SDK build environment for Caffe](https://developer.arm.com/technologies/machine-learning-on-arm/developer-material/how-to-guides/configuring-the-arm-nn-sdk-build-environment-for-caffe)