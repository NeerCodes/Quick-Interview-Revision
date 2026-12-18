# Arrays and Strings

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Arrays provide indexed, contiguous storage; Java String is immutable.

## Subtopics and how they work
Traverse by index, maintain invariants and consider bounds; prefer StringBuilder for repeated concatenation.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Log processing, buffers, parsing and searching.

## Benefits, limitations and common mistakes
An insertion in the middle shifts elements; String equality uses equals(), not ==.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. When choose ArrayList over an array?**

**Answer:** When dynamic size and collection APIs matter; an array suits fixed-size, primitive-friendly storage.

**Q2. Explain arrays and strings to a junior engineer.**

**Answer:** Start with its purpose: Arrays provide indexed, contiguous storage; Java String is immutable. Then describe its operation: Traverse by index, maintain invariants and consider bounds; prefer StringBuilder for repeated concatenation.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Log processing, buffers, parsing and searching. Important challenge: An insertion in the middle shifts elements; String equality uses equals(), not ==.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Implement reverse words and rotate an array.

## Quick revision
- **Core:** Arrays provide indexed, contiguous storage; Java String is immutable.
- **Mechanism:** Traverse by index, maintain invariants and consider bounds; prefer StringBuilder for repeated concatenation.
- **Use when:** Log processing, buffers, parsing and searching.
- **Watch out:** An insertion in the middle shifts elements; String equality uses equals(), not ==.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
