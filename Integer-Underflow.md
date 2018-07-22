## Description
**Integer Underflow** is one of the types vulnerabilities Mythril detects. Integer underflow vulnerabilities occur when a computed value is too small to be represented in the EVM's memory. 
As an example, if you subtract `1` from a `uint8` variable storing a `0` value, that will result in the number `255`,[**¹**](https://blog.sigmaprime.io/solidity-security.html#ouflow) and an underflow will have occurred.

## How to Fix
Integer underflow may be avoided by using a library that, after performing arithmetic, checks the value in question before returning it. One example of this type of library is the [**Basic Math Library**](https://github.com/Modular-Network/ethereum-libraries/blob/master/BasicMathLib/BasicMathLib.sol) from Zeppelin. Here is the appropriate code excerpt from that library for preventing integer underflow errors:

```solidity 
  /// @dev Subtracts two numbers and checks for underflow before returning.
  /// Does not throw but rather logs an Err event if there is underflow.
  /// @param a First number
  /// @param b Second number
  /// @return err False normally, or true if there is underflow
  /// @return res The difference between a and b, or 0 if there is underflow
  function minus(uint256 a, uint256 b) public pure returns (bool err,uint256 res) {
    assembly{
      res := sub(a,b)
      switch eq(and(eq(add(res,b), a), or(lt(res,a), eq(res,a))), 1)
      case 0 {
        err := 1
        res := 0
      }
    }
  }
}
```