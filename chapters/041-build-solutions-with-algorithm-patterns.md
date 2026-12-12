# Chapter 041 - Build Solutions with Algorithm Patterns

## Reusable ways to process data

An algorithm pattern is a common structure for solving a family of problems. Learning patterns helps you recognize a solution instead of starting from a blank page every time.

### Counting

```text
count = 0
FOR EACH item IN items
    IF item matches rule THEN count = count + 1
END FOR
```

### Accumulating

```text
total = 0
FOR EACH value IN values
    total = total + value
END FOR
```

### Filtering and transforming

Filtering keeps items that match a condition. Transforming creates a new value for each input, such as converting each temperature from Celsius to Fahrenheit.

## Track the invariant

An invariant is a fact that should remain true at a particular point in an algorithm. In a running sum loop, `total` should equal the sum of all values processed so far. In a maximum search, `maximum` should be the largest value seen so far. Invariants help explain why a loop is correct.

## Exercises with solutions

1. **Count values over 10 in `[4, 12, 14]`.** Solution: increment for 12 and 14; result 2.
2. **Transform `[1, 2, 3]` by doubling every value.** Solution: new list `[2, 4, 6]`.
3. **State the invariant for a running sum.** Solution: after processing each prefix, `total` equals the sum of that prefix.

## Coding challenge: average only positive readings

For `[2, -1, 6, 0]`, average the positive values only.

```text
total = 0
count = 0
FOR EACH reading IN readings
    IF reading > 0 THEN
        total = total + reading
        count = count + 1
    END IF
END FOR
IF count = 0 THEN OUTPUT "No positive readings"
ELSE OUTPUT total / count
```

**Solved:** positive values are 2 and 6. Total is 8, count is 2, average is 4. The zero-count case prevents division by zero.

## References

- [NIST Dictionary of Algorithms and Data Structures](https://www.nist.gov/dads)
