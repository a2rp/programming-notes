# Chapter 049 - Build Guided Practice Projects

## Combine concepts in complete programs

Projects reveal how concepts work together. Start with a clear user goal, list inputs and outputs, split responsibilities into functions, validate input, and test normal and boundary cases. Build a small working version before adding optional features.

## Project 1: score tracker

Read scores until the user chooses to stop. Store valid scores, then show count, average, highest, and pass count. Use a list for scores, a loop for input, validation for the allowed range, and separate functions for calculations.

**Solved design:** reject non-numbers and values outside 0 to 100; if no scores exist, display `No scores yet`; otherwise calculate total divided by count, scan for maximum, and count scores at least 50.

## Project 2: task list

Represent each task as a record with title and completed status. Support add, list, complete, and remove operations. Store tasks in a dynamic list and validate positions before updating them.

**Solved design:** `addTask(title)` appends `{title, completed: false}`; `completeTask(index)` checks the index and sets completed true; `listTasks()` displays each title and state.

## Project 3: text-file contact book

Store contact records, search by name, and save or load them from a file. Validate fields and handle missing or malformed files.

**Solved design:** use a record with name and phone text; use a list for contacts; use a function to search; write a documented format; reject invalid rows rather than crashing on the whole file.

## Plan before implementation

For any project, write a short specification, sample input/output, data model, and test cases. Implement one feature at a time. Save a working version after each milestone.

## Exercises with solutions

1. **Which concepts does a task list practice?** Solution: records, lists, functions, conditions, input validation, and tests.
2. **What should a score tracker display for an empty list?** Solution: a clear empty-state message instead of dividing by zero.
3. **Why save after each milestone?** Solution: it preserves a working baseline and makes regressions easier to locate.

## Coding challenge: project acceptance tests

Define three tests for the score tracker.

**Solved:** (1) input 80 and 60, stop: count 2, average 70, highest 80, pass count 2; (2) input 49: pass count 0; (3) no scores: show the empty-state message without division. These tests check normal, boundary-related, and empty cases.

## References

- [CS50: Introduction to Computer Science](https://cs50.harvard.edu/x/)
