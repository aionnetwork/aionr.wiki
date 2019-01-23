AionR logs help you debug issues. This wiki page explains:
* [How to Read Log](#how-to-read-log)
* [Configure AionR Logs](#configure-aionr-logs)
  * [Write Log to a File](#write-log-to-a-file)
  * [Edit Log Level](#edit-log-level)

## How to Read Log

### Log Format
For default setting, Kernel prints logs in the format like: 
```bash
> 2019-01-23 13:08:25 Staged blocks from 512 to 558 with parent: 088d…01c9
# |--- timestamp ---| |----------------- Log Message ---------------------|
``` 

If the log level is lower than info, Kernel will print logs in the format like:
```bash
> 2019-01-23 12:55:08 tokio-runtime-worker-2  INFO    sync      line:142     Best block number: 0, hash: 0989…a94f
# |--- timestamp ---| |---- thread_name ---| |level| |target| |log_location| |------------ log_message ------------|
```

### Log Header
When AionR launches, it prints a list of info:
![Log Header](https://github.com/chaion/resource-images/blob/master/FullExplainKernelLogHead.svg)


