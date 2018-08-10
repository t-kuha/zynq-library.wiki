
### Edit 

- _Makefile_: Remove "-lz"
```Makefile
LIBS := \
-lstdc++ \
-lpthread \
-lm
```

- _download_dependencies.sh_: Specify the exact version of flatbuffers

```shell
FLATBUFFERS_URL="https://github.com/google/flatbuffers/archive/v1.8.0.zip"
```
- Reference: https://github.com/tensorflow/tensorflow/issues/20900


***
### Build
```bash
# Download necessary files
$ tensorflow/contrib/lite/download_dependencies.sh

# Build
$ AR=arm-linux-gnueabihf-ar \
> CC_PREFIX=arm-linux-gnueabihf- \
> OS=LINUX \
> make -f tensorflow/contrib/lite/Makefile -j`nproc`
```


### Build label_image
```bash
$ mkdir -p `pwd`/tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image

$ arm-linux-gnueabihf-gcc --std=c++11 -O3 -DNDEBUG 
> -I. \
> -I`pwd`/tensorflow/contrib/lite/../../../ \
> -I`pwd`/tensorflow/contrib/lite/downloads/ \
> -I`pwd`/tensorflow/contrib/lite/downloads/eigen \
> -I`pwd`/tensorflow/contrib/lite/downloads/gemmlowp \
> -I`pwd`/tensorflow/contrib/lite/downloads/neon_2_sse \
> -I`pwd`/tensorflow/contrib/lite/downloads/farmhash/src \
> -I`pwd`/tensorflow/contrib/lite/downloads/flatbuffers/include \
> -I`pwd`/tensorflow/contrib/lite/gen/obj/ \
> -c tensorflow/contrib/lite/examples/label_image/bitmap_helpers.cc \
> -o `pwd`/tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/bitmap_helpers.o

$ arm-linux-gnueabihf-gcc --std=c++11 -O3 -DNDEBUG 
> -I. \
> -I`pwd`/tensorflow/contrib/lite/../../../ \
> -I`pwd`/tensorflow/contrib/lite/downloads/ \
> -I`pwd`/tensorflow/contrib/lite/downloads/eigen \
> -I`pwd`/tensorflow/contrib/lite/downloads/gemmlowp \
> -I`pwd`/tensorflow/contrib/lite/downloads/neon_2_sse \
> -I`pwd`/tensorflow/contrib/lite/downloads/farmhash/src \
> -I`pwd`/tensorflow/contrib/lite/downloads/flatbuffers/include \
> -I`pwd`/tensorflow/contrib/lite/gen/obj/ \
> -c tensorflow/contrib/lite/examples/label_image/label_image.cc \
> -o `pwd`/tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/label_image.o

$ arm-linux-gnueabihf-gcc --std=c++11 -O3 -DNDEBUG 
> -I. \
> -I`pwd`/tensorflow/contrib/lite/../../../ \
> -I`pwd`/tensorflow/contrib/lite/downloads/ \
> -I`pwd`/tensorflow/contrib/lite/downloads/eigen \
> -I`pwd`/tensorflow/contrib/lite/downloads/gemmlowp \
> -I`pwd`/tensorflow/contrib/lite/downloads/neon_2_sse \
> -I`pwd`/tensorflow/contrib/lite/downloads/farmhash/src \
> -I`pwd`/tensorflow/contrib/lite/downloads/flatbuffers/include \
> -I`pwd`/tensorflow/contrib/lite/gen/obj/ \
> -o `pwd`/tensorflow/contrib/lite/gen/bin/label_image \
> `pwd`/tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/label_image.o \
> `pwd`/tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/bitmap_helpers.o \
> `pwd`/tensorflow/contrib/lite/gen/lib/libtensorflow-lite.a -lstdc++ -lpthread -lm -ldl
```

***
### Run example

- label_image

- Download model file from [here](https://storage.googleapis.com/download.tensorflow.org/models/tflite/mobilenet_v1_224_android_quant_2017_11_08.zip)

- Test image is in: tensorflow/tensorflow/contrib/lite/examples/label_image/testdata/grace_hopper.bmp

```bash
$ tensorflow/contrib/lite/gen/bin/label_image
Loaded model ./mobilenet_quant_v1_224.tflite
resolved reporter
invoked
average time: 2665.28 ms
0.666667: 458 bow tie
0.290196: 653 military uniform
0.0117647: 835 suit
0.00784314: 611 jersey
0.00392157: 922 book jacket

```