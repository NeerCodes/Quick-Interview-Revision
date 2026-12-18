# Stacks and Queues

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Stack is last-in-first-out; queue is first-in-first-out.

## Subtopics and how they work
In Java favor ArrayDeque for stack/queue operations; revisit state with push/pop or offer/poll.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Parsing expressions, depth-first traversal, BFS and job scheduling.

## Benefits, limitations and common mistakes
Do not assume PriorityQueue is FIFO; it orders by priority.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. Why is a monotonic stack useful?**

**Answer:** It discards dominated elements, helping find next-greater answers in linear time.

**Q2. Explain stacks and queues to a junior engineer.**

**Answer:** Start with its purpose: Stack is last-in-first-out; queue is first-in-first-out. Then describe its operation: In Java favor ArrayDeque for stack/queue operations; revisit state with push/pop or offer/poll.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Parsing expressions, depth-first traversal, BFS and job scheduling. Important challenge: Do not assume PriorityQueue is FIFO; it orders by priority.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Solve valid parentheses and daily temperatures.

## Quick revision
- **Core:** Stack is last-in-first-out; queue is first-in-first-out.
- **Mechanism:** In Java favor ArrayDeque for stack/queue operations; revisit state with push/pop or offer/poll.
- **Use when:** Parsing expressions, depth-first traversal, BFS and job scheduling.
- **Watch out:** Do not assume PriorityQueue is FIFO; it orders by priority.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
