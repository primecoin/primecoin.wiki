This document is a guide to build Primecoin from source (branch master and dev0.16) on Ubuntu.

### Build from branch master (Ubuntu 16.04)

#### Install dependencies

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

### Build from branch dev0.16 (Ubuntu 16.04)

#### Install dependencies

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

### Build from branch dev0.16 (Ubuntu 18.04)

#### Install dependencies

```sh
sudo apt install build-essential autoconf libevent-dev
sudo apt-add-repository universe
sudo apt update
sudo apt install libboost-all-dev
```
Note, current bignum code is not compatible with libssl1.1, so using libssl-dev might not work.
```
sudo apt install libssl1.0-dev
```
```
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt update
sudo apt install libdb4.8-dev libdb4.8++-dev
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