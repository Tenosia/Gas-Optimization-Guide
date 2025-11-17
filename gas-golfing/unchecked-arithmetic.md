## Unchecked Arithmetic

If using solidity >= 0.8.0, safe arithmetic is built-in. In situations that overflow/underflow checks are redundant, code should be wrapped in an unchecked block. For example, the for loop increment can be unchecked as follows:

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Unnecessary overflow checks in loop
contract CheckedArithmetic {
  function loop(uint length) public pure {
    for (uint i = 0; i < length; i++) {
      // overflow check on each increment
    }
  }
}

// ✅ Good: Unchecked increment in loop
contract UncheckedArithmetic {
  function loop(uint length) public pure {
    for (uint i = 0; i < length; ) {
      // do something that doesn't change the value of i
      unchecked {
        i++;
      }
    }
  }
  
  // Alternative approach
  function loopWithHelper(uint length) public pure {
    for (uint i = 0; i < length; i = unchecked_inc(i)) {
      // do something that doesn't change the value of i
    }
  }
  
  function unchecked_inc(uint i) internal pure returns (uint) {
    unchecked {
      return i + 1;
    }
  }
}
```
