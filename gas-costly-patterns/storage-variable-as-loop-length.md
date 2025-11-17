## Storage Variable as Loop Length

Avoid using storage variables to set the length of a for loop.

```solidity
pragma solidity ^0.8.0;

uint[] public array;

function expensiveLoopLength() public {
  for (uint i = 0; i < array.length; i++) {
    // loop body
  }
}
```

Instead assign it to a variable in memory to avoid unnecessary SLOADs.

```solidity
pragma solidity ^0.8.0;

uint[] public array;

function cheapLoopLength() public {
  uint length = array.length;
  for (uint i = 0; i < length; i++) {
    // loop body
  }
}
```
