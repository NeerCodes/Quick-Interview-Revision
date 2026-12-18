# Heaps and Priority Queues

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
A heap supports efficient access to a minimum or maximum priority item.

## Subtopics and how they work
Java PriorityQueue is min-first by default; insert and remove in O(log n).

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Task schedulers, top-k elements and Dijkstra frontier.

## Benefits, limitations and common mistakes
A heap is not globally sorted; iterating PriorityQueue is not priority order.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. How find k largest elements efficiently?**

**Answer:** Maintain a min-heap of size k; remove the smallest as new larger values arrive.

**Q2. Explain heaps and priority queues to a junior engineer.**

**Answer:** Start with its purpose: A heap supports efficient access to a minimum or maximum priority item. Then describe its operation: Java PriorityQueue is min-first by default; insert and remove in O(log n).

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Task schedulers, top-k elements and Dijkstra frontier. Important challenge: A heap is not globally sorted; iterating PriorityQueue is not priority order.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Solve merge k sorted lists.

## Quick revision
- **Core:** A heap supports efficient access to a minimum or maximum priority item.
- **Mechanism:** Java PriorityQueue is min-first by default; insert and remove in O(log n).
- **Use when:** Task schedulers, top-k elements and Dijkstra frontier.
- **Watch out:** A heap is not globally sorted; iterating PriorityQueue is not priority order.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
