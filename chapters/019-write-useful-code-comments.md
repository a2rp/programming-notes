# Chapter 019 - Write Useful Code Comments

## Comments explain intent

Comments are notes in source code that a compiler or interpreter ignores as instructions. They can explain why a decision exists, document assumptions, or mark a task. Most languages support single-line comments and often block comments, but the exact markers differ.

```text
// Pseudocode comment: keep a one-unit buffer for rounding
buffer = 1
```

The comment explains a reason that is not obvious from the assignment alone.

## Prefer clear code first

```text
// Add each item's price to the running total.
FOR EACH price IN prices
    total = total + price
END FOR
```

This comment restates the code. If the loop is already clear, the comment adds little. A better comment might explain that prices have already been converted to one currency before summing.

## Comments can become stale

If code changes but its comment does not, the comment becomes misleading. Keep comments close to the code they explain and update both together. Avoid comments that repeat names or syntax.

## Documentation and TODO notes

Public functions may need documentation describing parameters, return values, side effects, and error behavior. A TODO should name an actionable task, not remain forever as “fix this later.” Never put passwords, private keys, or sensitive personal data in comments because source files are commonly shared.

## Exercises with solutions

1. **Should `// increase count` accompany `count = count + 1`?** Solution: usually not, because the code already says this.
2. **What is a useful comment for a complicated eligibility rule?** Solution: explain the policy reason and boundary assumptions, while keeping the actual rule in code.
3. **Why can stale comments be harmful?** Solution: they describe behavior the code no longer has and can mislead maintainers.

## Coding challenge: comment a conversion algorithm

Write a minutes-to-hours conversion and add one useful comment.

```text
INPUT totalMinutes
hours = totalMinutes DIV 60
remainingMinutes = totalMinutes MOD 60
// Keep the remainder below 60 so it is a valid minute component.
OUTPUT hours, remainingMinutes
```

**Solved:** For 135 minutes, output is 2 hours and 15 minutes. The comment states an invariant that helps check the result instead of repeating the syntax.

## References

- [Google style guide: comments](https://google.github.io/styleguide/jsguide.html#js-comments)
