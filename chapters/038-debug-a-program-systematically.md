# Chapter 038 - Debug a Program Systematically

## Debugging is a process

Debugging means locating the cause of incorrect behavior and verifying a repair. Do not guess at random. Reproduce the problem, narrow the relevant code, observe values, form a hypothesis, test it, and confirm that the fix works for other cases.

## A practical sequence

1. Record the exact input and unexpected result.
2. Confirm the result can be reproduced.
3. Check the relevant variables with a trace table, temporary output, or debugger.
4. Compare actual values with expected values at each step.
5. Change the smallest piece that addresses the cause.
6. Run the failing case and nearby cases again.

## Example: off-by-one bug

```text
FOR index FROM 0 TO LENGTH(items) - 1
    OUTPUT items[index]
END FOR
```

If the language treats the upper bound as exclusive, the last item will not print. Inspect the loop's index values. The correct end condition depends on the language; in a typical exclusive loop use `index < LENGTH(items)`.

## Breakpoints and watches

A breakpoint pauses execution at a chosen line. A watch displays a variable as it changes. These tools help inspect state without changing program behavior. If a debugger is unavailable, small temporary outputs can help, but remove or revise them after the diagnosis.

## Exercises with solutions

1. **Why keep the failing input?** Solution: it makes the bug reproducible and lets you verify the repair.
2. **A total jumps from 10 to 30 unexpectedly. What should you inspect?** Solution: trace the line that updates the total and inspect the input added at that step.
3. **Why test after fixing one cause?** Solution: to determine whether the change fixed the issue without introducing unrelated behavior.

## Coding challenge: debug a counter

Expected output is the sum of `[2, 3, 4]`. Buggy code starts `total = 1`. Identify the issue and produce the correct result.

```text
total = 0
FOR EACH value IN [2, 3, 4]
    total = total + value
END FOR
OUTPUT total
```

**Solved:** The accumulator must begin at the additive identity, 0. The repaired total is 9. Starting at 1 would incorrectly produce 10.

## References

- [MDN: Debugging JavaScript](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Debugging_JavaScript)
