# Chapter 017 - Combine Conditions with Logic

## Boolean logic builds decisions

Logical operators combine true/false values. `AND` is true only when both sides are true. `OR` is true when at least one side is true. `NOT` reverses the value.

| A | B | A AND B | A OR B |
| --- | --- | --- | --- |
| false | false | false | false |
| false | true | false | true |
| true | false | false | true |
| true | true | true | true |

## Example: entry rule

```text
hasTicket = true
age = 16
withAdult = true
allowed = hasTicket AND (age >= 18 OR withAdult)
```

`age >= 18` is false, `withAdult` is true, so the parentheses evaluate to true. Since `hasTicket` is also true, `allowed` is true.

## Short-circuit evaluation

Some languages stop evaluating a logical expression as soon as its outcome is known. In `item exists AND item.value > 0`, short-circuiting may prevent access to `item.value` when the item does not exist. This is useful for safe guards, but do not rely on side effects hidden inside conditions.

## De Morgan's laws

`NOT (A AND B)` is equivalent to `(NOT A) OR (NOT B)`. `NOT (A OR B)` is equivalent to `(NOT A) AND (NOT B)`. These identities help simplify conditions. Add parentheses to express intended grouping and avoid precedence mistakes.

## Exercises with solutions

1. **Evaluate `true AND false`.** Solution: false.
2. **Evaluate `false OR true`.** Solution: true.
3. **Negate `isReady = true`.** Solution: `NOT isReady` is false.

## Coding challenge: account access

Access is allowed only when the account is active and the user either has a valid password or a valid recovery code.

```text
allowed = accountActive AND (passwordValid OR recoveryCodeValid)
```

**Solved:** Active account with invalid password but valid recovery code is allowed. An inactive account is denied even if both credentials are valid. Parentheses make the rule explicit.

## References

- [MDN: Logical operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Logical_AND)
