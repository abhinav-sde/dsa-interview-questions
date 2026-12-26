# DSA Interview Preparation - Complete Revision Notes

Welcome to the DSA Interview Questions repository. This guide is a pattern-first revision map for coding interviews: data structures, algorithm families, complexity, and practice order.

## Table of Contents

### 1. How to Prepare
- 1.1 [Why pattern recognition matters](#11-why-pattern-recognition-matters)
- 1.2 [What should you say before coding?](#12-what-should-you-say-before-coding)
- 1.3 [How do you analyze complexity?](#13-how-do-you-analyze-complexity)

### 2. Core Data Structures
- 2.1 [Arrays and strings](#21-arrays-and-strings)
- 2.2 [Linked lists](#22-linked-lists)
- 2.3 [Stacks and queues](#23-stacks-and-queues)
- 2.4 [Hashing](#24-hashing)
- 2.5 [Trees and heaps](#25-trees-and-heaps)
- 2.6 [Graphs and tries](#26-graphs-and-tries)

### 3. Algorithm Families
- 3.1 [Recursion and backtracking](#31-recursion-and-backtracking)
- 3.2 [Dynamic programming](#32-dynamic-programming)
- 3.3 [Greedy](#33-greedy)
- 3.4 [Sorting, searching, bits, and math](#34-sorting-searching-bits-and-math)

### 4. Study Tracks in This Repo
- 4.1 [Topic index](#41-topic-index)

---

## 1. How to Prepare

### 1.1 Why pattern recognition matters
- Most interview problems are variations of a small set of patterns: two pointers, sliding window, BFS/DFS, binary search, heap, and DP.
- Learn the pattern, then map the new problem onto it.

### 1.2 What should you say before coding?
- Restate the problem, confirm constraints, walk through an example, name the pattern, and state time/space complexity.
- Then code, test edge cases, and discuss tradeoffs.

### 1.3 How do you analyze complexity?
- Count dominant operations as input size grows.
- Separate time from extra space. Mention best, average, and worst case when they differ.

[Back to Top](#table-of-contents)

---

## 2. Core Data Structures

### 2.1 Arrays and strings
- O(1) index access. Watch off-by-one errors and extra copies.
- Patterns: two pointers, sliding window, prefix sum, hashing for complements.

### 2.2 Linked lists
- Cheap insert/delete at a known node. No random access.
- Patterns: dummy head, reverse, fast/slow pointers, merge.

### 2.3 Stacks and queues
- Stack: LIFO, DFS, monotonic next-greater problems.
- Queue: FIFO, BFS, sliding-window maximum with a deque.

### 2.4 Hashing
- Average O(1) lookup for frequency, membership, and prefix-sum complements.
- Know collision handling and when a tree map is needed for order.

### 2.5 Trees and heaps
- Trees: DFS/BFS, BST invariants, LCA, serialize/deserialize.
- Heaps: k-th largest, merge k lists, streaming median.

### 2.6 Graphs and tries
- Graphs: adjacency list, BFS/DFS, topological sort, Dijkstra, union-find.
- Tries: prefix search, autocomplete, word search.

[Back to Top](#table-of-contents)

---

## 3. Algorithm Families

### 3.1 Recursion and backtracking
- Define base case, choice, and undo.
- Used for permutations, combinations, subsets, N-Queens, and constraint search.

### 3.2 Dynamic programming
- Overlapping subproblems plus optimal substructure.
- Identify state, transition, base case, and iteration order. Memoize or tabulate.

### 3.3 Greedy
- Make the locally best choice when it leads to a global optimum.
- Prove or argue the greedy-choice property. Interval scheduling is the standard example.

### 3.4 Sorting, searching, bits, and math
- Know comparison sorts vs counting/radix, and binary search on answer spaces.
- Bits: XOR tricks, masks, subsets. Math: gcd, primes, modular arithmetic.

[Back to Top](#table-of-contents)

---

## 4. Study Tracks in This Repo

### 4.1 Topic index
- [01 Arrays & Strings](./01_Arrays_Strings/README.md)
- [02 Linked Lists](./02_Linked_Lists/README.md)
- [03 Stack](./03_Stack/README.md)
- [04 Queue](./04_Queue/README.md)
- [05 Recursion & Backtracking](./05_Recursion_Backtracking/README.md)
- [06 Tree](./06_Tree/README.md)
- [07 Graph](./07_Graph/README.md)
- [08 Heap & Priority Queue](./08_Heap_PriorityQueue/README.md)
- [09 Hashing](./09_Hashing/README.md)
- [10 Trie](./10_Trie/README.md)
- [11 Dynamic Programming](./11_Dynamic_Programming/README.md)
- [12 Greedy](./12_Greedy/README.md)
- [13 Sorting & Searching](./13_Sorting_Searching/README.md)
- [14 Bit Manipulation](./14_Bit_Manipulation/README.md)
- [15 Math & Number Theory](./15_Math_Number_Theory/README.md)
- [Complexity Cheatsheet](./_Resources/Complexity_Cheatsheet.md)
- [Pattern Recognition](./_Resources/Pattern_Recognition.md)
- [Interview Tips](./_Resources/Interview_Tips.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
