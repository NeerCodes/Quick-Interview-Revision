# Linked Lists

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Nodes keep data and links rather than adjacent array positions.

## Subtopics and how they work
Manipulate next references; dummy nodes simplify head insertion/deletion.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
LRU cache internals and frequent node splicing.

## Benefits, limitations and common mistakes
Random access is O(n); pointer rewiring risks losing the list.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. How detect a cycle?**

**Answer:** Floyd slow/fast pointers meet if a cycle exists; otherwise fast reaches null.

**Q2. Explain linked lists to a junior engineer.**

**Answer:** Start with its purpose: Nodes keep data and links rather than adjacent array positions. Then describe its operation: Manipulate next references; dummy nodes simplify head insertion/deletion.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: LRU cache internals and frequent node splicing. Important challenge: Random access is O(n); pointer rewiring risks losing the list.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Reverse a singly linked list iteratively.

## Quick revision
- **Core:** Nodes keep data and links rather than adjacent array positions.
- **Mechanism:** Manipulate next references; dummy nodes simplify head insertion/deletion.
- **Use when:** LRU cache internals and frequent node splicing.
- **Watch out:** Random access is O(n); pointer rewiring risks losing the list.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
