## Explicit Function Visibility

Explicit function visibility can often provide benefits in terms of smart contract security as well as gas optimization. For example, explicitly labeling external functions forces the function parameter storage location to be set as calldata, which saves gas each time the function is executed.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Missing explicit visibility
contract ImplicitVisibility {
  function processData(uint[] memory data) {
    // function body
  }
}

// ✅ Good: Explicit external with calldata
contract ExplicitVisibility {
  function processData(uint[] calldata data) external {
    // calldata is cheaper than memory for external functions
  }
}
```