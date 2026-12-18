# Permissions and Ownership

> Topic: Linux | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Mode bits express read, write and execute rights for owner, group and others.

## Subtopics and how they work
Inspect ls -l; adjust with chmod and chown where authorized; understand umask defaults.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Securing scripts, shared directories and application secrets.

## Benefits, limitations and common mistakes
Directory execute means traversal, not running a directory; avoid indiscriminate 777.

### Hands-on notes
- Start with read-only commands when investigating production.
- Inspect exit codes and permissions; avoid destructive operations on live systems.
- Use `man <command>` to confirm platform-specific flags.

## Interview questions with answers
**Q1. Meaning of chmod 640?**

**Answer:** Owner read/write; group read; others no access.

**Q2. Explain permissions and ownership to a junior engineer.**

**Answer:** Start with its purpose: Mode bits express read, write and execute rights for owner, group and others. Then describe its operation: Inspect ls -l; adjust with chmod and chown where authorized; understand umask defaults.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Securing scripts, shared directories and application secrets. Important challenge: Directory execute means traversal, not running a directory; avoid indiscriminate 777.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Design permission settings for a private config file.

## Quick revision
- **Core:** Mode bits express read, write and execute rights for owner, group and others.
- **Mechanism:** Inspect ls -l; adjust with chmod and chown where authorized; understand umask defaults.
- **Use when:** Securing scripts, shared directories and application secrets.
- **Watch out:** Directory execute means traversal, not running a directory; avoid indiscriminate 777.

## Further reading
- https://manpages.ubuntu.com/manpages/noble/man1/man.1.html
- https://www.man7.org/mtk/man-pages.html
