## Short Revert Strings

Keeping revert strings under 32-bytes prevents the string from being stored in more than one memory slot.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Long revert string (> 32 bytes)
contract ExpensiveRevert {
  function expensiveRevertStrings(uint a, uint b) public pure {
    require(a < b, "long revert string over 32 bytes");
  }
}
```

Alternatively you can write comments to map short strings to longer ones in your contract, e.g.:

```solidity
pragma solidity ^0.8.0;

// Better: Short revert string (< 32 bytes)
// a: long revert string over 32 bytes
contract CheapRevert {
  function cheapRevertStrings(uint a, uint b) public pure {
    require(a < b, "a");
  }
}
```

Ideally, if you are using solidity >= 0.8.4, it is even better to use custom errors to further save on gas.

```solidity
pragma solidity ^0.8.4;

// ✅ Best: Custom errors (no string storage)
error InvalidComparison();

contract CustomErrors {
  function bestRevert(uint a, uint b) public pure {
    if (a < b) {
      revert InvalidComparison();
    }
  }
}
```
