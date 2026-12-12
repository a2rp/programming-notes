# Chapter 044 - Reason About Time and Space Cost

## Complexity describes growth

Time complexity describes how an algorithm's work grows as input size grows. Space complexity describes its extra memory use. Big O notation summarizes an upper growth pattern while ignoring constants and smaller terms.

| Pattern | Name | Example |
| --- | --- | --- |
| `O(1)` | constant | read one array element |
| `O(n)` | linear | scan each item once |
| `O(n^2)` | quadratic | compare every pair with nested loops |
| `O(log n)` | logarithmic | halve a sorted search range repeatedly |
| `O(n log n)` | linearithmic | common efficient comparison sorting |

## Count the dominant work

```text
FOR EACH item IN items
    OUTPUT item
END FOR
```

If there are `n` items, the loop processes each once, so work grows as `O(n)`. A loop inside another loop over the same `n` items may do about `n * n` comparisons, or `O(n^2)`.

## Best, average, and worst cases

Linear search may find its target immediately, but in the worst case scans all `n` items. Binary search on sorted data halves the range each step, so its worst-case number of steps grows logarithmically. Complexity is a tool for comparison, not a precise runtime prediction.

## Exercises with solutions

1. **One pass over 100 values is what complexity?** Solution: `O(n)`.
2. **Two nested loops each visiting n items?** Solution: generally `O(n^2)`.
3. **What condition does binary search need?** Solution: sorted data and a consistent ordering.

## Coding challenge: compare two plans

Plan A checks every item once. Plan B compares every item with every other item. Describe growth for n values.

**Solved:** Plan A performs proportional work `O(n)`. Plan B performs proportional to `n^2` pair checks, so `O(n^2)`. For large inputs, Plan A usually scales better, though exact runtime also depends on constants and data.

## References

- [MIT Introduction to Algorithms](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/)
