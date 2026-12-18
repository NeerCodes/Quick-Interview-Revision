# Linux - Complete Topic Guide

## Overview
This guide covers each included subtopic with its explanation, design/use cases, pitfalls, interview questions and practice prompts. Individual files are in this folder.

## Contents

- [Shell and Filesystem](Linux/Shell%20%26%20Filesystem.md)

- [Permissions and Ownership](Linux/Permissions%20%26%20Ownership.md)

- [Processes and Signals](Linux/Processes%20%26%20Signals.md)

- [Pipes Redirection and Text](Linux/Pipes-Redirection%20%26%20Text.md)

- [Services and Logs](Linux/Services%2026%20Logs.md)

- [Networking and Troubleshooting](Linux/Networking%20%26%20Troubleshooting.md)

- [Bash Automation](Linux/Bash%20%Automation.md)


## Detailed study notes


---

# Shell and Filesystem

> Topic: Linux | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
The shell parses commands; the Linux directory tree begins at /.

## Subtopics and how they work
Use pwd, cd, ls, find and file; paths can be absolute or relative.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Navigating servers, automating builds and investigating deployments.

## Benefits, limitations and common mistakes
Quote paths containing whitespace; be cautious with glob expansion and destructive commands.

### Hands-on notes
- Start with read-only commands when investigating production.
- Inspect exit codes and permissions; avoid destructive operations on live systems.
- Use `man <command>` to confirm platform-specific flags.

## Interview questions with answers
**Q1. Absolute vs relative path?**

**Answer:** Absolute begins at /; relative resolves from the current directory.

**Q2. Explain shell and filesystem to a junior engineer.**

**Answer:** Start with its purpose: The shell parses commands; the Linux directory tree begins at /. Then describe its operation: Use pwd, cd, ls, find and file; paths can be absolute or relative.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Navigating servers, automating builds and investigating deployments. Important challenge: Quote paths containing whitespace; be cautious with glob expansion and destructive commands.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Locate all *.log files under a sample folder.

## Quick revision
- **Core:** The shell parses commands; the Linux directory tree begins at /.
- **Mechanism:** Use pwd, cd, ls, find and file; paths can be absolute or relative.
- **Use when:** Navigating servers, automating builds and investigating deployments.
- **Watch out:** Quote paths containing whitespace; be cautious with glob expansion and destructive commands.

## Further reading
- https://manpages.ubuntu.com/manpages/noble/man1/man.1.html
- https://www.man7.org/mtk/man-pages.html


---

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


---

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


---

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


---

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


---

# Networking and Troubleshooting

> Topic: Linux | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Network tools allow inspection of sockets, IP interfaces, routes and application responses.

## Subtopics and how they work
Use ip addr, ip route, ss -tuln, curl and dig, each at the relevant layer.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Diagnosing DNS resolution, route failures, refused connections or HTTP errors.

## Benefits, limitations and common mistakes
Ping success does not guarantee application availability; firewalls may block ICMP.

### Hands-on notes
- Start with read-only commands when investigating production.
- Inspect exit codes and permissions; avoid destructive operations on live systems.
- Use `man <command>` to confirm platform-specific flags.

## Interview questions with answers
**Q1. What does connection refused mean?**

**Answer:** A destination actively rejected a connect attempt, often because no listener exists or policy rejects it.

**Q2. Explain networking and troubleshooting to a junior engineer.**

**Answer:** Start with its purpose: Network tools allow inspection of sockets, IP interfaces, routes and application responses. Then describe its operation: Use ip addr, ip route, ss -tuln, curl and dig, each at the relevant layer.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Diagnosing DNS resolution, route failures, refused connections or HTTP errors. Important challenge: Ping success does not guarantee application availability; firewalls may block ICMP.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Debug a service reachable by IP but not hostname.

## Quick revision
- **Core:** Network tools allow inspection of sockets, IP interfaces, routes and application responses.
- **Mechanism:** Use ip addr, ip route, ss -tuln, curl and dig, each at the relevant layer.
- **Use when:** Diagnosing DNS resolution, route failures, refused connections or HTTP errors.
- **Watch out:** Ping success does not guarantee application availability; firewalls may block ICMP.

## Further reading
- https://manpages.ubuntu.com/manpages/noble/man1/man.1.html
- https://www.man7.org/mtk/man-pages.html


---

# Bash Automation

> Topic: Linux | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Bash scripts combine commands, conditions, loops, variables and exit codes.

## Subtopics and how they work
Use a shebang, quote variables, test failures and make scripts repeatable.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Backup checks, release scripts and health checks.

## Benefits, limitations and common mistakes
Unquoted expansions cause word splitting; use strict mode thoughtfully and handle expected errors.

### Hands-on notes
- Start with read-only commands when investigating production.
- Inspect exit codes and permissions; avoid destructive operations on live systems.
- Use `man <command>` to confirm platform-specific flags.

## Interview questions with answers
**Q1. What does set -euo pipefail do?**

**Answer:** It enables exit-on-error, rejects unset variables and reports pipeline failure under common conditions, with caveats.

**Q2. Explain bash automation to a junior engineer.**

**Answer:** Start with its purpose: Bash scripts combine commands, conditions, loops, variables and exit codes. Then describe its operation: Use a shebang, quote variables, test failures and make scripts repeatable.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Backup checks, release scripts and health checks. Important challenge: Unquoted expansions cause word splitting; use strict mode thoughtfully and handle expected errors.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Create a safe script checking free disk space.

## Quick revision
- **Core:** Bash scripts combine commands, conditions, loops, variables and exit codes.
- **Mechanism:** Use a shebang, quote variables, test failures and make scripts repeatable.
- **Use when:** Backup checks, release scripts and health checks.
- **Watch out:** Unquoted expansions cause word splitting; use strict mode thoughtfully and handle expected errors.

## Further reading
- https://manpages.ubuntu.com/manpages/noble/man1/man.1.html
- https://www.man7.org/mtk/man-pages.html
