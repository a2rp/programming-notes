# Chapter 015 - Update Values with Assignment

## Assignment stores a value

Assignment places a value into a named variable. A simple assignment such as `count = 4` replaces the old value. A compound assignment such as `count += 2` is shorthand in languages that support it for `count = count + 2`.

```text
balance = 50
balance = balance + 10
balance = balance - 5
```

The balance progresses from 50 to 60, then 55. Each right-hand expression is evaluated before the result is stored.

## Common compound forms

Many languages support `+=`, `-=`, `*=`, and `/=`. Some also support remainder assignment. These operators update the variable in place. They are concise, but the expanded form is often easier for a beginner to trace.

## Assignment is not equality

In many languages, `=` assigns, while `==` compares two values. In pseudocode, use words such as `IS EQUAL TO` to avoid confusing these operations:

```text
score = 10
IF score IS EQUAL TO 10 THEN
    OUTPUT "Perfect match"
END IF
```

Some languages use `=` for comparison in particular contexts, so follow the syntax of the selected language.

## Increment and decrement

`count = count + 1` increases a count. `count = count - 1` decreases it. Many languages provide `++` and `--`, but whether they return the value before or after the update can matter inside expressions. Keep updates on their own line when learning.

## Watch for accidental overwrite

```text
total = 20
total = 5
```

The second assignment discards the earlier value. If the goal was to add 5, write `total = total + 5`.

## Exercises with solutions

1. **Start `points = 10`, add 4.** Solution: `points = points + 4`; result `14`.
2. **Start `items = 6`, remove 2 using compound assignment.** Solution: `items -= 2`; result `4`.
3. **Difference between assignment and comparison?** Solution: assignment changes a stored value; comparison checks a relationship and returns true or false.

## Coding challenge: savings tracker

Start with 100 units, deposit 25, then withdraw 40. Display the balance after every operation.

```text
balance = 100
OUTPUT balance
balance = balance + 25
OUTPUT balance
balance = balance - 40
OUTPUT balance
```

**Solved:** displayed balances are `100`, `125`, and `85`. A real account should validate that a withdrawal is permitted before reducing the balance.

## References

- [MDN: Assignment operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Assignment)
