### 

```bash
# Setup Petalinux
$ source <Your Petalinux installation path>/settings.sh

# Compile
$ CXX=arm-linux-gnueabihf-g++ CC=arm-linux-gnueabihf-gcc make -j`nproc`

# Install
$ sudo CXX=arm-linux-gnueabihf-g++ CC=arm-linux-gnueabihf-gcc DESTDIR=.
 make -j`nproc` install
```