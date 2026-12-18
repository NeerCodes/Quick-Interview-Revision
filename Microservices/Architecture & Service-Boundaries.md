# Architecture and Service Boundaries

> Topic: Microservices | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Microservices split an application into independently deployable services organized around business capabilities.

## Subtopics and how they work
Define explicit APIs, ownership and data responsibilities; favor cohesive boundaries over arbitrary tiny services.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Large product teams needing independent release cycles.

## Benefits, limitations and common mistakes
Distributed systems introduce network failures, operational overhead and harder transactions.

### Design review checklist
- Specify API/event contract, ownership and version compatibility.
- Set timeout, retry, idempotency, authentication and monitoring behavior.
- Describe degraded mode and rollback/recovery.

## Interview questions with answers
**Q1. Monolith or microservices for a new small product?**

**Answer:** Prefer modular monolith unless independent scaling, ownership or deployment needs justify distribution.

**Q2. Explain architecture and service boundaries to a junior engineer.**

**Answer:** Start with its purpose: Microservices split an application into independently deployable services organized around business capabilities. Then describe its operation: Define explicit APIs, ownership and data responsibilities; favor cohesive boundaries over arbitrary tiny services.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Large product teams needing independent release cycles. Important challenge: Distributed systems introduce network failures, operational overhead and harder transactions.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Sketch order, inventory and payment service boundaries.

## Quick revision
- **Core:** Microservices split an application into independently deployable services organized around business capabilities.
- **Mechanism:** Define explicit APIs, ownership and data responsibilities; favor cohesive boundaries over arbitrary tiny services.
- **Use when:** Large product teams needing independent release cycles.
- **Watch out:** Distributed systems introduce network failures, operational overhead and harder transactions.

## Further reading
- https://kubernetes.io/docs/concepts/
- https://kubernetes.io/docs/concepts/services-networking/service/
