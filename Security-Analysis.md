Run `myth analyze` with one of the input options described below to run the analysis. This will run the Python modules in the [/analysis/modules](https://github.com/b-mueller/mythril/tree/master/mythril/analysis/modules) directory. 

Mythril detects a range of [security issues](Mythril-Detection-Capabilities), including integer underflows, owner-overwrite-to-Ether-withdrawal, and others. However, the analysis will not detect business logic issues and is not equivalent to formal verification.

### Analyzing Solidity code

In order to work with Solidity source code files, the [solc command line compiler](http://solidity.readthedocs.io/en/develop/using-the-compiler.html) needs to be installed and in path. You can then provide the source file(s) as positional arguments, e.g.:

```
$ myth analyze solidity_examples/ether_send.sol 
==== Ether send ====
Type: Warning
Contract: Crowdfunding
Function name: withdrawfunds()
PC address: 816
In the function `withdrawfunds()` a non-zero amount of Ether is sent to msg.sender.

There is a check on storage index 7. This storage slot can be written to by calling the function `crowdfunding()`.
--------------------
In file: solidity_examples/ether_send.sol:18

msg.sender.transfer(this.balance)

```

If an input file contains multiple contract definitions, Mythril analyzes the *last* bytecode output produced by solc. You can override this by specifying the contract name explicitly:

```
$ myth analyze OmiseGo.sol:OMGToken
```

#### Specifying Solc versions

You can specify a version of the solidity compiler to be used with `--solv <version number>`. Please be aware that this uses [py-solc](https://github.com/ethereum/py-solc) and will only work on Linux and OS X versions of Mavericks, Yosemite and El Capitan as of the time of this writing. It will check you locally installed compiler, if this is not what is specified, it will download binaries on Linux or try to compile from source on OS X.

#### Output formats

By default, analysis results are printed to the terminal in text format. You can change the output format with the `-o` argument:

```
$ myth -xo json underflow.sol
```

The `json` format is useful for integration into other tools, while `-o markdown` creates a [human-readable report](static/sample_report.md).

### Analyzing on-chain contracts

When analyzing contracts on the blockchain, Mythril will by default query a local node via RPC. You can also use the built-in [INFURA](https://infura.io) support. Alternatively, you can override the RPC settings with the `--rpc` argument.

| Argument        | Description     |  
| ------------- |:-------------:| 
| None    | Connect to local Ethereum node |
| `-i`      | Connect to INFURA Mainnet via HTTPS |
| `--rpc ganache` | Connect to local Ganache  | 
| `--rpc infura-[netname]` | Connect to infura-mainnet, rinkeby, kovan or ropsten  | 
| `--rpc HOST:PORT` | Custom RPC connection   Custom |
| `--rpctls <True/False>` | RPC connection over TLS (default: False) | 
| `--ipc` | Connect to local Ethereum node via IPC | 

To analyze a mainnet contract via local RPC:

```
$ myth analyze -a 0x5c436ff914c458983414019195e0f4ecbef9e6dd
```

Or, using INFURA instead:

```
$ myth analyze -ia 0x5c436ff914c458983414019195e0f4ecbef9e6dd
```

### Speed vs. Coverage

The maximum recursion depth for the symbolic execution engine can be controlled with the `--max-depth` argument. The default value is 12. Lowering this value reduces the analysis time as well as the coverage / number of explored states.

```
$ myth analyze -ia 0x5c436ff914c458983414019195e0f4ecbef9e6dd --max-depth 8
```