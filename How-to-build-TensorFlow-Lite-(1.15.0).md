# Build

- Download & untar source code

  - https://github.com/tensorflow/tensorflow/archive/v1.15.0.tar.gz

- Edit _Makefile_ in _tensorflow/lite/tools/make_
  - INCLUDES: remove "-I$(OBJDIR)"
  - INCLUDES: remove "-I/usr/local/include"
  - LIBS: remove "-lz"
  - LDOPTS: remove "-L/usr/local/lib"

- Build

```shell-session
$ cd <root of source code>
$ ./tensorflow/lite/tools/make/download_dependencies.sh
$ make -f tensorflow/lite/tools/make/Makefile -j$(nproc) \
TARGET_ARCH=arm TARGET_TOOLCHAIN_PREFIX=arm-linux-gnueabihf-
```

- Output is in _tensorflow/lite/tools/make/gen/linux_arm_

***

# Run example

- Download example models from [here](https://storage.googleapis.com/download.tensorflow.org/models/tflite/mobilenet_v1_224_android_quant_2017_11_08.zip)

```shell-session
# minimal
$ bin/minimal mobilenet_quant_v1_224.tflite
```

```
# benchmark
$ tensorflow/lite/tools/make/gen/linux_arm/bin/benchmark_model \
--graph=mobilenet_quant_v1_224.tflite
```

***

# Build _label\_image_

```shell-session
$ arm-linux-gnueabihf-g++ -std=c++11 \
tensorflow/lite/examples/label_image/label_image.cc \
-I. \
-I./tensorflow \
-I./tensorflow/lite/tools/make/downloads \
-I./tensorflow/lite/tools/make/downloads/eigen \
-I./tensorflow/lite/tools/make/downloads/absl \
-I./tensorflow/lite/tools/make/downloads/gemmlowp \
-I./tensorflow/lite/tools/make/downloads/neon_2_sse \
-I./tensorflow/lite/tools/make/downloads/farmhash/src \
-I./tensorflow/lite/tools/make/downloads/flatbuffers/include \
-c -o tensorflow/lite/tools/make/gen/label_image.o

$ arm-linux-gnueabihf-g++ -std=c++11 \
tensorflow/lite/examples/label_image/bitmap_helpers.cc \
-I. \
-I./tensorflow \
-I./tensorflow/lite/tools/make/downloads \
-I./tensorflow/lite/tools/make/downloads/eigen \
-I./tensorflow/lite/tools/make/downloads/absl \
-I./tensorflow/lite/tools/make/downloads/gemmlowp \
-I./tensorflow/lite/tools/make/downloads/neon_2_sse \
-I./tensorflow/lite/tools/make/downloads/farmhash/src \
-I./tensorflow/lite/tools/make/downloads/flatbuffers/include \
-c -o tensorflow/lite/tools/make/gen/bitmap_helpers.o

$ arm-linux-gnueabihf-g++ -std=c++11 \
tensorflow/lite/tools/evaluation/utils.cc \
-I. \
-I./tensorflow \
-I./tensorflow/lite/tools/make/downloads \
-I./tensorflow/lite/tools/make/downloads/eigen \
-I./tensorflow/lite/tools/make/downloads/absl \
-I./tensorflow/lite/tools/make/downloads/gemmlowp \
-I./tensorflow/lite/tools/make/downloads/neon_2_sse \
-I./tensorflow/lite/tools/make/downloads/farmhash/src \
-I./tensorflow/lite/tools/make/downloads/flatbuffers/include \
-c -o tensorflow/lite/tools/make/gen/utils.o

$ arm-linux-gnueabihf-g++ \
tensorflow/lite/tools/make/gen/label_image.o \
tensorflow/lite/tools/make/gen/bitmap_helpers.o \
tensorflow/lite/tools/make/gen/utils.o \
tensorflow/lite/tools/make/gen/linux_arm/lib/libtensorflow-lite.a \
-o tensorflow/lite/tools/make/gen/linux_arm/bin/label_image \
-ldl -lpthread -lrt
```
