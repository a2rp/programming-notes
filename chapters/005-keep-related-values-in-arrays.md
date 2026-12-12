# Chapter 005 - Keep Related Values in Arrays

## What is an array?

An array stores an ordered group of values under one name. Instead of making `score1`, `score2`, and `score3`, store the scores in `scores`. Each item has a position called an **index**. Many languages start array indexes at zero, but some start at one. Always check the convention for the language being used.

```text
scores = [72, 85, 91]
OUTPUT scores[0]
```

In a zero-based language, the output is `72`. The number of elements is 3, while the last index is 2. Confusing a length with a last index is a common source of errors.

## Read and update an element

```text
colors = ["red", "green", "blue"]
colors[1] = "gold"
OUTPUT colors[1]
```

With zero-based indexes, the output is `gold`. The original array is now `["red", "gold", "blue"]`.

## Visit every item

```text
scores = [72, 85, 91]
total = 0
FOR EACH score IN scores
    total = total + score
END FOR
average = total / LENGTH(scores)
OUTPUT average
```

The total is `248`, and the average is about `82.67`. A for-each loop is convenient when you need each value but do not need its index.

## Arrays can hold records or rows

A two-dimensional array can represent a small table:

```text
temperatures = [[18, 20, 22], [21, 23, 24]]
OUTPUT temperatures[1][2]
```

With zero-based indexing, this reads row 1, column 2, or `24`. Nested arrays are useful for grids, but give rows and columns clear names when reasoning about them.

## Safe access

Before reading index `i`, ensure `0 <= i < LENGTH(values)` in a zero-based language. Accessing outside the valid range may cause an error or return an invalid result. Empty arrays need special care because they have no valid element index.

## Exercises with solutions

1. **What is the second value in `[4, 7, 9]` using zero-based indexing?** Solution: index `1`, value `7`.
2. **Find the sum of `[3, 5, 2]`.** Solution: start at 0; add 3, then 5, then 2; total is `10`.
3. **How many valid indexes are in an array of length 5 using zero-based indexing?** Solution: indexes `0` through `4`, which is five positions.

## Coding challenge: find the highest score

Scan `[68, 92, 81, 77]` and display the largest value. Start with the first element as the current maximum and compare each remaining value.

```text
scores = [68, 92, 81, 77]
maximum = scores[0]
FOR EACH score IN scores
    IF score > maximum THEN
        maximum = score
    END IF
END FOR
OUTPUT maximum
```

**Solved:** `68` is replaced by `92`; neither `81` nor `77` is larger. The result is `92`. For a robust implementation, handle an empty array separately before reading its first item.

## References

- [MDN: Array](https://developer.mozilla.org/en-US/docs/Glossary/Array)
