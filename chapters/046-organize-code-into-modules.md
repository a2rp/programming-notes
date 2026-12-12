# Chapter 046 - Organize Code into Modules

## Split a program by responsibility

A module is a named unit that groups related code. A project may separate input handling, calculations, data access, and presentation into modules. This keeps files focused and allows useful code to be reused.

```text
module pricing
    FUNCTION subtotal(price, quantity)
        RETURN price * quantity
    END FUNCTION
end module

total = pricing.subtotal(10, 3)
```

Import syntax and visibility rules depend on the language. Some languages use packages or namespaces to organize larger module collections.

## Public and private interfaces

A module's public interface exposes what other code needs. Internal helpers can remain private. A small stable interface makes it easier to change implementation without rewriting every caller.

## Reuse libraries thoughtfully

Libraries provide tested functionality such as date handling, file operations, or collections. Prefer maintained standard libraries when suitable. Understand what a dependency does, keep its version under control, and avoid adding a large library for a tiny task.

## Exercises with solutions

1. **Where should a reusable tax calculation live?** Solution: in a focused pricing or finance module.
2. **Why keep helpers private?** Solution: callers should depend only on the intended public behavior, not internal details.
3. **Why avoid unnecessary dependencies?** Solution: every dependency adds maintenance, updates, and potential security concerns.

## Coding challenge: split a small app

Separate an order program into `input`, `pricing`, and `display` responsibilities.

**Solved design:** `input.readOrder()` returns validated items; `pricing.calculateTotal(items)` returns the amount; `display.showReceipt(total)` formats the result. Data flows through explicit parameters and return values, so each module can be tested alone.

## References

- [MDN: JavaScript modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)
