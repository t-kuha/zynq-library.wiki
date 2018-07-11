### Environment
- TensorFlow 1.9.0
  - https://github.com/tensorflow/tensorflow
- Petalinux 2018.2


### 
```bash
# Get source & extract it
wget https://github.com/tensorflow/tensorflow/archive/v1.9.0.tar.gz
tar xf tensorflow-1.9.0.tar.gz
cd tensorflow-1.9.0

# Build protoc for host
tensorflow/contrib/makefile/download_dependencies.sh
tensorflow/contrib/makefile/compile_linux_protobuf.sh

# 

```