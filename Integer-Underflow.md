**Integer Underflow** is one of the types vulnerabilities Mythril detects. Integer overflow vulnerabilities occur when a computed value is too large for the type attached to the value.

The maximum value of any integer is 2^256 - 1. However if the maximum value of the type used to represent the computation is smaller, an overflow can occur on values less than 2^256.

In the most trivial cases, Solidity will warn when a value is to large for the type that needs to represent it.

There has been discussion on whether Solidity should guard against overflows more generally, such as by generating range checking code, and that approach has been rejected. The current thinking is that if overflow detection is too be is done, it should be done inside the EVM. However currently overflow is not detected in EVM execution.

The only EVM operations that can cause overflow are "add", "multiplication", and "exponentiation" instructions. All of these operations currently use modulo arithmetic, and are oblivious to overflow. So 2^256 is equivalent to 0 regardless of what type is attached to a computation.

Currently Mythril does not detect overflows on values less than 2^256.