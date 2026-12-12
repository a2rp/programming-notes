# Chapter 007 - Package Steps into Functions

## A function gives a task a name

A function is a named, reusable block of instructions. It helps divide a large problem into smaller tasks, avoids repeated code, and gives a program a readable structure. A function may accept inputs called parameters and may return a result.

```text
FUNCTION double(value)
    RETURN value * 2
END FUNCTION

answer = double(6)
OUTPUT answer
```

The function receives `6`, computes `12`, and returns it. `value` is a parameter in the definition; `6` is an argument supplied by the call.

## Return a value or perform an action

A function that returns a result can be used inside another calculation:

```text
FUNCTION rectangleArea(width, height)
    RETURN width * height
END FUNCTION

area = rectangleArea(5, 3)
OUTPUT area + 2
```

The result is `17`. A procedure or void function may perform an action, such as displaying a message, without returning a useful value.

## Keep each function focused

```text
FUNCTION isEven(number)
    RETURN number MOD 2 = 0
END FUNCTION

FUNCTION labelNumber(number)
    IF isEven(number) THEN
        RETURN "even"
    ELSE
        RETURN "odd"
    END IF
END FUNCTION
```

For input `7`, `isEven` returns false and `labelNumber` returns `odd`. Small functions can be combined to solve larger tasks.

## Parameters are local inputs

Changing a parameter inside a function usually changes only the local parameter name, not the caller's original value. Some languages also offer reference parameters or mutable objects. Know how the language handles them before depending on side effects.

## Common mistakes

- Calling a function with the wrong number or type of arguments.
- Forgetting to return a value on one decision path.
- Expecting a returned value to print itself. A caller must use or display it.
- Creating a function that does many unrelated tasks.

## Exercises with solutions

1. **Write `triple(n)`.** Solution: `FUNCTION triple(n) RETURN n * 3`; `triple(4)` returns `12`.
2. **Write `larger(a, b)`.** Solution: return `a` when `a > b`, otherwise return `b`; `larger(3, 9)` returns `9`.
3. **What is a parameter versus an argument?** Solution: in `add(x, y)`, `x` and `y` are parameters; in `add(2, 5)`, 2 and 5 are arguments.

## Coding challenge: reusable checkout calculation

Create functions for subtotal and tax. Use a tax rate of 8% and compute total for 3 items costing 12 each.

```text
FUNCTION calculateSubtotal(price, quantity)
    RETURN price * quantity
END FUNCTION

FUNCTION calculateTax(subtotal, rate)
    RETURN subtotal * rate
END FUNCTION

subtotal = calculateSubtotal(12, 3)
tax = calculateTax(subtotal, 0.08)
total = subtotal + tax
OUTPUT subtotal, tax, total
```

**Solved:** subtotal is `36`, tax is `2.88`, and total is `38.88`. Each function has one clear responsibility.

## References

- [MDN: Functions](https://developer.mozilla.org/en-US/docs/Glossary/Function)
