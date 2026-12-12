# Chapter 010 - Work with Text as Strings

## A string stores text

A string is a sequence of characters, such as a name, sentence, or file path. Strings are often written between quotes. A number written as text, such as `"42"`, is not automatically the same as numeric value `42`.

```text
firstName = "Asha"
greeting = "Hello, " + firstName
OUTPUT greeting
```

In languages where `+` joins strings, the output is `Hello, Asha`. Other languages use a dedicated concatenation operation or interpolation syntax.

## Length and indexing

```text
word = "code"
OUTPUT LENGTH(word)
OUTPUT word[0]
```

The length is 4. With zero-based indexing, `word[0]` is `c`. Some languages treat text as Unicode characters or encoded units, so “one visible character” may not always equal one index position.

## Useful operations

- **Concatenate:** combine pieces of text, such as first and last name.
- **Length:** count the string's stored units according to the language.
- **Slice:** take a portion using a start position and length or end position.
- **Search:** find whether a smaller string occurs within a larger one.
- **Normalize case:** convert to lower or upper case for case-insensitive comparisons.
- **Trim:** remove extra whitespace from the beginning and end.

```text
rawName = "  Mira  "
cleanName = TRIM(rawName)
normalized = LOWERCASE(cleanName)
OUTPUT normalized
```

The output is `mira`. Keep the original if the display version needs its capitalization.

## Strings may be immutable

In many languages, string operations create a new string rather than changing the original. For example, `name = UPPERCASE(name)` assigns a transformed result back to `name`. Check the language's behavior when repeatedly building large text.

## Escape special characters

Quotes and new lines inside string literals often need escaping. A backslash can introduce an escape such as `\n` for a line break or `\"` for a quote, though exact escape sequences depend on the language.

## Exercises with solutions

1. **Join `"Good"` and `" morning"`.** Solution: concatenate them to get `Good morning`.
2. **What is the length of `"sun"`?** Solution: 3 stored characters in this simple example.
3. **Normalize `"  Jo  "` for comparison.** Solution: trim it to `Jo`, then lowercase it to `jo`.

## Coding challenge: initials

Given first name `"Mina"` and last name `"Shah"`, create initials `M.S.`. Assume each name is non-empty and indexes are zero-based.

```text
firstName = "Mina"
lastName = "Shah"
initials = UPPERCASE(firstName[0]) + "." + UPPERCASE(lastName[0]) + "."
OUTPUT initials
```

**Solved:** the first characters are `M` and `S`, so the output is `M.S.`. A robust version validates that both strings contain at least one character first.

## References

- [MDN: String](https://developer.mozilla.org/en-US/docs/Glossary/String)
