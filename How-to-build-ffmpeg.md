```bash
# Configuration
$ ./configure \
--cross-prefix=arm-linux-gnueabihf- --arch=arm --target-os=linux \
--enable-shared --enable-pic --prefix=<Installation path>

# Build & install
$ make -j`nproc` install
```