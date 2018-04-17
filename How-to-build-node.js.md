#### Get source
```bash
$ git clone https://github.com/nodejs/node.git
$ cd node
$ git checkout v9.11.1
```

#### Build
```bash
# Configure
$ CC_host=gcc CXX_host=g++ \
CC=arm-linux-gnueabihf-gcc CXX=arm-linux-gnueabihf-g++ \
./configure --cross-compiling --dest-os=linux --dest-cpu=arm --without-snapshot \
--prefix=< destination >

# Start building
$ make -j`nproc` install
```