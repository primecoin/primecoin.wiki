This document is a guide to build Primecoin from source (branch master and dev0.16) on Ubuntu16.04.

### Build from branch master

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
./primecoind --daemon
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

#### Install dependencies
