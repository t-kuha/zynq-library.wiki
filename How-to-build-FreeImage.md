### Environment

- FreeImage 3.17.0 or 3.18.0


### Build

```bash
# Setup Petalinux
$ source <Your Petalinux installation path>/settings.sh

# or Xilinx SDK tool...
$ source <Your XSDK installation path>/settings64.sh 
```

```bash
# Compile
$ CXX=arm-linux-gnueabihf-g++ CC=arm-linux-gnueabihf-gcc \
make -j`nproc`

# Install - You need administrative privilege
$ sudo CXX=arm-linux-gnueabihf-g++ CC=arm-linux-gnueabihf-gcc \
DESTDIR=. \
make -j`nproc` install
```