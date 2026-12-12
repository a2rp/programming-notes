# Chapter 043 - Arrange Values with Sorting

## Sorting creates an ordered sequence

Sorting arranges values according to a rule, such as numbers from smallest to largest or names alphabetically. The ordering rule is called a comparator. Decide what should happen for equal values and whether the sort should change the original collection.

```text
values = [7, 2, 5]
SORT values ascending
OUTPUT values
```

The result is `[2, 5, 7]`. A built-in sorting operation is usually the right choice in real programs because it is well tested and optimized.

## Simple sorting ideas

Selection sort repeatedly selects the smallest remaining value and places it next. Insertion sort grows a sorted prefix by inserting the next item in the correct position. Bubble sort repeatedly swaps neighboring values that are out of order. These methods are useful for learning, but often perform poorly on large inputs.

## Stable sorting and custom order

A stable sort keeps equal-key items in their original relative order. Custom sorting can order records by a field, such as product price or student score. Make the comparison rule consistent so results are predictable.

## Exercises with solutions

1. **Sort `[9, 1, 4]` ascending.** Solution: `[1, 4, 9]`.
2. **Sort names by length.** Solution: compare each pair by string length; if equal, optionally compare alphabetically as a tie-breaker.
3. **Should a beginner reimplement a production sort?** Solution: use the language's tested built-in unless learning or a special requirement justifies custom code.

## Coding challenge: sort and show the middle value

Sort `[6, 1, 9, 3, 5]` and display its middle item.

```text
SORT values ascending
middleIndex = LENGTH(values) DIV 2
OUTPUT values[middleIndex]
```

**Solved:** sorted values are `[1, 3, 5, 6, 9]`; middle index is 2; median is 5. For an even number of values, define whether to average the two middle values.

## References

- [NIST: Sorting algorithms](https://www.nist.gov/dads)
