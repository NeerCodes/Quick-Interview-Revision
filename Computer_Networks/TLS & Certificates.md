# TLS and Certificates

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
TLS authenticates endpoints and protects data in transit with negotiated cryptography.

## Subtopics and how they work
A client validates certificate chain and hostname, then securely negotiates traffic keys.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Secure web, API calls, service-to-service encryption.

## Benefits, limitations and common mistakes
Encryption does not establish business-level identity or permission; expired certificates can break connections.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. What does a certificate prove?**

**Answer:** Given successful validation, it binds a public key to an asserted identity such as hostname.

**Q2. Explain tls and certificates to a junior engineer.**

**Answer:** Start with its purpose: TLS authenticates endpoints and protects data in transit with negotiated cryptography. Then describe its operation: A client validates certificate chain and hostname, then securely negotiates traffic keys.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Secure web, API calls, service-to-service encryption. Important challenge: Encryption does not establish business-level identity or permission; expired certificates can break connections.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Inspect an HTTPS hostname and certificate expiry.

## Quick revision
- **Core:** TLS authenticates endpoints and protects data in transit with negotiated cryptography.
- **Mechanism:** A client validates certificate chain and hostname, then securely negotiates traffic keys.
- **Use when:** Secure web, API calls, service-to-service encryption.
- **Watch out:** Encryption does not establish business-level identity or permission; expired certificates can break connections.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP
