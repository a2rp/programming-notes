# Chapter 034 - Understand Copying, References, and Mutation

## A value can be copied or shared

When one variable is assigned to another, some languages copy the value. For objects and collections, assignment may instead copy a reference to the same underlying data. Then two names can refer to one mutable object.

```text
first = [1, 2]
second = first
APPEND(second, 3)
```

If assignment shares the list, `first` also appears as `[1, 2, 3]`. If it makes a copy, `first` remains `[1, 2]`. Know the language's rule and use an explicit copy when needed.

## Mutation versus a new value

Mutation changes an existing object. A non-mutating operation returns a new value. Immutable values cannot be changed in place. Immutable data can reduce surprising side effects, while mutation may be convenient for controlled updates.

## Aliasing risks

Aliasing occurs when multiple names refer to one object. Updating through one name changes what the others observe. This can be intentional, but it can also cause bugs when functions mutate shared input unexpectedly.

## Exercises with solutions

1. **What is aliasing?** Solution: two or more variable names refer to the same underlying object.
2. **Why might a function avoid mutating its input list?** Solution: callers can reuse the original data without unexpected changes.
3. **How can you keep an original list while editing?** Solution: create a shallow or deep copy as appropriate for nested values.

## Coding challenge: preserve the original

Given `scores = [70, 80]`, make a separate list with an extra score 90, leaving the original unchanged.

```text
updatedScores = COPY(scores)
APPEND(updatedScores, 90)
```

**Solved:** original remains `[70, 80]`; updated list is `[70, 80, 90]`. For nested collections, a shallow copy may still share inner lists, so choose copy depth intentionally.

## References

- [MDN: JavaScript data structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
