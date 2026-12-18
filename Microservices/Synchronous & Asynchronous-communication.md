# Synchronous and Asynchronous Communication

> Topic: Microservices | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Synchronous calls wait for responses; event-driven messaging decouples producers and consumers.

## Subtopics and how they work
Use HTTP/gRPC for immediate queries and brokers/events for eventual workflows.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Order-created events, notifications and query requests.

## Benefits, limitations and common mistakes
Message duplicates, ordering, retries and eventual consistency need explicit handling.

### Design review checklist
- Specify API/event contract, ownership and version compatibility.
- Set timeout, retry, idempotency, authentication and monitoring behavior.
- Describe degraded mode and rollback/recovery.

## Interview questions with answers
**Q1. When prefer events to API calls?**

**Answer:** When consumers can process later and producer should not block on each consumer.

**Q2. Explain synchronous and asynchronous communication to a junior engineer.**

**Answer:** Start with its purpose: Synchronous calls wait for responses; event-driven messaging decouples producers and consumers. Then describe its operation: Use HTTP/gRPC for immediate queries and brokers/events for eventual workflows.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Order-created events, notifications and query requests. Important challenge: Message duplicates, ordering, retries and eventual consistency need explicit handling.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Design an order-created event contract.

## Quick revision
- **Core:** Synchronous calls wait for responses; event-driven messaging decouples producers and consumers.
- **Mechanism:** Use HTTP/gRPC for immediate queries and brokers/events for eventual workflows.
- **Use when:** Order-created events, notifications and query requests.
- **Watch out:** Message duplicates, ordering, retries and eventual consistency need explicit handling.

## Further reading
- https://kubernetes.io/docs/concepts/
- https://kubernetes.io/docs/concepts/services-networking/service/
