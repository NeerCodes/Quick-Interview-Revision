# Services and Logs

> Topic: Linux | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Service managers supervise long-running daemons; journaling helps diagnose failures.

## Subtopics and how they work
On systemd systems use systemctl status and journalctl -u; inspect exit status and startup configuration.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Web-service operations and incident response.

## Benefits, limitations and common mistakes
Command support varies across distributions and init systems; restart loops can hide underlying errors.

### Hands-on notes
- Start with read-only commands when investigating production.
- Inspect exit codes and permissions; avoid destructive operations on live systems.
- Use `man <command>` to confirm platform-specific flags.

## Interview questions with answers
**Q1. What is systemd?**

**Answer:** A common Linux init and service-management system that supervises units.

**Q2. Explain services and logs to a junior engineer.**

**Answer:** Start with its purpose: Service managers supervise long-running daemons; journaling helps diagnose failures. Then describe its operation: On systemd systems use systemctl status and journalctl -u; inspect exit status and startup configuration.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Web-service operations and incident response. Important challenge: Command support varies across distributions and init systems; restart loops can hide underlying errors.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Write a service debugging checklist.

## Quick revision
- **Core:** Service managers supervise long-running daemons; journaling helps diagnose failures.
- **Mechanism:** On systemd systems use systemctl status and journalctl -u; inspect exit status and startup configuration.
- **Use when:** Web-service operations and incident response.
- **Watch out:** Command support varies across distributions and init systems; restart loops can hide underlying errors.

## Further reading
- https://manpages.ubuntu.com/manpages/noble/man1/man.1.html
- https://www.man7.org/mtk/man-pages.html
