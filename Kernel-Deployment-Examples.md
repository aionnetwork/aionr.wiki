After setup the system environment, you can get Aion Rust Kernel binary package from [Release Page](../release), including:
* an executable binary file: aion
* 3 folders that contains configuration and genesis block file for Mainnet, Mastery and custom(solo) network
* 3 quick run shell scripts for Mainnet, Mastery and custom(solo) network

## Quick Run Execution on Mainnet, Mastery and Custom network
We recommend to launch Aion(R) with prepared quick run scripts: `mainnet.sh`, `mastery.sh`, and `custom.sh`. The quick run scripts will load the *.toml and *.json from each network directory. Kernel will print **configuration path**, **genesis file path**, **db directory** and **keystore location** at the top of its log.

### Follow-Up Executions with mainnet.sh:

```bash
$ ./mainnet.sh
> 2019-01-23 10:24:34 Config path /absolute/path/to/package/aionr-0.1.0/mainnet/mainnet.toml
> 2019-01-23 10:24:34 Genesis spec path /absolute/path/to/package/aionr-0.1.0/mainnet/mainnet.json
> 2019-01-23 10:24:34 Keys path /home/aion/.aion/keys/mainnet
> 2019-01-23 10:24:34 DB path /home/aion/.aion/chains/mainnet/db/a98e36807c1b0211
> 2019-01-23 10:24:34 
>              _____    ____    _   _ 
>      /\     |_   _|  / __ \  | \ | |
>     /  \      | |   | |  | | |  \| |
>    / /\ \     | |   | |  | | | . ` |
>   / ____ \   _| |_  | |__| | | |\  |
>  /_/    \_\ |_____|  \____/  |_| \_|
> 
> 
> 2019-01-23 10:24:34 Starting Aion(R)/v/x86_64-linux-gnu/rustc-1.28.0
> 2019-01-23 10:24:34 Configured for Mainnet using POWEquihashEngine engine
> 2019-01-23 10:24:35 Genesis hash: 30793b4ea012c6d3a58c85c5b049962669369807a98e36807c1b02116417f823
> 2019-01-23 10:24:35 State DB configuration: archive
> 2019-01-23 10:24:35 Wallet API is disabled.
> 2019-01-23 10:24:35 local node loaded: 46e3788b-13cc-4270-94c6-68cb9b2562c9@0.0.0.0:30303
> 2019-01-23 10:24:40 Listening on: 0.0.0.0:30303
> 2019-01-23 10:24:40 Local node fill back!
> 2019-01-23 10:24:40 ======================================================== Sync Statics =========================================================
> 2019-01-23 10:24:40 Best block number: 0, hash: 3079…f823
> 2019-01-23 10:24:40 Network Best block number: 0, hash: 0000…0000
> 2019-01-23 10:24:40 Max staged block number: 0
> 2019-01-23 10:24:40 Sync speed: 0 blks/sec
> 2019-01-23 10:24:40 Total/Connected/Active peers: 0/0/0
```
After Kernel launching, $HOME/.aion directory should contains:
* cache  - cache directory
* chains - database directory
* keys   - accounts keystore directory
* config.toml - default configuration
* jsonrpc.ipc - IPC connection file

If you launch Aion(R) with a configuration where `local_node = "p2p://00000000-0000-0000-0000-000000000000@0.0.0.0:30303"`, Kernel will generate a random node IP and fill it back into the original configuration:
```toml
[network]
local_node = "[NODE_ID]@[IP]:[PORT]"
```

## Execution without Quick Run Scripts

If you want to connect to a network other than the given network or you want to use the configuration from other directory, you can launch Kernel with `--config` options:
```bash
user@xxx:kernel/binary/dir:$ ./aion --config=path/to/<custom_configuration>.toml
```

If you want to use default configuration file but a custom genesis, you can launch Kernel with `--chain` options:
```bash
user@xxx:kernel/binary/dir:$ ./aion --chain=path/to/<custom_genesis>.json
```

The data of the chains will be stored in the folder named after "dataDir" field in its genesis file.

## Execution with self-defined Base Directory
If you want to use a self-defined base directory other than `$HOME/.aion`, edit configuration:
```toml
[aion]
base_path = "${HOME}/newBase"
```
*OR* launch the binary or quick run scripts with `-d` or `--base-path`
```bash
./mastery.sh -d=$HOME/newBase
```
Check out the new base path on the top of Kernel logs.

Sample Logs with launching Mastery with self-defined base directory:
```bash
$ ./mastery.sh -d=$HOME/newBase
> 2019-01-23 11:11:16 Config path /path/to/package/aionr-0.1.0/mastery/mastery.toml
> 2019-01-23 11:11:16 Genesis spec path /path/to/package/aionr-0.1.0/mastery/mastery.json
> 2019-01-23 11:11:16 Keys path /home/user/newData/keys/mastery
> 2019-01-23 11:11:16 DB path /home/user/newData/chains/mastery/db/f8ae64b686ab2cc6

```
