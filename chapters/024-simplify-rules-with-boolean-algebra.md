# Chapter 024 - Simplify Rules with Boolean Algebra

## Boolean values and expressions

Boolean algebra works with true and false values. It is the mathematical foundation of conditions and digital logic. Common operations are AND, OR, and NOT. Truth tables list the result for every possible input combination.

| A | NOT A |
| --- | --- |
| false | true |
| true | false |

| A | B | A AND B | A OR B |
| --- | --- | --- | --- |
| false | false | false | false |
| false | true | false | true |
| true | false | false | true |
| true | true | true | true |

## Useful identities

- Identity: `A AND true = A`; `A OR false = A`.
- Domination: `A AND false = false`; `A OR true = true`.
- Idempotent: `A AND A = A`; `A OR A = A`.
- Double negation: `NOT (NOT A) = A`.
- De Morgan: `NOT (A AND B) = (NOT A) OR (NOT B)`.
- De Morgan: `NOT (A OR B) = (NOT A) AND (NOT B)`.

These laws let us simplify long conditions while preserving their meaning. Parentheses show which values are grouped.

## Example: simplify a condition

Suppose access is denied when either `locked` is true or `suspended` is true. The equivalent allowed condition is:

```text
NOT (locked OR suspended)
```

By De Morgan's law, this is equivalent to:

```text
NOT locked AND NOT suspended
```

Both rules allow access only when neither blocking condition is true.

## From natural language to logic

Translate each phrase carefully. “Both A and B” means `A AND B`. “At least one of A or B” means `A OR B`. “Neither A nor B” means `NOT A AND NOT B`. Always identify whether “or” is inclusive, which means both may be true, or exclusive, which means exactly one is true.

## Exercises with solutions

1. **Simplify `A AND true`.** Solution: `A`.
2. **Rewrite `NOT (A AND B)`.** Solution: `NOT A OR NOT B`.
3. **Express “neither raining nor windy.”** Solution: `NOT raining AND NOT windy`.

## Coding challenge: simplify a permission rule

A user may view a record when the record is public or the user is its owner, provided the account is not suspended. Write the condition and test: public false, owner true, suspended false.

```text
mayView = (isPublic OR isOwner) AND NOT isSuspended
```

**Solved:** `(false OR true) AND NOT false` becomes `true AND true`, therefore `mayView` is true. If the account is suspended, the final AND makes the result false regardless of ownership or visibility.

## References

- [NIST: Boolean algebra](https://www.nist.gov/dads/HTML/booleanAlgebra.html)
