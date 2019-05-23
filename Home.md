# Welcome to the AionR wiki!
This wiki is a guide to using the Aion blockchain network with AionR.

## Modules
The AionR is Rust based implementation. The code structure of AionR is:
* **[aion]** - the main work-flow of AionR kernel from launching to termination
* **[core]** - the AionR core functionality interface
* **[db]**   - the AionR database implementation
* **[equihash]** - the equihash library
* **[json]** - the library to process json related data
* **[keystore]** - the tool that mananges keystore
* **[local-store]** - the library to holding local transaction caches
* **[machine]** - generalization of a state machine for a consensus engine
* **[pb-api]** - Aion Desktop Wallet related APIs implementation
* **[rpc]** - HTTP, WebSocket, and IPC jsonRPC implementation
* **[scripts]** - development and testing related scripts
* **[stratum]** - the stratum implementation for customed miner
* **[sync]** - peer-to-peer, node sync implementation
* **[util]** - utility tools
* **[vms]**  - fastVM, solidity compiler and AVM

## Resources
This wiki also contains documentation on:
* [User Manual](./User-Manual) - the general guideline of AionR 
* [Build AionR Kernel](./Build-Rust-Kernel) - the steps to build AionR from Source code
* [Genesis Block](./Genesis-(Spec)) - the gensis block field specifications
* [Command Line Interface & Configuration](./CMD-&-Config) - CLI and configuration file document
* *Tutorials* - Check out the Tutorials section on the right. They can help you get familiar with AionR.
* [AVM](https://docs.aion.network/docs/aion-virtual-machine) - Introduction to AVM and AVM contract tutorials.