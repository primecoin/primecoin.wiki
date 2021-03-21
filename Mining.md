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

```
make depends
cd depends
make build
wget https://ftp.gnu.org/gnu/gmp/gmp-6.1.2.tar.lz
wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.17.tar.gz
wget https://github.com/zeromq/libzmq/releases/download/v4.3.1/zeromq-4.3.1.tar.gz
wget https://github.com/protocolbuffers/protobuf/releases/download/v3.6.1/protobuf-cpp-3.6.1.tar.gz
wget https://developer.download.nvidia.com/compute/cuda/11.2.0/local_installers/cuda_11.2.0_460.27.04_linux.run
git clone https://github.com/CLRX/CLRX-mirror.git
```