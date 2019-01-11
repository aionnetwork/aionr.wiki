# Build Rust Kernel

## System Requirements and Dependencies:
* Operating System
	* Ubuntu 16.04 or a later version
	* macOS 10.12 or a later version. *MacOS is only supported for DApp developmemt; there is no garauntee of its performance as an Aion Node.*


* Dependent tools and libraries
  + Ubuntu
```bash
	sudo apt update
	sudo apt install g++ gcc libzmq3-dev libjsoncpp-dev python-dev libudev-dev llvm-4.0-dev cmake wget curl git pkg-config lsb-release
	
	## libboost 1.65.0
	# Ubuntu 18.04
	sudo apt install libboost-all-dev

	# Ubuntu 16.04
	wget https://dl.bintray.com/boostorg/release/1.65.1/source/boost_1_65_1.tar.bz2
	tar xf boost_1_65_1.tar.bz2
	cd boost_1_65_1
	./bootstrap.sh --libdir=/usr/lib/x86_64-linux-gnu/
	./b2
	sudo ./b2 install

	# Rust 1.28.0
	curl https://sh.rustup.rs -sSf | sh -s -- --default-toolchain 1.28.0 --default-host x86_64-unknown-linux-gnu
  	source $HOME/.cargo/env
```
*  + macOS
```bash
	# install Homebrew
	/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

	# install dependencies
	brew install llvm@4 make cmake boost@1.60 zmq pkg-config
	export BOOST_ROOT=/usr/local/opt/boost@1.60
	# install Rust 1.28.0
	curl https://sh.rustup.rs -sSf | sh -s -- --default-toolchain 1.28.0
	source $HOME/.cargo/env
```

*  - protobuf(Optional)
  Only if you want to modify wallet protobuf message, then you should install Google Protobuf. Make sure protoc is in PATH environment.

## Source Code
Download source code from [Release page](../../releases) or clone the repository:``` git clone http://github.com/aionnetwork/aionr.git ```

## Build Kernel
In aion_rust directory, run:
```./scripts/package.sh <Users_Defined_Package_Name>``` to compile code, package the executable binary, settings and quick run scripts into `aionr/package/<Users_Defined_Package_Name>` directory, and compress the directory into `<Users_Defined_Package_Name>.tar.gz` archive.

The new package should in the directory structure like below:
```bash
package/
└── <Users_Defined_Package_Name>/
    ├── aion                      # the executable binary 

    ├── custom                    # custom(solo) network setting directory
    │   ├── custom.json           # custom(solo) network genesis block file
    │   └── custom.toml           # custom(solo) network configuration
    ├── custom.sh                 # custom(solo) network quick launch script

    ├── mainnet                   # mainnet network setting directory
    │   ├── mainnet.json          # mainnet network genesis block file
    │   └── mainnet.toml          # mainnet network configuration
    ├── mainnet.sh                # mainnet network quick launch script

    ├── mastery                   # mastery network setting directory
    │   ├── mastery.json          # mastery network genesis block file
    │   └── mastery.toml          # mastery network configuration
    └── mastery.sh                # mastery network quick launch script
```

## Launch Rust Kernel
Go to `package/<Users_Defined_Package_Name>`, and go to [User Manual](../User-Manual#launch-rust-kernel).

## Configuration and Genesis File Locations
The configuration and genesis files are generated under each network folder in `aionr/package/<Users_Defined_Package_Name>`.