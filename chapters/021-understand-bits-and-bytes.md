# Chapter 021 - Understand Bits and Bytes

## The smallest digital unit

A **bit** is a binary digit with value 0 or 1. A **byte** is commonly a group of 8 bits. Bits represent data inside computers, from numbers and letters to colors and instructions.

```text
1 bit:       0 or 1
4 bits:      0101
8 bits:      00000101
```

With `n` bits, there are `2^n` possible patterns. Four bits represent 16 patterns, from `0000` to `1111`. Eight bits represent 256 patterns.

## Bits and storage size

One byte has 8 bits. A 16-bit value uses 2 bytes, and a 32-bit value uses 4 bytes. Storage units are often described with decimal prefixes such as kilobyte = 1,000 bytes or binary prefixes such as kibibyte = 1,024 bytes. Check which convention a context uses.

## Unsigned and signed ranges

An unsigned 8-bit integer has 256 possible values, from 0 through 255. A common signed representation uses those patterns to represent values from -128 through 127. The exact representation and overflow behavior depend on the language and hardware model. Avoid assuming integer overflow is harmless.

## Storage examples

- A Boolean may be represented logically by one bit, although a language may allocate more storage.
- An ASCII-compatible character commonly takes one byte, while modern text may use variable numbers of bytes per character.
- A color channel stored in 8 bits can represent 256 intensity levels.

Logical data type size and actual memory allocation are not always the same. Compilers may align values or add padding.

## Exercises with solutions

1. **How many patterns can 3 bits represent?** Solution: `2^3 = 8` patterns.
2. **How many bits are in 4 bytes?** Solution: `4 * 8 = 32` bits.
3. **How many unsigned values can 8 bits represent?** Solution: `2^8 = 256`, values 0 through 255.

## Coding challenge: storage calculator

Read a whole number of bytes and report the equivalent number of bits.

```text
INPUT byteCount
CONSTANT BITS_PER_BYTE = 8
bitCount = byteCount * BITS_PER_BYTE
OUTPUT bitCount
```

**Solved:** For 12 bytes, `12 * 8 = 96` bits. For a real implementation, reject negative byte counts and decide how very large values are handled.

## References

- [MDN: Bits and bytes](https://developer.mozilla.org/en-US/docs/Glossary/Byte)
