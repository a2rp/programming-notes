# Chapter 039 - Validate Input and Handle Failures

## Treat input as untrusted

Input may be missing, malformed, too large, or outside the allowed range. Validation checks whether data meets the program's rules before it is used. Error handling determines what the program does when an operation cannot succeed.

```text
IF quantity is not an integer OR quantity < 1 THEN
    OUTPUT "Quantity must be a positive whole number"
ELSE
    processOrder(quantity)
END IF
```

Validation should be close to the boundary where data enters the program and before operations that rely on the data.

## Expected failure and exceptional failure

Some languages represent failure with a return status or result type. Others use exceptions. An exception can separate the normal path from unusual failures, but it should be caught at a level that can respond meaningfully. Avoid hiding every error with an empty catch block.

## Validate for the actual rule

For an age, define whether zero is valid. For a date, check that the calendar date exists. For text, check length and allowed characters. Avoid overly broad rules that reject valid data or overly loose rules that allow impossible values.

## Exercises with solutions

1. **A quantity must be 1 through 20. What condition validates it?** Solution: `quantity >= 1 AND quantity <= 20` and it must be an integer.
2. **Should a failed file read be silently ignored?** Solution: usually no. Report or handle the failure so the user understands the result.
3. **Why validate before dividing by an input value?** Solution: reject zero and any other disallowed divisor before the operation.

## Coding challenge: safe division

Read numerator and denominator, reject invalid numbers and a zero denominator, otherwise show the quotient.

```text
IF inputs are not valid numbers THEN
    OUTPUT "Enter valid numbers"
ELSE IF denominator = 0 THEN
    OUTPUT "Cannot divide by zero"
ELSE
    OUTPUT numerator / denominator
END IF
```

**Solved:** 12 and 3 output 4; 12 and 0 show the clear error message. No invalid division is attempted.

## References

- [MDN: Error handling](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Control_flow_and_error_handling)
