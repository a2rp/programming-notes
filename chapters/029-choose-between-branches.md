# Chapter 029 - Choose Between Branches

## More than one decision shape

An `if` statement handles a condition. For many separate, fixed choices, a switch or match structure can make intent clearer. Nested conditions place one decision inside another. Use the structure that expresses the rule simply and avoids repeated checks.

```text
MATCH command
    CASE "start": OUTPUT "Starting"
    CASE "pause": OUTPUT "Paused"
    CASE "quit": OUTPUT "Goodbye"
    DEFAULT: OUTPUT "Unknown command"
END MATCH
```

Some languages require a `break` after a case; others do not. Some match structures return a value. Learn the exact behavior in the target language.

## Nested decision example

```text
IF hasAccount THEN
    IF passwordValid THEN
        OUTPUT "Welcome"
    ELSE
        OUTPUT "Check credentials"
    END IF
ELSE
    OUTPUT "Create an account"
END IF
```

Indentation makes the nested structure visible. When nesting becomes deep, extract a named Boolean or a helper function.

## Check boundaries and defaults

Every multi-branch decision should define what happens when no case matches. Numeric ranges should not overlap unintentionally or leave gaps. Test values exactly at each boundary.

## Exercises with solutions

1. **Use a match for weekday number 1, 2, otherwise invalid.** Solution: case 1 -> Monday; case 2 -> Tuesday; default -> Invalid day.
2. **What should a default branch do?** Solution: handle an unexpected or unmatched value safely and clearly.
3. **Why may deeply nested conditions be hard to maintain?** Solution: readers must track many levels and combinations simultaneously.

## Coding challenge: menu selection

For choice `1`, output `Add`; `2`, output `View`; `3`, output `Exit`; other values produce `Invalid option`.

```text
MATCH choice
    CASE 1: OUTPUT "Add"
    CASE 2: OUTPUT "View"
    CASE 3: OUTPUT "Exit"
    DEFAULT: OUTPUT "Invalid option"
END MATCH
```

**Solved:** choice 2 outputs `View`; choice 8 reaches the default. Test all cases including the default.

## References

- [MDN: Conditional statements](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/Conditionals)
