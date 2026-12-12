# Chapter 052 - Choose Recursion or Iteration

## Both can repeat work

Iteration repeats instructions with a loop. Recursion repeats by calling a function on a smaller problem. Many tasks can use either approach. Choose based on clarity, data shape, runtime limits, and language support.

## Factorial as a loop

```text
result = 1
FOR number FROM 2 TO n
    result = result * number
END FOR
```

For `n = 4`, result progresses 1, 2, 6, 24. This uses a fixed number of local variables.

## Factorial recursively

```text
FUNCTION factorial(n)
    IF n <= 1 THEN RETURN 1
    RETURN n * factorial(n - 1)
END FUNCTION
```

This mirrors the mathematical definition, but each call consumes stack space. Deep recursion may exceed the stack limit. Some languages optimize certain tail calls; many do not guarantee it.

## Trees and nested structures

Recursion often expresses traversal of a tree naturally because each child is itself a smaller tree. A loop may still be used with an explicit stack. Understanding both forms helps select the simpler safe implementation.

## Exercises with solutions

1. **Which approach often suits a simple counter?** Solution: iteration, because a loop is direct and does not add call-stack frames.
2. **Which approach often suits a tree traversal?** Solution: recursion can mirror the tree structure clearly, though iterative traversal is also possible.
3. **What does a recursion base case prevent?** Solution: it stops further calls and allows results to return.

## Coding challenge: sum a list both ways

Find the sum of `[2, 4, 6]` with a loop, then describe a recursive approach.

**Solved iterative:** initialize total to 0 and add values, giving 12. **Solved recursive:** `sum([]) = 0`; `sum([first, ...rest]) = first + sum(rest)`, giving `2 + 4 + 6 + 0 = 12`. For large lists, consider stack depth and language limits.

## References

- [NIST: Recursion](https://www.nist.gov/dads/HTML/recursion.html)
