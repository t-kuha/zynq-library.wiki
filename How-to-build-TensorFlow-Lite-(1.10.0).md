### Edit Makefile

- Remove "-lz" from Makefile

```Makefile
LIBS += \
-lstdc++ \
-lpthread \
-lm 
```

- Remove 
```Makefile
INCLUDES += -I/usr/local/include
LDOPTS += -L/usr/local/lib
```


### Start build

- Make sure source Petalinux before build

```bash
$ tensorflow/contrib/lite/download_dependencies.sh

$ TARGET_TOOLCHAIN_PREFIX=arm-linux-gnueabihf- make -j`nproc` -f tensorflow/contrib/lite/Makefile TARGET_ARCH=armv7
```
- Output is in _tensorflow/contrib/lite/gen_