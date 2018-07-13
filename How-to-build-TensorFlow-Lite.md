
# Edit Makefile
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

