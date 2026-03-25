This document is a guide to build and operate primecoin daemon from source code (branch master and dev0.16) on Ubuntu.


### Build from branch master

#### Install dependencies - Ubuntu 20.04/FocalFossa
```sh
sudo apt install build-essential
```
```sh
# OpenSSL
# Use libssl1.0-dev instead of libssl-dev
echo "deb http://security.ubuntu.com/ubuntu bionic-security main" | sudo tee -a /etc/apt/sources.list.d/bionic.list
sudo apt update
sudo apt install libssl1.0-dev
```
```sh
# Berkeley DB 4.8
cd ~/Downloads
wget -N http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
tar zxvf db-4.8.30.NC.tar.gz
cd db-4.8.30.NC
# Patch Berkeley DB 4.8
sed -i s/__atomic_compare_exchange/__atomic_compare_exchange_db/g dbinc/atomic.h
sed -i s/atomic_init/atomic_init_db/g dbinc/atomic.h mp/mp_region.c mp/mp_mvcc.c mp/mp_fget.c mutex/mut_method.c mutex/mut_tas.c
cd build_unix
mkdir -p build
BDB_PREFIX=/usr/local
../dist/configure --enable-cxx --prefix=$BDB_PREFIX
make
sudo make install
```
```sh
# Boost < 1.70 - FocalFossa has boost 1.71 which is incompatible
cd ~/Downloads
wget https://cyfuture.dl.sourceforge.net/project/boost/boost/1.64.0/boost_1_64_0.tar.gz
tar zxvf boost_1_64_0.tar.gz
cd boost_1_64_0
./bootstrap.sh --prefix=/usr/local
./b2
sudo ./b2 install
# Remember to set BOOST_INCLUDE_PATH and BOOST_LIB_PATH before making primecoind
export BOOST_LIB_PATH=/usr/local/lib
export BOOST_INCLUDE_PATH=/usr/local/include
```

#### Install dependencies - Ubuntu 18.04/BionicBeaver
```sh
# install libssl1.0-dev instead of libssl-dev
sudo apt install libssl1.0-dev
```
Rest see below.

#### Install dependencies - Ubuntu 16.04/XenialXerus

```
sudo apt-get install build-essential
sudo apt-get install libssl-dev
sudo apt-get install libboost-all-dev
```
```sh
sudo apt-add-repository ppa:bitcoin/bitcoin
sudo apt update
sudo apt install libdb4.8-dev
sudo apt install libdb4.8++-dev
```
#### To build
After successfully installing all dependencies:

```sh
cd primecoin/src
make primecoind -f makefile.unix USE_UPNP=
```

Add the following two lines to *~/.primecoin/primecoin.conf* 
```
rpcuser=primecoinrpc
rpcpassword=<somepassward>
```

#### Starting Primecoin service
Then start Primecoin with
```sh
./primecoind -daemon
```

#### Some commands you may use

To run Primecoin, enter the following command, which will run the Primecoin daemon in the background and have it running after you exit the terminal.

```
./primecoind -daemon
```

To get a list of commands type:
```
./primecoind help
```

To get help with a command type:
```
./primecoind help [command]
```

To stop the daemon type:
```
./primecoind stop
```

To get your mining status type:
```
./primecoind getmininginfo
```

To get your balance type (tells how much Primecoin you have in your wallet):
```
./primecoind getbalance
```

To see your transactions (including rewards for generating) type:
```
./primecoind gettransactions
```

To send primecoins to another address type:
```
./primecoind sendtoaddress [address] [amount] "[comment]"
```

For example:
```
./primecoind sendtoaddress AGx4qUkpKGLtBAib7AwzMyvRRFWChfnSdC 1 "Thanks for your help with setting up Primecoin"
```

### Build from branch dev0.16

#### Install dependencies - Ubuntu 18.04 BionicBeaver

```sh
sudo apt install build-essential autoconf libevent-dev
sudo apt-add-repository universe
sudo apt update
sudo apt install libboost-all-dev
```
Note, current bignum code is incompatible with libssl1.1, so using libssl-dev would not work.
```
sudo apt install libssl1.0-dev
```
```
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt update
sudo apt install libdb4.8-dev libdb4.8++-dev
```

#### Install dependencies - Ubuntu 16.04 XenialXerus

```sh
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3
sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev
sudo apt-get install libboost-all-dev
```
```
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev
```

#### To build
After successfully installing all dependencies:

```sh
git checkout dev0.16
# switch to branch dev0.16
./autogen.sh
./configure
make
```

