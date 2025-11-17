## Opaque Predicate

The outcome of some conditions can be known without being executed and thus do not need to be evaluated.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Redundant condition check
function opaquePredicate(uint x) public pure {
  if(x > 1) {
    // redundant - if x > 1, then x > 0 is always true
    if(x > 0) {
      return x;
    }
  }
}

// ✅ Good: Remove redundant check
function optimizedPredicate(uint x) public pure {
  if(x > 1) {
    return x;
  }
}
```
