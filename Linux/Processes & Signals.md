# Processes and Signals

> Topic: Linux | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
A process has a PID, state, descriptors and resource use.

## Subtopics and how they work
Use ps, top, pgrep and kill; SIGTERM asks for termination, SIGKILL forces it.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Investigating stuck workers, memory pressure and shutdown behavior.

## Benefits, limitations and common mistakes
SIGKILL cannot be handled for graceful cleanup; zombie is not a running process.

### Hands-on notes
- Start with read-only commands when investigating production.
- Inspect exit codes and permissions; avoid destructive operations on live systems.
- Use `man <command>` to confirm platform-specific flags.

## Interview questions with answers
**Q1. Process vs thread?**

**Answer:** Threads share much of a process address space; processes have separate virtual address spaces.

**Q2. Explain processes and signals to a junior engineer.**

**Answer:** Start with its purpose: A process has a PID, state, descriptors and resource use. Then describe its operation: Use ps, top, pgrep and kill; SIGTERM asks for termination, SIGKILL forces it.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Investigating stuck workers, memory pressure and shutdown behavior. Important challenge: SIGKILL cannot be handled for graceful cleanup; zombie is not a running process.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Inspect and gracefully stop a test process.

## Quick revision
- **Core:** A process has a PID, state, descriptors and resource use.
- **Mechanism:** Use ps, top, pgrep and kill; SIGTERM asks for termination, SIGKILL forces it.
- **Use when:** Investigating stuck workers, memory pressure and shutdown behavior.
- **Watch out:** SIGKILL cannot be handled for graceful cleanup; zombie is not a running process.

## Further reading
- https://manpages.ubuntu.com/manpages/noble/man1/man.1.html
- https://www.man7.org/mtk/man-pages.html
