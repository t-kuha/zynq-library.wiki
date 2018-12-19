#### Tools

- SDK / Petalinux: 2018.3


#### Build

- Edit _Makefile_ in _tensorflow/contrib/lite/tools/make_
  - INCLUDES: remove "-I$(OBJDIR)"
  - LIBS: remove "-lz"
  - INCLUDES: remove "-I/usr/local/include"
  - LDOPTS: remove "-L/usr/local/lib"


- Start build
```bash
$ tensorflow/contrib/lite/tools/make/download_dependencies.sh 

$ make -j`nproc` \
> -f tensorflow/contrib/lite/tools/make/Makefile \
> TARGET_ARCH=armv7 TARGET_TOOLCHAIN_PREFIX=arm-linux-gnueabihf- 
```

- Output products are in _tensorflow/contrib/lite/tools/make/gen_