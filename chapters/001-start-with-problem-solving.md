# Chapter 001 - Turn a Problem into Instructions

## The core idea

Programming is the act of describing precise steps that a computer can carry out. A computer follows instructions literally, so a useful solution begins by understanding the problem, identifying its inputs and expected outputs, and arranging the steps in a clear order.

An **algorithm** is a finite set of steps for solving a problem. It can be written in plain language, drawn as a flowchart, or expressed as pseudocode. Pseudocode is a readable middle ground between ordinary language and code. It focuses on the logic rather than the spelling rules of a particular language.

## A repeatable way to solve problems

1. Restate the task in your own words.
2. List the input values and the required result.
3. Work through a small example by hand.
4. Write the steps in order, including decisions and repetition.
5. Trace the steps with sample values.
6. Turn the steps into a program and test normal and boundary cases.

## Example: calculate the total price

Suppose a notebook costs 40 units and a learner buys 3. The input is `price = 40` and `quantity = 3`. The expected output is `120`.

```text
INPUT price
INPUT quantity
total = price * quantity
OUTPUT total
```

The calculation is separate from input and output. That makes the algorithm easier to test: for `40` and `3`, `total` must be `120`.

## Example: convert minutes to hours and minutes

For 135 minutes, one full hour is 60 minutes. Integer division gives 2 hours; the remainder is 15 minutes.

```text
INPUT minutes
hours = minutes DIV 60
remainingMinutes = minutes MOD 60
OUTPUT hours, remainingMinutes
```

Here `DIV` means whole-number division and `MOD` means remainder. The same idea can convert seconds into minutes and seconds.

## Trace before you run

For `minutes = 135`:

| Step | Value |
| --- | ---: |
| `hours = 135 DIV 60` | 2 |
| `remainingMinutes = 135 MOD 60` | 15 |

A **trace table** records how values change step by step. It helps reveal wrong assumptions before they become difficult bugs.

## Common beginner mistakes

- Starting to type code before defining the expected result.
- Forgetting boundary cases such as zero, a negative value, or an empty input.
- Using steps that are ambiguous, such as “process the number” without saying how.
- Testing only one example.

## Exercises with solutions

1. **Find the average of three scores.** Solution: read `a`, `b`, and `c`; calculate `average = (a + b + c) / 3`; output `average`. For `60, 75, 90`, the result is `75`.
2. **Convert 367 seconds to minutes and seconds.** Solution: `minutes = 367 DIV 60 = 6`; `seconds = 367 MOD 60 = 7`. Output `6 minutes, 7 seconds`.
3. **Name input and output for a rectangle-area problem.** Solution: inputs are `length` and `width`; output is `area`; processing is `area = length * width`.

## Coding challenge: simple checkout

Create an algorithm that reads a unit price and item count, computes the subtotal, adds a 5% tax, and displays both amounts. For price `20` and count `4`, the subtotal is `80` and tax is `4`.

```text
INPUT unitPrice
INPUT itemCount
subtotal = unitPrice * itemCount
tax = subtotal * 0.05
total = subtotal + tax
OUTPUT subtotal, tax, total
```

**Solved:** With inputs `20` and `4`, output `80, 4, 84`. Test another case such as `0` items to confirm the total remains zero.

## References

- [CS50: Introduction to Computer Science](https://cs50.harvard.edu/x/)
