# Chapter 053 - Understand Memory and Performance

## Programs use memory for values

Memory holds the data and instructions a program needs. A variable may contain a value directly or a reference to data elsewhere. The details depend on language and runtime. Beginners should first understand object lifetime, copying, references, and collection growth before attempting low-level optimization.

## Stack and heap as a mental model

Many systems describe short-lived function-call data as using a stack and dynamically created objects as using a heap. This is a useful introductory model, not a universal description of every runtime. Some languages manage memory automatically; others require explicit allocation and release.

## Performance starts with measurement

Prefer a clear correct implementation first. If it is too slow, measure the relevant operation and input size, inspect algorithmic complexity, and optimize the actual bottleneck. Avoid guessing based on how short the source code looks.

## Memory-safe habits

- Release resources such as files when finished.
- Avoid retaining large collections that are no longer needed.
- Validate indexes and sizes before using them.
- Understand whether a copy is shallow or deep.
- In manual-memory languages, match every allocation with the correct release and do not use data after release.

## Exercises with solutions

1. **Should you optimize before measuring?** Solution: usually no. First make behavior correct, then measure and target the bottleneck.
2. **Why can an unused large list be a problem?** Solution: it occupies memory and may increase resource use or cause failure.
3. **What is a dangling reference?** Solution: a reference to data whose lifetime has ended or that is no longer valid.

## Coding challenge: compare two search plans

Choose how to find a value in a large sorted list and explain the tradeoff.

**Solved:** Binary search repeatedly halves the search range and has logarithmic comparison growth, but requires sorted data and a consistent ordering. Linear search works without sorting but may inspect every item. If the list is small or searched once, linear search may be simpler; measure the real use case.

## References

- [MDN: Memory management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_management)
