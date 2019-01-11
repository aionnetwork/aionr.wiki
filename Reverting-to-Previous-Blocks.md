Aion Rust Kernel allows users to revert database to a curtain block number. This functionality is meant for removing from the database all blocks greater than the one given as parameter. **The revert feature makes permanent changes to the database. If you are unsure about using it, back-up the database first.**

```bash
user@pc:aion/binary/path/$ ./aion [--chain=<config/path/of/chain>.toml] revert --to=10
Loading config file from <config/path/of/chain>.toml
2019-01-02 18:19:38 Configured for <network_name> using POWEquihashEngine engine
2019-01-02 18:19:39 Attempting to revert best block from 24 to 10 ...
2019-01-02 18:19:39 Revert BlockChain to #10 completed in 310 ms
```