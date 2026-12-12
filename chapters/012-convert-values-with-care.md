# Chapter 012 - Convert Values with Care

## What is type conversion?

Type conversion changes a value from one type to another. A conversion may be automatic, called implicit conversion, or requested directly, called explicit conversion or casting. Whether a conversion is safe depends on the source and destination types.

```text
whole = 7
decimal = CONVERT_TO_DECIMAL(whole)
OUTPUT decimal
```

This conversion is safe for the value 7 and produces `7.0` in a decimal representation. Converting `7.9` to an integer may discard the fractional part or round, depending on the language and conversion method.

## Text to number requires validation

```text
textValue = "42"
IF textValue contains only valid digits THEN
    numberValue = PARSE_INTEGER(textValue)
    OUTPUT numberValue + 8
ELSE
    OUTPUT "Please enter a whole number"
END IF
```

For `"42"`, the result is 50. For `"four"`, parsing should be rejected rather than silently treated as zero.

## Narrowing may lose information

Converting a wide integer into a smaller integer type can overflow if the value is outside its allowed range. Converting a decimal to an integer can lose its fractional portion. Before converting, ask whether the destination can represent every relevant source value.

## Boolean conversions vary

Some languages treat zero, an empty string, or a null-like value as false. Others require an actual Boolean. Avoid relying on implicit truthiness when the rule is important; write the comparison explicitly, such as `count > 0`.

## Exercises with solutions

1. **Convert text `"18"` to a number and add 2.** Solution: validate and parse first; result is `20`.
2. **What may happen when 5.8 is converted to an integer?** Solution: the fractional part may be truncated or rounded; the language's conversion rule determines which.
3. **Should `"12x"` be parsed as an integer?** Solution: no. It is not a valid whole-number string, so report invalid input.

## Coding challenge: safe age input

Read an age supplied as text. Accept only digits, convert it to an integer, and report whether it is at least 18.

```text
INPUT ageText
IF ageText is not a valid non-negative integer THEN
    OUTPUT "Invalid age"
ELSE
    age = PARSE_INTEGER(ageText)
    IF age >= 18 THEN OUTPUT "Adult" ELSE OUTPUT "Under 18"
END IF
```

**Solved:** Input `"20"` becomes integer 20 and displays `Adult`; input `"12x"` displays `Invalid age`. Validation precedes conversion and comparison.

## References

- [MDN: Type coercion](https://developer.mozilla.org/en-US/docs/Glossary/Type_coercion)
