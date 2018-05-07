## Mythril Wiki
<img height="120px" align="left" src="https://github.com/ConsenSys/mythril/blob/master/static/mythril.png"/>

Mythril is a security analysis tool for Ethereum smart contracts. It was
[introduced at HITBSecConf 2018](https://github.com/b-mueller/smashing-smart-contracts/blob/master/smashing-smart-contracts-1of1.pdf).

Mythril detects a range of [security issues](security_checks.md), including
integer underflows, owner-overwrite-to-Ether-withdrawal, and others. However,
the analysis will not detect business logic issues and is not equivalent to
formal verification.
