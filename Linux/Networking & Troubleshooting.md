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
