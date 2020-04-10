# OANr 1.2.1 Release Note
## This release is a MANDATORY update.
<b>This release contains critical bug fixes and kernel behaviour alignment with the OAN Java implementation. Upgrading to this version is MANDATORY for nodes to be able to sync up the main chain.</b>

## Bug fix:
  * Fixed a bug when managing FVM receiver addresses in stack
  * Changed FVM version loading logic to be align with the OAN Java implementation

## Migration guide:
The OANr v1.2.1 is compatible with the database of v1.2.0 or earlier versions. You can run this new version with existing data.

  * Shutdown the old kernel.
  * Unpack the new kernel package and run it the same way as you did before.
  * (Optional) If you want to keep your existing configuration, replace mainnet/mainnet.toml file with the desired config file.

-------------
Please notice that this release does not match the latest master repo. Please link to tag revision if you are looking for source codes.