# Chapter 013 - Understand Operators and Expressions

## Operators act on values

An operator performs an operation on one or more values. The values it acts on are operands. An **expression** combines values, variables, and operators to produce a result.

```text
result = (price * quantity) - discount
```

Here `*` and `-` are operators, and the full expression produces a value that is stored in `result`.

## Common operator families

- Arithmetic: add, subtract, multiply, divide, remainder.
- Assignment: store or update a value.
- Comparison: test a relationship and produce a Boolean result.
- Logical: combine or invert Boolean conditions.
- Bitwise: operate on individual bits of integer representations.

## Precedence and parentheses

```text
answer = 2 + 3 * 4
```

Multiplication has higher precedence than addition in most common languages, so the result is 14. Parentheses make the intention explicit: `(2 + 3) * 4` produces 20. When an expression is hard to read, use parentheses or split it into named intermediate values.

## Expressions can have side effects

An expression such as `count = count + 1` changes program state. Some languages also have increment operators that both update and return a value. Mixing these updates into a larger expression can make evaluation order confusing. Prefer a separate statement when clarity matters.

## Types influence operator behavior

`"4" + "5"` may concatenate strings into `"45"`, while `4 + 5` is numeric addition. Integer division may discard a remainder, while decimal division may keep a fractional result. Understand the operand types before predicting an expression's output.

## Exercises with solutions

1. **Name the operator in `a >= b`.** Solution: `>=` is a comparison operator; the expression produces a Boolean result.
2. **Evaluate `3 + 2 * 5`.** Solution: multiplication first, so `3 + 10 = 13`.
3. **Make `(a + b) / 2` clear.** Solution: parentheses explicitly make the sum the numerator before division.

## Coding challenge: expression breakdown

Compute a final bill for 2 items at 15 each, with a 10% discount followed by a fixed fee of 3. Show each intermediate value.

```text
subtotal = 15 * 2
discount = subtotal * 0.10
afterDiscount = subtotal - discount
finalBill = afterDiscount + 3
OUTPUT subtotal, discount, afterDiscount, finalBill
```

**Solved:** subtotal `30`, discount `3`, after-discount `27`, final bill `30`. Named steps remove ambiguity about operation order.

## References

- [MDN: Expressions and operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators)
