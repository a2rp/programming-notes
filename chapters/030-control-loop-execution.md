# Chapter 030 - Control Loop Execution

## Stop, skip, or continue

Loops can use `BREAK` to leave the loop immediately and `CONTINUE` to skip the rest of the current iteration. These controls are useful for search and filtering, but the loop's normal condition should still be understandable.

```text
FOR EACH number IN [4, 8, 11, 15]
    IF number = 11 THEN BREAK
    OUTPUT number
END FOR
```

This displays 4 and 8, then stops when it finds 11.

## Skip one item

```text
total = 0
FOR EACH number IN [1, -2, 3]
    IF number < 0 THEN CONTINUE
    total = total + number
END FOR
```

The negative value is skipped and total becomes 4. Make sure the loop's progress update still occurs when using `CONTINUE` in a manual while loop.

## Sentinel-controlled input

A sentinel value marks the end of input. For example, read numbers until the user enters `-1`. Do not include the sentinel in the calculation unless the task explicitly says so. If every number could be valid, use a separate end signal rather than an ambiguous sentinel.

## Common pitfalls

- A `BREAK` inside nested loops normally exits only the nearest loop.
- `CONTINUE` can accidentally skip an index increment and create an infinite loop.
- Too many exits make control flow difficult to trace.

## Exercises with solutions

1. **What does `BREAK` do?** Solution: exits the nearest enclosing loop.
2. **What does `CONTINUE` do?** Solution: skips the remaining statements in the current iteration and advances to the next one.
3. **Sum values `[2, -1, 5]`, skipping negatives.** Solution: add 2, skip -1, add 5. Total is 7.

## Coding challenge: first matching item

Search `[3, 6, 9, 12]` for the first value greater than 7 and stop when found.

```text
found = false
FOR EACH number IN values
    IF number > 7 THEN
        result = number
        found = true
        BREAK
    END IF
END FOR
```

**Solved:** The first matching value is 9. `BREAK` prevents unnecessary checks of 12. If no value matches, `found` remains false and the caller should handle that case.

## References

- [MDN: Loops](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Loops)
