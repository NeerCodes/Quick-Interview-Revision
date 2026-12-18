# Dynamic Programming

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Reuse answers to overlapping subproblems with a recurrence.

## Subtopics and how they work
Define state, transition, base case, evaluation order and memory optimization.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Resource allocation, edit distance and sequence alignment.

## Benefits, limitations and common mistakes
Do not use DP without a clear state; greedy choices may fail globally.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. Memoization vs tabulation?**

**Answer:** Memoization computes reachable states recursively with caching; tabulation iterates states in dependency order.

**Q2. Explain dynamic programming to a junior engineer.**

**Answer:** Start with its purpose: Reuse answers to overlapping subproblems with a recurrence. Then describe its operation: Define state, transition, base case, evaluation order and memory optimization.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Resource allocation, edit distance and sequence alignment. Important challenge: Do not use DP without a clear state; greedy choices may fail globally.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Implement coin change and longest common subsequence.

## Quick revision
- **Core:** Reuse answers to overlapping subproblems with a recurrence.
- **Mechanism:** Define state, transition, base case, evaluation order and memory optimization.
- **Use when:** Resource allocation, edit distance and sequence alignment.
- **Watch out:** Do not use DP without a clear state; greedy choices may fail globally.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
