# OANr v1.1.0 Release Note
## This release is a recommended(?) update.
<b>This release includes new features such as AVM upgrade to v2.1 and log module upgrade. This release requires configuration update, please read the Migration guide before upgrading.</b>

## Features
* AVM v2.1 (with more details if applicable)

* Upgrade log module
  * runtime-changeable log configuration 
  * Logs compression

## Enhancements
  * Enhanced launch script
  * Enhanced sync static printing
  * Reduced cpu usage of p2p threads(?)
  * Reduced debug log printing

## Changes
  * Two release packages for Ubuntu 16.04 and 18.04

## Bug fix:
  * Fixed a bug that the node may stop syncing due to invalid block errors (if ARK-132 finished)
  * Fixed a bug that the node may stuck due to special fvm txs. (if applicable)
  * Fixed a bug that cannot run binary file without specified config file and spec file.
  * Fixed hash rate calculation for Unity.

## Migration guide:
The OANr v1.1.0 is compatible with the database of v1.0.3 or earlier versions. You can run this new version with existing data.
A few changes to note if you wish to migrate your previous configuration settings (taking the `main-net` for example):

#### To add:
New log module brings a new configuration and a new config file.
* log `config` in `mainnet.toml`:
```json
[log]
config = "log_config.yaml"
```
* log config file "log_config.yaml"

Add back option `sync_from_boot_nodes_only`
```json
[network]
sync_from_boot_nodes_only = false
```


#### To remove:
The following configurations are no longer supported:
* config:
```json
[account]
fast_signing

[log]
no_color
level
targets
log_file
```