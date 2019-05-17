# AVM Integration
Since AVM is built from Java. AionR 0.2.0 now requires new dependencies:
* [JDK 11](https://download.java.net/java/GA/jdk11/13/GPL/openjdk-11.0.1_linux-x64_bin.tar.gz) or Higher
* [Apache Ant 10]() (required when building the Kernel from source)
* Setup Environment Variables:
  * For launching Kernel: [User-Manual](https://github.com/aionnetwork/aionr/wiki/User-Manual#environment-variables-setupnew)
  * For building Kernel: [Build AionR Kernel AVM](https://github.com/aionnetwork/aionr/wiki/Build-AionR-Kernel-(AVM)#dependent-tools-and-libraries)


# Fork Number
Aion network is going to fork at #3346000 on Mainnet and #2393000 on Mastery.

In AionR genesis file, new property `params.monetaryPolicyUpdate` is added. Check `<executive_directory>/<network>/<network>.json`:
* mainnet/mainnet.json
 ```json
 {
 ...
 "params": {
		"gasLimitBoundDivisor": "0x0400",
		"registrar" : "0xe3389675d0338462dC76C6f9A3e432550c36A142000000000000000000000000",
		"maximumExtraDataSize": "0x20",
		"minGasLimit": "0x100590",
		"monetaryPolicyUpdate": "3346000"
},
 ...
 }
 ```
* mastery/mastery.json
 ```json
 { 
 ...
 "params": {
		"gasLimitBoundDivisor": "0x0400",
		"registrar" : "0xe3389675d0338462dC76C6f9A3e432550c36A142000000000000000000000000",
		"maximumExtraDataSize": "0x20",
		"minGasLimit": "0x100590",
                "monetaryPolicyUpdate": "2393000"
	},
 ...
 }
```