# Microservices - Complete Topic Guide

## Overview
This guide covers each included subtopic with its explanation, design/use cases, pitfalls, interview questions and practice prompts. Individual files are in this folder.

## Contents

- [Architecture and Service Boundaries](Microservices/Architecture%20%26%20Service-Boundaries.md)

- [API Gateway and Discovery](Microservices/API-Gateway%20%26%20Discovery.md)

- [Synchronous and Asynchronous Communication](Microservices/Synchronous%20%26%20Asynchronous-communication.md)

- [Resilience Patterns](Microservices/Resilience-Patterns.md)

- [Data Ownership and Sagas](Microservices/Data-Ownership%20%26%20Sagas.md)

- [Observability](Microservices/Observability.md)

- [Deployment and Kubernetes](Microservices/Deployment%20%26%20Kubernetes.md)


## Detailed study notes


---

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


---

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


---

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


---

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


---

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


---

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


---

# Deployment and Kubernetes

> Topic: Microservices | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Containers package processes; orchestration schedules workloads and reconciles desired state.

## Subtopics and how they work
Deploy replicas; expose them through stable Services; configure readiness/liveness probes and resource limits.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Independent releases, rolling updates and horizontal scale.

## Benefits, limitations and common mistakes
A readiness probe gates serving traffic; a liveness probe restarts unresponsive containers.

### Design review checklist
- Specify API/event contract, ownership and version compatibility.
- Set timeout, retry, idempotency, authentication and monitoring behavior.
- Describe degraded mode and rollback/recovery.

## Interview questions with answers
**Q1. Kubernetes Service vs Pod?**

**Answer:** A Pod runs containers; Service provides a stable logical access point to selected backends.

**Q2. Explain deployment and kubernetes to a junior engineer.**

**Answer:** Start with its purpose: Containers package processes; orchestration schedules workloads and reconciles desired state. Then describe its operation: Deploy replicas; expose them through stable Services; configure readiness/liveness probes and resource limits.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Independent releases, rolling updates and horizontal scale. Important challenge: A readiness probe gates serving traffic; a liveness probe restarts unresponsive containers.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Create a rollout checklist.

## Quick revision
- **Core:** Containers package processes; orchestration schedules workloads and reconciles desired state.
- **Mechanism:** Deploy replicas; expose them through stable Services; configure readiness/liveness probes and resource limits.
- **Use when:** Independent releases, rolling updates and horizontal scale.
- **Watch out:** A readiness probe gates serving traffic; a liveness probe restarts unresponsive containers.

## Further reading
- https://kubernetes.io/docs/concepts/
- https://kubernetes.io/docs/concepts/services-networking/service/
