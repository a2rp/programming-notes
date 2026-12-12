# Chapter 050 - Introduce Object-Oriented Design

## Objects combine state and behavior

Object-oriented programming organizes code around objects. An object holds state in fields and exposes behavior through methods. A class is a definition or blueprint used to create objects in class-based languages.

```text
CLASS Counter
    field value = 0
    METHOD increment()
        value = value + 1
    METHOD read()
        RETURN value
END CLASS
```

After creating a counter and calling `increment()` twice, `read()` returns 2.

## Encapsulation

Encapsulation keeps internal state behind a clear interface. A bank account might expose `deposit(amount)` and `withdraw(amount)` rather than allowing any code to set its balance to an invalid value. Validate changes inside the object.

## Composition and inheritance

Composition means building a type from other objects, such as a car containing an engine. Inheritance creates a specialized type from a more general type. Prefer composition when it expresses the relationship more clearly. Inheritance can become difficult when deep hierarchies make behavior hard to predict.

## Use objects when they help

Small calculations may be clearer as simple functions. Objects help when data and related behavior need a lifecycle or shared invariant. Do not create a class for every value automatically.

## Exercises with solutions

1. **What state and behavior might a timer object have?** Solution: state could be start time and running status; behavior could be start, stop, reset, and elapsed time.
2. **What does encapsulation protect?** Solution: valid state and a stable way to interact with an object.
3. **Model a playlist that has songs.** Solution: compose a playlist object with a list of song records and methods to add or remove songs.

## Coding challenge: safe score object

Design a score tracker that only accepts scores from 0 through 100.

```text
CLASS Score
    private value
    METHOD set(newValue)
        IF 0 <= newValue AND newValue <= 100 THEN value = newValue
        ELSE RETURN error
    METHOD read()
        RETURN value
END CLASS
```

**Solved:** setting 85 succeeds; setting 120 returns an error and does not corrupt the stored score. Exact class syntax and access rules depend on the language.

## References

- [MDN: Object-oriented programming](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Advanced_JavaScript_objects/Object-oriented_programming)
