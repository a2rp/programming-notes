# Chapter 003 - Protect Values That Should Not Change

## Variables and constants

A variable is expected to change while a program runs. A **constant** names a value that should stay fixed after it is defined. Examples include a tax rate used throughout one calculation, the number of days in a week, or a conversion factor.

The exact declaration syntax depends on the language. Some languages use a `const` or `final` keyword; pseudocode can simply label the value as constant:

```text
CONSTANT DAYS_PER_WEEK = 7
CONSTANT TAX_RATE = 0.05
weeks = 3
days = weeks * DAYS_PER_WEEK
OUTPUT days
```

The output is `21`. The name `DAYS_PER_WEEK` communicates why the number `7` appears. If the rule is represented by a name, the calculation is easier to understand and maintain.

## Why constants help

- They prevent accidental changes to values intended to stay fixed.
- They give meaningful names to values that might otherwise look like unexplained numbers.
- They let you update a rule in one place.
- They make assumptions visible to a reader.

## Example: circle measurements

```text
CONSTANT PI_APPROX = 3.14159
radius = 2
area = PI_APPROX * radius * radius
circumference = 2 * PI_APPROX * radius
OUTPUT area, circumference
```

For radius `2`, area is about `12.56636` and circumference is about `12.56636`. One constant supports two calculations consistently.

## Example: calculate a discounted price

```text
CONSTANT DISCOUNT_RATE = 0.10
price = 80
discount = price * DISCOUNT_RATE
finalPrice = price - discount
OUTPUT finalPrice
```

The final price is `72`. If the discount policy changes, edit the constant once rather than hunting for repeated `0.10` values.

## Naming and limitations

Many languages use uppercase names with underscores for constants, such as `MAX_ATTEMPTS`. This is a convention, not a universal rule. A constant prevents reassignment of the binding in some languages, but it may not make a complex object and everything inside it immutable. Learn the precise behavior of the language you use.

Do not turn every number into a constant. A number that is obvious and used once, such as `index + 1`, may not need a name. Name values that represent a rule, limit, or reusable assumption.

## Exercises with solutions

1. **Name the number of hours in a day.** Solution: `CONSTANT HOURS_PER_DAY = 24`.
2. **A 15% tip on a bill of 40.** Solution: `CONSTANT TIP_RATE = 0.15`; `tip = 40 * TIP_RATE = 6`.
3. **Why use `MAX_RETRIES = 3` instead of writing 3 in several conditions?** Solution: the name explains the rule, and one edit updates every use consistently.

## Coding challenge: temperature converter

Use the conversion rule `fahrenheit = celsius * 9 / 5 + 32`. Name `9`, `5`, and `32` as constants, then convert `20` Celsius.

```text
CONSTANT SCALE_NUMERATOR = 9
CONSTANT SCALE_DENOMINATOR = 5
CONSTANT FREEZING_POINT_F = 32
celsius = 20
fahrenheit = celsius * SCALE_NUMERATOR / SCALE_DENOMINATOR + FREEZING_POINT_F
OUTPUT fahrenheit
```

**Solved:** `20 * 9 / 5 + 32 = 68`. The named constants expose the conversion rule and make the calculation readable.

## References

- [MDN: const](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)
