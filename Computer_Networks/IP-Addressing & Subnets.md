# IP Addressing and Subnets

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
IP addresses identify logical interfaces; subnet prefixes locate networks.

## Subtopics and how they work
Apply a subnet mask to determine network membership; routers forward between subnets.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
VPC planning, LAN segmentation and CIDR allocation.

## Benefits, limitations and common mistakes
Do not confuse private addresses with automatic security or with public reachability.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. What does /24 mean in IPv4?**

**Answer:** 24 prefix bits identify the network and 8 host bits remain.

**Q2. Explain ip addressing and subnets to a junior engineer.**

**Answer:** Start with its purpose: IP addresses identify logical interfaces; subnet prefixes locate networks. Then describe its operation: Apply a subnet mask to determine network membership; routers forward between subnets.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: VPC planning, LAN segmentation and CIDR allocation. Important challenge: Do not confuse private addresses with automatic security or with public reachability.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Calculate network range for 192.168.10.0/26.

## Quick revision
- **Core:** IP addresses identify logical interfaces; subnet prefixes locate networks.
- **Mechanism:** Apply a subnet mask to determine network membership; routers forward between subnets.
- **Use when:** VPC planning, LAN segmentation and CIDR allocation.
- **Watch out:** Do not confuse private addresses with automatic security or with public reachability.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP
