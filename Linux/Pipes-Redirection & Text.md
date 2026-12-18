# Pipes Redirection and Text

> Topic: Linux | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Pipes stream stdout into the next command; redirection binds streams to files.

## Subtopics and how they work
Combine grep, sort, uniq, cut, awk and sed with explicit input/output handling.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Log analysis, extracting metrics and batch transformations.

## Benefits, limitations and common mistakes
2> handles stderr; > overwrites while >> appends; beware hidden failures in pipelines.

### Hands-on notes
- Start with read-only commands when investigating production.
- Inspect exit codes and permissions; avoid destructive operations on live systems.
- Use `man <command>` to confirm platform-specific flags.

## Interview questions with answers
**Q1. Difference between | and >?**

**Answer:** Pipe sends stdout to another process; redirect sends a stream to a file.

**Q2. Explain pipes redirection and text to a junior engineer.**

**Answer:** Start with its purpose: Pipes stream stdout into the next command; redirection binds streams to files. Then describe its operation: Combine grep, sort, uniq, cut, awk and sed with explicit input/output handling.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Log analysis, extracting metrics and batch transformations. Important challenge: 2> handles stderr; > overwrites while >> appends; beware hidden failures in pipelines.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Count unique status codes from a sample log.

## Quick revision
- **Core:** Pipes stream stdout into the next command; redirection binds streams to files.
- **Mechanism:** Combine grep, sort, uniq, cut, awk and sed with explicit input/output handling.
- **Use when:** Log analysis, extracting metrics and batch transformations.
- **Watch out:** 2> handles stderr; > overwrites while >> appends; beware hidden failures in pipelines.

## Further reading
- https://manpages.ubuntu.com/manpages/noble/man1/man.1.html
- https://www.man7.org/mtk/man-pages.html
