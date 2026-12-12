# Chapter 009 - Know Where Values Exist

## Scope describes visibility

Scope is the part of a program where a name can be used. A variable created inside a function is usually local to that function. A variable created in a surrounding block may be visible to nested blocks. A global variable is available broadly, but broad visibility can make programs harder to reason about.

```text
FUNCTION greet(name)
    message = "Hello, " + name
    RETURN message
END FUNCTION
```

`name` and `message` are local to `greet`. Code outside the function cannot normally use those local names.

## Shadowing

An inner scope may declare a name that hides an outer name. This is called shadowing.

```text
level = 1
IF true THEN
    level = 2
    OUTPUT level
END IF
OUTPUT level
```

The result depends on whether the inner assignment updates the outer binding or whether a new block-scoped binding is declared. Languages differ. Prefer distinct names when the difference would be confusing.

## Parameters and return values reduce hidden state

```text
FUNCTION addTax(price, rate)
    RETURN price + price * rate
END FUNCTION
```

This function's result depends on its explicit inputs. That is easier to test than a function that silently reads and changes global `price` and `rate` values.

## Lifetime is related but different

Scope is about where a name can be accessed. Lifetime is about how long the value exists in memory. A local value often exists during a function call, while a global value may live for most or all of the program. Some languages manage lifetime differently, so scope and lifetime should not be treated as identical concepts.

## Good practices

- Keep variables near the code that uses them.
- Pass needed data into functions as parameters.
- Return results instead of changing unrelated global state.
- Avoid using the same short name in nested blocks when it hides another value.

## Exercises with solutions

1. **Can outside code normally read a local function variable?** Solution: no, because the name is limited to the function's scope.
2. **Why is a parameter preferable to a hidden global input?** Solution: the dependency is visible at the call site and easier to test.
3. **If a loop counter is declared only in a loop block, where should it be used?** Solution: inside that loop block, unless the language's scope rules say otherwise.

## Coding challenge: pure discount function

Write a function that receives a price and discount rate, returning the discounted price without changing global values.

```text
FUNCTION discountedPrice(price, rate)
    discount = price * rate
    RETURN price - discount
END FUNCTION

result = discountedPrice(100, 0.20)
OUTPUT result
```

**Solved:** `discount` is local; `price` and `rate` arrive as parameters; result is `80`. The function has no hidden state and can be called with other values safely.

## References

- [MDN: Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
