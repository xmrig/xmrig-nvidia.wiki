## Ubuntu 17.04 Zesty Zapus
```bash
sudo apt-get install git build-essential cmake libuv1-dev nvidia-cuda-dev nvidia-cuda-toolkit gcc-5 g++-5 libmicrohttpd-dev
git clone https://github.com/xmrig/xmrig-nvidia.git
cd xmrig-nvidia
mkdir build
cd build
cmake .. -DCMAKE_C_COMPILER=gcc-5 -DCMAKE_CXX_COMPILER=g++-5
make
```

## Ubuntu 16.04 Xenial Xerus
```bash
sudo apt-get install git build-essential cmake libuv1-dev nvidia-cuda-dev nvidia-cuda-toolkit libmicrohttpd-dev
git clone https://github.com/xmrig/xmrig-nvidia.git
cd xmrig-nvidia
mkdir build
cd build
cmake .. -DCUDA_ARCH="20;30;50"
make
```
Please note CUDA 8.0 required to support NVIDIA Pascal GPUs, but nvidia-cuda-dev is 7.5.

`CUDA_ARCH` CMake variable can change a GPU architectures to build, example above skip build arch 60 unsupported by CUDA 7.5.
