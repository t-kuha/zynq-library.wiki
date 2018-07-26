#### Environment
- ComputeLibrary: v 18.05
  - https://github.com/ARM-software/ComputeLibrary
  - https://arm-software.github.io/ComputeLibrary/v18.05/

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