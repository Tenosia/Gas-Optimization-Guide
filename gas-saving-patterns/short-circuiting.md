## Short Circuiting

Short-circuiting is a strategy we can make use of when an operation makes use of either `||` or `&&`. This pattern works by ordering the lower-cost operation first so that the higher-cost operation may be skipped (short-circuited) if the first operation evaluates to true.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Expensive operation first
contract BadShortCircuit {
  function check(uint x, uint[] storage arr) public view returns(bool) {
    // Expensive storage read happens even if x == 0
    return arr.length > 100 || x == 0;
  }
}

// ✅ Good: Cheap operation first
contract GoodShortCircuit {
  function check(uint x, uint[] storage arr) public view returns(bool) {
    // If x == 0, arr.length check is skipped
    return x == 0 || arr.length > 100;
  }
}

// For && operations, put expensive check last
contract GoodShortCircuitAnd {
  function check(uint x, uint[] storage arr) public view returns(bool) {
    // If x == 0, arr.length check is skipped
    return x != 0 && arr.length > 100;
  }
}
```
