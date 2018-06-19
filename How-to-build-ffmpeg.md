```bash
$ ./configure --cross-prefix=arm-linux-gnueabihf- --arch=arm --target-os=linux --prefix=<Installation path>
$ make -j`nproc`
$ make -j`nproc` install
```