#### Get source
- node.js 10.7.0
  - https://nodejs.org/
  - https://nodejs.org/dist/v10.7.0/node-v10.7.0.tar.gz

#### Build
```bash
$ CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ \
> CC_host=gcc CXX_host=g++ \
> ./configure --prefix=`pwd`/_install \
> --cross-compiling --dest-os=linux --dest-cpu=arm --with-arm-fpu=neon \
> --without-intl --without-snapshot

$ make -j`nproc` install
```
