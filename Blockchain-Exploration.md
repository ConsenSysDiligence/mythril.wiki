If you are planning to do batch operations or use the contract search features, running a [go-ethereum](https://github.com/ethereum/go-ethereum) node is recommended. Start your local node as follows:

```bash
$ geth --syncmode fast --rpc
```
Mythril allows to search geth contract database directly as well as perform other operations targeting local geth database. This enables operations like those described in the [legendary "Mitch Brenner" blog post](https://medium.com/@rtaylor30/how-i-snatched-your-153-037-eth-after-a-bad-tinder-date-d1d84422a50b) in ~~seconds~~ minutes instead of days.

The default behavior is to search contracts with a non-zero balance.
You can disable this behavior with the ``--search-all`` flag. You may also use geth database directly instead of using IPC/RPC APIs by specifying ``--leveldb`` flag. This is useful because the search will return hashed addresses which will not be accepted by IPC/RPC APIs.
Default database operations will target default geth data directory on your system. You may edit the generated configuration at ``~/.mythril/config.ini`` or you may supply ``--leveldb-dir <PATH>`` parameter in the commandline  


```bash
$ myth --leveldb-dir ./geth/chaindata -s "code#PUSH#"
$ myth --leveldb-dir ./geth/chaindata -a 0xA692B965434F804BF7C39217E881F2c229befc2e --storage 0,10
```

Default geth data directories are:

* Mac: `~/Library/Ethereum`
* Linux: `~/.ethereum`
* Windows: `%APPDATA%\Ethereum`

The chaindata LevelDB is located at `<datadir>/geth/chaindata`

### Searching from the command line

The search feature allows you to find contract instances that contain specific function calls and opcode sequences. It supports simple boolean expressions, such as:

```bash
$ myth --search "func#changeMultisig(address)#"
$ myth --search "code#PUSH1 0x50,POP#" --search-all
$ myth --search "func#changeMultisig(address)# and code#PUSH1 0x50#"
$ myth --search "code#PUSH#" --leveldb-dir ~/.ethereum/rinkeby/geth/chaindata
```

### Reading contract storage

You can read the contents of storage slots from a deployed contract as follows.

```bash
$ myth --storage 0,1 -a "0x76799f77587738bfeef09452df215b63d2cfb08a"
0x0000000000000000000000000000000000000000000000000000000000000003
```
