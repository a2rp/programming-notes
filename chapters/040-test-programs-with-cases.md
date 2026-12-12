# Chapter 040 - Test Programs with Cases

## A test checks expected behavior

A test supplies inputs, runs code, and compares actual results with expected results. A **unit test** checks one small function or unit. An integration test checks cooperating parts. A manual test is useful while learning, but repeatable automated tests make regressions easier to catch.

```text
ASSERT add(2, 3) = 5
ASSERT add(0, 0) = 0
```

Each assertion should fail clearly when the actual result differs from the expected result.

## Select representative cases

- Typical valid input.
- Minimum and maximum allowed values.
- Empty and single-item collections.
- Invalid type or format.
- Boundary values just below, at, and above a threshold.

For a rule `score >= 50`, test 49, 50, and 51. This checks the boundary rather than only an easy example.

## Test behavior, not implementation details

Tests should usually describe what a user or caller can observe. A test that depends on an internal temporary variable may break when the implementation is improved even if behavior is unchanged.

## Exercises with solutions

1. **Test a function that returns the larger number.** Solution: check `(3, 8) -> 8`, `(8, 3) -> 8`, and `(5, 5) -> 5`.
2. **What cases test an empty-list average?** Solution: verify the documented behavior, such as a validation error or an optional result, instead of assuming a numeric answer.
3. **Why test 49, 50, and 51 for a pass threshold of 50?** Solution: they check below, exactly at, and above the boundary.

## Coding challenge: test even-number logic

Write test cases for `isEven(number)`.

```text
ASSERT isEven(4) = true
ASSERT isEven(5) = false
ASSERT isEven(0) = true
ASSERT isEven(-2) = true
```

**Solved:** These tests cover positive even, positive odd, zero, and negative even values. The function can use `number MOD 2 = 0` under the language's remainder rules.

## References

- [MDN: JavaScript testing](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Testing)
