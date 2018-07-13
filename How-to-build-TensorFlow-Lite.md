
```bash
# Download necessary files
$

# Build
$AR=arm-linux-gnueabihf-ar CC_PREFIX=arm-linux-gnueabihf- OS=LINUX make -f tensorflow/contrib/lite/Makefile -j`nproc`
```
