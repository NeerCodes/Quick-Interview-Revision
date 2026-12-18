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
