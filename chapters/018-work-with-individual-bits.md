# Chapter 018 - Work with Individual Bits

## Bits and bitwise operators

A bit is a binary digit, either 0 or 1. Bitwise operators apply Boolean-like operations independently to corresponding bit positions of integer values. They are used in flags, compact formats, low-level protocols, and some performance-sensitive tasks.

Common operators include AND `&`, OR `|`, XOR `^`, NOT `~`, left shift `<<`, and right shift `>>`. Symbols and signed-shift behavior vary across languages.

## Example with small binary values

```text
  0101   // decimal 5
& 0011   // decimal 3
  ----
  0001   // decimal 1
```

Only positions containing 1 in both operands remain 1. For OR, either input bit can set the result. XOR sets a bit when the inputs differ.

## Use masks for flags

Suppose bit 0 means `READ` and bit 1 means `WRITE`:

```text
READ = 0001
WRITE = 0010
permissions = READ OR WRITE = 0011
canRead = (permissions AND READ) != 0
```

`canRead` is true. To add a flag, OR in its mask. To remove a flag, use an AND with the inverted mask, following the language's fixed-width integer rules.

## Shifts

For a non-negative integer in a simple unsigned model, shifting left by one position often multiplies by 2, and shifting right by one often divides by 2 while discarding the remainder. Overflow and sign behavior make this shortcut language- and type-dependent.

## Exercises with solutions

1. **Compute `0101 AND 0011`.** Solution: `0001`.
2. **Compute `0101 OR 0011`.** Solution: `0111`.
3. **How do you test whether mask `0100` is present in flags `0110`?** Solution: `(flags AND mask) != 0`; result is true.

## Coding challenge: toggle a feature flag

Use mask `0100` to toggle one permission bit in flags `0010`.

```text
flags = 0010
mask = 0100
flags = flags XOR mask
OUTPUT flags
```

**Solved:** XOR changes the selected bit and leaves other bits alone, so `0010 XOR 0100 = 0110`. Applying the same operation again restores `0010`.

## References

- [MDN: Bitwise operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators)
