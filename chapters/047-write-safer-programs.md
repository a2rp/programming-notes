# Chapter 047 - Write Safer Programs

## Safety begins with assumptions

Programs should not trust input, paths, or external data automatically. Check types, lengths, ranges, and permissions. Treat data as data rather than executable instructions. Use well-tested libraries for sensitive operations instead of inventing your own cryptography or parsing rules.

## Protect secrets

Do not hard-code passwords, access tokens, or private keys into source code. Keep secrets out of public repositories, logs, screenshots, and error messages. Use an appropriate secret store or environment configuration, and rotate a secret if it is exposed.

## Use safe boundaries

- Check array indexes before access.
- Validate lengths before copying or processing data.
- Avoid constructing executable commands by joining raw user input.
- Use parameterized interfaces when passing data into a database or command tool.
- Give files and services only the permissions they need.

## Fail safely

Error messages should help users without exposing private internals. Avoid leaking file paths, secret values, or stack details in public-facing output. Record useful diagnostic information securely for authorized maintainers.

## Exercises with solutions

1. **Should a secret be committed in source?** Solution: no. Keep it in controlled configuration and remove or rotate it if exposed.
2. **Why validate an array index?** Solution: out-of-range access may fail or corrupt behavior.
3. **How should raw user input be sent to a database?** Solution: through a parameterized query or safe database API, not by concatenating it into executable query text.

## Coding challenge: validate a file name

Accept only a simple file name with no path separators and reject blank input before opening it.

```text
IF TRIM(fileName) = "" OR fileName contains "/" OR fileName contains "\\" THEN
    OUTPUT "Invalid file name"
ELSE
    open file within the application's approved data directory
END IF
```

**Solved:** blank names and path traversal attempts are rejected. A production program should use platform-safe path APIs and verify the resolved path stays inside its allowed directory.

## References

- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)
