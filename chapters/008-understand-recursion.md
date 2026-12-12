# Chapter 008 - Understand Recursion Through Smaller Problems

## A function can call itself

Recursion solves a problem by reducing it to a smaller version of the same problem. Every recursive solution needs a **base case** that stops the calls and a **recursive case** that moves toward that base case. Without progress toward the base case, recursion never ends.

## Example: countdown

```text
FUNCTION countdown(number)
    IF number <= 0 THEN
        OUTPUT "Go"
        RETURN
    END IF
    OUTPUT number
    countdown(number - 1)
END FUNCTION
```

Calling `countdown(3)` displays 3, 2, 1, then Go. Each call reduces the input by one until it reaches zero.

## Example: factorial

For a positive integer `n`, factorial is `n * (n - 1) * ... * 1`. Define `0! = 1` as the base case.

```text
FUNCTION factorial(n)
    IF n = 0 THEN
        RETURN 1
    END IF
    RETURN n * factorial(n - 1)
END FUNCTION
```

`factorial(4)` becomes `4 * factorial(3)`, then `4 * 3 * factorial(2)`, then `4 * 3 * 2 * factorial(1)`, then `4 * 3 * 2 * 1 * factorial(0)`. Since `factorial(0) = 1`, the answer is `24`.

## Call stack and cost

Each call waits for its smaller call to return. The runtime keeps these calls on a call stack, using memory for each active step. Deep recursion can exceed stack capacity. For a simple countdown, a loop often uses less memory; recursion is especially natural for nested or self-similar structures.

## Trace recursive functions

Write the call sequence and return sequence separately. For `sumTo(3) = 3 + sumTo(2)`, the base result for `sumTo(0)` is 0, so returns unwind as 1, 3, then 6.

## Exercises with solutions

1. **What is the base case for factorial?** Solution: `n = 0`, returning 1.
2. **What does `countdown(2)` display?** Solution: 2, 1, then the base-case message `Go`.
3. **Find the sum from 1 through 3 recursively.** Solution: `sumTo(n) = 0` when `n = 0`; otherwise `n + sumTo(n - 1)`. Result: `3 + 2 + 1 + 0 = 6`.

## Coding challenge: sum digits recursively

Return the sum of the digits of a non-negative integer.

```text
FUNCTION digitSum(number)
    IF number < 10 THEN
        RETURN number
    END IF
    lastDigit = number MOD 10
    remaining = number DIV 10
    RETURN lastDigit + digitSum(remaining)
END FUNCTION
```

**Solved:** `digitSum(472)` is `2 + digitSum(47)`, then `2 + 7 + digitSum(4)`, giving `2 + 7 + 4 = 13`. A production version should decide how negative inputs are handled.

## References

- [NIST: Recursion](https://www.nist.gov/dads/HTML/recursion.html)
