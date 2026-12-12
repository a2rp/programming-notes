# Chapter 051 - Introduce Functional Thinking

## Functions as values and transformations

Functional programming emphasizes expressions, transformations, and functions that avoid changing shared state. A pure function returns the same result for the same inputs and has no observable side effects.

```text
FUNCTION square(number)
    RETURN number * number
END FUNCTION
```

`square(4)` always returns 16. It does not read or update global state.

## Transform collections

Map transforms each item; filter keeps items that match a condition; reduce combines items into one result. These operations may be built-in functions or expressed with loops.

```text
values = [1, 2, 3]
doubled = MAP(values, value => value * 2)
```

The result is `[2, 4, 6]`. This describes the transformation directly without manually managing an output index.

## Immutability and side effects

Immutable data is not changed after creation. Instead, operations create new values. This can make reasoning and testing easier, especially when code shares data. Input/output, file writes, and user interaction are side effects and should be kept at clear boundaries.

## Exercises with solutions

1. **Is `square(n)` pure if it returns only `n * n`?** Solution: yes, assuming no hidden state or side effects.
2. **Filter `[2, 5, 8]` for values over 4.** Solution: `[5, 8]`.
3. **Reduce `[3, 4, 5]` by addition.** Solution: 12.

## Coding challenge: transform and total

Double `[2, 3, 4]`, then add the transformed values.

```text
doubled = MAP(values, value => value * 2)
total = REDUCE(doubled, 0, (sum, value) => sum + value)
```

**Solved:** doubled list is `[4, 6, 8]`, total is 18. A loop can produce the same result; choose the style that is clearest in the language and project.

## References

- [MDN: Functional programming](https://developer.mozilla.org/en-US/docs/Glossary/First-class_Function)
