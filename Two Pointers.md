# Two Pointers

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Two indices progress through a sequence without nested scans.

## Subtopics and how they work
Use opposite ends on sorted data, or slow/fast indices for filtering and cycle detection.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Deduplication, palindrome checks and merging sorted streams.

## Benefits, limitations and common mistakes
The sorted-input assumption is essential for many opposite-end solutions.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. How does two-sum work on a sorted array?**

**Answer:** Compare the endpoint sum to target; move left up to increase sum or right down to decrease it.

**Q2. Explain two pointers to a junior engineer.**

**Answer:** Start with its purpose: Two indices progress through a sequence without nested scans. Then describe its operation: Use opposite ends on sorted data, or slow/fast indices for filtering and cycle detection.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Deduplication, palindrome checks and merging sorted streams. Important challenge: The sorted-input assumption is essential for many opposite-end solutions.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Find three-sum after sorting.

## Quick revision
- **Core:** Two indices progress through a sequence without nested scans.
- **Mechanism:** Use opposite ends on sorted data, or slow/fast indices for filtering and cycle detection.
- **Use when:** Deduplication, palindrome checks and merging sorted streams.
- **Watch out:** The sorted-input assumption is essential for many opposite-end solutions.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
