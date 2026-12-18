# Recursion and Backtracking

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Recursion solves smaller instances; backtracking undoes choices to explore possibilities.

## Subtopics and how they work
Define termination, choose, recurse, undo; prune impossible branches early.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Combinatorial testing, permutations and constraint solving.

## Benefits, limitations and common mistakes
Exponential search grows quickly; state mutation must be rolled back.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. What differentiates backtracking from plain recursion?**

**Answer:** Backtracking explores alternatives while restoring state after each choice.

**Q2. Explain recursion and backtracking to a junior engineer.**

**Answer:** Start with its purpose: Recursion solves smaller instances; backtracking undoes choices to explore possibilities. Then describe its operation: Define termination, choose, recurse, undo; prune impossible branches early.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Combinatorial testing, permutations and constraint solving. Important challenge: Exponential search grows quickly; state mutation must be rolled back.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Generate subsets and solve a small Sudoku.

## Quick revision
- **Core:** Recursion solves smaller instances; backtracking undoes choices to explore possibilities.
- **Mechanism:** Define termination, choose, recurse, undo; prune impossible branches early.
- **Use when:** Combinatorial testing, permutations and constraint solving.
- **Watch out:** Exponential search grows quickly; state mutation must be rolled back.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
