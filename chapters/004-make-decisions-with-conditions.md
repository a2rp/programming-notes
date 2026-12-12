# Chapter 004 - Make Decisions with Conditions

## A program can choose a path

A conditional statement runs different instructions depending on whether a condition is true or false. The condition is a Boolean expression, which evaluates to one of those two outcomes.

```text
IF condition THEN
    instructions when true
ELSE
    instructions when false
END IF
```

Some programming languages use braces instead of `THEN` and `END IF`. The shape of the decision is the same.

## Example: check an age limit

```text
IF age >= 18 THEN
    OUTPUT "Eligible"
ELSE
    OUTPUT "Not yet eligible"
END IF
```

For `age = 20`, the comparison `20 >= 18` is true, so the first message is shown. For `age = 16`, the second message is shown. The condition uses `>=`, which includes the boundary value 18.

## Multiple alternatives

Use an else-if chain when exactly one of several ranges should be selected:

```text
IF score >= 90 THEN
    grade = "A"
ELSE IF score >= 80 THEN
    grade = "B"
ELSE IF score >= 70 THEN
    grade = "C"
ELSE
    grade = "Needs more practice"
END IF
```

Test the most restrictive threshold first. If the `score >= 70` check came first, a score of 95 would match it and never reach the A check.

## Combine conditions

```text
IF age >= 18 AND hasId = true THEN
    OUTPUT "Entry allowed"
END IF
```

`AND` requires both conditions to be true. `OR` requires at least one to be true. `NOT` reverses a Boolean result. Parentheses make complex conditions easier to read: `age >= 18 AND (hasTicket OR isGuest)`.

## Validate boundaries

For a score accepted from 0 through 100 inclusive, check both ends: `score >= 0 AND score <= 100`. A check that only tests `score <= 100` wrongly accepts negative scores.

## Exercises with solutions

1. **Is 14 even?** Solution: test `14 MOD 2 = 0`; this is true, so output `Even`.
2. **Return the larger of 8 and 5.** Solution: `IF a > b THEN larger = a ELSE larger = b`; result is `8`.
3. **Allow access to a member aged 18 or older.** Solution: `IF age >= 18 THEN allowAccess = true ELSE allowAccess = false`.

## Coding challenge: shipping fee

Shipping is free for orders of at least 50 units. Otherwise it costs 6 units. Compute the final amount for an order value.

```text
INPUT orderValue
IF orderValue >= 50 THEN
    shipping = 0
ELSE
    shipping = 6
END IF
total = orderValue + shipping
OUTPUT shipping, total
```

**Solved:** For `orderValue = 44`, shipping is `6` and total is `50`. For `orderValue = 50`, shipping is `0` and total is `50`. The boundary test confirms the rule says “at least.”

## References

- [MDN: Conditional statements](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Conditionals)
