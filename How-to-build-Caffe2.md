
#### Get source code

```bash
# Get source code
$ git clone --recursive https://github.com/pytorch/pytorch.git
$ cd pytorch
$ git checkout v0.4.0
$ git submodule update
```

#### Build protoc for host
```bash
$ scripts/build_host_protoc.sh
```

### Build caffe2
```bash
# Create output directory
# This directory does not have to be in root of PyTorch source
$ mkdir _caffe2
$ cd _caffe2

# -DCAFFE2_CUSTOM_PROTOC_EXECUTABLE is the crucial part
$ cmake <Root of PyTorch source> \
-G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=<Path to toolchain.make> -DCMAKE_CROSSCOMPILING=1 
-DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=`pwd`/../pytorch/build_host_protoc/bin/protoc -DCMAKE_INSTALL_PREFIX=`pwd`/_install -DUSE_CUDA=OFF -DUSE_GFLAGS=OFF -DUSE_GLOG=OFF -DUSE_LEVELDB=OFF -DUSE_LMDB=OFF -DUSE_METAL=OFF  -DUSE_MOBILE_OPENGL=OFF -DUSE_MPI=OFF -DUSE_NCCL=OF

$ cmake .. -G"Unix Makefiles" \
> -DCMAKE_TOOLCHAIN_FILE=<path to toolchain.make> \
> -DCMAKE_CROSSCOMPILING=1 \
> -DBUILD_TEST=OFF \
> -DBENCHMARK_ENABLE_TESTING=OFF \
> -DRUN_HAVE_STD_REGEX=0 \
> -DRUN_HAVE_POSIX_REGEX=0 \
> -DRUN_HAVE_STEADY_CLOCK=0 \
> -DBUILD_PYTHON=OFF \
> -DUSE_NNPACK=OFF \
> -DUSE_CUDA=OFF \
> -DCMAKE_INSTALL_PREFIX=<install path> \
> -DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=<Root of PyTorch source>/build_host_protoc/bin/protoc

# Set path to js_embed for host
$ PATH=${PATH}:<Root of PyTorch source>/build_host_protoc/build make -j`nproc`
$ make install
```