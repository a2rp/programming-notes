# Chapter 036 - Understand Character Encoding

## Text becomes bytes through an encoding

Humans see characters; computers store numeric data. A character encoding maps text to bytes. ASCII represents a limited set of basic characters. Unicode defines code points for a broad range of writing systems and symbols. UTF-8 is a common variable-length encoding for Unicode text.

## One visible character may use multiple units

In UTF-8, a basic English letter commonly uses one byte, while many other characters use multiple bytes. Some visible symbols are composed from multiple Unicode code points. Therefore byte length, code point count, and user-perceived character count can differ.

```text
text = "A"
character count = 1
UTF-8 byte count = 1
```

For a non-English symbol, the character count may be one while the byte count is greater than one.

## Why encoding matters

Incorrect encoding can produce unreadable text. Slicing a UTF-8 string at an arbitrary byte boundary can split a character. When processing user-facing text, use language libraries that understand Unicode instead of assuming every character is one byte.

## Exercises with solutions

1. **Are character count and byte count always equal?** Solution: no, encodings may use multiple bytes per character.
2. **Why should a file's encoding be consistent?** Solution: readers must decode the bytes using the same encoding to reconstruct the intended text.
3. **What can go wrong when slicing raw bytes?** Solution: the slice may cut through a multi-byte encoded character.

## Coding challenge: safe text summary

Given a user-provided message, display its character count using a Unicode-aware text operation and its encoded byte count using UTF-8.

```text
characterCount = UNICODE_LENGTH(message)
byteCount = LENGTH(ENCODE_UTF8(message))
OUTPUT characterCount, byteCount
```

**Solved:** For a simple ASCII message `"Hi"`, both counts are 2. For many non-ASCII messages, the UTF-8 byte count can be larger. The exact Unicode length function depends on the language and what it counts as a character.

## References

- [W3C: Character encodings](https://www.w3.org/International/articles/definitions-characters/)
