# Data Ownership and Sagas

> Topic: Microservices | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Each service owns its data boundary; cross-service workflows often require compensation instead of global ACID transactions.

## Subtopics and how they work
Model a saga as local steps with durable progress and compensating actions.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Checkout across inventory, billing and fulfillment.

## Benefits, limitations and common mistakes
Compensation is not always an exact rollback; design idempotent steps and recovery.

### Design review checklist
- Specify API/event contract, ownership and version compatibility.
- Set timeout, retry, idempotency, authentication and monitoring behavior.
- Describe degraded mode and rollback/recovery.

## Interview questions with answers
**Q1. What is eventual consistency?**

**Answer:** Different views can temporarily disagree but are intended to converge as processing completes.

**Q2. Explain data ownership and sagas to a junior engineer.**

**Answer:** Start with its purpose: Each service owns its data boundary; cross-service workflows often require compensation instead of global ACID transactions. Then describe its operation: Model a saga as local steps with durable progress and compensating actions.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Checkout across inventory, billing and fulfillment. Important challenge: Compensation is not always an exact rollback; design idempotent steps and recovery.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Write success and failure steps for checkout.

## Quick revision
- **Core:** Each service owns its data boundary; cross-service workflows often require compensation instead of global ACID transactions.
- **Mechanism:** Model a saga as local steps with durable progress and compensating actions.
- **Use when:** Checkout across inventory, billing and fulfillment.
- **Watch out:** Compensation is not always an exact rollback; design idempotent steps and recovery.

## Further reading
- https://kubernetes.io/docs/concepts/
- https://kubernetes.io/docs/concepts/services-networking/service/
