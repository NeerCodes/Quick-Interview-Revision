# Sliding Window

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Maintain an invariant over a contiguous subarray or substring.

## Subtopics and how they work
Expand right; shrink left until the window is valid; update the best answer.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Rate-limiting windows, longest unique substring and rolling statistics.

## Benefits, limitations and common mistakes
A fixed-length window differs from a variable-length one; negative numbers invalidate some sum-based shrink rules.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. Fixed vs variable sliding window?**

**Answer:** Fixed moves both boundaries together after reaching length k; variable adjusts left conditionally.

**Q2. Explain sliding window to a junior engineer.**

**Answer:** Start with its purpose: Maintain an invariant over a contiguous subarray or substring. Then describe its operation: Expand right; shrink left until the window is valid; update the best answer.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Rate-limiting windows, longest unique substring and rolling statistics. Important challenge: A fixed-length window differs from a variable-length one; negative numbers invalidate some sum-based shrink rules.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Return longest substring without repeating characters.

## Quick revision
- **Core:** Maintain an invariant over a contiguous subarray or substring.
- **Mechanism:** Expand right; shrink left until the window is valid; update the best answer.
- **Use when:** Rate-limiting windows, longest unique substring and rolling statistics.
- **Watch out:** A fixed-length window differs from a variable-length one; negative numbers invalidate some sum-based shrink rules.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
