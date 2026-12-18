# HTTP and HTTPS

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
HTTP defines request and response semantics; HTTPS protects HTTP traffic using TLS.

## Subtopics and how they work
Clients send methods, paths, headers and bodies; servers return statuses, headers and representations.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
REST APIs, browser navigation, caching and authentication flows.

## Benefits, limitations and common mistakes
GET should be safe; never transmit secrets in URLs; TLS does not fix application authorization.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Difference between 401 and 403?**

**Answer:** 401 means valid authentication is needed; 403 means the server refuses the operation.

**Q2. Explain http and https to a junior engineer.**

**Answer:** Start with its purpose: HTTP defines request and response semantics; HTTPS protects HTTP traffic using TLS. Then describe its operation: Clients send methods, paths, headers and bodies; servers return statuses, headers and representations.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: REST APIs, browser navigation, caching and authentication flows. Important challenge: GET should be safe; never transmit secrets in URLs; TLS does not fix application authorization.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Inspect an HTTP transaction with curl -i.

## Quick revision
- **Core:** HTTP defines request and response semantics; HTTPS protects HTTP traffic using TLS.
- **Mechanism:** Clients send methods, paths, headers and bodies; servers return statuses, headers and representations.
- **Use when:** REST APIs, browser navigation, caching and authentication flows.
- **Watch out:** GET should be safe; never transmit secrets in URLs; TLS does not fix application authorization.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP
