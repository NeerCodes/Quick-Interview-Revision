# Binary Search

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Discard half a monotonic search space per step.

## Subtopics and how they work
Maintain inclusive or half-open bounds and an explicit predicate; compute mid without overflow.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Indexed lookup, finding first threshold and answer-space optimization.

## Benefits, limitations and common mistakes
Off-by-one errors and infinite loops arise from inconsistent boundary updates.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. How find first true in a monotonic boolean array?**

**Answer:** Keep a [lo, hi) range; on true set hi=mid, otherwise lo=mid+1.

**Q2. Explain binary search to a junior engineer.**

**Answer:** Start with its purpose: Discard half a monotonic search space per step. Then describe its operation: Maintain inclusive or half-open bounds and an explicit predicate; compute mid without overflow.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Indexed lookup, finding first threshold and answer-space optimization. Important challenge: Off-by-one errors and infinite loops arise from inconsistent boundary updates.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Find first and last position of target.

## Quick revision
- **Core:** Discard half a monotonic search space per step.
- **Mechanism:** Maintain inclusive or half-open bounds and an explicit predicate; compute mid without overflow.
- **Use when:** Indexed lookup, finding first threshold and answer-space optimization.
- **Watch out:** Off-by-one errors and infinite loops arise from inconsistent boundary updates.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