#### Starting Primecoin service
Then start Primecoin with
```sh
cd primecoin/src
./primecoind -daemon
```

#### Some commands you may use

To run Primecoin, enter the following command, which will run the Primecoin daemon in the background and have it running after you exit the terminal.

```
./primecoind -daemon
```

To get a list of commands type:
```
./primecoin-cli help
```
To get help with a command type:
```
./primecoin-cli help [command]
```

To stop the daemon type:
```
./primecoin-cli stop
```

To get block info:
```
./primecoin-cli getblockchaininfo
```

### Operating primecoin explorer nodes (branch dev0.16 only)

Primecoin daemon can operate as a light-weight explorer node answering transaction history queries. In dev0.16 branch the rpc commands `searchrawtransactions` and `getaddressbalance` have been enabled for this feature. The branch is still in development and testing as of May 2019, so please refrain from using it for production purposes.

First build the daemon according to the instructions with dev0.16 branch.

```
primecoind -daemon -txindex -addrindex
```

This starts the daemon in the explorer mode. Note you need to redownload blockchain from start to build the indexes. You can query transaction history and balance of any given address via:

```
primecoin-cli searchrawtransactions <address>
primecoin-cli getaddressbalance '{"addresses": ["<address>"]}'
```

To accept non-local client access from Internet via jsonrpc, append to the configuration file as the following. Open incoming port 9912 on firewall if needed.

```
# First stop the running daemon
primecoin-cli stop

cd primecoin
share/rpcauth/rpcauth.py xpm
# The above generates the rpcauth configuration with user name 'xpm' and a randomly
# generated password. The line starts with 'rpcauth=...' should be copied into the
# configuration file below

cat >> ~/.primecoin/bitcoin.conf <<EOF
>
> rpcallowip=0.0.0.0/0
> rpcauth=<from-output-of-rpcauth-tool-above>
>EOF

# Start daemon now with both indexes
primecoind -daemon -txindex -addrindex
```

These steps generate a `rpcauth` configuration setting containing the username `xpm` and a randomly generated password for your configuration file. The configuration file currently is still `bitcoin.conf` (yes this will be fixed) in the data directory (default `$HOME/.primecoin`).

You can test the jsonrpc http connection e.g.

```
curl --user xpm:<password> --data-binary '{"jsonrpc": "1.0", "id": "curltext", "method": "searchrawtransactions", "params": ["<address>"] }' -H 'content-type: text/plain;' http://<ip>:9912
curl --user xpm:<password> --data-binary '{"jsonrpc": "1.0", "id": "curltext", "method": "getaddressbalance", "params": ["{\"addresses\": [\"<address>\"]}"] }' -H 'content-type: text/plain;' http://<ip>:9912
```

### Build primecoind on NixOS

#### Install toolchain
```sh
nix-env -iA gcc gnumake

$ gcc --version
gcc (GCC) 11.3.0

$ make --version
GNU Make 4.3
```

#### Install dependencies
```sh
# Boost 1.60
nix-env -qaP boost
nix-env -iA boost160
# boost <=1.64 should be compatible, >=1.68 not compatible
export BOOST_INCLUDE_PATH=/nix/store/0zn3zax1mp62d2al0sqphlswzlr5v88r-boost-1.60.0-dev/include
export BOOST_LIB_PATH=/nix/store/rd73nzv3bxwz9pn9qr9xg3kb7ss3k52x-boost-1.60.0/lib
```

```sh
# Openssl 1.0.2
export NIXPKGS_ALLOW_INSECURE=1
nix-env -iA openssl_1_0_2 -f https://github.com/NixOS/nixpkgs/archive/d1c3fea7ecbed758168787fe4e4a3157e52bc808.tar.gz
export OPENSSL_INCLUDE_PATH=/nix/store/zamp51kqhy9n2n8ka8gqx3vnd01ilww9-openssl-1.0.2u-dev/include
export OPENSSL_LIB_PATH=/nix/store/jnj160kffn2vm55vcw35i1dpky0rb0m1-openssl-1.0.2u/lib
```

```sh
# Openssl 1.0.2 from github source (alternative way)
cd ~/Downloads
git clone https://github.com/openssl/openssl
cd openssl
git checkout OpenSSL_1_0_2u
./config --prefix=~/.local --openssldir=~/.local/openssl
make
make install
export OPENSSL_INCLUDE_PATH=~/.local/include
export OPENSSL_LIB_PATH=~/.local/lib
```

