# Chapter 016 - Compare Values and Test Rules

## Comparisons produce Boolean results

Comparison operators ask whether two values have a relationship. Typical operators are equal to, not equal to, greater than, less than, greater than or equal to, and less than or equal to. The result is true or false and can be used in a condition.

| Meaning | Common notation |
| --- | --- |
| equal | `==` |
| not equal | `!=` |
| greater than | `>` |
| less than | `<` |
| at least | `>=` |
| at most | `<=` |

Syntax varies. In some contexts, `=` means equality, so use the conventions of the language you're learning.

## Example: range check

```text
score = 84
passed = score >= 50
validScore = score >= 0 AND score <= 100
OUTPUT passed, validScore
```

Both results are true. For `score = 120`, `passed` stays true but `validScore` is false. This shows why checking only the lower bound is insufficient.

## Compare text carefully

Text comparisons may be case-sensitive and may follow language-specific ordering rules. `"Sam"` and `"sam"` can be treated as different. For case-insensitive comparison, normalize both values consistently before comparing. Avoid assuming that alphabetic ordering matches every locale.

## Equality and approximate numbers

Floating-point decimals may contain small representation errors. Instead of asking whether two calculated decimal values are exactly equal, compare whether their difference is within a small tolerance:

```text
approximatelyEqual = ABS(actual - expected) < tolerance
```

## Exercises with solutions

1. **Is 7 greater than 4?** Solution: `7 > 4` is true.
2. **Is 13 within 1 through 10 inclusive?** Solution: test `13 >= 1 AND 13 <= 10`; result is false.
3. **Does `5 != 5` hold?** Solution: no, it is false because the values are equal.

## Coding challenge: classify a result

Accept a score from 0 to 100. Display `Invalid` outside the range, `Pass` for 50 or more, otherwise `Try again`.

```text
IF score < 0 OR score > 100 THEN
    OUTPUT "Invalid"
ELSE IF score >= 50 THEN
    OUTPUT "Pass"
ELSE
    OUTPUT "Try again"
END IF
```

**Solved:** `84` is Pass, `49` is Try again, and `101` is Invalid. The invalid check comes first so out-of-range scores cannot pass.

## References

- [MDN: Equality comparisons](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)
