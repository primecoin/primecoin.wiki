### Pool Mining with Mad Prime Miner - Ubuntu 20.04 FocalFossa

Ubuntu 20.04 instructions (verified on nVidia Tesla T4):  
Ubuntu 18.04 instructions (verified on nVidia Tesla M60):

`lspci` command can confirm graphics hardware:
```
lspci | grep -i nvidia
```

The easiest way to install drivers is probably this:

```sh
# ppa was needed for 18.04 BionicBeaver, but not 20.04 FocalFossa
# sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install ubuntu-drivers-common
sudo ubuntu-drivers autoinstall
```

Then reboot the system:

```
sudo shutdown -r now
```

After reboot:

```sh
# 18.04 BionicBeaver
# sudo apt install gcc-6
sudo apt install nvidia-cuda-toolkit
nvcc --version
```

Then follow the [configuration](https://bitcointalk.org/index.php?topic=831708.0) instructions of xpmclient and begin mining!

### How to Build xpmclient - Ubuntu 18.04 BionicBeaver

This build instruction is based on https://github.com/eXtremal-ik7/xpmclient/blob/master/contrib/build.sh and has been tested in Ubuntu 18.04 with nVidia Tesla T4 GPU

1, build depends
```
sudo apt install nvidia-driver-460
(reboot system)
sudo apt-get update
sudo apt-get install build-essential
sudo apt  install cmake
sudo apt install lzip
sudo apt-get install m4
mkdir depends
cd depends
wget https://ftp.gnu.org/gnu/gmp/gmp-6.1.2.tar.lz
wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.17.tar.gz
wget https://github.com/zeromq/libzmq/releases/download/v4.3.1/zeromq-4.3.1.tar.gz
wget https://github.com/protocolbuffers/protobuf/releases/download/v3.6.1/protobuf-cpp-3.6.1.tar.gz
wget https://developer.download.nvidia.com/compute/cuda/11.2.0/local_installers/cuda_11.2.0_460.27.04_linux.run
git clone https://github.com/CLRX/CLRX-mirror.git
mkdir build
cd build
export DEPENDS=`pwd`
mkdir tmp
mkdir toolkit
mkdir samples
cd ..
```
run commands in contrib/build.sh, 
```
# gmp
tar --lzip -xvf gmp-6.1.2.tar.lz
cd gmp-6.1.2
./configure --prefix=$DEPENDS --enable-cxx --enable-static --disable-shared 
make 
make install
cd ..

# sodium
tar -xzf libsodium-1.0.17.tar.gz
cd libsodium-1.0.17
./configure --prefix=$DEPENDS --enable-static --disable-shared 
make 
make install
cd ..

# zmq
tar -xzf zeromq-4.3.1.tar.gz
cd zeromq-4.3.1
# disable glibc 2.25 'getrandom' usage for compatibility
sed -i 's/libzmq_cv_getrandom=\"yes\"/libzmq_cv_getrandom=\"no\"/' configure
./configure --prefix=$DEPENDS --enable-static --disable-shared 
make 
make install
cd ..

# protobuf
tar -xzf protobuf-cpp-3.6.1.tar.gz
cd protobuf-3.6.1
./configure --prefix=$DEPENDS --enable-static --disable-shared
make 
make install
cd ..

# CLRX
cd CLRX-mirror
mkdir build
cd build
cmake ../ -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$DEPENDS
make
make install
rm $DEPENDS/lib64/libCLRX*.so*
cd ../../
#cuda
sudo sh cuda_11.2.0_460.27.04_linux.run --toolkit --toolkitpath=$DEPENDS/toolkit --samples --samplespath=$DEPENDS/samples --tmpdir=$DEPENDS/tmp --silent

export PATH=$DEPENDS/bin:$DEPENDS/toolkit/bin:$PATH
export LD_LIBRARY_PATH=$DEPENDS/toolkit/lib64:$DEPENDS/toolkit/lib64/stubs:$DEPENDS/toolkit/lib64/nvrtc-prev:$LD_LIBRARY_PATH
export C_INCLUDE_PATH=$C_INCLUDE_PATH:$DEPENDS/include
export CPLUS_INCLUDE_PATH=$CPLUS_INCLUDE_PATH:$DEPENDS/include
cd ..
```
2, build xpmclient
```
git clone https://github.com/eXtremal-ik7/xpmclient.git
cd xpmclient
mkdir build
cd  build
cmake ../src -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$DEPENDS -DSTATIC_BUILD=ON -DOpenCL_INCLUDE_DIR=$DEPENDS/toolkit/include -DOpenCL_LIBRARY=$DEPENDS/toolkit/lib64/libOpenCL.so
possibly another choice is
(cmake ../src -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$DEPENDS -DSTATIC_BUILD=ON -DOpenCL_INCLUDE_DIR=$DEPENDS/toolkit/include -DOpenCL_LIBRARY=$DEPENDS/toolkit/lib64/libOpenCL.so  -DCUDA_driver_LIBRARY=$DEPENDS/toolkit/lib64/stubs/libcuda.so -DCUDA_CUDA_LIBRARY=$DEPENDS/toolkit/lib64/libcudart.so -DCUDA_nvrtc_LIBRARY=$DEPENDS/toolkit/lib64/libnvrtc.so)
make
strip xpmclient
strip xpmclientnv
```
3, build a package
```
# make NVidia distr
mkdir xpmclient-cuda-11-linux
cd xpmclient-cuda-11-linux
cp ../xpmclientnv ./miner
echo "#/bin/bash" > xpmclientnv
echo "DIR=\$(dirname \"\$0\")" >> xpmclientnv
echo "LD_LIBRARY_PATH=\$DIR/. ./miner \$@" >> xpmclientnv
chmod +x xpmclientnv
cp ../../src/xpm/cuda/config.txt .
mkdir -p xpm/cuda
cp ../../src/xpm/cuda/*.cu xpm/cuda
cp $DEPENDS/toolkit/lib64/nvrtc-prev/libnvrtc.so.11.2 .
cp $DEPENDS/toolkit/lib64/nvrtc-prev/libnvrtc-builtins.so.11.2 .
cd ..
tar -czf xpmclient-cuda-11-linux.tar.gz xpmclient-cuda-11-linux
```

### How to Build xpmcpuminer - Ubuntu 20.04 FocalFossa

```sh
git clone https://github.com/eXtremal-ik7/xpmminer
cd xpmminer
# Install dependencies
sudo apt install libgmp-dev libjansson-dev libcurl4-gnutls-dev
# 18.04 BionicBeaver can install libssl1.0-dev directly
# Workaround for 20.04 FocalFossa:
echo "deb http://security.ubuntu.com/ubuntu bionic-security main" | sudo tee -a /etc/apt/sources.list.d/bionic.list
sudo apt update
sudo apt install libssl1.0-dev
```

Patch cmake to disable opencl build:
```
diff --git a/src/CMakeLists.txt b/src/CMakeLists.txt
index 5b4cc6f..dd373ec 100644
--- a/src/CMakeLists.txt
+++ b/src/CMakeLists.txt
@@ -6,12 +6,10 @@ set (CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH}
 
 find_package(OpenSSL REQUIRED)
 
-include(FindOpenCL)
 include(FindDependencies)
 include(TestBigEndian)
 include(CheckTypeSize)
 
-option(DEBUG_MINING_AMD_OPENCL "Print performance counters")
 
 set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++0x")
 
@@ -53,10 +51,8 @@ include_directories(
   ${CMAKE_SOURCE_DIR}/include
   ${CMAKE_BINARY_DIR}/include
   ${CMAKE_SOURCE_DIR}/blkmaker
-  ${OPENCL_INCLUDE_DIRS}
 )
 
 add_subdirectory(blkmaker)
 add_subdirectory(common)
 add_subdirectory(CPU)
-add_subdirectory(OpenCL)
```

Then build xpmcpuminer:
```sh
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../src
make
```

To mine via a primecoin mainnet/testnet node:
```sh
CPU/xpmcpuminer --url <rpc-host>:<rpc-port> --user <rpc-user> --pass <rpc-password> --wallet <miner-address>
```