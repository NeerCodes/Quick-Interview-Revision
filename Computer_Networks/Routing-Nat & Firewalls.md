# Routing NAT and Firewalls

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Routing chooses next hops; NAT rewrites address information; firewalls enforce traffic policy.

## Subtopics and how they work
Routers consult route tables; network devices may filter by addresses, ports and connection state.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Home networks, cloud egress, segmentation and perimeter controls.

## Benefits, limitations and common mistakes
NAT is not a substitute for firewall policy; asymmetric routes can affect connectivity.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Router versus switch?**

**Answer:** A router forwards between IP networks; an Ethernet switch forwards frames in a LAN by MAC address.

**Q2. Explain routing nat and firewalls to a junior engineer.**

**Answer:** Start with its purpose: Routing chooses next hops; NAT rewrites address information; firewalls enforce traffic policy. Then describe its operation: Routers consult route tables; network devices may filter by addresses, ports and connection state.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Home networks, cloud egress, segmentation and perimeter controls. Important challenge: NAT is not a substitute for firewall policy; asymmetric routes can affect connectivity.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Diagnose a blocked outbound connection.

## Quick revision
- **Core:** Routing chooses next hops; NAT rewrites address information; firewalls enforce traffic policy.
- **Mechanism:** Routers consult route tables; network devices may filter by addresses, ports and connection state.
- **Use when:** Home networks, cloud egress, segmentation and perimeter controls.
- **Watch out:** NAT is not a substitute for firewall policy; asymmetric routes can affect connectivity.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP
