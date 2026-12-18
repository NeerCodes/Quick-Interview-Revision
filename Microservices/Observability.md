# Observability

> Topic: Microservices | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Logs capture events, metrics quantify behavior and traces connect a request across services.

## Subtopics and how they work
Propagate correlation/trace IDs; record latency, error rate, saturation and request rate.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Root cause analysis, production debugging and SLO monitoring.

## Benefits, limitations and common mistakes
High-cardinality labels and sensitive log data can raise cost and risk.

### Design review checklist
- Specify API/event contract, ownership and version compatibility.
- Set timeout, retry, idempotency, authentication and monitoring behavior.
- Describe degraded mode and rollback/recovery.

## Interview questions with answers
**Q1. Why distributed tracing?**

**Answer:** An end-to-end trace links service spans to expose latency and errors across hops.

**Q2. Explain observability to a junior engineer.**

**Answer:** Start with its purpose: Logs capture events, metrics quantify behavior and traces connect a request across services. Then describe its operation: Propagate correlation/trace IDs; record latency, error rate, saturation and request rate.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Root cause analysis, production debugging and SLO monitoring. Important challenge: High-cardinality labels and sensitive log data can raise cost and risk.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Define alerts for a checkout API.

## Quick revision
- **Core:** Logs capture events, metrics quantify behavior and traces connect a request across services.
- **Mechanism:** Propagate correlation/trace IDs; record latency, error rate, saturation and request rate.
- **Use when:** Root cause analysis, production debugging and SLO monitoring.
- **Watch out:** High-cardinality labels and sensitive log data can raise cost and risk.

## Further reading
- https://kubernetes.io/docs/concepts/
- https://kubernetes.io/docs/concepts/services-networking/service/
