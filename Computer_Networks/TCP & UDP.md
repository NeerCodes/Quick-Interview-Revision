# TCP and UDP

> Topic: Computer Networks | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
TCP offers ordered reliable byte streams; UDP offers datagrams with minimal transport guarantees.

## Subtopics and how they work
TCP establishes a connection, acknowledges data and controls congestion; UDP applications manage needed guarantees.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
TCP for many APIs and databases; UDP for real-time media and DNS queries.

## Benefits, limitations and common mistakes
TCP is a byte stream, not a message-preserving protocol; UDP delivery is not assured.

### Diagnostic approach
1. Verify local configuration, name resolution and target address.
2. Check reachability/route, then transport port, then application response.
3. Compare observed headers, errors and timing with expected behavior.

## Interview questions with answers
**Q1. Does TCP preserve message boundaries?**

**Answer:** No. Applications frame messages using lengths, delimiters or higher-level protocols.

**Q2. Explain tcp and udp to a junior engineer.**

**Answer:** Start with its purpose: TCP offers ordered reliable byte streams; UDP offers datagrams with minimal transport guarantees. Then describe its operation: TCP establishes a connection, acknowledges data and controls congestion; UDP applications manage needed guarantees.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: TCP for many APIs and databases; UDP for real-time media and DNS queries. Important challenge: TCP is a byte stream, not a message-preserving protocol; UDP delivery is not assured.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Compare file transfer with real-time voice.

## Quick revision
- **Core:** TCP offers ordered reliable byte streams; UDP offers datagrams with minimal transport guarantees.
- **Mechanism:** TCP establishes a connection, acknowledges data and controls congestion; UDP applications manage needed guarantees.
- **Use when:** TCP for many APIs and databases; UDP for real-time media and DNS queries.
- **Watch out:** TCP is a byte stream, not a message-preserving protocol; UDP delivery is not assured.

## Further reading
- https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works
- https://developer.mozilla.org/en-US/docs/Web/HTTP
