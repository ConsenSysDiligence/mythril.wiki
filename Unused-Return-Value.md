An unused return value can result in a very dangerous situation, where a contract assumes successful execution while in truth a call failed.

The execution of the message call does not always have to succeed and can very well result in an exception. This is also where there might be a bit of confusion, there is a difference between calls to other contracts and calls within the current contract. 
If a call to a function in the current contract fails due to an exception, then the exception will propagate to the calling code. While, if a call to another contract fails this does not happen, in which case you will need to manually check the return value.

## Example
```
// INSECURE
function send(address _to, uint256 _value) public {
    /* Check if sender has balance and for overflows */
    require(balanceOf[msg.sender] >= _value);

    balanceOf[msg.sender] -= _value;

    _to.send(_value);
}
```
As you can see this is a simple example where you can send eth from an internal balance. The unchecked return value is part of the last statement ```_to.send(_value);```. If this call fails then the balance of the sender will be reduced by _value, while the transaction to send the eth failed.

## How to fix
This can easily be fixed by checking the value, and adding some kind of error handling:
```
// INSECURE
function send(address _to, uint256 _value) public {
    /* Check if sender has balance and for overflows */
    require(balanceOf[msg.sender] >= _value);

    balanceOf[msg.sender] -= _value;

    require(_to.send(_value));
}
```

## Links 
[ConsenSys Smart Contract Best Practices](https://consensys.github.io/smart-contract-best-practices/recommendations/#handle-errors-in-external-calls)