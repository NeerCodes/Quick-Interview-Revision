# Graphs

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Vertices and edges represent relationships; graphs may be directed and weighted.

## Subtopics and how they work
Adjacency lists represent sparse graphs; BFS finds unweighted shortest paths; DFS explores connectivity.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Dependency graphs, recommendations, maps and network routing.

## Benefits, limitations and common mistakes
Visited state prevents repeated exploration; negative weights invalidate Dijkstra.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. When use BFS rather than DFS?**

**Answer:** Choose BFS for minimum-edge paths and level order; DFS for connectivity and backtracking.

**Q2. Explain graphs to a junior engineer.**

**Answer:** Start with its purpose: Vertices and edges represent relationships; graphs may be directed and weighted. Then describe its operation: Adjacency lists represent sparse graphs; BFS finds unweighted shortest paths; DFS explores connectivity.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Dependency graphs, recommendations, maps and network routing. Important challenge: Visited state prevents repeated exploration; negative weights invalidate Dijkstra.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Implement topological sort and number of islands.

## Quick revision
- **Core:** Vertices and edges represent relationships; graphs may be directed and weighted.
- **Mechanism:** Adjacency lists represent sparse graphs; BFS finds unweighted shortest paths; DFS explores connectivity.
- **Use when:** Dependency graphs, recommendations, maps and network routing.
- **Watch out:** Visited state prevents repeated exploration; negative weights invalidate Dijkstra.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html
