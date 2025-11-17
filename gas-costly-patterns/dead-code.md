## Dead Code

Dead code is code that will never run because it's evaluation is predicated on a condition that will always return false.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Contains unreachable code
function deadCode(uint x) public pure {
  if(x < 1) {
    if(x > 2) {
      // this will never run - if x < 1, it cannot be > 2
      return x;
    }
  }
}

// ✅ Good: Remove unreachable code
function optimizedCode(uint x) public pure {
  if(x < 1) {
    // only handle x < 1 case
  }
}
```
