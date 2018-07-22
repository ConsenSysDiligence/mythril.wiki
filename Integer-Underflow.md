**Integer Underflow** is one of the types vulnerabilities Mythril detects. Integer underflow vulnerabilities occur when a computed value is too small to be represented in the EVM's memory. 
> For example, subtracting `1` from a `uint8` (unsigned integer of 8 bits, i.e. only positive) variable that stores `0` as it's value, will result in the number `255`. 

[**Source**](https://blog.sigmaprime.io/solidity-security.html#ouflow)