```sh
# Berkeley DB 4.8.30
# nix-env -iA db4 -f https://github.com/NixOS/nixpkgs/archive/6adf48f53d819a7b6e15672817fa1e78e5f4e84f.tar.gz
nix-env -iA nixos.db4
export BDB_INCLUDE_PATH=/nix/store/fhx8glcbkwys1mvadpp3xx8bbnri7ill-db-4.8.30-dev/include
export BDB_LIB_PATH=/nix/store/2hl7x7m06qqni73awwmqvw0cggg288kz-db-4.8.30/lib
export BDB_LIB_PATH=/nix/store/cr8hkp5lgmsf82x6db3zxxv2sm00by5n-db-4.8.30/lib
# Found two builds on nixos? since there were two patches,
# can try the alternative build from source to make sure. 
```

```sh
# Berkeley DB 4.8.30 from oracle source (alternative way)
cd ~/Downloads
wget -N http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
tar zxvf db-4.8.30.NC.tar.gz
cd db-4.8.30.NC
# Patch Berkeley DB 4.8
sed -i s/__atomic_compare_exchange/__atomic_compare_exchange_db/g dbinc/atomic.h
sed -i s/atomic_init/atomic_init_db/g dbinc/atomic.h mp/mp_region.c mp/mp_mvcc.c mp/mp_fget.c mutex/mut_method.c mutex/mut_tas.c
cd build_unix
mkdir -p build
BDB_PREFIX=~/.local
../dist/configure --enable-cxx --prefix=$BDB_PREFIX
make
make install
export BDB_INCLUDE_PATH=~/.local/include
export BDB_LIB_PATH=~/.local/lib
```

```sh
# Zlib
nix-env -iA zlib
export ZLIB_LIB_PATH=/nix/store/4xqki8nyafl26w2p71w988djvfmfz4x1-zlib-1.2.13/lib
```

#### Build primecoind
```sh
cd ~/Downloads
git clone https://github.com/primecoin/primecoin
cd primecoin/src
# Patch makefile for zlib
sed -i "s/\$(OPENSSL_LIB_PATH)/\$(OPENSSL_LIB_PATH) \$(ZLIB_LIB_PATH)/g" makefile.unix
# Build
make primecoind -f makefile.unix USE_UPNP=
```

## Build the branch primecoin-0.16.3 in Ubuntu24.04

### Building with Nix & Devenv
1. Prerequisites

