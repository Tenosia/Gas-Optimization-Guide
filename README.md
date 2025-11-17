# Gas Optimizations in Solidity

A comprehensive collection of gas optimization patterns, techniques, and best practices for Solidity smart contracts. This repository contains detailed explanations and code examples for reducing gas costs in Ethereum smart contracts.

## 📋 Table of Contents

- [Overview](#overview)
- [Gas Costly Patterns](#gas-costly-patterns) - Patterns to avoid
- [Gas Saving Patterns](#gas-saving-patterns) - Best practices
- [Gas Golfing](#gas-golfing) - Advanced optimization techniques
- [References](#references)

## Overview

Gas optimization is crucial for Ethereum smart contracts as it directly impacts transaction costs. This repository categorizes optimization techniques into three main areas:

1. **Gas Costly Patterns** - Common anti-patterns that waste gas
2. **Gas Saving Patterns** - Fundamental best practices for efficient contracts
3. **Gas Golfing** - Advanced techniques for extreme optimization

Each pattern includes:
- Clear explanation of the concept
- ❌ Bad example (inefficient code)
- ✅ Good example (optimized code)
- Code examples with proper Solidity syntax

## Gas Costly Patterns

These patterns should be avoided as they unnecessarily increase gas consumption:

- [Comparison with Unilateral Outcome in a Loop](./gas-costly-patterns/comparison-with-unilateral-outcome-in-a-loop.md) - Remove constant comparisons from loops
- [Constant Outcome of a Loop](./gas-costly-patterns/constant-outcome-of-a-loop.md) - Replace loops with constant outcomes
- [Dead Code](./gas-costly-patterns/dead-code.md) - Remove unreachable code
- [Expensive Operations in a Loop](./gas-costly-patterns/expensive-operations-in-a-loop.md) - Avoid storage operations in loops
- [Loop Fusion](./gas-costly-patterns/loop-fusion.md) - Combine loops with identical parameters
- [Opaque Predicate](./gas-costly-patterns/opaque-predicate.md) - Remove redundant condition checks
- [Repeated Computations in a Loop](./gas-costly-patterns/repeated-computations-in-a-loop.md) - Move invariant computations outside loops
- [Storage Variable as Loop Length](./gas-costly-patterns/storage-variable-as-loop-length.md) - Cache storage reads before loops
- [Unnecessary Libraries](./gas-costly-patterns/unnecessary-libraries.md) - Inline simple library functions

## Gas Saving Patterns

Fundamental best practices for writing gas-efficient Solidity contracts:

- [Constants and Immutables](./gas-saving-patterns/constants-and-immutables.md) - Use `constant` and `immutable` keywords
- [Explicit Function Visibility](./gas-saving-patterns/explicit-function-visibility.md) - Specify visibility and use `calldata` for external functions
- [Proper Data Types](./gas-saving-patterns/proper-data-types.md) - Choose efficient data types (`uint256`, `bytes32`, etc.)
- [Short Circuiting](./gas-saving-patterns/short-circuiting.md) - Order conditions to minimize expensive operations
- [Struct Bit Packing](./gas-saving-patterns/struct-bit-packing.md) - Pack struct members into fewer storage slots

## Gas Golfing

Advanced optimization techniques for extreme gas savings:

- [Function Ordering](./gas-golfing/function-ordering.md) - Optimize function selector ordering
- [Optimal Comparison Operator](./gas-golfing/optimal-comparison-operator.md) - Use `<`/`>` over `<=`/`>=`, `!=` in conditionals
- [Optimal Increment and Decrement Operators](./gas-golfing/optimal-increment-and-decrement-operators.md) - Use `++i` instead of `i++`
- [Payable Functions](./gas-golfing/payable-functions.md) - Mark functions as `payable` when appropriate
- [Short Revert Strings](./gas-golfing/short-revert-strings.md) - Keep revert strings under 32 bytes or use custom errors
- [Unchecked Arithmetic](./gas-golfing/unchecked-arithmetic.md) - Use `unchecked` blocks for safe operations
- [Using Mulmod Over Mul & Div](./gas-golfing/using-mulmod-over-mul&div.md) - Use `mulmod` for exact division checks

## Quick Reference

### Gas Costs by Operation

| Operation | Gas Cost | Notes |
|-----------|----------|-------|
| SLOAD (storage read) | ~100 gas | First read from storage slot |
| SSTORE (storage write) | ~20,000 gas | First write to zero slot |
| MLOAD (memory read) | ~3 gas | Reading from memory |
| MSTORE (memory write) | ~3 gas | Writing to memory |
| CALLDATALOAD | ~3 gas | Reading calldata |
| External call | ~2,100+ gas | Base cost for external calls |

### Optimization Priority

1. **High Impact**: Avoid storage operations in loops, use `calldata` for external functions
2. **Medium Impact**: Use `constant`/`immutable`, proper data types, short-circuiting
3. **Low Impact**: Function ordering, comparison operators, increment style

## Best Practices Summary

1. ✅ Always use explicit function visibility (`external`, `public`, `internal`, `private`)
2. ✅ Use `calldata` for external function parameters
3. ✅ Cache storage variables in memory before loops
4. ✅ Use `uint256` instead of smaller uint types for storage
5. ✅ Prefer `bytes32` over `string` when possible
6. ✅ Use `constant` for compile-time constants
7. ✅ Use `immutable` for deployment-time constants
8. ✅ Pack structs efficiently (bit packing)
9. ✅ Remove dead code and unreachable paths
10. ✅ Use custom errors (Solidity 0.8.4+) instead of revert strings

## References

### Articles & Guides
- [Optimizing Your Solidity Contract's Gas Usage](https://medium.com/coinmonks/optimizing-your-solidity-contracts-gas-usage-9d65334db6c7)
- [How to Write an Optimized Gas Cost Smart Contract](https://ethereum.stackexchange.com/questions/28813/how-to-write-an-optimized-gas-cost-smart-contract)
- [Why Does uint8 Cost More Gas Than uint256?](https://ethereum.stackexchange.com/questions/3067/why-does-uint8-cost-more-gas-than-uint256)
- [Use String Type or bytes32?](https://ethereum.stackexchange.com/questions/11556/use-string-type-or-bytes32)

### Research Papers
- [Under-Optimized Smart Contracts Devour Your Money](https://arxiv.org/pdf/1703.03994.pdf)

### Tools & Resources
- [Solidity Optimize Name Tool](https://emn178.github.io/solidity-optimize-name/) - Function name optimizer
- [Re-Golf Course](https://github.com/ZeroEkkusu/re-golf-course) - Gas golfing examples
- [Gas Golfing Gist](https://gist.github.com/hrkrshnn/ee8fabd532058307229d65dcd5836ddc)

### Videos
- [Gas Optimization Techniques](https://www.youtube.com/watch?v=qwBkeJ84d2g&feature=youtu.be&t=68)

## Contributing

Contributions are welcome! If you have additional gas optimization patterns or improvements to existing ones, please feel free to submit a pull request.

## License

This repository is open source and available for educational purposes.

---

**Note**: Gas costs mentioned in this repository are approximate and may vary based on network conditions, Solidity compiler version, and EVM implementation. Always benchmark your specific use case.
