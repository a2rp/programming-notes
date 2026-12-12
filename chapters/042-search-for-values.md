# Chapter 042 - Search for Values

## Linear search

Linear search checks items one at a time until it finds a match or reaches the end. It works on unsorted data and is easy to implement.

```text
FOR index FROM 0 WHILE index < LENGTH(items)
    IF items[index] = target THEN RETURN index
END FOR
RETURN NOT_FOUND
```

For `items = [8, 3, 5]` and target 5, it checks 8, then 3, then finds 5 at index 2.

## Binary search

Binary search repeatedly halves the remaining range. It requires sorted data. Compare the target with the middle item, then continue in the half that could contain the target. If the range becomes empty, the target is absent.

For sorted `[2, 5, 8, 12, 16]`, target 12: middle is 8, search right half; next middle is 12, found. The search makes fewer comparisons on large sorted data than scanning every item.

## Return a clear result

Do not use an ordinary valid index to mean “not found.” Use an explicit result, optional value, or sentinel that cannot conflict with a valid index. Consider duplicates: decide whether to return any match or the first match.

## Exercises with solutions

1. **Which search works on an unsorted list?** Solution: linear search.
2. **What must be true before binary search?** Solution: items are sorted according to the same ordering used by the search.
3. **Search `[4, 9, 13]` for 7.** Solution: linear search checks all values and returns not found.

## Coding challenge: find first passing score

Return the first index whose score is at least 50 in `[42, 55, 71]`.

```text
FOR index FROM 0 WHILE index < LENGTH(scores)
    IF scores[index] >= 50 THEN RETURN index
END FOR
RETURN NOT_FOUND
```

**Solved:** index 0 fails; index 1 has score 55, so result is 1. Since the condition is not exact equality, this is a linear search for the first match.

## References

- [NIST: Searching algorithms](https://www.nist.gov/dads)
