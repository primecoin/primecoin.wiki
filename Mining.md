## Pool Mining
### Pool Mining with Mad Prime Miner

[Configuration instructions of xpmclient](https://bitcointalk.org/index.php?topic=831708.0)

Mining Pools :

[coinsforall](http://coinsforall.io/new/)

[xpmforall](http://xpmforall.org/)

### Pool Mining - Ubuntu 24.04 Noble Numbat

Ubuntu 24.04 instructions (verified on nVidia GeForce GTX 1060):  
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
sudo apt install ubuntu-drivers-common -y
#Issues: https://www.nemotos.net/?p=5061
sudo apt install alsa-base
sudo ubuntu-drivers autoinstall
```

Then reboot the system:

```
sudo shutdown -r now
```



```sh
 If on 18.04 BionicBeaver:
# sudo apt install gcc-6
sudo apt install nvidia-cuda-toolkit -y
nvcc --version
```

WSL Ubuntu on Windows (verified on Windows 10 w/ GTX 1060):
* [Install the latest nVidia Game Ready driver for Windows](https://www.nvidia.com/Download/index.aspx)
* [Install WSL Ubuntu for Windows](https://learn.microsoft.com/en-us/windows/wsl/install)
* [Install CUDA for WSL Ubuntu](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=WSL-Ubuntu&target_version=2.0&target_type=deb_network)



AWS Ubuntu 18.04 instructions (verified on AMD):

[Please follow the article here to install driver.](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-amd-driver.html)

Then follow the [configuration](https://bitcointalk.org/index.php?topic=831708.0) instructions of xpmclient and begin mining!



## 🛠 Prerequisites: Driver Installation

**Before compiling any software, you must install the correct drivers for your GPU.**

### 🟢 NVIDIA Users
* **Official Driver Download**: [NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx)
* **CUDA Toolkit (Ubuntu)**:
    ```bash
    # Recommended for Ubuntu 20.04 / 22.04 / 24.04
    sudo apt update
    sudo apt install nvidia-cuda-toolkit -y
    
    # Verify installation
    nvcc --version
    nvidia-smi
    ```

### 🔴 AMD Users
* **Official Driver Download**: [AMD Linux Drivers & Support](https://www.amd.com/en/support/download/linux-drivers.html#linux-for-radeon)
* **AMD ROCm Ubuntu native tutorial is** [here](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/quick-start.html).
* **ROCm & OpenCL Setup (Ubuntu 24.04)**:
    
    ```bash
    # 1. Download the specific AMDGPU .deb package from the AMD website.
    #    Install it (replace filename with your downloaded file):
    #    sudo apt install ./amdgpu-install_*.deb
    
    # 2. Update and install OpenCL components
    sudo apt update
    sudo amdgpu-install -y --usecase=opencl --opencl=rocr
    
    # 3. Add user to render/video groups (Required for access)
    sudo usermod -a -G render,video $LOGNAME
    
    # 4. Reboot system
    sudo reboot
    ```

---



## Solo Mining (work in progess, for developers only)
### How to Build xpmclient - Ubuntu 18.04 BionicBeaver, Ubuntu 20.04 FocalFossa

This build instruction is based on https://github.com/eXtremal-ik7/xpmclient/tree/master/contrib and has been tested in Ubuntu 18.04 and Ubuntu 20.04. To build xpmclient, you don't need a GPU in your machine.

1, Install docker (on Windows 10 also needed msys2 or different bash terminal)

2, Download latest CUDA 10 for Windows: https://developer.nvidia.com/cuda-downloads and put it to contrib directory
Setup CUDA10_INSTALLER variable in deploy.sh file:
```CUDA10_INSTALLER="cuda_11.2.2_461.33_win10.exe"```

3, 
```
cd contrib
sudo bash deploy.sh
```
Sometimes, you need to remove 
```docker exec $CONTAINER chmod +x /home/user/build/build.sh``` in deploy.sh



## Building with Nix & Devenv (Recommended)

Using **Devenv** is the easiest way to build xpmminer because it automatically sets up the correct compiler versions (GCC), CUDA Toolkit (for Nvidia), and ROCm/HIP (for AMD) in an isolated environment, without modifying your system files.

** This method fully supports Ubuntu 24.04 LTS**

1. Prerequisites

First, install the Nix package manager and Devenv by following the [official Getting Started guide](https://devenv.sh/getting-started/).

2. Clone the Repository

```sh
git clone https://github.com/primecoin/xpmminer.git
cd xpmminer
# This will take some time on the first run as it downloads the toolchains
NIXPKGS_ALLOW_UNFREE=1 devenv shell --impure
# Wait for the download to complete
# Run 'build-miner'  -> Auto-start compilation
build-miner
```



## Manually build xpmminer

### How to Build xpmcpuminer on Ubuntu/NixOS

```sh
git clone https://github.com/primecoin/xpmminer
cd xpmminer
```

```sh
# Ubuntu 24.04 Noble Numbat, 22.04 Jammy Jellyfish
# Install dependencies
sudo apt install build-essential cmake libcurl4-gnutls-dev libncurses5-dev libncursesw5-dev
sudo apt install libgmp-dev libjansson-dev 
# libssl 3 seems okay with xpmcpuminer
sudo apt install libssl-dev
# 18.04 BionicBeaver can install libssl1.0-dev directly
# Workaround for 20.04 FocalFossa:
# echo "deb http://security.ubuntu.com/ubuntu bionic-security main" | sudo tee -a /etc/apt/sources.list.d/bionic.list
# sudo apt update
# sudo apt install libssl1.0-dev
```

```sh
# NixOS 23.05 Stoat
nix-shell -p cmake openssl jansson gmp5 curl
```

Then build xpmcpuminer:
```sh
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release -DBUILDOPENCLMINER=OFF -DBUILDCUDAMINER=OFF ../src
make
```

Mining with xpmcpuminer (not recommended for mainnet as less efficient compared to GPU mining, good for testnet):
```sh
# Authenticated daemon/node RPC
CPU/xpmcpuminer --url <rpc-host>:<rpc-port> --user <rpc-user> --pass <rpc-password> --wallet <miner-address>
# Unauthenticated daemon/node RPC or solo pool JSONRPC passthrough
CPU/xpmcpuminer --url <rpc-url> --wallet <miner-address>
```



### How to Build xpmcudaminer - Ubuntu 24.04

Install Dependencies

```sh
sudo apt update
sudo apt install build-essential cmake libcurl4-gnutls-dev libncurses5-dev libncursesw5-dev \
libgmp-dev libjansson-dev libssl-dev nvidia-cuda-toolkit
```

Then build xpmcudaminer :
```sh
git clone https://github.com/primecoin/xpmminer.git
cd xpmminer
mkdir build && cd build
cmake ../src -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```



### How to Build xpmhipminer - Ubuntu 24.04

Install Dependencies
```sh
sudo apt update
sudo apt-get install libzmq3-dev
sudo apt install -y protobuf-compiler libprotobuf-dev libcurl4-openssl-dev libgmp-dev libgmpxx4ldbl libjansson-dev ocl-icd-opencl-dev libssl-dev
```
Then build xpmhipminer :
```sh
git clone https://github.com/primecoin/xpmminer.git
cd xpmminer
mkdir build && cd build
cmake ../src -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```



### How to build xpmclminer - Ubuntu 18.04 Bionic with AMD GPU(Experimental)

```sh
git clone https://github.com/eXtremal-ik7/xpmminer.git
cd xpmminer
# Install dependencies
sudo apt install libgmp-dev libjansson-dev libcurl4-gnutls-dev libncurses5-dev libncursesw5-dev ocl-icd-opencl-dev libssl-dev
```

Fix functional error:
```
vi ./src/OpenCL/utils.cpp 
```
#Add `#include <functional>` at the head of the file.


Then build miner:
```sh
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../src
make
```

And in the end there will be openssl linking problem. It can fixed by execute this command:

```
cd ./OpenCL
/usr/bin/c++   -std=c++0x -O3 -DNDEBUG  -rdynamic CMakeFiles/xpmclminer.dir/xpmclminer.cpp.o CMakeFiles/xpmclminer.dir/benchmarks.cpp.o CMakeFiles/xpmclminer.dir/utils.cpp.o  -o xpmclminer ../common/libcommon.a ../blkmaker/libblkmaker.a -lgmp -lgmpxx -lcurl -ljansson -lOpenCL -lncurses -lpthread -lssl -lcrypto
```
Note that the linking problem is fixed because adding **-lssl -lcrypto** to the end.
Now you can double verify if the miner built successfully by `make` again and the executable `xpmclminer` should be in the directory.



### How to build xpmclminer - Ubuntu 24.04 Bionic with AMD GPU(Experimental)

```sh
git clone https://github.com/primecoin/xpmminer.git
cd xpmminer
# Install dependencies
sudo apt install libgmp-dev libjansson-dev libcurl4-gnutls-dev libncurses5-dev libncursesw5-dev ocl-icd-opencl-dev libssl-dev
```

Then build miner:
```sh
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../src
make
#To bypass optimization issues, run the miner with the --disable-opt flag:
```

###  Start Mining

- **NVIDIA Users**:

  ```
  # Authenticated daemon/node RPC
  cd build/Cuda/
  ./xpmcuda --url <rpc-host>:<rpc-port> --user <rpc-user> --pass <rpc-password> --wallet <miner-address>
  
  # Unauthenticated daemon/node RPC or solo pool JSONRPC passthrough
  cd build/Cuda/
  ./xpmcuda --url <rpc-url> --wallet <miner-address>
  ```
  
- **AMD Users**:

  ```
  # Authenticated daemon/node RPC
  cd build/Hip/
  ./xpmhip --url <rpc-host>:<rpc-port> --user <rpc-user> --pass <rpc-password> --wallet <miner-address>
  
  # Unauthenticated daemon/node RPC or solo pool JSONRPC passthrough
  cd build/Hip/
  ./xpmhip --url <rpc-url> --wallet <miner-address>
  ```

## Manually build  xpmclient

### Building xpmclient (AMD OpenCL Version) on Ubuntu 24.04

This builds xpmclient.

⚠️ Important for Ubuntu 24.04: You must compile and patch the CLRX library first.

#### Step 1: Patch and Build CLRX

Create clrx_compatibility_fix.patch

```sh
diff --git a/clwrapper/CLWrapper.h b/clwrapper/CLWrapper.h
index 5d0eff90..b696e70b 100644
--- a/clwrapper/CLWrapper.h
+++ b/clwrapper/CLWrapper.h
@@ -1,3 +1,4 @@
+#include "cl_fix_compat.h"
 /*
  *  CLRadeonExtender - Unofficial OpenCL Radeon Extensions Library
  *  Copyright (C) 2014-2018 Mateusz Szpakowski
diff --git a/clwrapper/DispatchStruct.h b/clwrapper/DispatchStruct.h
index 83a6c13f..21e59d23 100644
--- a/clwrapper/DispatchStruct.h
+++ b/clwrapper/DispatchStruct.h
@@ -1,3 +1,4 @@
+#include "cl_fix_compat.h"
 /*
  *  CLRadeonExtender - Unofficial OpenCL Radeon Extensions Library
  *  Copyright (C) 2014-2018 Mateusz Szpakowski
diff --git a/clwrapper/cl_fix_compat.h b/clwrapper/cl_fix_compat.h
new file mode 100644
index 00000000..b609a8cf
--- /dev/null
+++ b/clwrapper/cl_fix_compat.h
@@ -0,0 +1,38 @@
+#ifndef CLRX_CL_FIX_COMPAT_H
+#define CLRX_CL_FIX_COMPAT_H
+
+// ---- Compatibility shim for OpenCL 3.x headers ----
+// Adds missing macros from OpenCL 1.1/1.2 era that CLRX requires
+
+#ifndef CL_EXT_SUFFIX__VERSION_1_0_DEPRECATED
+#define CL_EXT_SUFFIX__VERSION_1_0_DEPRECATED
+#endif
+#ifndef CL_EXT_SUFFIX__VERSION_1_1_DEPRECATED
+#define CL_EXT_SUFFIX__VERSION_1_1_DEPRECATED
+#endif
+#ifndef CL_EXT_SUFFIX__VERSION_1_1
+#define CL_EXT_SUFFIX__VERSION_1_1
+#endif
+#ifndef CL_EXT_SUFFIX__VERSION_1_2
+#define CL_EXT_SUFFIX__VERSION_1_2
+#endif
+#ifndef CL_EXT_PREFIX__VERSION_1_0_DEPRECATED
+#define CL_EXT_PREFIX__VERSION_1_0_DEPRECATED
+#endif
+#ifndef CL_EXT_PREFIX__VERSION_1_1_DEPRECATED
+#define CL_EXT_PREFIX__VERSION_1_1_DEPRECATED
+#endif
+#ifndef CL_API_SUFFIX__VERSION_1_1
+#define CL_API_SUFFIX__VERSION_1_1
+#endif
+#ifndef CL_API_SUFFIX__VERSION_1_2
+#define CL_API_SUFFIX__VERSION_1_2
+#endif
+#ifndef CL_API_PREFIX__VERSION_1_1_DEPRECATED
+#define CL_API_PREFIX__VERSION_1_1_DEPRECATED
+#endif
+#ifndef CL_TARGET_OPENCL_VERSION
+#define CL_TARGET_OPENCL_VERSION 120
+#endif
+
+#endif // CLRX_CL_FIX_COMPAT_H
```



```
# Install Dependencies
sudo apt install build-essential cmake libzmq3-dev protobuf-compiler libprotobuf-dev \
libcurl4-openssl-dev libgmp-dev libgmpxx4ldbl libjansson-dev ocl-icd-opencl-dev libssl-dev

# Clone CLRX Mirror
cd $HOME
git clone [https://github.com/CLRX/CLRX-mirror.git](https://github.com/CLRX/CLRX-mirror.git)
cd CLRX-mirror/

# Apply Patch and Build CLRX
git apply clrx_compatibility_fix.patch
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

#### Step 2: Build xpmclient

```sh
cd $HOME
git clone [https://github.com/primecoin/xpmclient.git](https://github.com/primecoin/xpmclient.git)
cd xpmclient
mkdir build && cd build
cmake ../src -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)

# Output executable: ./xpmclient
```



### Building xpmclient (CUDA Version) on Ubuntu 24.04

This builds `xpmclientnv`.

```sh
# Install Dependencies
sudo apt update
sudo apt-get install libzmq3-dev
sudo apt install -y protobuf-compiler libprotobuf-dev libcurl4-openssl-dev libgmp-dev libgmpxx4ldbl libjansson-dev ocl-icd-opencl-dev libssl-dev
# install CUDA
sudo apt install nvidia-cuda-toolkit
```



Then build xpmclientnv:
```sh
git clone https://github.com/primecoin/xpmclient.git
cd xpmclient
mkdir build && cd build
cmake ../src -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

⚙️ Configuration & Running

### 1. Edit Configuration

Edit `config.txt` in the same folder as your executable:

Perl

```sh
# 1. Edit the configuration file (config.txt)
# Set the mining mode: "solo" for solo mining, "pool" for pool mining
mode = "solo";

# 2. Configure the RPC connection (for solo mode)
rpcurl  = "127.0.0.1:9912";  # Replace with your node RPC URL
rpcuser = "your_rpc_username";  # Set in ~/.primecoin/primecoin.conf
rpcpass = "your_rpc_password";  # Set in ~/.primecoin/primecoin.conf

# 3. Set your wallet address (for rewards)
wallet  = "your_wallet_address";

```

### 2. Start Mining

- **NVIDIA Users**:

  ```
  ./xpmclientnv
  ```
  
- **AMD Users**:

  ```
  ./xpmclient
  ```