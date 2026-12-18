# Resilience Patterns

> Topic: Microservices | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Timeouts limit waiting; retries address transient failure; circuit breakers reduce pressure on failing dependencies.

## Subtopics and how they work
Set deadline budgets, bounded backoff with jitter and fallback only where semantically safe.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Downstream API instability and peak traffic protection.

## Benefits, limitations and common mistakes
Retries can amplify outages or duplicate side effects without idempotency.

### Design review checklist
- Specify API/event contract, ownership and version compatibility.
- Set timeout, retry, idempotency, authentication and monitoring behavior.
- Describe degraded mode and rollback/recovery.

## Interview questions with answers
**Q1. Why combine retry with timeout?**

**Answer:** Timeout bounds each attempt, retry gives transient recovery; total deadline bounds overall work.

**Q2. Explain resilience patterns to a junior engineer.**

**Answer:** Start with its purpose: Timeouts limit waiting; retries address transient failure; circuit breakers reduce pressure on failing dependencies. Then describe its operation: Set deadline budgets, bounded backoff with jitter and fallback only where semantically safe.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Downstream API instability and peak traffic protection. Important challenge: Retries can amplify outages or duplicate side effects without idempotency.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Plan safe retries for a payment request.

## Quick revision
- **Core:** Timeouts limit waiting; retries address transient failure; circuit breakers reduce pressure on failing dependencies.
- **Mechanism:** Set deadline budgets, bounded backoff with jitter and fallback only where semantically safe.
- **Use when:** Downstream API instability and peak traffic protection.
- **Watch out:** Retries can amplify outages or duplicate side effects without idempotency.

## Further reading
- https://kubernetes.io/docs/concepts/
- https://kubernetes.io/docs/concepts/services-networking/service/
