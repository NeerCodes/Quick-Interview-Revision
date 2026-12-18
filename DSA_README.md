# DSA - Complete Topic Guide

## Overview
This guide covers each included subtopic with its explanation, design/use cases, pitfalls, interview questions and practice prompts. Individual files are in this folder.

## Contents

- [Arrays and Strings](DSA/Arrays%20%26%20Strings.md)

- [Hash Maps and Sets](DSA/Hash%20maps%20%26%20Sets.md)

- [Two Pointers](DSA/Two%20Pointers.md)

- [Sliding Window](DSA/Sliding%20Window.md)

- [Binary Search](DSA/Binary-Search.md)

- [Linked Lists](DSA/Linked%20Lists.md)

- [Stacks and Queues](DSA/Stacks%20%26%20Queues.md)

- [Trees and Binary Search Trees](DSA/Trees%20%26%%20Binary%20Search%20Trees.md)

- [Graphs](DSA/Graphs.md)

- [Heaps and Priority Queues](DSA/Heaps%20%26%20Priority%20Queues.md)

- [Dynamic Programming](DSA/Dynamic-Programming.md)

- [Recursion and Backtracking](DSA/Recursion%20%26%20Backtracking.md)


## Detailed study notes


---

# Arrays and Strings

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
Arrays provide indexed, contiguous storage; Java String is immutable.

## Subtopics and how they work
Traverse by index, maintain invariants and consider bounds; prefer StringBuilder for repeated concatenation.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
Log processing, buffers, parsing and searching.

## Benefits, limitations and common mistakes
An insertion in the middle shifts elements; String equality uses equals(), not ==.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. When choose ArrayList over an array?**

**Answer:** When dynamic size and collection APIs matter; an array suits fixed-size, primitive-friendly storage.

**Q2. Explain arrays and strings to a junior engineer.**

**Answer:** Start with its purpose: Arrays provide indexed, contiguous storage; Java String is immutable. Then describe its operation: Traverse by index, maintain invariants and consider bounds; prefer StringBuilder for repeated concatenation.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: Log processing, buffers, parsing and searching. Important challenge: An insertion in the middle shifts elements; String equality uses equals(), not ==.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Implement reverse words and rotate an array.

## Quick revision
- **Core:** Arrays provide indexed, contiguous storage; Java String is immutable.
- **Mechanism:** Traverse by index, maintain invariants and consider bounds; prefer StringBuilder for repeated concatenation.
- **Use when:** Log processing, buffers, parsing and searching.
- **Watch out:** An insertion in the middle shifts elements; String equality uses equals(), not ==.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html


---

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


---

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


---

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


---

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


---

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


---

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


---

# Trees and Binary Search Trees

> Topic: DSA | Java is the primary language for DSA examples.

## Introduction and fundamental explanation
A tree models hierarchical nodes; a BST orders keys across left and right subtrees.

## Subtopics and how they work
Use preorder/inorder/postorder DFS or level-order BFS; exploit the BST ordering invariant.

### Key ideas to master
1. **Concept and invariant:** Explain what remains true at every step, or which contract each component guarantees.
2. **Input and output:** Identify the input format, expected result and failure behavior.
3. **Complexity and constraints:** Consider latency, memory, scale and the limiting assumption.
4. **Edge cases:** Check empty data, duplicate events, unavailable dependencies or malformed input as applicable.

## Real-world use cases
File hierarchies, database indexes and range queries.

## Benefits, limitations and common mistakes
An unbalanced BST can have O(n) height; recursion depth can overflow.

### Java-oriented implementation notes
- State time and space complexity before writing code.
- Prefer focused helper methods, predictable return values and meaningful tests.
- Explicitly test empty input, singleton input, duplicates and boundary values.

## Interview questions with answers
**Q1. Why does inorder of a BST yield sorted keys?**

**Answer:** Every left key is smaller and every right key larger, so left-root-right preserves order.

**Q2. Explain trees and binary search trees to a junior engineer.**

**Answer:** Start with its purpose: A tree models hierarchical nodes; a BST orders keys across left and right subtrees. Then describe its operation: Use preorder/inorder/postorder DFS or level-order BFS; exploit the BST ordering invariant.

**Q3. Where would you use it and what could go wrong?**

**Answer:** Applications: File hierarchies, database indexes and range queries. Important challenge: An unbalanced BST can have O(n) height; recursion depth can overflow.

**Q4. How would you test or validate your solution?**

**Answer:** Build a normal-case example, a boundary/empty case, an invalid or failed case, and a performance/scale check. Verify the invariant and compare results with an independent baseline where possible.

## Practice exercise
Implement lowest common ancestor and tree diameter.

## Quick revision
- **Core:** A tree models hierarchical nodes; a BST orders keys across left and right subtrees.
- **Mechanism:** Use preorder/inorder/postorder DFS or level-order BFS; exploit the BST ordering invariant.
- **Use when:** File hierarchies, database indexes and range queries.
- **Watch out:** An unbalanced BST can have O(n) height; recursion depth can overflow.

## Further reading
- https://docs.oracle.com/en/java/javase/21/core/java-collections-framework.html


---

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


---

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


---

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


---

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
