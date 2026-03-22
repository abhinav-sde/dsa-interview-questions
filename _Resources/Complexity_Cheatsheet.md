# ⏱️ Complexity Cheatsheet

Quick reference for time and space complexity of common operations.

---

## Arrays

| Operation | Time | Space |
|-----------|------|-------|
| Access | O(1) | - |
| Search (unsorted) | O(n) | - |
| Search (sorted - binary) | O(log n) | - |
| Insert at end | O(1)* | - |
| Insert at beginning | O(n) | - |
| Insert at middle | O(n) | - |
| Delete at end | O(1) | - |
| Delete at beginning | O(n) | - |
| Delete at middle | O(n) | - |

*Amortized for dynamic arrays

---

## Linked Lists

| Operation | Singly | Doubly |
|-----------|--------|--------|
| Access by index | O(n) | O(n) |
| Search | O(n) | O(n) |
| Insert at head | O(1) | O(1) |
| Insert at tail | O(n)* | O(1)** |
| Insert at middle | O(n) | O(n) |
| Delete at head | O(1) | O(1) |
| Delete at tail | O(n) | O(1)** |
| Delete at middle | O(n) | O(n) |

*O(1) with tail pointer | **With tail pointer

---

## Stack & Queue

| Operation | Stack | Queue |
|-----------|-------|-------|
| Push/Enqueue | O(1) | O(1) |
| Pop/Dequeue | O(1) | O(1) |
| Peek/Front | O(1) | O(1) |
| Search | O(n) | O(n) |
| Space | O(n) | O(n) |

---

## Hash Table

| Operation | Average | Worst Case |
|-----------|---------|------------|
| Search | O(1) | O(n) |
| Insert | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Space | O(n) | O(n) |

---

## Binary Search Tree

| Operation | Average | Worst Case |
|-----------|---------|------------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Traverse | O(n) | O(n) |
| Space | O(n) | O(n) |

**Note**: Worst case when tree is skewed (like a linked list)

---

## Balanced Trees (AVL, Red-Black)

| Operation | Time |
|-----------|------|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Space | O(n) |

---

## Heap / Priority Queue

| Operation | Time |
|-----------|------|
| Find Min/Max | O(1) |
| Insert | O(log n) |
| Delete Min/Max | O(log n) |
| Build Heap | O(n) |
| Heapify | O(log n) |
| Space | O(n) |

---

## Trie

| Operation | Time | Space |
|-----------|------|-------|
| Insert | O(m) | O(m × n × ALPHABET_SIZE) |
| Search | O(m) | - |
| Delete | O(m) | - |
| Prefix search | O(m) | - |

*m = length of word, n = number of words

---

## Graph Algorithms

### Traversal
| Algorithm | Time | Space |
|-----------|------|-------|
| DFS | O(V + E) | O(V) |
| BFS | O(V + E) | O(V) |

### Shortest Path
| Algorithm | Time | Space | Notes |
|-----------|------|-------|-------|
| Dijkstra | O((V + E) log V) | O(V) | Non-negative weights |
| Bellman-Ford | O(VE) | O(V) | Handles negative weights |
| Floyd-Warshall | O(V³) | O(V²) | All pairs |

### Minimum Spanning Tree
| Algorithm | Time | Space |
|-----------|------|-------|
| Kruskal | O(E log E) | O(V) |
| Prim | O(E log V) | O(V) |

### Other
| Algorithm | Time | Space |
|-----------|------|-------|
| Topological Sort | O(V + E) | O(V) |
| Union Find | O(α(n)) ≈ O(1) | O(n) |

---

## Sorting Algorithms

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting Sort | O(n + k) | O(n + k) | O(n + k) | O(k) | Yes |
| Radix Sort | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | Yes |
| Bucket Sort | O(n + k) | O(n + k) | O(n²) | O(n) | Yes |

*k = range of values, d = number of digits

---

## Searching Algorithms

| Algorithm | Time | Space | Requirements |
|-----------|------|-------|--------------|
| Linear Search | O(n) | O(1) | None |
| Binary Search | O(log n) | O(1) | Sorted array |
| Jump Search | O(√n) | O(1) | Sorted array |
| Interpolation | O(log log n) | O(1) | Uniformly distributed |

---

## String Algorithms

| Algorithm | Time | Space | Use Case |
|-----------|------|-------|----------|
| Brute Force | O(nm) | O(1) | Pattern matching |
| KMP | O(n + m) | O(m) | Pattern matching |
| Rabin-Karp | O(n + m) | O(1) | Multiple patterns |
| Boyer-Moore | O(n/m) best | O(m) | Pattern matching |
| Trie Search | O(m) | O(ALPHABET × n) | Prefix search |

*n = text length, m = pattern length

---

## Common Patterns Complexity

### Two Pointers
- **Time**: O(n)
- **Space**: O(1)

### Sliding Window
- **Time**: O(n)
- **Space**: O(1) or O(k)

### Fast & Slow Pointers
- **Time**: O(n)
- **Space**: O(1)

### Prefix Sum
- **Time**: O(n) build, O(1) query
- **Space**: O(n)

### Monotonic Stack/Queue
- **Time**: O(n)
- **Space**: O(n)

### Backtracking
- **Time**: Exponential (often O(2ⁿ) or O(n!))
- **Space**: O(n) for recursion depth

### Dynamic Programming
- **Time**: Varies (often O(n²) or O(n × m))
- **Space**: Can often optimize from O(n²) to O(n)

---

## Big O Notation Hierarchy

```
O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!)
```

**Practical Limits** (assuming 1 billion ops/sec):

| Complexity | Max n |
|------------|-------|
| O(1), O(log n) | Any |
| O(n) | ≈ 10⁸ to 10⁹ |
| O(n log n) | ≈ 10⁷ to 10⁸ |
| O(n²) | ≈ 10⁴ |
| O(n³) | ≈ 500 |
| O(2ⁿ) | ≈ 20-25 |
| O(n!) | ≈ 10-11 |

---

## Space Complexity Tips

1. **O(1)**: Constant extra variables
2. **O(log n)**: Recursion depth (binary search, balanced tree)
3. **O(n)**: Linear data structures (array, hash table)
4. **O(n²)**: 2D matrices
5. **O(2ⁿ)**: Recursive branching (subsets, permutations)

---

## Amortized Analysis

Some operations have different **worst-case** vs **amortized** complexity:

| Operation | Worst Case | Amortized |
|-----------|------------|-----------|
| Dynamic array append | O(n) | O(1) |
| Union-Find operations | O(log n) | O(α(n)) ≈ O(1) |
| Splay tree operations | O(n) | O(log n) |

---

[← Back to Main README](../README.md)
