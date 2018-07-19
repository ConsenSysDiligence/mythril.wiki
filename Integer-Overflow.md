Integer overflow vulnerabilities occur when a computed value is too large for the type attached to the value. 

The maximum value of _any_ integer is 2^256 - 1. However if the maximum value of the type used to represent the computation is smaller, an overflow can occur on values less than 2^256. 

In the most trivial cases, Solidity will warn when a value is to large for the type that needs to represent it.

There has been discussion on whether Solidity should guard against overflows more generally, such as by generating range checking code, and that approach has been rejected. The current thinking is that if overflow detection is too be is done, it should be done inside the EVM. However currently overflow is not detected in EVM execution.

The only EVM operations that can cause overflow are "add", "multiplication", and "exponentiation" instructions. All of these operations currently use modulo arithmetic, and are oblivious to overflow. So 2^256 is equivalent to 0 regardless of what type is attached to a computation.

Currently Mythril does not detect overflows on values less than 2^256.

- [Example](#example)
- [How to fix](#how-to-fix)
- [Sources and more information](#sources-and-more-information)

### Example

_source:_ Ethereum Smart Contract Best Practices, [Integer Overflow and Underflow](https://consensys.github.io/smart-contract-best-practices/known_attacks/#integer-overflow-and-underflow)

```solidity
mapping (address => uint256) public balanceOf;

// INSECURE
function transfer(address _to, uint256 _value) public {
    /* Check if sender has balance */
    require(balanceOf[msg.sender] >= _value);
    /* Add and subtract new balances */
    balanceOf[msg.sender] -= _value;
    balanceOf[_to] += _value;
}

// SECURE
function transfer(address _to, uint256 _value) public {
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

_source:_ github `ethereum-libraries/BasicMathLib/`[`BasicMathLib.sol`](https://github.com/Modular-Network/ethereum-libraries/blob/master/BasicMathLib/BasicMathLib.sol)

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