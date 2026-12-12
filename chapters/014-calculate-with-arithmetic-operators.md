# Chapter 014 - Calculate with Arithmetic Operators

## The basic operations

Arithmetic operators work with numbers. Common operations are addition `+`, subtraction `-`, multiplication `*`, division `/`, and remainder `MOD` or `%`. The exact symbols can vary by language.

```text
sum = 8 + 3          // 11
difference = 8 - 3   // 5
product = 8 * 3      // 24
quotient = 8 / 3     // may be 2 or about 2.667, depending on types
remainder = 8 MOD 3  // 2
```

## Integer and decimal division

If both operands are integers, some languages perform integer division: `8 / 3` becomes `2`. If either operand is a decimal, the result may be approximately `2.6667`. Make the intended type explicit when a fractional answer is required.

## Remainder is useful

```text
IF number MOD 2 = 0 THEN
    OUTPUT "Even"
ELSE
    OUTPUT "Odd"
END IF
```

An even number has remainder zero after division by 2. Remainder also helps wrap positions around a repeating range, such as selecting a weekday in a repeating seven-day cycle.

## Order of operations

Multiplication and division are generally evaluated before addition and subtraction. Parentheses can change or clarify the order. For example, `10 + 6 / 2` is 13, while `(10 + 6) / 2` is 8.

## Division by zero

Division by zero is undefined or raises an error in many contexts. Validate a divisor before dividing. Also decide how your program should handle a negative divisor and whether rounding is acceptable.

## Exercises with solutions

1. **Compute 17 MOD 5.** Solution: 5 fits 3 times with remainder `2`.
2. **Compute the average of 4 and 9.** Solution: `(4 + 9) / 2 = 6.5`; use decimal division.
3. **Split 125 minutes into hours and minutes.** Solution: `125 DIV 60 = 2` hours and `125 MOD 60 = 5` minutes.

## Coding challenge: split a duration

Convert a non-negative number of seconds into hours, minutes, and leftover seconds.

```text
INPUT totalSeconds
hours = totalSeconds DIV 3600
remaining = totalSeconds MOD 3600
minutes = remaining DIV 60
seconds = remaining MOD 60
OUTPUT hours, minutes, seconds
```

**Solved:** For `3672`, hours are `1`; remaining seconds are `72`; minutes are `1`; leftover seconds are `12`. Output `1:01:12` if zero-padding is desired.

## References

- [MDN: Arithmetic operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators)
