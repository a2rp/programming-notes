# Chapter 002 - Store and Update Values

## What is a variable?

A variable is a named place in a program where a value can be stored. Think of it as a labeled box. The label helps humans explain what the value means, while the program uses that label to read or update the value.

In pseudocode, `score = 10` means “store 10 in score.” In many languages, a declaration also states what kind of value the variable can hold. Exact syntax differs, but the ideas of naming, initialization, reading, and updating are shared.

## Choose meaningful names

Prefer `itemCount`, `temperatureCelsius`, or `accountBalance` over `x`, `n`, or `b`. Names usually begin with a letter or underscore and then use letters, digits, or underscores. Spaces and punctuation are generally not allowed, and reserved language words cannot be used as names. Follow one consistent style, such as `camelCase`.

## Initialize before use

```text
name = "Mira"
age = 19
isEnrolled = true
OUTPUT name, age, isEnrolled
```

Initialization gives a variable its first known value. Reading an uninitialized variable can produce an error or an unpredictable value, depending on the language.

## Assignment replaces the current value

```text
score = 10
score = score + 5
OUTPUT score
```

The right side is evaluated first. `score + 5` is `15`, and then `15` is stored back in `score`. The final output is `15`. Assignment is different from a mathematical equality statement: it changes stored program state.

## Multiple values and swaps

```text
first = 4
second = 9
temporary = first
first = second
second = temporary
```

After these steps, `first` is `9` and `second` is `4`. The temporary variable safely holds one value while the other is replaced.

## Variables in a practical calculation

```text
unitPrice = 12.50
quantity = 3
subtotal = unitPrice * quantity
OUTPUT subtotal
```

The output is `37.5`. Separate values by meaning: do not reuse `unitPrice` to later hold the subtotal.

## Common mistakes

- Using unclear names that hide what a value represents.
- Updating a variable before assigning its first value.
- Confusing assignment with comparison. In many languages, `=` assigns and a different operator checks equality.
- Reusing one variable for unrelated meanings, making the algorithm hard to follow.

## Exercises with solutions

1. **Store a person's name and birth year.** Solution: `name = "Ravi"`; `birthYear = 2004`; output both.
2. **Increase `visits` from 7 by 1.** Solution: `visits = visits + 1`; the new value is `8`.
3. **Swap `left = 2` and `right = 8`.** Solution: save `left` in `temp`, assign `right` to `left`, then `temp` to `right`. Final values: `left = 8`, `right = 2`.

## Coding challenge: trip cost tracker

Given distance in kilometers and fuel use in liters per 100 kilometers, calculate fuel required. With 250 km and 8 liters per 100 km, the answer is 20 liters.

```text
distanceKm = 250
litersPer100Km = 8
fuelNeeded = distanceKm * litersPer100Km / 100
OUTPUT fuelNeeded
```

**Solved:** `250 * 8 / 100 = 20`. If the distance is zero, the result is zero. Use descriptive variables so each part of the calculation is clear.

## References

- [MDN: Variables](https://developer.mozilla.org/en-US/docs/Glossary/Variable)
