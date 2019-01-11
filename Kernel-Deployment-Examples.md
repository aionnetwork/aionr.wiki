After setup the system environment, you can get Aion Rust Kernel binary package from [Release Page](../release), including:
* an executable binary file: aion
* configuration examples: [network_name]/[network_name].toml
* and genesis example files: [network_name]/[network_name].json

## First Execution on Default Network: mainnet
Launching Aion Rust Kernel without any options will use interval mainnet configurations to generate default config.toml in $BASE($HOME/.aion) directory and use it to connect to mainnet. Here are the logs after launching Kernel:
```bash
user@xxx:kernel/binary/dir$ ./aion
Create config file /home/xxx/.aion/config.toml, you can modify it if needed
Loading config file from /home/xxx/.aion/config.toml
2019-01-02 14:24:07 Genesis hash: <Genesis_Hash>
2019-01-02 14:24:07 Starting Aion(R)/v0.1.0-77-g585ccab5/x86_64-linux-gnu/rustc-1.28.0
2019-01-02 14:24:07 Keys path /home/xxx/.aion/keys/mainnet
2019-01-02 14:24:07 DB path /home/xxx/.aion/chains/mainnet/db/a98e36807c1b0211
2019-01-02 14:24:07 
             _____    ____    _   _ 
     /\     |_   _|  / __ \  | \ | |
    /  \      | |   | |  | | |  \| |
   / /\ \     | |   | |  | | | . ` |
  / ____ \   _| |_  | |__| | | |\  |
 /_/    \_\ |_____|  \____/  |_| \_|


2019-01-02 14:24:07 State DB configuration: archive
2019-01-02 14:24:07 Configured for Mainnet using POWEquihashEngine engine
2019-01-02 14:24:08 Wallet API is disabled.
2019-01-02 14:24:08 local node loaded: [NODE_ID]@[IP]:[PORT]
2019-01-02 14:24:13 Listening on: [IP]:[PORT]
2019-01-02 14:24:13 ==================== Sync Statics ====================
2019-01-02 14:24:13 Best block number: 0, hash: 3079…f823
2019-01-02 14:24:13 Network Best block number: 0, hash: 0000…0000
2019-01-02 14:24:13 Max staged block number: 0
2019-01-02 14:24:13 Sync speed: 0 blks/sec
2019-01-02 14:24:13 Total/Connected/Active peers: 0/0/0
2019-01-02 14:24:13 Total difficulty  Blk No.    Blk hash    Address                 Seed    LstReq No.  Mode
2019-01-02 14:24:16 New block #1 2837…671a, added in chain, time elapsed: 1.901541ms.
2019-01-02 14:24:16 New block #2 4874…17f3, added in chain, time elapsed: 3.887631ms.

```
After Kernel launching, $HOME/.aion directory should contains:
* cache  - cache directory
* chains - database directory
* keys   - accounts keystore directory
* config.toml - default configuration
* jsonrpc.ipc - IPC connection file

## Follow-Up Executions on Default Network: mainnet
On the next launch, Kernel will use $HOME/.aion/config.toml
```bash
user@xxx:kernel/binary/dir:$ ./aion
Loading config file from /home/xxx/.aion/config.toml
2019-01-02 17:23:45 Genesis hash: <Genesis_Hash>
2019-01-02 17:23:45 Starting Aion(R)/v0.1.0-77-g585ccab5/x86_64-linux-gnu/rustc-1.28.0
2019-01-02 17:23:45 Keys path /home/xxx/.aion/keys/mainnet
2019-01-02 17:23:45 DB path /home/xxx/.aion/chains/mainnet/db/a98e36807c1b0211
2019-01-02 17:23:45 
             _____    ____    _   _ 
     /\     |_   _|  / __ \  | \ | |
    /  \      | |   | |  | | |  \| |
   / /\ \     | |   | |  | | | . ` |
  / ____ \   _| |_  | |__| | | |\  |
 /_/    \_\ |_____|  \____/  |_| \_|


2019-01-02 17:23:45 State DB configuration: archive
2019-01-02 17:23:45 Configured for Mainnet using POWEquihashEngine engine
2019-01-02 17:23:45 Wallet API is disabled.
2019-01-02 17:23:45 local node loaded: [NODE_ID]@[IP]:[PORT]
2019-01-02 17:23:50 Listening on: [IP]:[PORT]
2019-01-02 17:23:50 ==================== Sync Statics ====================
2019-01-02 17:23:50 Best block number: 24, hash: 5f71…16eb
2019-01-02 17:23:50 Network Best block number: 0, hash: 0000…0000
2019-01-02 17:23:50 Max staged block number: 0
2019-01-02 17:23:50 Sync speed: 0 blks/sec
2019-01-02 17:23:50 Total/Connected/Active peers: 0/0/0
2019-01-02 17:23:50 Total difficulty  Blk No.    Blk hash    Address                 Seed    LstReq No.  Mode
2019-01-02 17:23:53 Finishing work, please wait...
2019-01-02 17:23:58 Shutdown.
```
Local NODE_ID will be randomly generated each time. In order to use a constant NODE_ID, copy [NODE_ID]@[IP]:[PORT] in the log and paste it into config.toml:
```toml
[network]
local_node = "[NODE_ID]@[IP]:[PORT]"
```

## Execution on Specific Network
If you want to connect to a network other than mainnet, you can launch Kernel with `--config` options:
```bash
# Execute on Mastery network
user@xxx:kernel/binary/dir:$ ./aion --config=path/to/mastery.toml
# Execute on customed network
user@xxx:kernel/binary/dir:$ ./aion --config=path/to/<customed_configuration>.toml
```
The data of the chains will be stored in the folder named after "dataDir" field in its genesis file. The data locations will be printed on the top of Kernel logs.


