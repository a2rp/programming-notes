# Chapter 025 - Set Up a Language and Its Tools

## From pseudocode to an executable program

Pseudocode helps plan logic, but a computer needs instructions written in a real programming language. A language toolchain may include an editor, compiler or interpreter, runtime, package manager, and debugger. The parts vary by language.

An **editor** helps create source files. A **compiler** translates source into a form the computer can run. An **interpreter** executes source or an intermediate form. A **runtime** provides services a program needs while it runs. Some languages combine these roles.

## A repeatable setup workflow

1. Choose a language and install its official toolchain or use an approved environment.
2. Create a project folder and a source file with the correct extension.
3. Write the smallest valid program, such as one that displays a greeting.
4. Run it using the language's compiler, interpreter, or project command.
5. Read every error message and fix the first reported issue before continuing.
6. Save a known-good version before adding features.

The command might be `language-tool run file` in one environment and completely different in another. Learn the command for the chosen language instead of assuming one command works everywhere.

## Example workflow in pseudocode

```text
project: hello-course
source file: main.<language extension>
program action: OUTPUT "Hello, learner!"
run action: use the language tool to execute main
expected result: Hello, learner!
```

The placeholder extension is intentional. For example, a compiled language may need a build step before run, while an interpreted language may execute the source directly.

## Keep projects understandable

Use one folder per practice project. Keep source code, input samples, and notes organized. Do not place passwords or private tokens in source files. If a tool reports that a command is unknown, confirm installation and the environment's path configuration.

## Exercises with solutions

1. **What does a compiler do?** Solution: it translates source code into an executable or another representation that can run.
2. **The command says the source file cannot be found. What should you check?** Solution: current folder, file name, spelling, and extension.
3. **Why begin with a tiny output program?** Solution: it tests the toolchain before adding more logic.

## Coding challenge: first run checklist

Create a tiny program that outputs your name and one learning goal. Verify that the command runs from the intended project directory.

```text
OUTPUT "Name: Asha"
OUTPUT "Goal: Build a useful program"
```

**Solved:** The expected output is two lines with those messages. If it does not appear, check the file path, language syntax, and tool command before changing the program logic.

## References

- [MDN: Tools and setup](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Environment_setup)
