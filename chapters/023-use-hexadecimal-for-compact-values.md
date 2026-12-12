# Chapter 023 - Use Hexadecimal for Compact Values

## Base sixteen

Hexadecimal, or hex, is a base-16 number system. It uses digits `0` through `9` and letters `A` through `F` for values 10 through 15. Uppercase and lowercase letters represent the same values.

| Hex digit | Decimal value | Four-bit binary |
| --- | ---: | --- |
| `0` | 0 | `0000` |
| `5` | 5 | `0101` |
| `A` | 10 | `1010` |
| `F` | 15 | `1111` |

One hex digit corresponds exactly to four binary bits, called a nibble. Two hex digits correspond to one byte. Some languages use a prefix such as `0x` for a hexadecimal literal.

## Convert hex to decimal

Each position has a power-of-16 weight:

```text
2F₁₆ = 2*16 + 15 = 47₁₀
```

For multiple digits, multiply each digit by the positional weight and add. Example: `1A3₁₆ = 1*256 + 10*16 + 3 = 419₁₀`.

## Convert between binary and hex

Group binary digits into groups of four from the right, adding leading zeroes if needed:

```text
Binary 11010110 -> 1101 0110 -> D 6 -> hexadecimal D6
```

This compact form is helpful for inspecting byte values, color codes, and bit masks.

## Exercises with solutions

1. **Convert `A₁₆` to decimal.** Solution: `10`.
2. **Convert `1C₁₆` to decimal.** Solution: `1*16 + 12 = 28`.
3. **Convert binary `1111 0000` to hex.** Solution: `F0`.

## Coding challenge: convert one byte to hex digits

Convert the decimal value 173 into two hex digits by dividing by 16.

```text
value = 173
highDigit = value DIV 16
lowDigit = value MOD 16
OUTPUT HEX_DIGIT(highDigit), HEX_DIGIT(lowDigit)
```

**Solved:** `173 DIV 16 = 10`, which maps to `A`; remainder is `13`, which maps to `D`. The byte is `AD` in hexadecimal. A general implementation needs a lookup from 0 through 15 to the symbols `0` through `F`.

## References

- [MDN: Hexadecimal](https://developer.mozilla.org/en-US/docs/Glossary/Hexadecimal)
