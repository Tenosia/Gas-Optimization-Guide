## Repeated Computations in a Loop

If an expression in a loop produces the same outcome in each iteration, it can be moved out of the loop. This is especially important when the variables(s) used in the expression are stored in storage.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Repeated storage reads in loop
uint a = 4;
uint b = 5;

function repeatedComputations(uint x) public returns(uint) {
  uint sum = 0;
  for(uint i = 0; i <= x; i++) {
    sum = a + b; // SLOAD for a and b on each iteration
  }
  return sum;
}
```

```solidity
pragma solidity ^0.8.0;

// ✅ Good: Compute once before loop
uint a = 4;
uint b = 5;

function optimizedComputations(uint x) public returns(uint) {
  uint sum = 0;
  uint temp = a + b; // Single SLOAD for a and b
  for(uint i = 0; i <= x; i++) {
    sum = temp; // Only memory operations
  }
  return sum;
}
```
