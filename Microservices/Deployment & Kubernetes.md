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
