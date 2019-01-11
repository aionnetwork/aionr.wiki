* [RPC APIs and Providers](#rpc-apis-and-providers)
* [Web3](#web3)
* [Genesis File](#gensis-file)
* [Import Accounts](#import-accounts)
* [Mining](#mining)

## RPC APIs and Providers
### APIs
Rust Aion Kernel supports all the APIs Aion Kernel provided. [JSON-RPC APIs Rust vs Java](./JSON-RPC-APIs-Rust-Kernel-vs-Java-Kernel) page provides more details.

### Providers
Rust Aion Kernel and Aion Kernel both opens port 8545(default) for HTTP request. Rust Aion Kernel opens port 8546 for WebSocket and $BASE/jsonrpc.ipc for IPC connections.

## Web3
Rust Aion Kernel is compatible with [Aion-Web3](https://github.com/aionnetwork/aion_web3)

## Genesis File
See [Genesis Spec](./Genesis-(Spec)) wiki page.

## Import Accounts
### Import from Aion Kernel keystores
To import local aion keystores into Rust Kernel, go to Rust Kernel directory and enter:
```bash
./aion account import <path/to/keystore/files>
```
And you can find imported keystore files in `$BASE/keys/<chainname>`

### Import from private keys
To import private keys into Rust Kernel, go to Rust Kernel directory and enter:
```bash
./aion account import-by-key <private key>
```

## Mining
To get mining rewards, an author need to add into config.toml file.
```toml
[mining]
author = "an aion account where the rewards go"
```
Rust Kernel does not contain an internal miner. External Miner for Rust Kernel can be downloaded on [Release page](../releases). This miner is recommended for testing purpose. The default stratum port for Rust Kernel is 8008.
```bash
./aionminer -l <IP>:<PORT> -t <cpu threads>
```
Rust Kernel also supports Aion solo mining pool.
