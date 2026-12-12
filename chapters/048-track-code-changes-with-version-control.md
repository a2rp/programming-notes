# Chapter 048 - Track Code Changes with Version Control

## A history for your project

Version control records changes over time. It lets you see what changed, restore earlier work, and collaborate. A repository contains project files and their history. A commit is a named snapshot of selected changes.

```text
check current changes
stage the files for one logical task
commit with a clear message
review the recorded change
```

The exact commands and hosting workflow depend on the tool. Keep commits small and focused so each one explains one change.

## Branches and collaboration

A branch is a separate line of work. Developers can make a change on a branch, review it, then integrate it into a shared branch. If two changes overlap, a merge conflict may require a person to choose how the combined version should look.

## Safe habits

- Review staged changes before committing.
- Never commit credentials or generated secrets.
- Pull or synchronize before collaborating on the same branch.
- Use descriptive commit messages.
- Keep a clean working tree before beginning unrelated work.

## Exercises with solutions

1. **What does a commit represent?** Solution: a recorded snapshot of selected project changes.
2. **Why use a branch?** Solution: isolate work so it can be developed and reviewed independently.
3. **What should you do before committing?** Solution: inspect the changed files and confirm they belong to the intended task.

## Coding challenge: make a clean feature commit

Add a small function, test it, inspect the diff, then record it with a message such as `Add score average helper`.

**Solved workflow:** implement the helper, run its tests, review only the intended source and test files, stage those files, commit with the message, and verify the new commit appears in history. Do not include temporary output or private credentials.

## References

- [Pro Git book](https://git-scm.com/book/en/v2)
