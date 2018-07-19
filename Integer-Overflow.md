Integer overflow vulnerabilities happen when an integer gets too big. The maximum value for an integer is 2^256 - 1, if it reaches this value it overflow and go back to 0.

- [Example](#example)
- [How to fix](#how-to-fix)
- [Sources and more information](#sources-and-more-information)

### Example

source: Ethereum Smart Contract Best Practices, [Integer Overflow and Underflow](https://consensys.github.io/smart-contract-best-practices/known_attacks/#integer-overflow-and-underflow)

```solidity
mapping (address => uint256) public balanceOf;

// INSECURE
function transfer(address _to, uint256 _value) {
    /* Check if sender has balance */
    require(balanceOf[msg.sender] >= _value);
    /* Add and subtract new balances */
    balanceOf[msg.sender] -= _value;
    balanceOf[_to] += _value;
}

// SECURE
function transfer(address _to, uint256 _value) {
    /* Check if sender has balance and for overflows */
    require(balanceOf[msg.sender] >= _value && balanceOf[_to] + _value >= balanceOf[_to]);

    /* Add and subtract new balances */
    balanceOf[msg.sender] -= _value;
    balanceOf[_to] += _value;
}
```
### How to fix

In the example you can see that the overflow can be prevented by adding a simple statement to the requires call. Checking beforehand if the result is bigger than the original value is a simple but effective mechanism to prevent integer overflows.

Another solution to this problem could be to use a construct similar to BasicMathLib:

source: github `ethereum-libraries/BasicMathLib/`[`BasicMathLib.sol`](https://github.com/Modular-Network/ethereum-libraries/blob/master/BasicMathLib/BasicMathLib.sol)

```solidity

function plus(uint256 a, uint256 b) public pure returns (bool err, uint256 res) {
  assembly{
    res := add(a,b)
    switch and(eq(sub(res,b), a), or(gt(res,b),eq(res,b)))
    case 0 {
      err := 1
      res := 0
    }
  }
}
```
If you use a construct like this, `err` should be checked before using the result of the equation.

### Sources and more information

* [ConsenSys Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/known_attacks/#integer-overflow-and-underflow)
* [Basic Math Lib](https://github.com/Modular-Network/ethereum-libraries/blob/master/BasicMathLib/BasicMathLib.sol)