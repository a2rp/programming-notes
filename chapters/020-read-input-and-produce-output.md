# Chapter 020 - Read Input and Produce Output

## Programs communicate through input and output

Input is information provided to a program, such as typed text, a file, a sensor reading, or a request from another program. Output is information the program displays, saves, or sends elsewhere. For beginner examples, `INPUT` and `OUTPUT` represent these actions without tying them to one language.

```text
OUTPUT "What is your name?"
INPUT name
OUTPUT "Welcome, ", name
```

The exact functions used for console input and output differ across languages. The important sequence is prompt, read, validate, process, and present.

## Input arrives with a type and trust boundary

Console input often starts as text. Convert it to a number only after checking that it is a valid number and is within the expected range. Do not assume user input is well-formed or safe.

```text
INPUT ageText
IF ageText is not a valid integer THEN
    OUTPUT "Enter a whole-number age"
ELSE
    age = PARSE_INTEGER(ageText)
    OUTPUT age * 2
END IF
```

## Make output useful

Label values and format them for the reader. Displaying `82.5` is ambiguous; `Average score: 82.5` tells the reader what the number means. For money or measurements, choose suitable rounding and units.

## Separate input, calculation, and display

```text
INPUT length
INPUT width
area = length * width
OUTPUT "Area: ", area
```

The calculation can be tested independently from the console. A larger program may read from a file or a web request but keep the same separation of responsibilities.

## Exercises with solutions

1. **Prompt for a city and echo it with a label.** Solution: output `Enter city`, read `city`, then output `Selected city: ` followed by `city`.
2. **Why validate a numeric input?** Solution: the user may enter letters, an empty value, or a number outside the allowed range.
3. **How should an app display a calculated temperature?** Solution: include a label and unit, such as `Temperature: 21.4 C`.

## Coding challenge: two-number calculator

Read two valid numbers and display their sum and product.

```text
INPUT firstText
INPUT secondText
IF either input is not a valid number THEN
    OUTPUT "Invalid number"
ELSE
    first = PARSE_NUMBER(firstText)
    second = PARSE_NUMBER(secondText)
    OUTPUT "Sum: ", first + second
    OUTPUT "Product: ", first * second
END IF
```

**Solved:** For `4` and `3`, output is `Sum: 7` and `Product: 12`. Invalid text is rejected before arithmetic.

## References

- [CS50: Introduction to Computer Science](https://cs50.harvard.edu/x/)
