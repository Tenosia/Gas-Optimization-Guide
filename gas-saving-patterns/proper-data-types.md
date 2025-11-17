## Proper Data Types

In Solidity, some data types are more expensive than others. It's valuable to know the most efficient type that can be used. Here are a few rules about data types.

- Type `uint256` or `bytes32` should be used in place of type `string` whenever possible.
- Type `uint256` takes less gas to store than other uint types ([see why](https://ethereum.stackexchange.com/questions/3067/why-does-uint8-cost-more-gas-than-uint256)).
- Type `bytes` should be used over `byte[]`.
- If the length of bytes can be limited, use the lowest amount possible from `bytes1` to `bytes32`.

```solidity
pragma solidity ^0.8.0;

// ❌ Bad: Using string and smaller uints
contract ExpensiveTypes {
  string public name = "Token";
  uint8 public decimals = 18;
  byte[] public data;
}

// ✅ Good: Using bytes32 and uint256
contract EfficientTypes {
  bytes32 public name = "Token";
  uint256 public decimals = 18; // uint256 is cheaper than uint8 for storage
  bytes public data; // bytes is cheaper than byte[]
}
```
