# Chapter 026 - Read Program Structure and Syntax

## Syntax is the grammar of code

Programming languages define rules for how instructions are written. A syntax error means the source does not follow those rules. Many programs contain statements, expressions, declarations, blocks, and function definitions.

```text
FUNCTION main()
    message = "Welcome"
    OUTPUT message
END FUNCTION
```

This pseudocode has a function block, an assignment statement, and an output statement. A real language may require braces, semicolons, types, or a specific entry point.

## Statements and expressions

A **statement** performs an action, such as assigning a value or starting a loop. An **expression** calculates a value, such as `price * quantity`. Some languages let an expression stand alone as a statement, but the concepts remain useful for reading code.

## Blocks group instructions

Blocks organize instructions that belong together. Conditions, loops, and functions commonly have blocks. Indentation does not always affect meaning, but consistent indentation makes nested structure visible.

```text
IF isReady THEN
    OUTPUT "Start"
ELSE
    OUTPUT "Wait"
END IF
```

## Read top to bottom, then follow branches

Execution usually begins at a defined entry point. It proceeds through statements, may call functions, and may jump between branches or repeat a loop. To understand a file, first find its entry point, then follow the statements and calls.

## Exercises with solutions

1. **Is `4 + 5` a statement or an expression?** Solution: it is an expression that evaluates to 9.
2. **What does indentation help show?** Solution: which instructions belong inside a block.
3. **A missing closing brace causes what kind of issue?** Solution: a syntax or build error, depending on the language and tool.

## Coding challenge: annotate a program's structure

Write a function that checks whether a number is positive and outputs a message.

```text
FUNCTION describe(number)
    IF number > 0 THEN
        OUTPUT "Positive"
    ELSE
        OUTPUT "Zero or negative"
    END IF
END FUNCTION
```

**Solved:** The function is the outer block. The conditional has two branches. For input 4 it outputs `Positive`; for 0 it outputs `Zero or negative`.

## References

- [MDN: Syntax and grammar](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar)
