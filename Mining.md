### Pool Mining with Mad Prime Miner

Ubuntu 18.04 instructions (verified on nVidia Tesla M60):

`lspci` command can confirm graphics hardware:
```
lspci | grep -i nvidia
```

The easiest way to install drivers is probably this:

```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install ubuntu-drivers-common
sudo ubuntu-drivers autoinstall
```

Then reboot the system:

```
sudo shutdown -r now
```

After reboot:

```
sudo apt install nvidia-cuda-toolkit gcc-6
nvcc --version
```

Then follow the [configuration](https://bitcointalk.org/index.php?topic=831708.0) instructions of xpmclient and begin mining!

### How to build xpmclient
This build instruction is based on https://github.com/eXtremal-ik7/xpmclient/blob/master/contrib/build.sh and has been tested in Ubuntu 18.04 with Tesla T4 GPU

1, install depends
```
sudo apt install lzip
sudo apt-get install m4
make depends
cd depends
wget https://ftp.gnu.org/gnu/gmp/gmp-6.1.2.tar.lz
wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.17.tar.gz
wget https://github.com/zeromq/libzmq/releases/download/v4.3.1/zeromq-4.3.1.tar.gz
wget https://github.com/protocolbuffers/protobuf/releases/download/v3.6.1/protobuf-cpp-3.6.1.tar.gz
wget https://developer.download.nvidia.com/compute/cuda/11.2.0/local_installers/cuda_11.2.0_460.27.04_linux.run
git clone https://github.com/CLRX/CLRX-mirror.git
make build
export DEPENDS=`pwd`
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
tar -xzf ../zeromq-4.3.1.tar.gz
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
```