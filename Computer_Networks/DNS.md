# DNS

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
DNS maps domain names to records such as A, AAAA, CNAME and MX.

## Subtopics and how they work
Resolvers check caches and query authoritative sources when needed; TTL influences how long answers may be cached.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Website routing, mail delivery and service discovery.

## Benefits, limitations and common mistakes
DNS propagation is influenced by caching; DNS does not itself establish an HTTP connection.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Recursive vs authoritative DNS?**

**Answer:** Recursive resolvers seek answers for clients; authoritative servers provide answers for their zones.

**Q2. Explain dns to a junior engineer.**

**Answer:** Start with its purpose: DNS maps domain names to records such as A, AAAA, CNAME and MX. Then describe its operation: Resolvers check caches and query authoritative sources when needed; TTL influences how long answers may be cached.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Website routing, mail delivery and service discovery. Important challenge: DNS propagation is influenced by caching; DNS does not itself establish an HTTP connection.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Use dig or nslookup to inspect records.

## Quick revision
- **Core:** DNS maps domain names to records such as A, AAAA, CNAME and MX.
- **Mechanism:** Resolvers check caches and query authoritative sources when needed; TTL influences how long answers may be cached.
- **Use when:** Website routing, mail delivery and service discovery.
- **Watch out:** DNS propagation is influenced by caching; DNS does not itself establish an HTTP connection.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP
