# Chapter 032 - Use Growable Lists

## Arrays and dynamic lists

A fixed-size array has a predetermined number of slots. A dynamic list can grow or shrink as items are added or removed. Names differ by language, including list, vector, and dynamic array.

```text
tasks = ["Read", "Practice"]
APPEND(tasks, "Review")
OUTPUT LENGTH(tasks)
```

The length is now 3. A list is useful when the number of items is not known in advance.

## Common list operations

- Append at the end.
- Insert at a position.
- Read or replace an item by index.
- Remove an item by value or position.
- Search for an item.
- Iterate over all items.

Some operations shift later elements and take more work for long lists. Choose operations based on how the data will be used.

## Avoid modifying while iterating carelessly

Removing an item can shift indexes. If a loop increments the index afterward, it may skip the element that moved into the removed position. Safer patterns include building a filtered list or iterating backward when the language permits it.

## Exercises with solutions

1. **Append `"Call"` to `["Email"]`.** Solution: `["Email", "Call"]`.
2. **What is the length after adding 2 items to a list of length 4?** Solution: 6.
3. **Why can removing items during a forward index loop skip a value?** Solution: following items shift left while the loop counter advances.

## Coding challenge: keep positive values

Create a new list containing only positive numbers from `[-3, 5, 0, 2, -1]`.

```text
positive = []
FOR EACH value IN values
    IF value > 0 THEN APPEND(positive, value)
END FOR
```

**Solved:** The result is `[5, 2]`. The original list remains unchanged, which makes the transformation easy to reason about.

## References

- [MDN: Array](https://developer.mozilla.org/en-US/docs/Glossary/Array)
