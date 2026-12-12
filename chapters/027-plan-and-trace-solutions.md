# Chapter 027 - Plan and Trace a Solution

## Decompose before coding

Problem decomposition means splitting a large task into smaller tasks with clear inputs and outputs. A flowchart can show steps as boxes and decisions as branches. Pseudocode describes the same logic in ordered text. Choose whichever makes the plan easiest to check.

For a grade summary, smaller tasks could be: read scores, validate them, calculate the average, choose a grade label, and display the result. Each part can be checked independently.

## Trace with a table

```text
total = 0
FOR value IN [3, 4, 2]
    total = total + value
END FOR
```

| Iteration | value | total after update |
| ---: | ---: | ---: |
| Start | - | 0 |
| 1 | 3 | 3 |
| 2 | 4 | 7 |
| 3 | 2 | 9 |

The final output is 9. A trace table catches incorrect initialization and update order.

## Define a contract

For each small task, state what inputs are allowed and what output is expected. Example: `average(scores)` accepts at least one numeric score and returns a decimal. If the list can be empty, define the behavior instead of dividing by zero.

## Practice boundary cases

Try the smallest valid input, largest valid input, empty input, repeated values, and invalid input. A plan that only works for the sample values is incomplete.

## Exercises with solutions

1. **Decompose a login form into tasks.** Solution: read identifier and secret, validate presence, check credentials, display success or a safe failure message.
2. **Trace total for `[2, 2, 5]`.** Solution: totals are 0, 2, 4, 9. Final total is 9.
3. **Why define an empty-list case for average?** Solution: an empty list has no valid count for division, so behavior must be specified.

## Coding challenge: plan a count of passing scores

Count how many scores in `[40, 70, 55, 91]` are at least 50.

```text
passedCount = 0
FOR EACH score IN scores
    IF score >= 50 THEN passedCount = passedCount + 1
END FOR
OUTPUT passedCount
```

**Solved:** 70, 55, and 91 meet the condition. The result is 3. The trace should show the counter changing from 0 to 1 to 2 to 3.

## References

- [CS50: Introduction to Computer Science](https://cs50.harvard.edu/x/)
