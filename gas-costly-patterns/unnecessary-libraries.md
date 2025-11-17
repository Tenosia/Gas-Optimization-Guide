## Unnecessary Libraries

Libraries are often only imported for a small number of uses, meaning that they can contain a significant amount of code that is redundant to your contract. If you can safely and effectively implement the functionality imported from a library within your contract, it is optimal to do so.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Using library for simple operations
import './SafeMath.sol' as SafeMath;

contract SafeAddition {
  function safeAdd(uint a, uint b) public pure returns(uint) {
    return SafeMath.add(a, b);
  }
}
```

```solidity
pragma solidity ^0.8.0;

// ✅ Good: Inline implementation (Note: Solidity 0.8+ has built-in overflow protection)
contract SafeAddition {
  function safeAdd(uint a, uint b) public pure returns(uint) {
    return a + b; // Built-in overflow protection in Solidity 0.8+
  }
}

// For Solidity < 0.8.0:
contract SafeAdditionLegacy {
  function safeAdd(uint a, uint b) public pure returns(uint) {
    uint c = a + b;
    require(c >= a, "Addition overflow");
    return c;
  }
}
```
