# Chapter 011 - Choose the Right Data Type

## Data types describe values

A data type tells a program what kind of value is stored and what operations make sense for it. Common categories include integers, decimal numbers, Boolean values, characters, strings, and collections. The names and exact limits differ by language.

| Type idea | Example | Typical use |
| --- | --- | --- |
| Integer | `42` | counts, indexes |
| Decimal number | `3.5` | measurements, averages |
| Boolean | `true` | yes/no decisions |
| Character | `'A'` | one character in languages with a char type |
| String | `"hello"` | text |

## Choose based on meaning

```text
age = 21                 // whole-number count
temperature = 19.6       // measured decimal
isOpen = false            // yes/no state
initial = 'M'             // one character
city = "Pune"             // text sequence
```

Using a string for a numeric quantity can prevent arithmetic: `"12" + "3"` might join text into `"123"`, while numeric addition yields `15`. A date, identifier, and quantity may all look like digits but have different meanings. A postal code is usually text because you do not add postal codes.

## Numeric precision

Binary floating-point types approximate many decimal fractions. A calculation such as `0.1 + 0.2` may not be represented exactly in some languages. For money, use an appropriate decimal type or store the smallest currency unit as an integer, such as 1250 cents for 12.50 units.

## Type errors are useful signals

Trying to multiply a sentence by an account balance may be invalid. A type checker or runtime error helps identify the mismatch. Avoid converting values blindly; validate that the content is meaningful first.

## Exercises with solutions

1. **Best type for number of books?** Solution: integer, because it is a whole-number count.
2. **Best representation for phone number `001234`?** Solution: text, because leading zeroes matter and arithmetic is not meaningful.
3. **Best type for `hasPaid`?** Solution: Boolean, because it represents true or false.

## Coding challenge: typed profile summary

Represent a learner's name, age, completed-course count, and active status, then display a summary.

```text
name = "Asha"                 // string
age = 20                      // integer
completedCourses = 3          // integer
isActive = true                // Boolean
OUTPUT name, age, completedCourses, isActive
```

**Solved:** The four values use types matching their meaning. If `age` were stored as text, later numeric comparisons would require a validated conversion.

## References

- [MDN: Data structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
