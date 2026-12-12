# Chapter 031 - Group Data into Records

## Model one thing with related fields

An array groups values of a similar kind. A record groups named fields that describe one entity. Languages may call this a record, struct, class, or object. Field names make data easier to understand than unrelated positional values.

```text
student = { name: "Mina", age: 18, active: true }
OUTPUT student.name
```

The output is `Mina`. Accessing `student.age` is clearer than remembering that the second value in an array means age.

## Enums represent a fixed set of choices

An enumeration defines a closed set of named options, such as `PENDING`, `PAID`, and `CANCELLED`. This avoids inconsistent text values like `"paid"`, `"Paid"`, and `"PAYED"`.

```text
status = PENDING
IF status = PAID THEN OUTPUT "Ready to ship"
```

The compiler may restrict values to the defined choices, depending on the language.

## Validate records at boundaries

Creating a record does not automatically make its fields valid. A learner age may need to be within a range, and a name may need to be non-empty. Validate data when it enters the program or changes.

## Exercises with solutions

1. **Model a book with title, author, and page count.** Solution: `{ title: "River", author: "Lee", pageCount: 240 }`.
2. **Why use an enum for a task state?** Solution: it limits inconsistent spellings and clarifies the allowed choices.
3. **What should be checked for page count?** Solution: it should be a positive whole number, unless the domain defines another valid rule.

## Coding challenge: product record

Create a product record and compute the cost for three units.

```text
product = { name: "Notebook", unitPrice: 4.5, inStock: true }
quantity = 3
lineTotal = product.unitPrice * quantity
OUTPUT product.name, lineTotal
```

**Solved:** Output identifies Notebook and total `13.5`. A complete inventory program would also check that enough units are in stock.

## References

- [MDN: JavaScript objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
