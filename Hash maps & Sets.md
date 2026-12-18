# Hash Maps and Sets

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
HashMap maps keys to values; HashSet tracks unique keys.

## Subtopics and how they work
Use hashing for expected constant-time lookup, frequency counting, and deduplication.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Caching, two-sum lookups, vote counting and indexing.

## Benefits, limitations and common mistakes
Collisions can degrade performance; mutable keys and incorrect equals/hashCode break lookups.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. Why must equals and hashCode agree?**

**Answer:** Equal objects must have identical hash codes so hash-based collections locate keys correctly.

**Q2. Explain hash maps and sets to a junior engineer.**

**Answer:** Start with its purpose: HashMap maps keys to values; HashSet tracks unique keys. Then describe its operation: Use hashing for expected constant-time lookup, frequency counting, and deduplication.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Caching, two-sum lookups, vote counting and indexing. Important challenge: Collisions can degrade performance; mutable keys and incorrect equals/hashCode break lookups.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Solve two sum and group anagrams in Java.

## Quick revision
- **Core:** HashMap maps keys to values; HashSet tracks unique keys.
- **Mechanism:** Use hashing for expected constant-time lookup, frequency counting, and deduplication.
- **Use when:** Caching, two-sum lookups, vote counting and indexing.
- **Watch out:** Collisions can degrade performance; mutable keys and incorrect equals/hashCode break lookups.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
