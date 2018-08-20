### Edit files

- In _Makefile_, remove 
  - "-lz"
  - "INCLUDES += -I/usr/local/include"
  - "LDOPTS += -L/usr/local/lib"


- Edit _benchmark_params.h_ to make _GetValueType()_ protected as shown below:

  - Before:
  ```c++
  ...
   private:
    static void AssertHasSameType(ParamType a, ParamType b);
    template <typename T>
    static ParamType GetValueType();
  
    const ParamType type_;
  };
  ```

  - After
  ```c++
  class BenchmarkParam {
   protected:
    enum class ParamType { TYPE_INT32, TYPE_FLOAT, TYPE_BOOL, TYPE_STRING };
  
    template <typename T>
    static ParamType GetValueType();
  ...
  ```

### Start build

- Make sure source Petalinux before build

```bash
$ tensorflow/contrib/lite/download_dependencies.sh

$ TARGET_TOOLCHAIN_PREFIX=arm-linux-gnueabihf- make -j`nproc` -f tensorflow/contrib/lite/Makefile TARGET_ARCH=armv7
```
- Output is in _tensorflow/contrib/lite/gen_


***
### Build _label_image_

```bash
$ mkdir -p tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image

$ arm-linux-gnueabihf-g++ -O3 -DNDEBUG --std=c++11 \
-I. \
-Itensorflow/contrib/lite/../../../ \
-Itensorflow/contrib/lite/downloads/ \
-Itensorflow/contrib/lite/downloads/eigen \
-Itensorflow/contrib/lite/downloads/gemmlowp \
-Itensorflow/contrib/lite/downloads/neon_2_sse \
-Itensorflow/contrib/lite/downloads/farmhash/src \
-Itensorflow/contrib/lite/downloads/flatbuffers/include \
-Itensorflow/contrib/lite/gen/obj/ \
-lstdc++ -lpthread -lm  -ldl \
-c tensorflow/contrib/lite/examples/label_image/label_image.cc \
-o tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/label_image.o

$ arm-linux-gnueabihf-g++ -O3 -DNDEBUG --std=c++11 \
-I. \
-Itensorflow/contrib/lite/../../../ \
-Itensorflow/contrib/lite/downloads/ \
-Itensorflow/contrib/lite/downloads/eigen \
-Itensorflow/contrib/lite/downloads/gemmlowp \
-Itensorflow/contrib/lite/downloads/neon_2_sse \
-Itensorflow/contrib/lite/downloads/farmhash/src \
-Itensorflow/contrib/lite/downloads/flatbuffers/include \
-Itensorflow/contrib/lite/gen/obj/ \
-lstdc++ -lpthread -lm  -ldl \
-c tensorflow/contrib/lite/examples/label_image/bitmap_helpers.cc \
-o tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/bitmap_helpers.o

$ arm-linux-gnueabihf-g++ -O3 -DNDEBUG --std=c++11 -lstdc++ -lpthread -lm  -ldl \
tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/label_image.o \
tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/bitmap_helpers.o \
-o tensorflow/contrib/lite/gen/bin/label_image \
tensorflow/contrib/lite/gen/lib/libtensorflow-lite.a 
```

***
### Make tests

- Build googletest first:

```bash
$ cd tensorflow/contrib/lite/downloads/googletest/
$ mkdir _zynq & cd _zynq

$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=~/toolchain.make -DCMAKE_INSTALL_PREFIX=`pwd`/../../../googletest
$ make -j`nproc` install
```

- Example: label_image_test

```bash
$ arm-linux-gnueabihf-g++ -O3 -DNDEBUG --std=c++11 \
-I. \
-Itensorflow/contrib/lite/../../../ \
-Itensorflow/contrib/lite/downloads/ \
-Itensorflow/contrib/lite/downloads/eigen \
-Itensorflow/contrib/lite/downloads/gemmlowp \
-Itensorflow/contrib/lite/downloads/neon_2_sse \
-Itensorflow/contrib/lite/downloads/farmhash/src \
-Itensorflow/contrib/lite/downloads/flatbuffers/include \
-Itensorflow/contrib/lite/gen/obj/ \
-Itensorflow/contrib/lite/googletest/include \
-lstdc++ -lpthread -lm  -ldl \
-c tensorflow/contrib/lite/examples/label_image/label_image_test.cc \
-o tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/label_image_test.o

$ arm-linux-gnueabihf-g++ -O3 -DNDEBUG --std=c++11 \
-lstdc++ -lpthread -lm  -ldl \
tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/label_image_test.o \
tensorflow/contrib/lite/gen/obj/tensorflow/contrib/lite/examples/label_image/bitmap_helpers.o \
-o tensorflow/contrib/lite/gen/bin/label_image_test \
tensorflow/contrib/lite/gen/lib/libtensorflow-lite.a \
tensorflow/contrib/lite/googletest/lib/libgtest.a
```