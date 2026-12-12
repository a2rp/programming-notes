# Chapter 035 - Handle Missing Values Safely

## Missing is different from zero or empty text

Programs often receive absent data. A null-like value or optional type represents “there is no value.” That is distinct from `0`, `false`, or `""`, each of which is a real value.

```text
nickname = NONE
IF nickname exists THEN
    OUTPUT nickname
ELSE
    OUTPUT "No nickname provided"
END IF
```

The check prevents trying to display a value that does not exist.

## Optional values make absence explicit

An optional value can contain a value or be empty. A safe program checks which case it has before using the contained value. Some languages provide defaulting operators, but a default should make sense for the problem.

```text
displayName = nickname OR ELSE "Guest"
```

This is useful when absence is expected. It is unsafe to replace every missing value with zero because zero may have a meaningful interpretation.

## Avoid unsafe assumptions

Do not immediately access a field on a value that might be absent. Validate at input boundaries and communicate whether missing data is permitted, defaulted, or an error.

## Exercises with solutions

1. **Is missing quantity the same as quantity zero?** Solution: no. Missing means unknown or absent; zero means a known count of none.
2. **What should happen if a middle name is absent?** Solution: omit it from the formatted name rather than displaying a null marker.
3. **Why check optional data before use?** Solution: to prevent errors and handle the absent case deliberately.

## Coding challenge: safe greeting

Create a greeting that uses a provided name, or `Guest` when the name is missing or blank.

```text
IF name is missing OR TRIM(name) = "" THEN
    displayName = "Guest"
ELSE
    displayName = TRIM(name)
END IF
OUTPUT "Hello, ", displayName
```

**Solved:** missing input displays `Hello, Guest`; input `"  Nia "` displays `Hello, Nia`. The blank check is separate from the missing-value check.

## References

- [MDN: null](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/null)
