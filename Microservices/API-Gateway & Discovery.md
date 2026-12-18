# API Gateway and Discovery

> Topic: Microservices | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
A gateway fronts APIs; service discovery maps a logical service to healthy endpoints.

## Subtopics and how they work
Gateway handles routing and cross-cutting controls; discovery may use platform DNS or registries.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Public API aggregation, auth enforcement and moving replicas.

## Benefits, limitations and common mistakes
Avoid putting all business logic in the gateway; it can become a bottleneck.

### Design review checklist
- Specify API/event contract, ownership and version compatibility.
- Set timeout, retry, idempotency, authentication and monitoring behavior.
- Describe degraded mode and rollback/recovery.

## Interview questions with answers
**Q1. Load balancing vs service discovery?**

**Answer:** Discovery locates possible endpoints; balancing chooses an endpoint for a request.

**Q2. Explain api gateway and discovery to a junior engineer.**

**Answer:** Start with its purpose: A gateway fronts APIs; service discovery maps a logical service to healthy endpoints. Then describe its operation: Gateway handles routing and cross-cutting controls; discovery may use platform DNS or registries.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Public API aggregation, auth enforcement and moving replicas. Important challenge: Avoid putting all business logic in the gateway; it can become a bottleneck.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Design gateway routes and timeout policy.

## Quick revision
- **Core:** A gateway fronts APIs; service discovery maps a logical service to healthy endpoints.
- **Mechanism:** Gateway handles routing and cross-cutting controls; discovery may use platform DNS or registries.
- **Use when:** Public API aggregation, auth enforcement and moving replicas.
- **Watch out:** Avoid putting all business logic in the gateway; it can become a bottleneck.

## Further reading
- https://kubernetes.io/docs/concepts/
- https://kubernetes.io/docs/concepts/services-networking/service/
