# Chapter 045 - Read and Write Files

## Files keep data between runs

Values in memory usually disappear when a program ends. A file can preserve information for later. A file workflow commonly opens a path, reads or writes data, then closes the file. Many modern languages offer a context manager or scoped API that closes it automatically.

```text
OPEN "notes.txt" for writing
WRITE "Practice one idea each day"
CLOSE file
```

The exact API depends on the language. Always handle the possibility that a path is missing, permissions are denied, or storage is unavailable.

## Read line by line

```text
OPEN "scores.txt" for reading
FOR EACH line IN file
    OUTPUT line
END FOR
CLOSE file
```

Line-by-line reading can use less memory than loading a very large file all at once. For small files, reading all contents may be simpler.

## Choose a data format

Plain text is easy to inspect. Structured formats can preserve records and collections, but the program must parse and validate them. Do not assume file contents are correct merely because your program wrote them previously.

## Exercises with solutions

1. **Why close a file after use?** Solution: release system resources and ensure buffered writes are completed.
2. **What if a requested file does not exist?** Solution: handle the missing-file case, such as show a clear message or create it when appropriate.
3. **Why validate file contents?** Solution: data may be edited, corrupted, incomplete, or created by another program.

## Coding challenge: save and load a greeting

Write `"Hello, Mina"` to a text file, then read and display it.

```text
WRITE_TEXT("greeting.txt", "Hello, Mina")
message = READ_TEXT("greeting.txt")
OUTPUT message
```

**Solved:** output is `Hello, Mina`. The actual program should handle read and write errors and should use a safe path selected for the application.

## References

- [MDN: File system APIs](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API)
