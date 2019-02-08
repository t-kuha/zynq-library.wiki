- Chainer: v6.0.0b1
- Compiler: Linaro GCC 7.3-2018.04-rc3

```bash
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=<path to toolchain.make> \
-DCMAKE_INSTALL_PREFIX=<destination>

# Build & install
$ make -j`nproc` install
```