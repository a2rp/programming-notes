# Chapter 006 - Repeat Work with Loops

## Why loops matter

A loop repeats a block of instructions. Loops make a program useful for lists of unknown length and prevent copy-pasting the same operation many times. Every loop needs a clear stopping rule. If its condition never becomes false, the program can get stuck in an infinite loop.

## Count-controlled loop

Use a for loop when the number of repetitions is known:

```text
FOR number FROM 1 TO 5
    OUTPUT number
END FOR
```

This displays 1 through 5. Some languages treat the ending value as exclusive, so verify whether the final bound is included in the language you choose.

## Condition-controlled loop

Use a while loop when repetition depends on a condition:

```text
count = 1
WHILE count <= 3
    OUTPUT count
    count = count + 1
END WHILE
```

The output is 1, 2, 3. Updating `count` is essential. Without it, `count <= 3` stays true forever.

## Accumulate a total

```text
total = 0
FOR number FROM 1 TO 4
    total = total + number
END FOR
OUTPUT total
```

The total progresses through 1, 3, 6, and 10. An accumulator stores a result built from repeated smaller steps.

## Process a collection

```text
prices = [5, 12, 8]
total = 0
FOR EACH price IN prices
    total = total + price
END FOR
OUTPUT total
```

This outputs `25`. A for-each loop avoids manual index management when only the values matter.

## Break and continue

`BREAK` exits the current loop. `CONTINUE` skips the rest of the current iteration and begins the next one. Use them when they clarify the logic, not to hide a complicated stopping rule.

## Exercises with solutions

1. **Display 2, 4, 6, 8.** Solution: start `number = 2`; while `number <= 8`, output it and add 2.
2. **Sum 1 through 3.** Solution: initialize `total = 0`, add each number from 1 to 3; result `6`.
3. **Count values in `[4, 7, 2]` greater than 3.** Solution: inspect each value and increment a counter when `value > 3`; count is `2`.

## Coding challenge: multiplication table

Read a number and display its first five multiples.

```text
INPUT number
FOR multiplier FROM 1 TO 5
    product = number * multiplier
    OUTPUT number, " x ", multiplier, " = ", product
END FOR
```

**Solved:** For input `4`, the products are 4, 8, 12, 16, and 20. The loop executes five times because the multiplier moves from 1 through 5.

## References

- [MDN: Looping code](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Loops)
