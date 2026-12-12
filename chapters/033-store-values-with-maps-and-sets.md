# Chapter 033 - Store Values with Maps and Sets

## Maps connect keys to values

A map, dictionary, or hash map stores key-value pairs. A key is used to find its associated value. Keys are usually unique.

```text
prices = { "tea": 3, "bread": 5 }
OUTPUT prices["tea"]
```

The result is 3. Adding `prices["tea"] = 4` replaces that key's previous value in many map types.

## Sets store unique values

A set stores each distinct value once and is useful for membership checks or removing duplicates.

```text
tags = { "beginner", "practice", "beginner" }
OUTPUT tags contains "practice"
```

The set contains two distinct values. Sets may not preserve insertion order, so do not assume a display order unless the chosen type promises one.

## Choose the structure

Use a list when order and repeated values matter. Use a set when uniqueness and membership matter. Use a map when each key needs an associated value. Data structures offer different tradeoffs for lookup, ordering, and updates.

## Exercises with solutions

1. **Store a score by player name.** Solution: use a map such as `{ "Asha": 90 }`.
2. **How many values remain after inserting 2, 2, 5 into a set?** Solution: two, namely 2 and 5.
3. **Best structure for ordered shopping items that may repeat?** Solution: a list.

## Coding challenge: count words

Count occurrences in `["red", "blue", "red"]` using a map.

```text
counts = empty map
FOR EACH word IN words
    IF word exists in counts THEN counts[word] = counts[word] + 1
    ELSE counts[word] = 1
END FOR
```

**Solved:** `counts["red"] = 2` and `counts["blue"] = 1`. Check whether a key exists before reading it, because missing-key behavior varies by language.

## References

- [MDN: Keyed collections](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Keyed_collections)
