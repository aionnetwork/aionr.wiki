* [System Requirements](#system-requirements)
* [Dependent Libraries](#dependent-libraries)
* [Kernel](#kernel)
* [Configures](#configures)
  * [Data Location](#data-location)
  * [Peer Connection](#peer-connection)
  * [JSON RPC Configuration](#json-rpc-configuration)
* [Accounts](#accounts)
* [Launch Rust Kernel](#launch-rust-kernel)
  * [Launch Rust Kernel with a Specific Network](#launch-rust-kernel-with-a-specific-network)
  * [Launch Rust Kernel with a Specific Chain](#launch-rust-kernel-with-a-specific-chain)
* [Mining](#mining)
  * [Miner for Rust Kernel](#miner-for-rust-kernel)
  * [Mining Pool](#mining-pool)
* [Use Aion Rust](#use-aion-rust)
  * [JSON RPC APIs](#json-rpc-apis)
  * [Web3](#web3)
  * [Desktop Wallet](#desktop-wallet)
* [External Sources](#external-sources)

# AION RUST KERNEL

## System Requirements:
* Ubuntu 16.04 or a later version
* macOS 10.12 or a later version is also supported, but not recommended.

## Dependent Libraries:
* g++, gcc
* libboost-all-dev: version 1.65.0
* libzmq3-dev
* libjsoncpp-dev 
* python-dev
* libudev-dev
* llvm-4.0-dev

### For Ubuntu 18.04
Install dependencies:
```bash
sudo apt update
sudo apt install g++ gcc libzmq3-dev libjsoncpp-dev python-dev libudev-dev libboost-all-dev llvm-4.0-dev 
```
### For Ubuntu 16.04
Install dependencies:
```bash
sudo apt update
sudo apt install g++ gcc libzmq3-dev libjsoncpp-dev python-dev libudev-dev llvm-4.0-dev

# Ubuntu 16.04 repository only have libboost-1.58 while Aion Rust Kernel requires libboost-1.65.0.
# To build the correct version libboost in the system, run the following command:
sudo apt install wget lbzip2 cmake

# Get the source code libboost 1.65.1
wget https://dl.bintray.com/boostorg/release/1.65.1/source/boost_1_65_1.tar.bz2
tar xf boost_1_65_1.tar.bz2
cd boost_1_65_1

# Configure the library destination folder and install libboost 1.65.1
./bootstrap.sh --libdir=/usr/lib/x86_64-linux-gnu/
./b2
sudo ./b2 install
```
### For macOS
Homebrew is required to install dependencies
```bash
# install Homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
# install dependencies
brew install llvm@4 make cmake boost@1.60 zmq  
# notes: the latest version boost provided by Homebrew is 1.60
# add BOOST_ROOT to $HOME/.profile
export BOOST_ROOT=/usr/local/opt/boost@1.60
```

## Kernel
* Downloaded binary file based on OS from our [Release Page](https://github.com/aionnetwork/aionr/releases).

Or

* To build the Kernel from source code, please checkout [Build Rust Kernel](https://github.com/aionnetwork/aionr/wiki/Build-Rust-Kernel) for details.

## Configures
### Data Location
The release packages come with the configure toml files and genesis files for Mainnet, Mastery, and other network. If Rust Kernel first starts without any option, it will generate a hidden BASE directory `$HOME/.aion` and the default configuration file `config.toml` connecting to Mainnet. The .aion BASE contains with 
 * cache - the cache data of Rust Kernel
 * chains - the database of each chain
 * keys - the accounts of each chain

To relocate the base directory, edit config.toml:
```toml
  [aion]
  base_path = "new/location/path"
```

### Peer Connection
The default config will auto assign a peer ID on the first boot, and will continue to use that ID afterwards. If you want to generate a custom ID, you can manually enter a valid peer ID into the config file. Peer ID can be changed any point.

Edit config.toml to meet your needs:
```toml
  [network]
# if local_node = "p2p://00000000-0000-0000-0000-000000000000@0.0.0.0:30303"
# kernel will generate a random peer ID. If you can change it to a valid peer ID at anytime.
# - IP: the public ip address
# - PORT: the port where other nodes listen on
  local_node = "p2p://PeerID@IP:PORT"

# boot_nodes are the peer node list. 
# Each node will be present in a string "p2p://NodeID@IP:PORT"
  boot_nodes = []

# ip_black_list list the suspicious ip addresses
  ip_black_list = []
```
**Notes:** If you just want start a single node without connecting any other node, leave `boot_nodes` field to an empty array.

### JSON RPC Configuration
Aion Rust support JSON RPC via HTTP, Websocket and IPC. 
```toml
  [rpc]           # HTTP JSON RPC configures
  disable = false # Disable HTTP JSON RPC option
  port = 8545     # default port
  apis = ["all"]  # possible values: all, safe, web3, eth, stratum, net, personal, rpc

  [websockets]    # websocket JSON RPC configures
  disable = false # Disable websocket option
  port = 8546     # default port
  apis = ["all"]  # possible values: all, safe, web3, eth, stratum, net, personal, rpc, pubsub

  [ipc]           # ipc JSON RPC configures
  disable =false  # Disable IPC option
  path = "$BASE/jsonrpc.ipc" # default ipc file 
  apis = ["all"]  # possible values: all, safe, web3, eth, stratum, net, personal, rpc, pubsub
```
To find the complete configuration options, see [Aion Rust Configuration](./CMD-&-Config).

## Accounts:

Aion Rust Kernel allows users to do simple accounts managements through CLI. Go the Kernel binary directory. *If you build the Kernel from the source code, please direct to `aion_rust/package/<User_Defined_Package_Name>`.*

To manage a specific network or a specific chain, use `--config` or `--chain` options in commands; otherwise, the Kernel will perform the operations on Mainnet by default.
1. create account from CLI
```bash
# In aion_rust package folder, enter
./aion [options] account new

# e.g  create an account in Mastery network
./aion --config=mastery/mastery.toml account new
```
2. import accounts from existing aion keystore files
```bash
# In aion_rust package folder, enter
./aion [options] account import <path/to/keystore/files>

# e.g. import accounts from Mastery network into custom network
./aion --config=custom/custom.toml account import $HOME/.aion/keys/mastery/*
```
3. import account from private keys
```bash
# In aion_rust package folder, enter
./aion [options] account import-by-key <private key>
# e.g. import a private key into Mainnet network with a custom chain
./aion --chain=path/to/custom/genesis.json account import-by-key <private key>
```
For more accounts importing examples, check [Importing Accounts](./Importing-Accounts) wiki page.

## Launch Rust Kernel

The binary package contains:
```bash
<package directory>/
  ├── aion                      # the executable binary 

  ├── custom                    # custom(solo) network setting directory
  │   ├── custom.json           # custom(solo) network genesis block file
  │   └── custom.toml           # custom(solo) network configuration
  ├── custom.sh                 # custom(solo) network quick launch script

  ├── mainnet                   # mainnet network setting directory
  │   ├── mainnet.json          # mainnet network genesis block file
  │   └── mainnet.toml          # mainnet network configuration
  ├── mainnet.sh                # mainnet network quick launch script

  ├── mastery                   # mastery network setting directory
  │   ├── mastery.json          # mastery network genesis block file
  │   └── mastery.toml          # mastery network configuration
  └── mastery.sh                # mastery network quick launch script
```

In package directory, to run:
```bash
./aion [options]
```
### Launch Rust Kernel with a Specific Network
Configuration file defines a network id, its boot node, and its chain(genesis block file):
```toml
[aion]
chain = "path/to/genesis.json"  # If chain is undefined, Kernel uses the default (mainnet) genesis file instead.

[network]
net_id = 32
boot_nodes = []
```

Switching a configuration file changes the connecting network.
* To launch Rust Kernel for Mainnet:
  * `./aion` launches with default settings and will create config.toml in $BASE(`$HOME/.aion`) directory if no config.toml exists. 
  * **OR** use the quick run script: `./mainnet.sh` 
  * **OR** use `--config` option and the configuration file in the package: `./aion --config=mainnet/mainnet.toml`

* To launch Rust Kernel for Mastery:
  * Use the quick run script: `./mastery.sh` 
  * **OR** use `--config` option and the configuration file in the package: `./aion --config=mastery/mastery.toml`

* To launch Rust Kernel for a customed network:
  * Use the quick run script: `./custom.sh` 
  * **OR** use `--config` option and the configuration file in the package: `./aion --config=custom/custom.toml`


### Launch Rust Kernel with a Specific Chain
A chain file defines the [genesis block](./Genesis-(Spec)) of each chain. It also defines the data directory name:
```json
"dataDir": "yourDirName"
```
After you launch Kernel with the chain file, Kernel will create new data directories with the given name under the `$BASE/chains` and `$BASE/keys`:
```bash
.aion
├── cache
│   └── yourDirName
├── chains
│   └── yourDirName
└── keys
    └── yourDirName
```

To switch a chain on Kernel Launching:
```bash
./aion [--config=path/to/a/config.toml] --chain=path/to/new/chain.json
```
`--chain` option overwrites the `chain` field in config.toml.
**Notes:** *`--config`, `--chain` and `chain` field in the configuration file take the absolute path and the relative path from the directory you launching the Kernel.*

To check all options of Rust Kernel, run ` ./aion -h `, or visit [Aion Rust Kernel Command Line Interface](./CMD-&-Config). **The quick run scripts of each network also support CLIs.**

*Notes:Command line options will overwrite the fields in the configuration.*

More Examples:[Kernel Deployment Examples](./Kernel-Deployment-Examples)

## Mining
Unlike [Java Kernel](https://github.com/aionnetwork/aion), Aion(Rust) Kernel do not have an internal miner. In order to allow miners/mining pool connections, Rust Kernel requests an author by launching Kernel with `--author=<an aion account where the rewards go>`, Or add author under cofiguration mining section:
```toml
[mining]
author = "an aion account where the rewards go"
```
Aion(Rust) Kernel only reseals the local transactions by default. To seal the transactions from other nodes, edit configuration:
```toml
[mining]
reseal_on_txs = "all"   #reseal all the transactions from both the local node and the external nodes
# OR
reseal_on_txs = "ext"   #reseal only the transactions from the external nodes
```
check all `reseal_on_txs` options in [CMD-&-Config](./CMD-&-Config#reseal-on-txs).

### Miner for Rust Kernel
External Miner for Rust Kernel can be downloaded on [Release page](../releases). This miner is recommended for testing purpose. The default stratum port for Rust Kernel is 8008. You can edit it in Configuration:
```toml
[stratum]
port = 8008
```
Rust compatible Miner launch options:
```
# Aion Reference Miner
Options:
  -h [ --help ]                   Print help messages
  -l [ --location ] arg           Stratum server:port
  -u [ --username ] arg           Username (Aion Addess)
  -a [ --apiPort ] arg            Local port (default 0 = do not bind)
  -d [ --level ] arg              Debug print level (0 = print all, 5 = fatal 
                                  only, default: 2)
  -b [ --benchmark ] [=arg(=200)] Run in benchmark mode (default: 200 
                                  iterations)
  -t [ --threads ] arg            Number of CPU threads
  -e [ --ext ] arg                Force CPU ext (0 = SSE2, 1 = AVX, 2 = AVX2)
  --ci                            Show CUDA info
  --cv arg                        CUDA solver (0 = djeZo, 1 = tromp, default=1)
  --cd arg                        Enable mining on spec. devices
  --cb arg                        Number of blocks (per device)
  --ct arg                        Number of threads per block (per device)
```
```bash
# example of aionminer connecting to local Kernel using 1 thread:
./aionminer -l 127.0.0.1:8008 -t 1
```

### Mining Pool
Launching Kernel with stratum module enabled can allow mining pool to connect to the Kernel. Open config.toml file and make sure `stratum` or `all` is included in rpc apis, like this:
```toml
[rpc]
apis = ["stratum"]  
# Or apis = ["all"]
```
Checkout our [Aion doc pages](https://docs.aion.network/docs/mining-pools) to see the mining pools we supports.

## Use Aion Rust

### JSON RPC APIs

Rust Kernel supports eth_*, web3_*, net_*,and personal_* APIs in [Aion Kernel(Java)](https://github.com/aionnetwork/aion). Besides these, Rust Kernel also supports pub_sub methods through websocket and ipc. 

### Web3
Aion Rust Kernel is compatible with [Aion Web3](aionnetwork/aion-web3).

### Desktop Wallet
Aion Rust also supports [Aion Desktop Wallet](https://github.com/aionnetwork/Desktop-Wallet). To open the port 8547 for Aion Wallet,
* Start Kernel with ``` --enable-wallet ``` option
* Or edit configuration file
 ```toml
 [wallet]
 disable = false
 ```
The instruction of Aion Wallet, please see [Desktop Wallet](https://github.com/aionnetwork/Desktop-Wallet).

## External Sources
* [Aion Kernel (Java)](https://github.com/aionnetwork/aion) -- Aion Network Kernel Java implementation