First, install the Nix package manager and Devenv by following the [official Getting Started guide](https://devenv.sh/getting-started/).

2. Clone the Repository

```sh
# 1. Clone the repository and checkout the specific branch
git clone -b primecoin-0.16.3 https://github.com/primecoin/primecoin.git
cd primecoin

# 2. Enter the development shell
# Note: The first run will download necessary toolchains; this may take several minutes.
devenv shell

# 3. Compile the project
# This triggers the 'build' script defined in your devenv.nix configuration.
build

# ---------------------------------------------------------
# 4. Service Management (Choose one of the following)
# ---------------------------------------------------------

# Option A: Manage via devenv (Recommended)
# This uses Process Compose to start the daemon and provides a real-time log viewer.
devenv up

# Option B: Manual background execution (Traditional)
# Use this if you only need the daemon running silently in the background.
cd src
./primecoind -daemon
```


### Manual construction install dependencies - Ubuntu 24.04

```sh
sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3
sudo apt-get install libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev
sudo apt-get install libboost-all-dev
```

```sh
# Berkeley DB 4.8
cd ~/Downloads
wget -N http://download.oracle.com/berkeley-db/db-4.8.30.NC.tar.gz
tar zxvf db-4.8.30.NC.tar.gz
cd db-4.8.30.NC
# Patch Berkeley DB 4.8
sed -i s/__atomic_compare_exchange/__atomic_compare_exchange_db/g dbinc/atomic.h
sed -i s/atomic_init/atomic_init_db/g dbinc/atomic.h mp/mp_region.c mp/mp_mvcc.c mp/mp_fget.c mutex/mut_method.c mutex/mut_tas.c
cd build_unix
mkdir -p build
BDB_PREFIX=/usr/local
../dist/configure --enable-cxx --prefix=$BDB_PREFIX CFLAGS="-Wno-error=implicit-function-declaration -Wno-error=implicit-int"
make
sudo make install
```

```sh
# Boost < 1.70 - FocalFossa has boost 1.71 which is incompatible
cd ~/Downloads
wget https://cyfuture.dl.sourceforge.net/project/boost/boost/1.64.0/boost_1_64_0.tar.gz
tar zxvf boost_1_64_0.tar.gz
cd boost_1_64_0
./bootstrap.sh --prefix=/usr/local
./b2
sudo ./b2 install
# Remember to set BOOST_INCLUDE_PATH and BOOST_LIB_PATH before making primecoind
export BOOST_LIB_PATH=/usr/local/lib
export BOOST_INCLUDE_PATH=/usr/local/include
```

```sh
# Openssl 1.0.2
cd /usr/local/src/
wget https://github.com/openssl/openssl/releases/download/OpenSSL_1_0_2u/openssl-1.0.2u.tar.gz
tar xzvf openssl-1.0.2u.tar.gz
cd openssl-1.0.2u
sudo ./config --prefix=/usr/local/ssl --openssldir=/usr/local/ssl shared zlib
sudo make
sudo make test
sudo make install_sw
```

#### To build
After successfully installing all dependencies:

```sh
#Pay attention to using gcc 10
git clone -b primecoin-0.16.3 https://github.com/primecoin/primecoin.git
cd primecoin

 ./autogen.sh 
 
 ./configure CXXFLAGS="-I$BOOST_INCLUDE_PATH -I/usr/local/ssl/include" LDFLAGS="-L$BOOST_LIB_PATH -L${BDB_PREFIX}/lib/ -L/usr/local/ssl/lib -L/usr/local/src/openssl-1.0.2u/lib" CPPFLAGS="-I/usr/local/ssl/include -I${BDB_PREFIX}/include/ -I$BOOST_INCLUDE_PATH" --with-boost-libdir=$BOOST_LIB_PATH
 
 make
 
 #Create a soft connection to resolve the problem that libcrypto.so.1.0.0 cannot be found
 
sudo ln -s /usr/local/ssl/lib/libcrypto.so.1.0.0 /usr/lib/x86_64-linux-gnu/libcrypto.so.1.0.0

```
#### build qt
```sh
sudo apt install -y qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libqt5gui5t64 libqt5core5t64 libqt5dbus5t64 qttools5-dev qttools5-dev-tools libqt5network5t64 libqt5widgets5t64 libqt5test5t64

cd primecoin

 ./autogen.sh 
 
 ./configure CXXFLAGS="-I$BOOST_INCLUDE_PATH -I/usr/local/ssl/include" LDFLAGS="-L$BOOST_LIB_PATH -L${BDB_PREFIX}/lib/ -L/usr/local/ssl/lib -L/usr/local/src/openssl-1.0.2u/lib" CPPFLAGS="-I/usr/local/ssl/include -I${BDB_PREFIX}/include/ -I$BOOST_INCLUDE_PATH" --with-boost-libdir=$BOOST_LIB_PATH --with-gui=qt5

make -j$(nproc)
```

## Notes on getting gitian builds up and running using Docker:

These instructions distilled from:
  https://docs.docker.com/install/linux/docker-ce/ubuntu/
  https://docs.docker.com/docker-for-mac/install/

... see there for complete details.


Here's a description of eXtremal's setup on ubuntu 16.04 and 18.04:

1. Prepare root directory for build
2. git clone https://github.com/devrandom/gitian-builder.git
   appy patch https://pastebin.com/AUtfxVsi

```sh
diff --git a/bin/make-base-vm b/bin/make-base-vm
index a0967ad..a636485 100755
--- a/bin/make-base-vm
+++ b/bin/make-base-vm
@@ -201,6 +201,7 @@ if [ $DOCKER = "1" ]; then
 FROM $base_image

 ENV DEBIAN_FRONTEND=noninteractive
+RUN rm /etc/apt/sources.list.d/ubuntu-esm-infra-trusty.list
 RUN echo 'Acquire::http { Proxy "$MIRROR_BASE"; };' > /etc/apt/apt.conf.d/50cacher
 RUN apt-get update && apt-get --no-install-recommends -y install $addpkg
```

3. git clone https://github.com/primecoin/primecoin -b primecoin-0.16.3
4. Obtain MacOSX10.11.sdk.tar.gz as described in README https://github.com/primecoin/primecoin/blob/primecoin-0.16.3/doc/README_osx.md
   MacOSX10.11.sdk.tar.gz needs to be put in gitian-builder/inputs/
5. Install docker https://docs.docker.com/install
   6, sudo apt-get install apt-cacher-ng
6. Create VM (run from gitian-builder root directory): bin/make-base-vm --suite trusty --arch amd64 --docker
7. Build primecoin (run from root build directory): primecoin/contrib/gitian-build.sh --build -c -j 8 -m 11000 eXtremal primecoin-0.16.3
   
Where is:
   -j N: Parallel build using N threads
   -m M: Memory limit in megabytes