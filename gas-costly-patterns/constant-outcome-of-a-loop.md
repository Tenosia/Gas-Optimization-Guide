## Constant Outcome of a Loop

If the outcome of a loop is a constant that can be inferred during compilation, it should not be used.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Loop computes a constant value
function constantOutcome() public pure returns(uint) {
  uint num = 0;
  for(uint i = 0; i < 100; i++) {
    num += 1;
  }
  return num;
}

// ✅ Good: Directly return the constant
function optimizedOutcome() public pure returns(uint) {
  return 100;
}
```
