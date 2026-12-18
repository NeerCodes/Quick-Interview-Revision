# Software Engineering Interview Handbook

## DSA → System Design → APIs → Microservices → Computer Networks → Linux

> **Purpose:** A practical, interview-focused revision handbook for
> software engineering roles, with a foundation that also supports
> backend engineering and AI Forward Deployed Engineer (AI FDE) work.
>
> **How to use:** Read a concept, explain it aloud without looking, run
> the practical command/code where applicable, then answer the interview
> questions. Keep this file in a GitHub repository and update the
> checkboxes as you revise.

------------------------------------------------------------------------

## Table of contents

1.  [How to study this handbook](#how-to-study-this-handbook)
2.  [DSA in Java](#1-dsa-in-java)
3.  [System Design](#2-system-design)
4.  [APIs](#3-apis)
5.  [Microservices](#4-microservices)
6.  [Computer Networks](#5-computer-networks)
7.  [Linux](#6-linux)
8.  [End-to-end practical exercises](#7-end-to-end-practical-exercises)
9.  [High-value interview scenarios](#8-high-value-interview-scenarios)
10. [Final revision checklist](#9-final-revision-checklist)

------------------------------------------------------------------------

# How to study this handbook

For every topic, use this four-step loop:

1.  **Understand:** Learn the definition and the problem the concept
    solves.
2.  **Visualize:** Draw the flow, data structure, architecture or
    command effect.
3.  **Apply:** Solve a coding problem or perform the practical task.
4.  **Explain:** Give a 60--90 second interview answer, then discuss
    trade-offs.

A strong interview answer usually follows this structure:

-   Define the concept in one sentence.
-   Explain how it works.
-   Give a concrete example.
-   State when it is useful.
-   Mention one limitation or trade-off.

For DSA, always state time and space complexity. For system design,
clarify requirements and bottlenecks before choosing technology. For
Linux and networking, explain the diagnostic sequence rather than
listing commands.

------------------------------------------------------------------------

# 1. DSA in Java

Data Structures and Algorithms (DSA) is the discipline of organizing
data and solving computational problems efficiently. Interviews use DSA
to evaluate problem decomposition, correctness, complexity analysis and
coding clarity.

## 1.1 Foundations: complexity, Java collections and problem solving

### Time complexity

Time complexity describes how an algorithm's running time grows as input
size `n` grows. It is not an exact measurement in seconds; it describes
the growth rate.

  Complexity   Typical example                   Growth
  ------------ --------------------------------- --------------
  O(1)         Array index access                Constant
  O(log n)     Binary search                     Logarithmic
  O(n)         One pass through an array         Linear
  O(n log n)   Efficient comparison sorting      Linearithmic
  O(n²)        Two nested loops over `n` items   Quadratic
  O(2ⁿ)        Enumerating subsets recursively   Exponential
  O(n!)        Enumerating all permutations      Factorial

**Example:** A loop that visits every element once is O(n). Two
independent nested loops over the same array are usually O(n²).

### Space complexity

Space complexity measures additional memory used as input grows.
Distinguish total memory from **auxiliary space**, which is extra memory
beyond the input.

Examples: - Iterative sum: O(1) auxiliary space. - Copying an array:
O(n). - Recursive depth of a balanced tree: O(log n). - Recursive depth
of a skewed tree: O(n).

### Big-O, Big-Theta and Big-Omega

-   **O(f(n))**: asymptotic upper bound.
-   **Ω(f(n))**: asymptotic lower bound.
-   **Θ(f(n))**: tight asymptotic bound.

In interviews, Big-O is commonly used to communicate an upper-bound
growth rate.

### Best, average and worst cases

For linear search: - Best: target is first → O(1). - Average: target is
around the middle → O(n). - Worst: target is last or absent → O(n).

Always state the assumptions behind your complexity.

### Java data structures to know

  -----------------------------------------------------------------------
  Java type               Main use                Typical operation
  ----------------------- ----------------------- -----------------------
  `int[]`                 Fixed-size indexed data `a[i]` O(1)

  `ArrayList<E>`          Resizable array         append amortized O(1)

  `LinkedList<E>`         Linked nodes / deque    end operations O(1)

  `HashMap<K,V>`          Key-value lookup        average O(1)

  `HashSet<E>`            Uniqueness / membership average O(1)

  `TreeMap<K,V>`          Sorted keys             O(log n)

  `PriorityQueue<E>`      Min-heap by default     peek O(1), add/remove
                                                  O(log n)

  `ArrayDeque<E>`         Stack or queue          end operations
                                                  amortized O(1)
  -----------------------------------------------------------------------

Use `StringBuilder` for repeated string concatenation in loops. Use
`long` when a sum or product may exceed the `int` range. For sorting
custom objects, understand `Comparator`.

### Problem-solving framework

1.  Restate the problem and clarify constraints.
2.  Work through a small example manually.
3.  Identify the brute-force solution.
4.  Find repeated work or useful structure.
5.  Choose a pattern or data structure.
6.  Prove correctness informally with an invariant.
7.  Analyze time and space.
8.  Test empty, smallest, largest, duplicate and boundary cases.

**Likely interview questions** - What is the difference between time and
space complexity? - Why is `HashMap` average O(1), not guaranteed
O(1)? - When would you use `ArrayList` instead of `LinkedList`? - What
is amortized complexity? - Why can recursion cause stack overflow?

------------------------------------------------------------------------

## 1.2 Arrays

An array stores elements in contiguous indexed positions. Random access
by index is O(1); searching an unsorted array is O(n); inserting into
the middle is O(n) because elements must shift.

**Example:** Find the maximum:

``` java
int max = arr[0];
for (int x : arr) {
    if (x > max) max = x;
}
```

Time O(n), auxiliary space O(1).

**Common techniques** - Single traversal for min, max, sum and
frequency. - Prefix sums for repeated range-sum queries. - Difference
arrays for multiple range updates. - Sorting when order can simplify the
problem. - In-place swaps to reduce auxiliary memory.

**Practical use:** Analytics systems often process arrays of
measurements, event counts or scores. Prefix sums can answer many
interval-total questions efficiently.

**Likely questions** - Find the second-largest distinct element. - Move
all zeroes to the end while preserving order. - Rotate an array by
`k`. - Find the maximum subarray sum (Kadane's algorithm). - Find a pair
with a target sum.

------------------------------------------------------------------------

## 1.3 Strings

A string is an immutable sequence of characters in Java. Operations that
create modified strings may allocate new objects; use `StringBuilder`
for repeated mutation.

**Core ideas** - Character frequency arrays for a known alphabet. - Hash
maps for general character counts. - Two pointers for palindrome and
comparison problems. - Sliding windows for substring constraints. -
Sorting characters to compare anagrams.

**Example -- palindrome check**

``` java
boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        if (s.charAt(left++) != s.charAt(right--)) return false;
    }
    return true;
}
```

Time O(n), space O(1).

**Practical use:** Validation, text processing, search, parsing and log
analysis.

**Likely questions:** Valid palindrome, valid anagram, longest substring
without repeating characters, longest common prefix, string compression.

------------------------------------------------------------------------

## 1.4 Hashing

Hashing maps a key to a bucket/index using a hash function. A hash table
uses this to support fast average-case lookup, insertion and deletion.

In Java: - `HashMap` stores key-value pairs. - `HashSet` stores unique
values. - `equals()` and `hashCode()` must be consistent: equal objects
must have equal hash codes. - Collisions occur when different keys map
to the same bucket; the implementation handles them.

**Example -- two sum**

``` java
int[] twoSum(int[] a, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < a.length; i++) {
        int need = target - a[i];
        if (seen.containsKey(need)) return new int[]{seen.get(need), i};
        seen.put(a[i], i);
    }
    return new int[]{-1, -1};
}
```

Average O(n) time and O(n) space.

**Practical use:** Deduplication, caches, indexes, counting events and
fast membership checks.

**Likely questions:** Two Sum, group anagrams, longest consecutive
sequence, subarray sum equals K, first non-repeating character.

------------------------------------------------------------------------

## 1.5 Two pointers

Two pointers maintain two indices and move them according to a
condition. They are especially useful for sorted arrays, pairs,
partitions and inward scans.

**Example -- pair sum in a sorted array**

``` java
boolean hasPair(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l < r) {
        int sum = a[l] + a[r];
        if (sum == target) return true;
        if (sum < target) l++;
        else r--;
    }
    return false;
}
```

Time O(n), space O(1).

**Why it works:** If the sum is too small, moving the right pointer left
cannot increase it; the left pointer must move right. The opposite
applies when the sum is too large.

**Practical use:** Merging sorted data, removing duplicates in-place,
partitioning and comparing sequences.

**Likely questions:** 3Sum, container with most water, remove duplicates
from sorted array, trapping rain water, merge two sorted arrays.

------------------------------------------------------------------------

## 1.6 Sliding window

A sliding window maintains a contiguous range and updates it as the
left/right boundaries move. It avoids recalculating every subarray from
scratch.

**Fixed-size example:** Sum of every window of size `k`.

``` java
int windowSum(int[] a, int k) {
    int sum = 0;
    for (int i = 0; i < k; i++) sum += a[i];
    int best = sum;
    for (int r = k; r < a.length; r++) {
        sum += a[r] - a[r - k];
        best = Math.max(best, sum);
    }
    return best;
}
```

Time O(n), space O(1).

**Variable-size window:** Expand the right edge; while the constraint is
violated, shrink from the left. This is common when values are
non-negative or the condition is monotonic.

**Practical use:** Rate measurements, recent activity windows, streaming
analytics and substring problems.

**Likely questions:** Maximum sum subarray of size K, longest substring
without repeating characters, minimum window substring, longest
repeating character replacement.

------------------------------------------------------------------------

## 1.7 Binary search

Binary search finds a target in sorted data by repeatedly eliminating
half the search space. It requires a monotonic decision condition.

**Template**

``` java
int binarySearch(int[] a, int target) {
    int l = 0, r = a.length - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (a[mid] == target) return mid;
        if (a[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
```

Time O(log n), space O(1).

**Beyond arrays:** Binary search on answer is useful when asking for the
smallest/largest feasible value and feasibility changes monotonically.

**Practical use:** Search in sorted records, threshold selection and
capacity optimization.

**Likely questions:** First/last occurrence, search rotated sorted
array, square root, minimum eating speed, capacity to ship packages.

------------------------------------------------------------------------

## 1.8 Recursion

Recursion solves a problem by calling the same function on smaller
input. Every recursive solution needs: - A base case. - Progress toward
the base case. - A recurrence describing the work.

**Example -- factorial**

``` java
long factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}
```

Time O(n), call-stack space O(n).

Recursion is expressive for trees, divide-and-conquer and backtracking,
but deep recursion may overflow the stack. Convert to iteration when
depth is large or stack usage matters.

**Likely questions:** Reverse a linked list recursively, tree height,
Fibonacci, recursive binary search, explain call stack and base case.

------------------------------------------------------------------------

## 1.9 Backtracking

Backtracking explores choices, recurses, then undoes the choice. It is
used when the answer is built through a search tree of possibilities.

**Template**

``` java
void search(List<Integer> path, int start) {
    // If path satisfies the required condition, record a copy.
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);          // choose
        search(path, i + 1);        // explore
        path.remove(path.size()-1); // undo
    }
}
```

The search space may be exponential. Pruning stops branches that cannot
produce valid answers.

**Practical use:** Scheduling combinations, configuration search, puzzle
solvers and test-case generation.

**Likely questions:** Subsets, permutations, combination sum, N-Queens,
Sudoku solver. Explain the difference between recursion and
backtracking.

------------------------------------------------------------------------

## 1.10 Linked lists

A linked list stores nodes where each node references the next node (and
sometimes the previous node). Access by index is O(n), while
insertion/deletion at a known node can be O(1).

**Important patterns** - Dummy/sentinel node simplifies edge cases. -
Fast and slow pointers find a midpoint or cycle. - Reverse links
iteratively using `prev`, `curr`, `next`. - Merge two sorted lists with
a tail pointer.

**Cycle detection -- Floyd's algorithm:** Move slow by one and fast by
two. If they meet, a cycle exists. O(n) time, O(1) space.

**Practical use:** Specialized queues, linked structures and
understanding pointer/reference manipulation. In production Java, arrays
and `ArrayList` are often more cache-friendly.

**Likely questions:** Reverse list, detect cycle, find middle, merge
sorted lists, remove Nth node from end, find cycle entry.

------------------------------------------------------------------------

## 1.11 Stacks and queues

A **stack** is Last-In, First-Out (LIFO); a **queue** is First-In,
First-Out (FIFO).

Use Java `ArrayDeque` for most stack/queue tasks:

``` java
Deque<Integer> stack = new ArrayDeque<>();
stack.push(10);
int top = stack.pop();

Deque<Integer> queue = new ArrayDeque<>();
queue.offer(10);
int first = queue.poll();
```

**Stack applications:** Function calls, undo, parsing parentheses,
monotonic stack, expression evaluation.

**Queue applications:** BFS, task scheduling, producer-consumer
pipelines and request buffering.

**Likely questions:** Valid parentheses, next greater element, daily
temperatures, implement queue using stacks, sliding window maximum.

------------------------------------------------------------------------

## 1.12 Heaps and priority queues

A heap is a complete binary tree commonly represented as an array. A
min-heap exposes the smallest item; a max-heap exposes the largest.

Java `PriorityQueue` is a min-heap by default:

``` java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(8);
pq.offer(3);
int smallest = pq.poll(); // 3
```

Complexities: peek O(1), insert O(log n), remove top O(log n).

**Practical use:** Top-K results, job scheduling, shortest-path
algorithms and merging sorted streams.

**Likely questions:** Kth largest element, top K frequent elements,
merge K sorted lists, find median from data stream.

------------------------------------------------------------------------

## 1.13 Binary trees

A binary tree node has at most two children. A tree traversal visits
nodes in a defined order.

-   Preorder: root, left, right.
-   Inorder: left, root, right.
-   Postorder: left, right, root.
-   Level order: breadth-first using a queue.

For a balanced tree, height is O(log n); for a skewed tree, height can
be O(n).

**Example -- maximum depth:** `1 + max(depth(left), depth(right))`;
empty tree depth is 0.

**Practical use:** Hierarchical data, expression trees, UI/DOM-like
structures and decision trees.

**Likely questions:** Maximum depth, diameter, invert tree, level-order
traversal, lowest common ancestor, check balanced tree.

------------------------------------------------------------------------

## 1.14 Binary Search Trees (BST)

A BST maintains an ordering rule: values in the left subtree are smaller
and values in the right subtree are larger (duplicate handling depends
on the implementation).

Search/insert/delete take O(h), where `h` is tree height. Balanced:
O(log n); skewed: O(n).

Inorder traversal of a BST returns values in sorted order.

**Practical use:** Ordered lookup and range queries. Production systems
often use self-balancing trees or database indexes.

**Likely questions:** Validate BST, kth smallest, lowest common
ancestor, insert/delete, construct BST from preorder.

------------------------------------------------------------------------

## 1.15 Tries

A trie is a prefix tree used to store strings by character paths. Each
node represents a prefix; terminal markers identify complete words.

Search/insert is O(L), where L is word length, independent of the number
of stored words in the basic model. Memory can be high due to many
nodes.

**Practical use:** Autocomplete, prefix search, spell checking, routing
tables and dictionary lookup.

**Likely questions:** Implement trie, word search, replace words,
longest common prefix, maximum XOR using a bitwise trie.

------------------------------------------------------------------------

## 1.16 Graphs: BFS and DFS

A graph consists of vertices and edges. It may be directed/undirected
and weighted/unweighted.

Representations: - Adjacency list: O(V + E) space; good for sparse
graphs. - Adjacency matrix: O(V²) space; fast edge lookup.

**BFS** explores level by level using a queue; finds shortest path in an
unweighted graph.\
**DFS** explores deeply using recursion or a stack; useful for
components, cycles and traversal.

Both run in O(V + E) with adjacency lists.

**Practical use:** Social networks, dependency graphs, maps,
recommendation systems and service relationships.

**Likely questions:** Number of islands, clone graph, connected
components, shortest path in a grid, cycle detection.

------------------------------------------------------------------------

## 1.17 Topological sorting

Topological ordering is a linear ordering of vertices in a directed
acyclic graph (DAG) such that every edge `u → v` places `u` before `v`.

Kahn's algorithm: 1. Compute indegree of each node. 2. Queue all nodes
with indegree zero. 3. Remove one, append it to the result and reduce
neighbors' indegrees. 4. If fewer than V nodes are output, a cycle
exists.

Time O(V + E).

**Practical use:** Build systems, course prerequisites, workflow
orchestration and package dependency resolution.

**Likely questions:** Course Schedule I/II, detect cycle in directed
graph, alien dictionary, task ordering.

------------------------------------------------------------------------

## 1.18 Dijkstra and shortest paths

Dijkstra finds shortest paths from one source in a graph with
non-negative edge weights. It uses a min-priority queue and relaxes
edges.

Typical complexity with adjacency list and binary heap: O((V + E) log
V).

**Relaxation:** If `dist[u] + weight(u,v) < dist[v]`, update `dist[v]`.

Do not use standard Dijkstra when negative edge weights are present.
Bellman-Ford supports negative edges and detects reachable negative
cycles.

**Practical use:** Route planning, network paths and cost-minimizing
workflows.

**Likely questions:** Network Delay Time, shortest path in weighted
graph, Dijkstra vs BFS, why negative weights break Dijkstra.

------------------------------------------------------------------------

## 1.19 Union-Find / Disjoint Set Union (DSU)

DSU maintains a collection of disjoint sets and supports: - `find(x)`:
identify the representative/root. - `union(a,b)`: merge two sets.

Use path compression and union by size/rank. Operations are nearly O(1)
amortized (inverse Ackermann).

**Practical use:** Connectivity, cycle detection in undirected graphs,
Kruskal's minimum spanning tree and grouping related entities.

**Likely questions:** Number of provinces, redundant connection,
accounts merge, Kruskal's algorithm.

------------------------------------------------------------------------

## 1.20 Dynamic programming (DP)

DP solves problems with overlapping subproblems and optimal substructure
by storing results rather than recomputing them.

Two common styles: - **Memoization:** Top-down recursion plus cache. -
**Tabulation:** Bottom-up table.

A DP solution needs: 1. State definition. 2. Transition/recurrence. 3.
Base cases. 4. Evaluation order. 5. Final answer location.

**Example -- Fibonacci:** `dp[i] = dp[i-1] + dp[i-2]`; O(n) time, O(n)
space, reducible to O(1) space.

**Practical use:** Resource allocation, sequence alignment, pricing and
optimization.

**Likely questions:** Climbing stairs, house robber, coin change,
longest increasing subsequence, longest common subsequence, edit
distance, grid paths, knapsack.

------------------------------------------------------------------------

## 1.21 Greedy algorithms

A greedy algorithm makes the locally best choice at each step. It is
correct only when the problem has a structure proving that local choices
lead to a global optimum.

**Examples:** Activity selection, interval scheduling, Huffman coding,
minimum spanning tree algorithms and some coin systems.

**Important:** A greedy approach is not automatically correct just
because it seems intuitive. Prove an exchange argument, a greedy-choice
property or another correctness argument.

**Likely questions:** Jump Game, gas station, non-overlapping intervals,
minimum number of arrows, meeting rooms and interval scheduling.

------------------------------------------------------------------------

## 1.22 DSA practice plan

  Stage   Focus                                           Target
  ------- ----------------------------------------------- ---------------------------
  1       Arrays, strings, hashing                        25--35 problems
  2       Two pointers, sliding window, binary search     25--30
  3       Recursion, backtracking, linked lists           20--25
  4       Stacks, queues, heaps                           20--25
  5       Trees, BST, tries                               25--30
  6       Graphs, topological sort, shortest paths, DSU   25--35
  7       DP and greedy                                   30--40
  8       Mixed timed practice                            2--3 problems per session

For every solved problem, record: pattern, brute-force idea, optimized
idea, complexity, edge cases and the mistake you made.

------------------------------------------------------------------------

# 2. System Design

System design is the process of defining components, data flows,
interfaces and operational properties of a software system. Interviewers
look for requirements clarification, sensible trade-offs, scalability,
reliability, security and clear communication.

## 2.1 Design foundations and requirements

First separate: - **Functional requirements:** What the system does. -
**Non-functional requirements:** How well it does it---latency,
availability, durability, security, scalability and cost.

Clarify users, read/write patterns, peak traffic, data size, geographic
scope, consistency needs and failure expectations.

**Example:** For a URL shortener, functional requirements include
creating a short URL and redirecting it. Non-functional requirements
include low-latency redirects, high availability and collision-safe code
generation.

**Interview approach:** Ask clarifying questions, estimate scale, define
APIs/data model, draw high-level components, identify bottlenecks, then
discuss failure modes and trade-offs.

## 2.2 Scalability: vertical vs horizontal

-   **Vertical scaling:** Add CPU, RAM or storage to one machine.
    Simple, but has hardware limits and a single-machine failure
    boundary.
-   **Horizontal scaling:** Add more machines/instances. Improves
    capacity and resilience but requires load distribution, coordination
    and often stateless services.

A stateless application server is easier to scale horizontally because
any instance can handle a request when shared state is stored
externally.

**Likely questions:** When would you scale vertically? Why make
application servers stateless? What becomes harder with horizontal
scaling?

## 2.3 Load balancing

A load balancer distributes requests across healthy servers.

Common strategies: - Round robin. - Least connections. - Weighted round
robin. - IP hash. - Least response time (implementation-dependent).

Health checks remove unhealthy instances from rotation. Consider session
affinity, connection draining, TLS termination and load-balancer
failure.

**Practical use:** Multiple API instances behind a load balancer.

**Likely questions:** L4 vs L7 load balancing? What happens when one
server fails? What is sticky session and why can it be limiting?

## 2.4 Caching

A cache stores frequently used data closer to the consumer to reduce
latency and load.

Common patterns: - Cache-aside: Application checks cache; on miss reads
DB and fills cache. - Read-through: Cache layer loads data on miss. -
Write-through: Writes go to cache and backing store. - Write-behind:
Cache accepts writes and persists asynchronously.

Important issues: - TTL/expiration. - Invalidation. - Stale data. -
Cache stampede. - Hot keys. - Eviction policies such as LRU/LFU.

**Practical use:** Cache product details, user settings or expensive
query results in Redis.

**Likely questions:** Why is cache invalidation hard? What is cache
stampede? How do you handle stale data?

## 2.5 CDN

A Content Delivery Network serves static or cacheable content from
geographically distributed edge locations.

It reduces distance to users and origin-server load. Typical content
includes images, scripts, stylesheets, video segments and cacheable API
responses.

Use cache-control headers, versioned asset names and purge/invalidation
strategies. Dynamic personalized content needs careful caching rules.

**Likely questions:** CDN vs reverse proxy? How does CDN caching work?
How do you invalidate old assets?

## 2.6 Sharding / partitioning

Sharding distributes rows across multiple database partitions or servers
using a shard key.

Strategies: - Range-based. - Hash-based. - Directory/lookup-based. -
Geographic.

Challenges include hot partitions, rebalancing, cross-shard joins,
transactions and changing shard keys.

**Example:** Store customer records by `customer_id` hash to spread
load.

**Likely questions:** How do you choose a shard key? What is a hot
shard? How do you rebalance data?

## 2.7 Replication

Replication maintains copies of data on multiple nodes.

-   Primary/replica: Writes go to primary; replicas serve reads or
    failover.
-   Synchronous replication: Acknowledgment waits for replica
    confirmation; stronger consistency but more latency.
-   Asynchronous replication: Lower write latency, but replicas may lag
    and recent writes may be lost during failure.

Replication improves read capacity and availability, but it is not the
same as backup.

**Likely questions:** What is replication lag? Can replicas serve stale
reads? Why do we still need backups?

## 2.8 CAP theorem

During a network partition, a distributed data system must trade off
between: - **Consistency:** Every read sees the latest successful write
(as defined by the system's consistency model). - **Availability:**
Every request to a non-failing node receives a response. - **Partition
tolerance:** The system continues operating despite network partitions.

CAP does not mean a system simply picks any two at all times. The key
trade-off appears when a partition occurs.

**Likely questions:** Explain CAP with an example. Why is partition
tolerance unavoidable in distributed systems? What is the difference
between CAP consistency and ACID consistency?

## 2.9 Consistency models

-   Strong/linearizable consistency: Reads behave as if operations
    occurred atomically in a single real-time order.
-   Eventual consistency: Replicas converge if no new updates occur.
-   Read-your-writes: A user sees their own successful writes.
-   Monotonic reads: A user does not move backward to older values.
-   Causal consistency: Causally related operations preserve order.

Choose based on product needs. A bank balance may require stronger
guarantees than a social-media like count.

**Likely questions:** Strong vs eventual consistency? Where is eventual
consistency acceptable? What is read-your-writes?

## 2.10 Consistent hashing

Consistent hashing maps nodes and keys onto a logical ring. When nodes
are added or removed, only a subset of keys should move. Virtual nodes
improve distribution.

**Practical use:** Distributed caches, partition assignment and data
placement.

**Likely questions:** Why not use `hash(key) % numberOfServers`? What
are virtual nodes? How does consistent hashing reduce remapping?

## 2.11 Message queues

A message queue decouples producers from consumers and enables
asynchronous processing.

Concepts: - Producer publishes a message. - Broker stores/routes it. -
Consumer processes it. - Acknowledgment confirms processing. - Retry and
dead-letter queues handle failures.

Queues absorb bursts and improve isolation, but introduce eventual
consistency and operational complexity.

**Practical use:** Send email, process uploads, generate reports and run
AI jobs asynchronously.

**Likely questions:** Queue vs pub/sub? What if a consumer crashes? How
do you prevent duplicate processing?

## 2.12 Rate limiting

Rate limiting controls how many requests a client can make in a time
period.

Algorithms: - Fixed window. - Sliding window log. - Sliding window
counter. - Token bucket. - Leaky bucket.

A distributed limiter may use Redis or a gateway. Define the key (user,
API key, IP, tenant), limit, window and response behavior (often HTTP
429).

**Likely questions:** Token bucket vs leaky bucket? How do you
rate-limit across multiple API servers? How do you avoid one tenant
affecting another?

## 2.13 API Gateway

An API Gateway is an entry point that routes client requests to backend
services. It may handle authentication, rate limiting, TLS termination,
routing, request transformation and observability.

Avoid putting all business logic into the gateway; that creates a
bottleneck and tight coupling.

**Likely questions:** API Gateway vs load balancer? What belongs in a
gateway? What happens if the gateway fails?

## 2.14 Monolith vs microservices

A monolith packages much of the application into one deployable unit.
Microservices split capabilities into independently deployable services.

Monolith advantages: simpler development, testing, deployment and
transactions at small scale.\
Microservices advantages: independent scaling, deployment and team
ownership, at the cost of distributed-system complexity.

A modular monolith is often a good starting point. Split services when
boundaries and organizational needs justify it.

**Likely questions:** When should a monolith be split? What problems do
microservices introduce? What is a modular monolith?

## 2.15 SQL vs NoSQL

SQL databases provide relational tables, schemas, joins and often strong
transactional guarantees. NoSQL includes document, key-value,
wide-column and graph stores.

Choose based on access patterns, consistency, relationships, query
flexibility, scale and operational expertise---not fashion.

**Likely questions:** When choose PostgreSQL over MongoDB? What is
schema flexibility? Can SQL databases scale horizontally?

## 2.16 Indexing

An index is an auxiliary data structure that speeds up queries by
allowing the database to locate rows without scanning the entire table.

Common indexes include B-tree and hash indexes; specialized databases
support full-text, spatial and inverted indexes.

Trade-offs: - Faster reads. - Extra storage. - Slower writes/updates. -
Maintenance overhead. - Poor index choice can hurt performance.

Use query plans (`EXPLAIN` in PostgreSQL) and index columns used in
filters, joins and ordering, considering selectivity and column order.

**Likely questions:** What is a composite index? Why does column order
matter? Why can too many indexes be harmful?

## 2.17 Proxies: forward and reverse

A forward proxy represents clients when accessing external servers. A
reverse proxy sits in front of servers and represents the server side to
clients.

Reverse proxies can provide TLS termination, routing, compression,
caching, access control and load balancing.

**Likely questions:** Reverse proxy vs API Gateway? Where does Nginx
fit? Does a proxy automatically encrypt traffic?

## 2.18 Heartbeats and health checks

A heartbeat is a periodic signal indicating that a node/process is
alive. Health checks may be: - Liveness: Should this process be
restarted? - Readiness: Can it safely receive traffic? - Startup: Has
initialization completed?

A process can be alive but not ready to serve. Avoid overly aggressive
checks that cause healthy instances to be removed during temporary load.

**Likely questions:** Liveness vs readiness? How do you detect a dead
worker? What is a false positive health check?

## 2.19 Idempotency

An operation is idempotent if repeating it has the same intended effect
as performing it once.

HTTP GET, PUT and DELETE are defined as idempotent in their intended
semantics; POST is not inherently idempotent.

For payments or order creation, clients can send an idempotency key. The
server stores the key and result so retries do not create duplicate
effects.

**Likely questions:** Why are retries dangerous? How do you make payment
APIs idempotent? Is exactly-once processing guaranteed?

## 2.20 Bloom filters

A Bloom filter is a space-efficient probabilistic data structure for set
membership.

It can say: - Definitely not present. - Possibly present.

False positives are possible; false negatives are not (assuming correct
operation and no unsupported deletions). Counting Bloom filters support
deletions at additional cost.

**Practical use:** Avoid unnecessary database/cache lookups, deduplicate
large streams and check likely membership.

**Likely questions:** What is a false positive? Can Bloom filters
produce false negatives? Why use one instead of a HashSet?

## 2.21 Distributed transactions

A distributed transaction spans multiple services or databases.

Approaches: - Two-phase commit (2PC): Coordinator prepares participants,
then commits/aborts. Strong coordination but blocking and availability
costs. - Saga: A sequence of local transactions with compensating
actions if a later step fails. - Outbox pattern: Store business change
and event in one local DB transaction, then publish reliably.

**Example:** Order → reserve inventory → charge payment → arrange
shipment. If payment fails, release inventory through a compensating
action.

**Likely questions:** 2PC vs Saga? What is a compensating transaction?
How does the outbox pattern prevent lost events?

## 2.22 Low-Level Design (LLD) and High-Level Design (HLD)

**LLD** focuses on classes, interfaces, object relationships, methods,
design patterns and code-level responsibilities.\
**HLD** focuses on services, databases, queues, APIs, scaling,
deployment and data flow.

For LLD, clarify requirements, identify entities, define interfaces,
apply SOLID principles and discuss extensibility. For HLD, estimate
scale, draw components, identify bottlenecks and discuss failures.

**Likely questions:** Design a parking lot (LLD), elevator, library
system, URL shortener (HLD), chat system or notification service.

------------------------------------------------------------------------

# 3. APIs

An API (Application Programming Interface) defines how software
components communicate. In web development, an HTTP API commonly exposes
resources or operations to clients.

## 3.1 What is an API?

An API is a contract: it defines available operations, inputs, outputs,
errors and rules.

Example: A frontend requests `GET /api/users/42`; the backend returns
the user's representation.

An API may be internal or public, synchronous or asynchronous, REST,
GraphQL, gRPC or another style.

**Practical use:** React frontend calls a FastAPI/Spring backend; one
service requests data from another service.

**Likely questions:** API vs endpoint? API vs SDK? What makes an API
contract good?

## 3.2 REST

REST is an architectural style based on resources, representations,
stateless requests, a uniform interface and cacheable responses where
appropriate.

Example resource routes: - `GET /users/42` - `POST /users` -
`PUT /users/42` - `DELETE /users/42`

REST is not simply "JSON over HTTP." Good REST design uses
resource-oriented URLs and appropriate HTTP semantics.

**Likely questions:** What are REST constraints? What does stateless
mean? Is every HTTP JSON API RESTful?

## 3.3 OAuth 2.0 and JWT

**OAuth 2.0** is an authorization framework that allows a client to
obtain limited access to a resource on behalf of a user or itself. It
defines flows such as Authorization Code with PKCE and Client
Credentials.

**JWT** is a token format containing claims, commonly signed. A JWT is
not automatically encrypted; its payload can usually be decoded by
anyone who possesses it.

Typical JWT parts: header, payload, signature.

Security practices: - Validate signature, issuer, audience and expiry. -
Use short-lived access tokens. - Protect refresh tokens. - Do not store
secrets or sensitive data in readable claims. - Use HTTPS.

**Likely questions:** OAuth vs authentication? JWT vs session? Access vs
refresh token? What is PKCE?

## 3.4 HTTP methods

  Method    Intended purpose                    Idempotent?
  --------- ----------------------------------- ----------------
  GET       Retrieve representation             Yes
  POST      Create/process action               Not inherently
  PUT       Replace resource at known URI       Yes
  PATCH     Partially modify resource           Not guaranteed
  DELETE    Remove resource                     Yes
  HEAD      GET headers without response body   Yes
  OPTIONS   Discover communication options      Yes

Idempotency describes intended server effect, not whether every response
body is identical.

**Likely questions:** PUT vs PATCH? POST vs PUT? Why should GET not
change server state?

## 3.5 HTTP status codes

  Range   Meaning                Examples
  ------- ---------------------- -------------------------------------
  1xx     Informational          100 Continue
  2xx     Success                200 OK, 201 Created, 204 No Content
  3xx     Redirection/cache      301, 302, 304
  4xx     Client/request issue   400, 401, 403, 404, 409, 422, 429
  5xx     Server issue           500, 502, 503, 504

Important distinctions: - 401: Authentication is missing/invalid. - 403:
Request is understood but not permitted. - 404: Resource not found (or
intentionally concealed). - 409: Conflict with current resource state. -
422: Semantically invalid input in APIs that use it. - 429: Rate limit
exceeded. - 502: Gateway received an invalid upstream response. - 503:
Service unavailable. - 504: Gateway timed out waiting for upstream.

**Likely questions:** 401 vs 403? 502 vs 504? When return 201 vs 200?

## 3.6 Request and response

An HTTP request includes method, target URI, headers and optional body.
A response includes status code, headers and optional body.

Example:

``` http
POST /api/users HTTP/1.1
Content-Type: application/json
Authorization: Bearer <token>

{"name":"Asha","email":"asha@example.com"}
```

Response:

``` http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":42,"name":"Asha","email":"asha@example.com"}
```

Validate input at the boundary, enforce authorization, return stable
response shapes and avoid exposing internal stack traces.

**Likely questions:** What is the request body? What is a response
header? How should validation errors be represented?

## 3.7 HTTP headers

Headers carry metadata about the request or response.

Common headers: - `Content-Type`: Format of the message body. -
`Accept`: Response formats the client accepts. - `Authorization`:
Credentials/token. - `Cache-Control`: Caching policy. - `Cookie` /
`Set-Cookie`: Browser cookie exchange. - `Origin`: Request origin,
important for CORS. - `User-Agent`: Client information. - `ETag`:
Representation validator.

**Likely questions:** Content-Type vs Accept? What is ETag? Where should
authentication credentials be sent?

## 3.8 CORS

Cross-Origin Resource Sharing is a browser security mechanism that
controls whether JavaScript from one origin may access a response from
another origin.

An origin is scheme + host + port. The server uses headers such as
`Access-Control-Allow-Origin`.

Some requests trigger a preflight `OPTIONS` request. CORS is enforced by
browsers; it is not an authentication or server-to-server security
mechanism.

Do not combine credentialed requests with wildcard origin `*`.
Explicitly allow trusted origins, methods and headers.

**Likely questions:** Why does CORS happen? What is preflight? Does
Postman enforce browser CORS? Is CORS a replacement for authentication?

## 3.9 JSON

JSON is a lightweight text format for structured data. It supports
objects, arrays, strings, numbers, booleans and null.

Example:

``` json
{
  "id": 42,
  "active": true,
  "roles": ["reader", "editor"],
  "profile": {"city": "Hyderabad"}
}
```

Validate schemas, handle missing/null fields, avoid assuming every
number is an integer and define date/time formats explicitly (commonly
ISO 8601 strings).

**Likely questions:** JSON vs XML? How do you validate request JSON?
What is the difference between absent and null?

## 3.10 Endpoints and resources

An endpoint is a network-accessible API location plus method/behavior. A
resource is the conceptual entity exposed by the API.

Prefer nouns and stable resource paths: - `/orders` -
`/orders/123/items`

Avoid encoding every action as a verb route when resource semantics fit.
Some domain actions naturally use explicit action endpoints, such as
`/orders/123/cancel`.

**Likely questions:** What is a resource? How would you design CRUD
endpoints? How should nested resources be modeled?

## 3.11 Query parameters and path parameters

Path parameter identifies a resource: `GET /users/42`

Query parameter filters, sorts or paginates:
`GET /users?role=admin&page=2`

Use path parameters for resource identity and query parameters for
optional selection/representation controls. Validate and encode values
correctly.

**Likely questions:** Path vs query parameter? When should a filter be
in the path? How do you handle optional filters?

## 3.12 Rate limiting

Rate limiting protects APIs from abuse, accidental overload and unfair
resource consumption.

Return `429 Too Many Requests`; optionally include `Retry-After` and
rate-limit metadata. Apply limits by user, API key, IP, tenant or
endpoint depending on the threat and product model.

**Likely questions:** How do you rate-limit a public API? How do you
avoid bypass by using multiple application instances? What is a burst?

## 3.13 Pagination

Pagination limits response size.

**Offset pagination:** `?limit=20&offset=40`. Simple, but large offsets
can be slow and concurrent inserts can cause duplicates/skips.

**Cursor pagination:** `?limit=20&cursor=...`. Uses a stable ordering
key and is generally better for large/changing datasets.

Always define deterministic sorting, maximum page size and next-page
behavior.

**Likely questions:** Offset vs cursor? Why must sorting be stable? How
do you paginate millions of rows?

## 3.14 API versioning

Versioning manages breaking changes.

Common approaches: - URI: `/v1/users` - Header-based version. -
Media-type versioning.

Prefer backward-compatible additive changes where possible. Define
deprecation windows, migration documentation and usage monitoring.

**Likely questions:** When is a new version needed? How do you avoid
breaking existing clients? URL vs header versioning?

## 3.15 Idempotency

Idempotency is critical when clients retry after timeouts because they
may not know whether the server completed the first request.

For a payment creation endpoint: 1. Client generates a unique
idempotency key. 2. Server stores key, request identity and result. 3.
Repeated request with same key returns the stored result. 4. Reuse of a
key with a different payload is rejected.

Use a durable store and define key expiry and concurrency behavior.

**Likely questions:** How do you prevent duplicate orders? What if two
identical requests arrive simultaneously? Is a UUID alone enough?

## 3.16 GraphQL

GraphQL exposes a typed schema and lets clients request specific fields.
It commonly uses queries for reads, mutations for writes and
subscriptions for real-time updates.

Advantages: flexible data fetching and fewer over/under-fetching issues.
Challenges: query complexity, authorization at field level, caching and
N+1 database calls.

Use query depth/complexity limits and batching/data-loader patterns.

**Likely questions:** GraphQL vs REST? What is N+1? How do you secure
expensive GraphQL queries?

## 3.17 gRPC

gRPC is a high-performance RPC framework commonly using Protocol Buffers
and HTTP/2. It supports unary and streaming communication.

Good for strongly typed service-to-service communication, efficient
payloads and bidirectional streaming. Browser use may require gRPC-Web
or a gateway.

**Likely questions:** gRPC vs REST? What is Protocol Buffers? When is
streaming useful?

## 3.18 Webhooks

A webhook is an HTTP callback: one system sends an event to a registered
URL when something happens.

Reliable webhook design: - Sign payloads (for example, HMAC). - Verify
signature and timestamp. - Include event ID. - Retry transient failures
with backoff. - Make consumers idempotent. - Respond quickly and process
asynchronously. - Provide replay and delivery logs where possible.

**Likely questions:** Webhook vs polling? How do you verify a webhook?
What if the receiver is down?

## 3.19 API keys

An API key identifies an application or caller and is often used for
project-level access or simple service authentication.

Keys are secrets: - Store hashed keys where practical. - Show secret
only once. - Rotate and revoke. - Scope permissions. - Apply quotas. -
Never expose privileged keys in frontend code.

API keys alone are not a substitute for user authentication or
fine-grained authorization.

**Likely questions:** API key vs JWT? How do you rotate keys without
downtime? Why is a frontend API key public?

## 3.20 OpenAPI

OpenAPI is a machine-readable specification for HTTP APIs. It describes
paths, methods, parameters, request/response schemas, authentication and
responses.

It enables documentation, client/server code generation, contract
validation and mock servers.

Keep the specification aligned with actual behavior; add examples and
error schemas.

**Likely questions:** What is OpenAPI/Swagger? How does contract-first
development work? How do you prevent documentation drift?

------------------------------------------------------------------------

# 4. Microservices

Microservices architecture decomposes an application into small services
aligned with business capabilities. Each service can be developed and
deployed independently, but communication, data consistency,
observability and operations become distributed-system problems.

## 4.1 Monolith vs microservices

A monolith is one deployable application; a microservices system
consists of multiple independently deployable services.

Choose microservices when independent ownership, scaling, deployment or
fault isolation provides real value. Do not split simply because the
application has many modules.

**Example:** An e-commerce platform may eventually separate catalog,
order, inventory and payment capabilities.

**Interview questions** - What are the benefits and costs of
microservices? - When should you keep a monolith? - What is a modular
monolith?

## 4.2 Service boundaries and Domain-Driven Design (DDD)

A service boundary should align with a business capability or bounded
context, not merely a technical layer.

DDD concepts: - Domain: Business problem space. - Bounded context:
Boundary where a domain model and language have consistent meaning. -
Entity: Object with identity. - Value object: Object defined by its
attributes. - Aggregate: Consistency boundary for domain changes. -
Domain event: Something meaningful that happened.

**Example:** Order and Payment may use different meanings and lifecycles
for status. Avoid forcing both into one shared model.

**Interview questions:** How do you identify service boundaries? What is
a bounded context? Why can shared databases create coupling?

## 4.3 API Gateway

The gateway is a front door for client traffic. It may authenticate,
route, rate-limit, transform and log requests.

It simplifies client access but can become a bottleneck or single
failure point. Use redundancy and keep domain-specific business logic in
services.

**Interview questions:** Gateway vs service discovery? Gateway vs
reverse proxy? How do you secure gateway-to-service traffic?

## 4.4 Service discovery

Service discovery lets services find healthy instances without
hardcoding IP addresses.

-   Client-side discovery: Client queries registry and selects an
    instance.
-   Server-side discovery: Load balancer/gateway queries registry and
    routes.

Discovery may use DNS, a platform control plane or a registry. Handle
stale registrations, health status and instance churn.

**Interview questions:** Why is service discovery needed? Client-side vs
server-side? How do containers find each other?

## 4.5 Synchronous vs asynchronous communication

**Synchronous:** Caller waits for response, commonly HTTP or gRPC. Easy
to reason about but couples availability and latency.

**Asynchronous:** Sender publishes a message/event and continues.
Improves decoupling and burst handling but introduces eventual
consistency, retries and duplicate delivery.

Use sync for immediate queries/commands when the caller needs an answer;
async for background work, event propagation and workflows.

**Interview questions:** When use a queue instead of REST? What are the
failure modes of synchronous chains? How do you track async workflows?

## 4.6 Event-driven architecture

Services publish events when facts occur; interested consumers react
independently.

Example: `OrderPlaced` may trigger inventory reservation, notification
and analytics.

Events should be immutable facts, versioned and include
identifiers/correlation IDs. Consumers must tolerate duplicates and
out-of-order delivery where applicable.

**Interview questions:** Event vs command? How do you evolve event
schemas? How do you debug an event-driven workflow?

## 4.7 Kafka and RabbitMQ

**Kafka:** Distributed event streaming platform with partitioned topics,
retained logs, consumer groups and offsets. Strong for high-throughput
streams and replay.

**RabbitMQ:** Message broker supporting exchanges, queues, routing keys,
acknowledgments and flexible routing patterns. Strong for task queues
and message delivery workflows.

They overlap but have different models and operational trade-offs.
Choose based on replay, throughput, routing, ordering and delivery
needs.

**Interview questions:** Kafka vs RabbitMQ? What is a Kafka partition?
What is a consumer group? What is a RabbitMQ exchange?

## 4.8 Database per service

Each service owns its data and exposes it through APIs/events rather
than allowing other services to directly modify its tables.

Benefits: loose coupling and independent schema evolution. Costs:
cross-service joins, duplicated read models and distributed consistency.

Use CQRS/read models or data pipelines for cross-domain queries instead
of sharing tables indiscriminately.

**Interview questions:** Why database per service? How do services join
data? Can services share the same database server but own separate
schemas?

## 4.9 Retries and timeouts

Every remote call should have a bounded timeout. Retries are useful for
transient failures but can amplify overload.

Best practices: - Set connection and request deadlines. - Retry only
safe/idempotent operations or use idempotency keys. - Use exponential
backoff with jitter. - Limit attempts and total retry budget. - Avoid
retrying permanent errors. - Prevent retry storms.

**Interview questions:** Why are retries dangerous? What is exponential
backoff? Why add jitter? What is a retry budget?

## 4.10 Circuit breaker

A circuit breaker prevents repeated calls to a failing dependency.

States: - Closed: Requests flow; failures are counted. - Open: Calls
fail fast for a period. - Half-open: A limited number of trial calls
test recovery.

It protects resources and reduces cascading failures. It does not fix
the dependency; it controls the impact.

**Interview questions:** Circuit breaker vs retry? Explain the three
states. How do you choose thresholds and reset time?

## 4.11 Load balancing

Distributes traffic across service instances. Common strategies include
round robin, least connections and weighted routing. Health checks and
connection draining are important.

At the service level, consider whether the load balancer is L4 or L7,
whether requests are sticky, and how discovery updates targets.

**Interview questions:** What if one instance becomes unhealthy? What is
session affinity? How does load balancing support horizontal scaling?

## 4.12 Docker

Docker packages an application and its dependencies into an image, which
can run as a container.

Key terms: - Image: Immutable template/layers. - Container: Running
instance of an image. - Dockerfile: Build instructions. - Registry:
Stores images. - Volume: Persistent data. - Network: Container
communication.

Containers share the host kernel; they are not full virtual machines.

**Practical example**

``` dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "main.py"]
```

**Likely questions:** Image vs container? Container vs VM? Why use
multi-stage builds? How do volumes work?

## 4.13 Kubernetes

Kubernetes orchestrates containers across a cluster.

Core objects: - Pod: Smallest deployable unit. - Deployment: Manages
replicated Pods and rolling updates. - Service: Stable network
endpoint. - ConfigMap: Non-secret configuration. - Secret: Sensitive
configuration (protect with proper encryption/RBAC). - Ingress/Gateway:
External HTTP routing, depending on installed controller. - Namespace:
Logical isolation. - HPA: Horizontal Pod Autoscaler.

**Likely questions:** Pod vs container? Deployment vs Service? Readiness
vs liveness probe? What happens during a rolling update?

## 4.14 Service mesh

A service mesh provides infrastructure for service-to-service
communication, often using data-plane proxies and a control plane.

Capabilities may include mutual TLS, traffic policy, retries, telemetry
and canary routing. It adds operational complexity and latency, so use
it when the capabilities justify the cost.

**Likely questions:** What problem does a service mesh solve? Sidecar vs
ambient architecture? Service mesh vs API Gateway?

## 4.15 Distributed tracing

Distributed tracing follows a request across multiple services using
trace and span identifiers.

-   Trace: End-to-end request journey.
-   Span: One operation within the trace.
-   Context propagation: Pass trace context across service boundaries.

Use traces with logs and metrics. Avoid putting sensitive data in span
attributes.

**Likely questions:** Logs vs metrics vs traces? What is a span? How do
you trace an async message?

## 4.16 Event sourcing

Event sourcing stores state changes as an append-only sequence of
events; current state is derived by replaying them.

Benefits: audit history and reconstruction. Costs: event schema
evolution, replay time, projections and operational complexity.

Snapshots can reduce replay cost. Event sourcing is not the same as
merely publishing events from a conventional database.

**Likely questions:** Event sourcing vs CRUD? What is a snapshot? How do
you change an event schema?

## 4.17 Microservices security

Secure service identity, user identity and service-to-service
communication.

Important controls: - TLS/mTLS. - OAuth/OIDC or signed service
credentials where appropriate. - Least-privilege authorization. - Secret
management and rotation. - Network segmentation. - Input validation. -
Audit logs. - Dependency and image scanning.

Never assume internal network traffic is automatically trusted.

**Likely questions:** How do services authenticate each other? What is
mTLS? How do you rotate secrets safely?

## 4.18 Configuration and secrets

Separate deploy-time configuration from application code. Use
environment variables or configuration services for non-secret settings;
use a secrets manager for passwords, tokens and keys.

Support validation, versioning, rotation and safe reload/restart
behavior. Never commit production secrets to source control or bake them
into container images.

**Likely questions:** ConfigMap vs Secret? How do you rotate database
credentials? Why are environment variables not automatically a secure
secret vault?

## 4.19 Distributed transactions and Saga

A Saga coordinates a business process through local transactions. Each
step may have a compensating action.

Example: 1. Create order. 2. Reserve inventory. 3. Charge payment. 4.
Confirm order. If payment fails, release inventory and mark the order
failed.

Sagas can be orchestrated by a coordinator or choreographed through
events. Compensation is a new business action, not a true rollback of
history.

**Likely questions:** Saga vs 2PC? Orchestration vs choreography? What
if compensation fails?

## 4.20 Reliability patterns and production operations

Combine: - Timeouts. - Bounded retries. - Circuit breakers. - Bulkheads
(isolate resource pools). - Rate limits. - Backpressure. - Health
checks. - Graceful shutdown. - Dead-letter queues. - Idempotent
consumers. - Observability and alerting.

**Practical use:** A service should not exhaust all worker threads
waiting on a slow dependency; isolate calls and shed load safely.

**Likely questions:** What is a cascading failure? What is bulkheading?
How do you handle poison messages? What is graceful degradation?

------------------------------------------------------------------------

# 5. Computer Networks

Computer networking explains how devices communicate. For software
engineers, it is essential for debugging APIs, deployments, containers,
cloud systems and production incidents.

## 5.1 OSI model

The OSI model has seven conceptual layers:

  -----------------------------------------------------------------------
  Layer             Name              Responsibility    Example
  ----------------- ----------------- ----------------- -----------------
  7                 Application       Network services  HTTP, DNS
                                      used by           
                                      applications      

  6                 Presentation      Data              TLS-related
                                      representation,   presentation
                                      encoding,         functions
                                      encryption        
                                      concepts          

  5                 Session           Session/dialog    Session control
                                      management        

  4                 Transport         End-to-end        TCP, UDP
                                      transport         

  3                 Network           Logical           IP
                                      addressing and    
                                      routing           

  2                 Data Link         Local frame       Ethernet, Wi-Fi
                                      delivery          MAC

  1                 Physical          Signals and media Copper, fiber,
                                                        radio
  -----------------------------------------------------------------------

The model is a teaching/reference model; real protocols do not always
map neatly to one layer.

**Practical example:** A browser request is created at the application
level, transported using TCP or QUIC/UDP depending on protocol, routed
by IP and transmitted over a link.

**Likely questions:** Which layer does a router primarily operate at?
Where does TCP operate? What is encapsulation?

## 5.2 TCP/IP model

A common four-layer model:

  TCP/IP layer          Approximate OSI mapping
  --------------------- -------------------------
  Application           OSI 5--7
  Transport             OSI 4
  Internet              OSI 3
  Network access/link   OSI 1--2

TCP/IP is the practical protocol architecture of the Internet. The
mapping is approximate, not a perfect one-to-one correspondence.

**Likely questions:** OSI vs TCP/IP? Where do HTTP, TCP and IP fit?

## 5.3 IP addressing

An IP address identifies an interface on an IP network.

-   IPv4: 32-bit, e.g. `192.168.1.10`.
-   IPv6: 128-bit, e.g. `2001:db8::10`.
-   Public address: Routable on the public Internet.
-   Private IPv4 ranges: `10.0.0.0/8`, `172.16.0.0/12`,
    `192.168.0.0/16`.
-   Static/dynamic: Describes how an address is assigned.

An IP identifies a network interface logically; it is not necessarily a
permanent identity for a physical device.

**Likely questions:** IPv4 vs IPv6? Public vs private IP? Can one device
have multiple IP addresses?

## 5.4 Subnetting and CIDR

CIDR expresses a network prefix, such as `192.168.1.0/24`. The `/24`
means 24 bits are network prefix bits.

For a conventional IPv4 `/24` subnet: - Total addresses: 2\^(32−24) =
256. - Common usable host addresses: 254 (network and broadcast
addresses excluded).

For `/26`, there are 64 total addresses per subnet, commonly 62 usable
host addresses.

Special-purpose subnets, point-to-point links and IPv6 have different
rules; do not blindly apply the 254-host rule.

**Practical use:** Divide a cloud VPC into public, private application
and database subnets.

**Likely questions:** What does `/24` mean? How many addresses in `/26`?
Why subnet a network?

## 5.5 MAC address and ARP

A MAC address is a link-layer address used for local network delivery.
ARP resolves an IPv4 address to a MAC address on the local link.

Typical ARP flow: 1. Host checks its ARP cache. 2. If missing, it
broadcasts an ARP request on the local network. 3. The owner of the IPv4
address replies with its MAC. 4. The sender can build a local Ethernet
frame.

For a destination outside the local subnet, the host resolves the MAC of
its default gateway, not the remote server.

IPv6 uses Neighbor Discovery rather than ARP.

**Likely questions:** IP vs MAC? What does ARP do? Does ARP cross
routers?

## 5.6 DNS

DNS translates domain names into records such as A (IPv4), AAAA (IPv6),
CNAME and MX.

A resolver may use caches and query root, top-level-domain and
authoritative name servers. Recursive resolvers do the work on behalf of
clients.

DNS caching improves speed but means changes may take time to become
visible according to TTL and resolver behavior.

**Practical use:** When an application cannot reach `api.example.com`,
check DNS resolution before debugging application code.

**Likely questions:** What happens when you type a domain? Recursive vs
authoritative DNS? What is TTL? A vs CNAME?

## 5.7 DHCP

DHCP automatically provides IP configuration such as address, subnet
mask/prefix, gateway and DNS resolver.

IPv4 DHCP commonly uses DORA: 1. Discover. 2. Offer. 3. Request. 4.
Acknowledge.

Leases expire and may be renewed. If DHCP is unavailable, a host may
fail to obtain expected configuration.

**Likely questions:** Explain DORA. What is a DHCP lease? What is
APIPA/link-local addressing?

## 5.8 TCP vs UDP

  -----------------------------------------------------------------------
  TCP                                 UDP
  ----------------------------------- -----------------------------------
  Connection-oriented                 Connectionless

  Reliable, ordered byte stream       Best-effort datagrams

  Retransmission and flow/congestion  No built-in delivery/reordering
  control                             guarantee

  More protocol state                 Lower protocol overhead

  Common for HTTP/1.1, HTTP/2         Used by DNS and real-time
                                      protocols; HTTP/3 uses QUIC over
                                      UDP
  -----------------------------------------------------------------------

UDP itself is not always faster in every application; application
behavior and network conditions matter.

**Practical use:** Reliable file transfer typically needs TCP-like
reliability; real-time media may prefer UDP-based protocols to avoid
waiting for retransmission.

**Likely questions:** TCP vs UDP? Why use UDP for real-time traffic?
Does UDP guarantee delivery?

## 5.9 TCP three-way handshake

TCP connection establishment: 1. Client sends SYN with initial sequence
number. 2. Server replies SYN-ACK. 3. Client sends ACK.

Both sides synchronize connection state and sequence-number spaces.
After establishment, data transfer begins.

**Likely questions:** Explain SYN, SYN-ACK and ACK. What is a sequence
number? What is the TCP four-way close?

## 5.10 Ports and sockets

A port identifies an application endpoint on a host for a transport
protocol. A socket is a communication endpoint; a TCP connection is
commonly identified by source IP, source port, destination IP,
destination port and protocol.

Common ports: - 22 SSH - 53 DNS - 80 HTTP - 443 HTTPS - 25 SMTP - 3306
MySQL - 5432 PostgreSQL - 6379 Redis - 8080 common alternative HTTP port

A port number alone does not uniquely identify a connection.

**Likely questions:** IP vs port? What is a socket? Can two processes
use the same port?

## 5.11 HTTP and HTTPS

HTTP is an application protocol for request/response communication.
HTTPS is HTTP protected by TLS.

HTTPS provides encryption in transit, integrity and authentication of
the server (when certificate validation succeeds). It does not guarantee
that the website itself is trustworthy or that data is safe after it
reaches the server.

Common ports: HTTP 80, HTTPS 443.

**Likely questions:** HTTP vs HTTPS? What does HTTPS protect? Can HTTPS
prevent SQL injection?

## 5.12 TLS/SSL

SSL is obsolete; modern secure connections use TLS.

TLS typically: 1. Negotiates protocol version and cipher parameters. 2.
Authenticates the server using its certificate. 3. Establishes shared
key material. 4. Uses symmetric encryption for application data.

Certificates bind identities to public keys and are validated through a
trust chain and hostname checks.

**Likely questions:** TLS vs SSL? What is a certificate? Asymmetric vs
symmetric encryption? What does a CA do?

## 5.13 NAT and PAT

Network Address Translation modifies IP address information as packets
pass through a router/firewall.

PAT (Port Address Translation), often called NAT overload, lets many
private devices share one public IPv4 address by tracking different
transport ports.

NAT helps conserve IPv4 addresses but is not itself a complete security
control.

**Likely questions:** Why is NAT used? NAT vs PAT? Does NAT replace a
firewall?

## 5.14 Routing

Routing selects a path for packets between networks. Routers consult
routing tables using destination prefixes and choose a next
hop/interface.

-   Static routing: Manually configured.
-   Dynamic routing: Learned/updated through protocols such as OSPF or
    BGP.

Routing chooses the path; forwarding sends the packet to the selected
next hop.

**Likely questions:** Routing vs forwarding? What is a default route?
What is BGP used for?

## 5.15 Switches vs routers

A traditional Layer 2 switch forwards Ethernet frames based on MAC
addresses within a LAN. A router forwards IP packets between networks
using IP routes.

Layer 3 switches can also route. Modern devices may combine switching,
routing, firewalling and wireless functions.

**Likely questions:** Switch vs router? What is a broadcast domain? Can
a switch connect different VLANs?

## 5.16 Firewalls

A firewall enforces traffic rules based on properties such as
source/destination IP, port, protocol, connection state and application
identity.

Types include stateless packet filters, stateful firewalls, proxy
firewalls and next-generation firewalls.

Use least privilege: allow only required traffic. A firewall is not a
replacement for secure application code, authentication or endpoint
protection.

**Likely questions:** Stateful vs stateless firewall? Firewall vs
antivirus? How would you allow an API but block database access from the
Internet?

## 5.17 Proxies and VPNs

A forward proxy represents clients to external servers. A reverse proxy
represents servers to clients. A VPN creates an encrypted tunnel between
a device/network and a VPN endpoint.

A VPN protects traffic across the tunnel but does not make a user
completely anonymous. A proxy may or may not encrypt traffic depending
on the protocol.

**Likely questions:** Forward vs reverse proxy? Proxy vs VPN? What is
split tunneling?

## 5.18 Load balancers

A load balancer distributes traffic across backend servers and may
perform health checks, TLS termination and Layer 4/Layer 7 routing.

Layer 4 uses transport-level information; Layer 7 can route based on
HTTP details such as host or path.

**Likely questions:** L4 vs L7? How do health checks work? What is
connection draining?

## 5.19 Latency

Latency is the delay between sending a request/data and receiving the
corresponding response or result. Network latency is often measured as
round-trip time (RTT).

Sources include propagation distance, routing, congestion, queuing,
packet loss/retransmission and server processing.

Reduce latency by using nearby regions/CDNs, connection reuse, caching,
smaller payloads and efficient queries. Measure before optimizing.

**Likely questions:** Latency vs bandwidth? Why is a nearby server
usually faster? How does packet loss affect latency?

## 5.20 Bandwidth and throughput

Bandwidth is the capacity of a link; throughput is the achieved
data-transfer rate. Goodput is useful application data delivered per
unit time, excluding protocol overhead and retransmissions.

A 100 Mbps link may deliver less than 100 Mbps throughput because of
congestion, overhead, loss or server limits.

**Likely questions:** Bandwidth vs throughput vs goodput? Can throughput
exceed link capacity? What is jitter?

## 5.21 End-to-end: what happens when you open a website?

A useful interview walkthrough:

1.  Browser checks relevant caches and resolves the domain through DNS
    if needed.
2.  Device determines whether destination is local or needs the default
    gateway.
3.  It uses ARP (IPv4) or Neighbor Discovery (IPv6) to reach the
    next-hop MAC.
4.  A connection is established: TCP handshake for TCP-based HTTP, or
    QUIC setup for HTTP/3.
5.  TLS secures HTTPS (QUIC integrates TLS 1.3).
6.  Browser sends HTTP request with headers/cookies.
7.  Load balancer/reverse proxy routes to a healthy backend.
8.  Backend may call caches, databases and other services.
9.  Response returns; browser processes HTML/CSS/JS and requests
    additional assets.

The exact sequence varies because of caching, connection reuse, HTTP
version and browser behavior.

**Likely questions:** Explain everything from URL entry to page
rendering. Where can the request fail? How would you debug each stage?

------------------------------------------------------------------------

# 6. Linux

Linux is an operating system kernel and the ecosystem of distributions
and tools built around it. Engineers use Linux to run applications,
inspect processes, manage permissions, automate tasks and debug
production systems.

> **Practice safely:** Use a local Ubuntu VM, WSL or a disposable
> container. Avoid running destructive commands such as `rm -rf`,
> recursive ownership changes or firewall modifications on a
> work/production machine unless the target and impact are understood.

## 6.1 File system hierarchy

Linux presents files, devices and many system interfaces through one
tree rooted at `/`.

  Directory    Typical purpose
  ------------ -----------------------------------------------
  `/`          Root of the filesystem tree
  `/home`      Home directories for normal users
  `/root`      Root user's home directory
  `/etc`       System-wide configuration
  `/var`       Variable data such as logs and spool files
  `/var/log`   System/application logs
  `/tmp`       Temporary files
  `/usr`       User applications, libraries and shared data
  `/opt`       Optional third-party application software
  `/dev`       Device nodes
  `/proc`      Virtual process/kernel information filesystem
  `/sys`       Kernel/device information
  `/boot`      Bootloader and kernel-related files
  `/run`       Runtime state since boot

The exact contents vary by distribution and filesystem layout.

**Practical use:** Check `/var/log` for logs, `/etc` for service
configuration and `/proc` for process details.

**Likely questions:** `/etc` vs `/var`? What is `/proc`? What is the
root directory?

## 6.2 Navigation: `ls`, `cd`, `pwd`

-   `pwd`: Print current working directory.
-   `ls`: List directory contents.
-   `cd`: Change directory.

Examples:

``` bash
pwd
ls
ls -lah
cd /var/log
cd ..
cd ~
cd -
```

Useful path symbols: - `.` current directory. - `..` parent directory. -
`~` current user's home. - `/` filesystem root.

`ls -l` shows permissions, owner, group, size and modification time;
`-a` includes hidden names; `-h` makes sizes human-readable.

**Likely questions:** Absolute vs relative path? What does `ls -la`
show? What does `cd -` do?

## 6.3 Copy, move and remove: `cp`, `mv`, `rm`

``` bash
cp report.txt report-backup.txt
cp -r source-dir backup-dir
mv old-name.txt new-name.txt
mv report.txt /tmp/
rm report.txt
rm -r old-dir
```

-   `cp` copies.
-   `mv` moves or renames.
-   `rm` removes directory entries; it does not normally move items to a
    recycle bin.

Be very careful with `rm -rf`. Quote paths containing spaces and inspect
variables before using them in destructive scripts.

**Likely questions:** `cp` vs `mv`? How do you copy a directory? Why is
`rm -rf` dangerous?

## 6.4 Create directories and files: `mkdir`, `touch`

``` bash
mkdir logs
mkdir -p app/src app/tests
touch app/src/main.py
```

`mkdir -p` creates parent directories as needed and does not fail if the
directory already exists. `touch` creates an empty file if absent or
updates timestamps if present.

**Practical use:** Create project layouts and placeholder files in
deployment scripts.

**Likely questions:** `mkdir` vs `touch`? What does `mkdir -p` do?

## 6.5 Read files: `cat`, `less`, `head`, `tail`

``` bash
cat config.yaml
less large.log
head -n 20 app.log
tail -n 50 app.log
tail -f app.log
```

-   `cat`: Print/concatenate file contents.
-   `less`: Scroll/search through large files.
-   `head`: First lines.
-   `tail`: Last lines.
-   `tail -f`: Follow new log output.

For logs, `less` is safer than printing huge files to the terminal.

**Likely questions:** How do you watch logs live? `head` vs `tail`? How
do you search inside `less`?

## 6.6 Permissions: `chmod`

Linux permissions apply to owner, group and others. Each has read (`r`),
write (`w`) and execute (`x`) permissions.

For regular files: - Read: view contents. - Write: modify contents. -
Execute: run as a program (subject to interpreter/format and other
controls).

For directories: - Read: list names. - Write: create/remove/rename
entries (usually together with execute). - Execute: traverse/search the
directory.

Octal values: `r=4`, `w=2`, `x=1`. - `755`: owner `rwx`, group `r-x`,
others `r-x`. - `644`: owner `rw-`, group `r--`, others `r--`.

``` bash
chmod 755 deploy.sh
chmod 644 config.txt
chmod u+x deploy.sh
chmod g-w shared.txt
```

**Likely questions:** Explain 755 and 644. Why does a directory need
execute permission? Symbolic vs numeric chmod?

## 6.7 Ownership: `chown`

`chown` changes file owner and optionally group.

``` bash
sudo chown appuser app.log
sudo chown appuser:appgroup app.log
sudo chown -R appuser:appgroup /opt/myapp
```

Recursive ownership changes can affect many files; inspect the target
first. `chgrp` changes group ownership.

**Practical use:** Ensure an application process can read its
configuration and write to its designated log/data directory without
running as root.

**Likely questions:** `chmod` vs `chown`? Why avoid running applications
as root? What does `-R` do?

## 6.8 Users and groups

Linux uses user IDs (UIDs) and group IDs (GIDs) for access control.

Useful commands:

``` bash
whoami
id
who
groups
sudo useradd -m appuser
sudo passwd appuser
sudo groupadd developers
sudo usermod -aG developers appuser
```

`-aG` appends supplementary groups; omitting `-a` can replace the
existing supplementary group list. A new login/session may be needed for
group membership to take effect.

**Likely questions:** Root vs normal user? Why use groups? What does
`sudo` do? What is least privilege?

## 6.9 `grep`

`grep` searches text using patterns/regular expressions.

``` bash
grep "ERROR" app.log
grep -i "timeout" app.log
grep -n "Exception" app.log
grep -r "TODO" ./src
grep -v "healthcheck" access.log
grep -c "ERROR" app.log
```

Options: - `-i`: ignore case. - `-n`: show line numbers. - `-r`:
recursive search. - `-v`: invert match. - `-c`: count matching lines. -
`-E`: extended regular expressions.

**Practical use:** Find exceptions, failed requests or a specific
request ID in logs.

**Likely questions:** `grep` vs `find`? How do you search recursively?
How do you match multiple patterns?

## 6.10 `find`

`find` searches filesystem paths by name, type, size, timestamps,
ownership and other predicates.

``` bash
find . -name "*.log"
find /var/log -type f -mtime -7
find . -type d -name "cache"
find /tmp -type f -size +100M
```

Be cautious with `-delete` or `-exec rm`; first run the search without
deletion to inspect matches.

**Practical use:** Find large files, old logs or configuration files.

**Likely questions:** `find` vs `grep`? How do you find files modified
in the last day? How do you find files larger than 100 MB?

## 6.11 Pipes and redirection

A pipe sends one command's standard output to another command's standard
input.

``` bash
grep -i error app.log | sort | uniq -c
```

Redirection: - `>` overwrite stdout to a file. - `>>` append stdout. -
`<` read stdin from a file. - `2>` redirect stderr. - `2>&1` send stderr
to the same destination as stdout (ordering matters). - `|` connect
stdout to next command.

Examples:

``` bash
echo "hello" > output.txt
echo "another line" >> output.txt
command-that-may-fail 2> errors.txt
command > all.log 2>&1
```

**Likely questions:** stdout vs stderr? `>` vs `>>`? What does `2>&1`
mean? What is a pipeline?

## 6.12 Processes: `ps`, `top`

A process is a running program instance with a PID, address space and
resources.

``` bash
ps
ps aux
ps -ef
top
```

-   `ps`: Snapshot of process information.
-   `top`: Interactive, updating process/resource view.
-   `htop`: Friendlier interactive alternative if installed.

Inspect CPU, memory, state, PID, parent PID and command. A high CPU
process is not necessarily faulty; understand expected workload.

**Likely questions:** What is PID? Process vs thread? How do you find a
process consuming CPU? What is a zombie process?

## 6.13 `kill` and signals

`kill` sends a signal to a process; it does not always mean immediate
termination.

``` bash
kill -TERM 1234
kill -KILL 1234
kill -STOP 1234
kill -CONT 1234
```

Common signals: - `SIGTERM` (15): Graceful termination request; process
can handle it. - `SIGKILL` (9): Forced termination; cannot be caught or
ignored. - `SIGSTOP`: Stop execution. - `SIGCONT`: Continue a stopped
process.

Prefer SIGTERM, inspect whether the process exits, and use SIGKILL only
when necessary.

**Likely questions:** SIGTERM vs SIGKILL? Can a process catch SIGKILL?
How do you terminate by process name?

## 6.14 Package managers

Package managers install, update and remove software while resolving
dependencies.

  Distribution family   Common tool
  --------------------- -------------------------------------
  Debian/Ubuntu         `apt`
  Fedora/RHEL           `dnf` (older systems may use `yum`)
  Arch                  `pacman`

Ubuntu examples:

``` bash
sudo apt update
sudo apt upgrade
sudo apt install nginx
sudo apt remove nginx
```

`apt update` refreshes package indexes; `apt upgrade` installs available
upgrades. Use trusted repositories and understand what a package
changes.

**Likely questions:** `apt update` vs `apt upgrade`? What is a package
dependency? How do you find an installed package?

## 6.15 Environment variables

Environment variables are named values inherited by child processes.

``` bash
echo "$HOME"
echo "$PATH"
printenv
export APP_ENV=production
export PORT=8000
```

`PATH` is a list of directories searched by the shell for executable
commands. A variable assigned without `export` is usually a shell
variable, not automatically passed to child processes.

Use environment variables for runtime configuration, but use a proper
secrets manager or protected secret injection for sensitive production
credentials.

**Likely questions:** What is PATH? Shell variable vs environment
variable? How do you persist variables? Why not commit secrets?

## 6.16 Bash scripting

Bash scripts automate command-line workflows.

``` bash
#!/usr/bin/env bash
set -euo pipefail

APP_DIR="/opt/myapp"

if [[ -d "$APP_DIR" ]]; then
  echo "Application directory exists"
else
  echo "Application directory is missing"
  exit 1
fi
```

Important ideas: - Shebang selects interpreter. - Variables use
`$NAME`. - Quote variables to handle spaces and avoid word splitting. -
`if`, `case`, `for`, `while` control flow. - Functions organize reusable
logic. - Exit codes communicate success/failure. - `set -euo pipefail`
can make scripts safer, but understand its semantics and edge cases.

Run:

``` bash
chmod +x check.sh
./check.sh
```

**Practical use:** Deployment, backups, log rotation, health checks and
environment setup.

**Likely questions:** What is exit code 0? Why quote variables? What is
`$?`? What does `set -euo pipefail` do?

## 6.17 Cron jobs

Cron schedules commands using a five-field expression:

``` text
minute hour day-of-month month day-of-week
```

Examples:

``` cron
*/5 * * * * /opt/scripts/health-check.sh
0 2 * * * /opt/scripts/backup.sh
0 9 * * 1 /opt/scripts/weekly-report.sh
```

Manage:

``` bash
crontab -e
crontab -l
```

Cron jobs run with a limited environment. Use absolute paths, set
required environment variables and redirect logs. Consider time zones
and overlapping runs.

**Likely questions:** Explain cron fields. How do you inspect scheduled
jobs? Why can a command work manually but fail in cron?

## 6.18 SSH

SSH provides encrypted remote shell access and secure file transfer.

``` bash
ssh user@server.example.com
ssh -i ~/.ssh/id_ed25519 user@server
```

Generate a key pair:

``` bash
ssh-keygen -t ed25519
```

The private key stays secret; the public key is placed in the server's
authorized keys. Protect private keys with permissions/passphrases and
verify host keys to reduce man-in-the-middle risk.

Related tools:

``` bash
scp file.txt user@server:/tmp/
sftp user@server
```

**Practical use:** Connect to a cloud VM, inspect logs, restart a
service or deploy code.

**Likely questions:** SSH vs Telnet? Public vs private key? What is
`known_hosts`? How does key authentication work?

## 6.19 `curl`, `ping`, `netstat` and `ss`

**curl** sends requests and inspects HTTP behavior:

``` bash
curl https://example.com
curl -I https://example.com
curl -v https://example.com
curl -X POST http://localhost:8000/items \
  -H "Content-Type: application/json" \
  -d '{"name":"book"}'
```

**ping** tests reachability using ICMP echo where allowed:

``` bash
ping -c 4 example.com
```

A failed ping does not prove a host is down; ICMP may be blocked.

**netstat** is a legacy network diagnostic tool; `ss` is commonly
preferred:

``` bash
ss -tuln
ss -tulnp
```

Options commonly mean TCP, UDP, listening, numeric output and process
information. Process details may require elevated privileges.

Other useful commands:

``` bash
ip addr
ip route
dig example.com
traceroute example.com
```

**Likely questions:** How do you check if port 8000 is listening? Why
might ping fail while HTTPS works? How do you debug DNS?

## 6.20 systemd and services

`systemd` is a system and service manager used by many Linux
distributions. `systemctl` controls units.

``` bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
```

-   `start`: Start now.
-   `enable`: Configure startup at boot.
-   `restart`: Restart now.
-   `status`: Inspect current state and recent information.

View logs:

``` bash
journalctl -u nginx
journalctl -u nginx -f
```

A service unit describes how a process should start, stop, restart and
run under a chosen user.

**Likely questions:** `start` vs `enable`? How do you inspect service
logs? What is a systemd unit? How would you keep a backend service
running after reboot?

## 6.21 Additional Linux commands worth knowing

  Command                                Purpose
  -------------------------------------- -----------------------------------------------
  `df -h`                                Filesystem free/used space
  `du -sh directory`                     Directory size
  `free -h`                              Memory usage
  `uptime`                               Uptime and load averages
  `uname -a`                             Kernel/system information
  `which python` / `command -v python`   Locate executable
  `tar -czf archive.tar.gz dir/`         Create compressed tar archive
  `tar -xzf archive.tar.gz`              Extract archive
  `history`                              Shell command history
  `man ls`                               Manual page
  `ln -s target link`                    Create symbolic link
  `df -i`                                Inode usage
  `lsof -i :8000`                        Processes using a network port (if installed)
  `journalctl -xe`                       Inspect system journal errors

**Common diagnostic distinctions** - `df`: Filesystem capacity. - `du`:
Space used by files/directories. - `free`: Memory and swap. - `top`:
Process-level resource use. - `uptime`: Load averages and uptime.

------------------------------------------------------------------------

# 7. End-to-end practical exercises

These exercises connect the subjects and give you stories to discuss in
interviews.

## Project 1: Solve and document a DSA pattern set

For each pattern: 1. Write the brute-force solution. 2. Derive the
optimized solution. 3. Implement in Java. 4. Add unit tests and edge
cases. 5. Record complexity and the invariant.

Suggested repository layout:

``` text
dsa-java/
  arrays/
  strings/
  hashing/
  two-pointers/
  sliding-window/
  binary-search/
  recursion-backtracking/
  linked-list/
  stacks-queues/
  heaps/
  trees/
  bst/
  tries/
  graphs/
  topological-sort/
  shortest-path/
  union-find/
  dynamic-programming/
  greedy/
  README.md
```

## Project 2: Design a URL shortener

Requirements: - Create a short code for a long URL. - Redirect short
links. - Track clicks. - Prevent collisions. - Support expiration.

Discuss: - API: `POST /links`, `GET /{code}`. - Database schema and
unique index. - Code generation strategy. - Cache hot redirects. -
Read/write scaling. - Abuse prevention and rate limits. - Analytics
queue. - Availability and failure behavior.

## Project 3: Build a production-style REST API

Use a backend framework you know (for example, FastAPI or Spring Boot).

Implement: - CRUD endpoints. - Input validation. - Consistent error
responses. - Authentication and role-based authorization. - Pagination
and filtering. - API documentation with OpenAPI. - Rate limiting. -
Idempotent create/payment-like endpoint. - Automated tests and
structured logs.

## Project 4: Split a domain into microservices

Start with a modular application and identify bounded contexts such as
Order, Inventory and Notification.

Then: - Give each service ownership of its data. - Use synchronous calls
where an immediate response is required. - Publish domain events for
asynchronous work. - Add retries, timeouts and circuit breakers. - Make
consumers idempotent. - Add tracing/correlation IDs. - Document failure
and compensation behavior.

## Project 5: Deploy a backend on Linux

On a disposable Ubuntu VM: 1. Connect using SSH. 2. Install runtime
dependencies. 3. Create a dedicated non-root application user. 4. Deploy
application files. 5. Configure environment variables securely. 6. Set
correct ownership and permissions. 7. Create a systemd service. 8. Put
Nginx or another reverse proxy in front. 9. Open only required firewall
ports. 10. Inspect logs with `journalctl`. 11. Test the API using
`curl`. 12. Document rollback and restart steps.

## Project 6: Diagnose a simulated production incident

Simulate an API that is unavailable or slow. Follow this sequence:

1.  Is the host reachable? Check route and basic connectivity.
2.  Does DNS resolve? Use `dig`.
3.  Is the expected port listening? Use `ss -tulnp`.
4.  Is the service running? Use `systemctl status`.
5.  What do logs show? Use `journalctl` and application logs.
6.  Is CPU/memory/disk exhausted? Use `top`, `free`, `df`, `du`.
7.  Does the API respond locally? Use `curl`.
8.  Is the reverse proxy or firewall misconfigured?
9.  Are dependencies (database/cache/queue) healthy?
10. Mitigate safely, verify recovery and write a short incident report.

------------------------------------------------------------------------

# 8. High-value interview scenarios

Use these as spoken practice prompts. A strong answer explains the
reasoning and trade-offs.

## DSA

1.  Given an array, find two numbers that add to a target. Explain brute
    force and HashMap optimization.
2.  Find the longest substring without repeating characters. Explain the
    sliding-window invariant.
3.  Detect a cycle in a linked list. Explain Floyd's two-pointer method.
4.  Find shortest path in an unweighted graph. Why BFS?
5.  When does greedy fail where DP succeeds? Give a counterexample.

## System Design

1.  Design a URL shortener for high read traffic.
2.  Design a rate limiter shared by many API instances.
3.  Design a notification system that retries failed deliveries.
4.  Design a file-upload service for large files.
5.  Design a multi-tenant SaaS application with isolation and audit
    logs.

## APIs

1.  Design a paginated endpoint for millions of records.
2.  How do you prevent duplicate payment requests?
3.  Explain a CORS failure and how to fix it securely.
4.  Design consistent validation and error responses.
5.  How would you version an API without breaking clients?

## Microservices

1.  An Order service calls Inventory and Payment. What happens if
    Payment times out?
2.  How do you prevent duplicate event processing?
3.  A service is failing and all callers are retrying. How do you stop
    cascading failure?
4.  How do you trace a request across five services?
5.  How do you maintain data consistency without a shared database
    transaction?

## Computer Networks

1.  Explain what happens from entering a URL to receiving a web page.
2.  The domain resolves, but the API connection times out. What do you
    check?
3.  Explain TCP handshake and what packet loss changes.
4.  Explain the difference between DNS, DHCP, ARP and NAT.
5.  An application works locally but not from another machine. How do
    you diagnose it?

## Linux

1.  A service is down after a reboot. How do you investigate?
2.  A process uses 100% CPU. What commands and evidence do you inspect?
3.  A disk is full. How do you identify the cause safely?
4.  Port 8080 is already in use. How do you identify the process?
5.  A script works manually but fails in cron. What environment
    differences might explain it?

------------------------------------------------------------------------

# 9. Final revision checklist

Mark each item only after you can explain it without reading and solve
at least one practical problem.

## DSA

-   [ ] Explain Big-O and auxiliary space.
-   [ ] Recognize arrays, strings and hashing patterns.
-   [ ] Apply two pointers and sliding window.
-   [ ] Implement binary search correctly.
-   [ ] Explain recursion and backtracking.
-   [ ] Reverse and detect cycles in linked lists.
-   [ ] Use stacks, queues and heaps.
-   [ ] Traverse trees and validate BSTs.
-   [ ] Implement trie operations.
-   [ ] Solve graph traversal and topological-order problems.
-   [ ] Explain Dijkstra and DSU.
-   [ ] Define DP states and transitions.
-   [ ] Prove when a greedy strategy is valid.

## System Design

-   [ ] Clarify functional and non-functional requirements.
-   [ ] Explain horizontal and vertical scaling.
-   [ ] Design load balancing and caching.
-   [ ] Explain CDN, sharding and replication.
-   [ ] Explain CAP and consistency models accurately.
-   [ ] Explain consistent hashing and message queues.
-   [ ] Design rate limiting and API gateways.
-   [ ] Compare monoliths and microservices.
-   [ ] Choose SQL/NoSQL and indexes based on access patterns.
-   [ ] Explain proxies, health checks and idempotency.
-   [ ] Explain Bloom filters and distributed transactions.
-   [ ] Distinguish LLD from HLD.

## APIs

-   [ ] Explain API contracts and REST.
-   [ ] Explain OAuth 2.0, JWT and token security.
-   [ ] Choose HTTP methods and status codes correctly.
-   [ ] Explain request/response headers and bodies.
-   [ ] Debug CORS and validate JSON.
-   [ ] Design resources, path/query parameters and pagination.
-   [ ] Explain rate limits, versioning and idempotency.
-   [ ] Compare GraphQL and gRPC.
-   [ ] Design secure webhooks and API-key handling.
-   [ ] Read and maintain OpenAPI specifications.

## Microservices

-   [ ] Choose service boundaries using business capabilities.
-   [ ] Explain gateway and service discovery.
-   [ ] Compare sync and async communication.
-   [ ] Explain events, Kafka and RabbitMQ.
-   [ ] Explain database-per-service.
-   [ ] Configure timeouts, retries and circuit breakers.
-   [ ] Explain load balancing, Docker and Kubernetes.
-   [ ] Explain service mesh and distributed tracing.
-   [ ] Explain event sourcing and secure service communication.
-   [ ] Explain configuration/secrets, Saga and reliability patterns.

## Computer Networks

-   [ ] Explain OSI and TCP/IP.
-   [ ] Explain IP, subnetting and CIDR.
-   [ ] Explain MAC, ARP, DNS and DHCP.
-   [ ] Compare TCP and UDP; explain handshake.
-   [ ] Explain ports, sockets, HTTP and HTTPS.
-   [ ] Explain TLS certificates and handshake.
-   [ ] Explain NAT, routing, switches and routers.
-   [ ] Explain firewalls, proxies, VPNs and load balancers.
-   [ ] Distinguish latency, bandwidth and throughput.
-   [ ] Walk through a browser request end to end.

## Linux

-   [ ] Navigate the filesystem and explain key directories.
-   [ ] Use file/directory commands safely.
-   [ ] Read and follow logs.
-   [ ] Set permissions and ownership correctly.
-   [ ] Manage users and groups.
-   [ ] Search with grep and find.
-   [ ] Use pipes and redirection.
-   [ ] Inspect processes and send signals safely.
-   [ ] Use package managers.
-   [ ] Manage environment variables and Bash scripts.
-   [ ] Schedule cron jobs.
-   [ ] Connect using SSH.
-   [ ] Troubleshoot networking with curl, ping and ss.
-   [ ] Manage systemd services and inspect journal logs.

------------------------------------------------------------------------

## Suggested GitHub repository structure

You can keep this as one master file or split it later:

``` text
software-engineering-interview-handbook/
├── README.md
├── 01-dsa-java.md
├── 02-system-design.md
├── 03-apis.md
├── 04-microservices.md
├── 05-computer-networks.md
├── 06-linux.md
└── practical-projects/
    ├── url-shortener.md
    ├── production-api.md
    ├── microservices-workflow.md
    └── linux-deployment-runbook.md
```

## Final advice

Do not measure preparation only by how many pages you have read. Measure
it by whether you can:

1.  Solve a new DSA problem and explain the optimization.
2.  Design a system and defend the trade-offs.
3.  Build and secure a clear API contract.
4.  Explain failure handling in a distributed workflow.
5.  Trace a request through DNS, TCP/TLS, proxies and services.
6.  Diagnose a Linux production issue using evidence.

That combination is much closer to real engineering ability than
memorizing definitions.

**Keep this handbook as a living document:** add your own mistakes,
diagrams, interview experiences and project notes after every revision
session.
