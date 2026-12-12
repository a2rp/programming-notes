# Chapter 022 - Read and Convert Binary Numbers

## Base two uses two digits

Binary is a base-2 number system. Each position represents a power of 2, beginning at the right with `2^0 = 1`.

```text
Binary:  1 0 1 1
Weights: 8 4 2 1
```

So `1011` in binary is `8 + 0 + 2 + 1 = 11` in decimal. A prefix such as `0b` is used in some programming languages to mark a binary literal.

## Convert binary to decimal

Multiply each digit by its positional weight and add the results:

```text
11010₂ = 1*16 + 1*8 + 0*4 + 1*2 + 0*1 = 26₁₀
```

The subscript identifies the base. Without a base label, a string of digits can be ambiguous.

## Convert decimal to binary

Repeatedly divide by 2 and record remainders, then read the remainders from bottom to top.

```text
13 DIV 2 = 6 remainder 1
 6 DIV 2 = 3 remainder 0
 3 DIV 2 = 1 remainder 1
 1 DIV 2 = 0 remainder 1
```

Reading upward gives `1101₂`, which equals decimal 13. For zero, the binary representation is `0`.

## Binary place values

For `n` binary digits, the largest unsigned value is `2^n - 1`. Four bits range from 0 to 15. Leading zeroes may be kept when a fixed-width representation is useful, such as `0011` for a 4-bit value of 3.

## Exercises with solutions

1. **Convert `101₂` to decimal.** Solution: `4 + 0 + 1 = 5`.
2. **Convert decimal 6 to binary.** Solution: `6 = 4 + 2`, so `110₂`.
3. **What is the decimal value of `10000₂`?** Solution: the leftmost 1 has weight 16, so result is 16.

## Coding challenge: binary place-value evaluator

Evaluate the four-bit string `1010` from left to right using weights 8, 4, 2, 1.

```text
bits = [1, 0, 1, 0]
weights = [8, 4, 2, 1]
value = 0
FOR index FROM 0 TO 3
    value = value + bits[index] * weights[index]
END FOR
OUTPUT value
```

**Solved:** `1*8 + 0*4 + 1*2 + 0*1 = 10`. A general version can calculate each weight as a power of two based on the remaining positions.

## References

- [Khan Academy: Binary numbers](https://www.khanacademy.org/computing/computer-science/informationtheory)
