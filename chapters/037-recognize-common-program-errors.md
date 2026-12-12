# Chapter 037 - Recognize Common Program Errors

## Four useful error categories

1. **Syntax errors:** code violates language grammar, such as a missing delimiter.
2. **Build or type errors:** the tool cannot translate the program or detects incompatible types.
3. **Runtime errors:** execution reaches an invalid operation, such as dividing by zero or reading beyond a list.
4. **Logic errors:** the program runs but produces the wrong result.

Knowing the category narrows the search. A program that prints the wrong total likely has a logic error; a program that cannot start may have a syntax or build issue.

## Example: diagnose a wrong average

```text
average = first + second / 2
```

For 8 and 4, this calculates `8 + 2 = 10`, not 6. The code runs, so the problem is the logic and operator grouping. Correct it with `(first + second) / 2`.

## Read errors as clues

Error messages can point to a line, operation, or expected type. Read the message and inspect nearby code. Fix one issue, run again, and observe whether the next error changes. The first error can cause many follow-on messages.

## Exercises with solutions

1. **A missing parenthesis prevents compilation. Category?** Solution: syntax or build error.
2. **Program crashes when the list is empty. Category?** Solution: runtime error from assuming an element exists.
3. **Program outputs 10 instead of 6 for the average example. Category and fix?** Solution: logic error. Parenthesize the sum before division.

## Coding challenge: repair a perimeter bug

The intended rectangle perimeter is `2 * (width + height)`, but code uses `2 * width + height`. Find and fix the error for 4 by 3.

```text
perimeter = 2 * (width + height)
```

**Solved:** the incorrect expression gives 11; the corrected expression gives `2 * 7 = 14`. A test with unequal sides makes the mistake visible.

## References

- [MDN: JavaScript errors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors)
