
### Edit Makefile
- Remove "-lz"
```Makefile
LIBS := \
-lstdc++ \
-lpthread \
-lm
```

- Start build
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
> -I/usr/local/include \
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
> -I/usr/local/include \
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
> -I/usr/local/include \
> -o `pwd`/tensorflow/contrib/lite/gen/bin/label_image \
> `pwd`/tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/label_image.o \
> `pwd`/tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/bitmap_helpers.o \
> `pwd`/tensorflow/contrib/lite/gen/lib/libtensorflow-lite.a -lstdc++ -lpthread -lm -ldl
```