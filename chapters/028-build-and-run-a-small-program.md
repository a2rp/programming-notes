# Chapter 028 - Build and Run a Small Program

## The complete edit-build-run cycle

A program is not complete just because its source looks plausible. A beginner workflow is: edit the source, save it, build or interpret it, run it with known inputs, compare the output with the expected result, and correct problems.

Compiled languages commonly separate **build** from **run**. Interpreted languages may run source directly. Some environments hide both steps behind one command. Whatever the tool, distinguish errors while translating or preparing code from errors while executing it.

## Example: area calculator

```text
INPUT width
INPUT height
area = width * height
OUTPUT "Area: ", area
```

For width 5 and height 3, the expected output is `Area: 15`. Test a zero dimension and decide whether negative dimensions are allowed.

## Read error output carefully

An error message may identify a file, line, character position, or failed operation. Start with the first relevant error. Later messages can be consequences of one earlier typo. Check spelling, delimiters, indentation where required, and the values passed to functions.

## Keep a reproducible run

Write down the input and expected output for important tests. If a bug occurs, preserve the failing input so you can verify the repair. Avoid changing several unrelated lines at once because that makes the cause harder to find.

## Exercises with solutions

1. **Expected area for 8 by 2?** Solution: `16`.
2. **The output is blank. What should you check first?** Solution: whether the output statement executes and whether the program was run from the correct file.
3. **Why save before running?** Solution: the tool should execute the latest source, not an older unsaved version.

## Coding challenge: rectangle report

Read width and height, display area and perimeter, and test with 4 and 3.

```text
area = width * height
perimeter = 2 * (width + height)
OUTPUT "Area: ", area
OUTPUT "Perimeter: ", perimeter
```

**Solved:** width 4, height 3 gives area 12 and perimeter 14. Record those as expected results and compare them with the actual run.

## References

- [MDN: Environment setup](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup)
