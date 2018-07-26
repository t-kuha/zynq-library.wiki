#### Environment
- ComputeLibrary: v 18.05
  - https://github.com/ARM-software/ComputeLibrary
  - https://arm-software.github.io/ComputeLibrary/v18.05/


#### Build boost
- 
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

#### ARM ComputeLibrary

```bash

$ scons -j`nproc` extra_cxx_flags="-fPIC" benchmark_tests=1 validation_tests=1 neon=1 opencl=0
```

#### ARM NN SDK
```bash

```


#### Integration to Caffe


***
#### Reference
- [Configuring the Arm NN SDK build environment for Caffe](https://developer.arm.com/technologies/machine-learning-on-arm/developer-material/how-to-guides/configuring-the-arm-nn-sdk-build-environment-for-caffe)