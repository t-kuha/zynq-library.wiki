```bash
$ ./configure \
--cross-prefix=arm-linux-gnueabihf- --arch=arm --target-os=linux \
--enable-shared --enable-pic --prefix=<Installation path>

$ make -j`nproc`
$ make -j`nproc` install
```