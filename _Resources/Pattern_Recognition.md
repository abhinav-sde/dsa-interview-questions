# 🎯 Pattern Recognition Guide

How to identify which data structure or algorithm pattern to use.

---

## Problem Keywords → Pattern Mapping

### Array & String Keywords

| Keywords | Pattern | Example |
|----------|---------|---------|
| "Pair sum", "Two numbers" | Two Pointers | Two Sum II |
| "Subarray", "Contiguous" | Sliding Window / Kadane's | Max Subarray Sum |
| "Palindrome" | Two Pointers / Expand Center | Valid Palindrome |
| "Anagram" | Hash Map / Sorting | Group Anagrams |
| "Range sum", "Prefix" | Prefix Sum | Subarray Sum = K |
| "Subsequence" | DP | Longest Increasing Subsequence |

### Stack Keywords

| Keywords | Pattern |
|----------|---------|
| "Valid parentheses", "Balanced" | Stack |
| "Next greater/smaller" | Monotonic Stack |
| "Expression evaluation" | Stack |
| "Recent calls", "Undo" | Stack |

### Queue Keywords

| Keywords | Pattern |
|----------|---------|
| "Level order", "Shortest path" (unweighted) | BFS / Queue |
| "Sliding window maximum" | Deque |
| "Recent requests", "Rate limiter" | Queue |

### Tree Keywords

| Keywords | Pattern |
|----------|---------|
| "Binary tree traversal" | DFS (recursive/iterative) or BFS |
| "Path from root to leaf" | DFS |
| "Level order" | BFS |
| "Lowest common ancestor" | DFS + Recursion |
| "Serialize/deserialize" | DFS or BFS |
| "Balanced tree" | Check heights recursively |

### Graph Keywords

| Keywords | Pattern |
|----------|---------|
| "Connected components", "Islands" | DFS or BFS |
| "Shortest path" (unweighted) | BFS |
| "Shortest path" (weighted, non-negative) | Dijkstra |
| "Shortest path" (negative weights) | Bellman-Ford |
| "Cycle detection" | DFS (colors) or Union Find |
| "Course schedule", "Dependency" | Topological Sort |
| "Minimum spanning tree" | Kruskal or Prim |

### DP Keywords

| Keywords | Pattern |
|----------|---------|
| "Count ways" | DP (combinations) |
| "Maximum/Minimum" | DP (optimization) |
| "Longest/Shortest" | DP (sequence) |
| "Subset", "Partition" | Knapsack DP |
| "Edit distance", "Two strings" | 2D DP (LCS pattern) |
| "Buy/Sell stock" | State Machine DP |

---

## Problem Type → Data Structure

### When to use Each Data Structure

**Array/String**:
- Random access needed
- Iteration in order
- Simple data storage

**Hash Map/Set**:
- Need O(1) lookup
- Frequency counting
- Detect duplicates
- Caching

**Stack**:
- LIFO behavior
- Matching/balancing
- Backtracking
- DFS iterative

**Queue**:
- FIFO behavior
- Level order processing
- BFS
- Scheduling

**Deque**:
- Need both ends
- Sliding window maximum
- Palindrome check

**Heap/Priority Queue**:
- K-th largest/smallest
- Continuous median
- Merge K sorted
- Scheduling with priority

**Tree**:
- Hierarchical data
- Sorted data (BST)
- Fast search + insert

**Graph**:
- Relationships/connections
- Networks
- Dependencies
- Shortest paths

**Trie**:
- Prefix matching
- Autocomplete
- Dictionary operations

**Union Find**:
- Dynamic connectivity
- Cycle detection
- Connected components

---

## Constraint Analysis → Complexity

### Choose Algorithm Based on Constraints

| n (input size) | Acceptable Complexity | Suitable Algorithms |
|----------------|----------------------|---------------------|
| n ≤ 10 | O(n!), O(2ⁿ) | Brute force, Backtracking |
| n ≤ 20 | O(2ⁿ) | Backtracking, DP with bitmasks |
| n ≤ 500 | O(n³) | Floyd-Warshall, 3 nested loops |
| n ≤ 5,000 | O(n²) | DP, nested loops |
| n ≤ 100,000 | O(n log n) | Sorting, Heap, Divide & Conquer |
| n ≤ 1,000,000 | O(n) | Hash Map, Two Pointers, Sliding Window |
| n > 1,000,000 | O(1), O(log n) | Math formula, Binary Search |

---

## Decision Trees

### Array/String Problem Decision Tree

```
START: Array/String Problem
│
├─ Need to find pair/triplet?
│  └─ YES → Sort + Two Pointers
│
├─ Substring/Subarray with condition?
│  ├─ Fixed size → Sliding Window (Fixed)
│  └─ Variable size → Sliding Window (Variable)
│
├─ Range sum queries?
│  └─ YES → Prefix Sum
│
├─ Maximum/Minimum subarray?
│  └─ YES → Kadane's Algorithm or DP
│
├─ Palindrome?
│  └─ YES → Two Pointers or Expand from Center
│
├─ Anagram/Character frequency?
│  └─ YES → Hash Map
│
└─ Need to modify in-place?
   └─ YES → Two Pointers (same direction)
```

### Graph Problem Decision Tree

```
START: Graph Problem
│
├─ Need all nodes at same distance?
│  └─ YES → BFS
│
├─ Need shortest path?
│  ├─ Unweighted → BFS
│  ├─ Weighted (non-negative) → Dijkstra
│  ├─ Weighted (negative) → Bellman-Ford
│  └─ All pairs → Floyd-Warshall
│
├─ Detect cycle?
│  ├─ Undirected → DFS or Union Find
│  └─ Directed → DFS with colors
│
├─ Topological order needed?
│  └─ YES → Kahn's Algorithm or DFS
│
├─ Connected components?
│  └─ YES → DFS or Union Find
│
└─ Minimum spanning tree?
   ├─ Edges sorted → Kruskal
   └─ Dense graph → Prim
```

### DP Problem Decision Tree

```
START: DP Problem?
│
├─ Keywords: "count ways", "maximum", "minimum", "longest"?
│  └─ YES → Likely DP
│
├─ Can be broken into similar subproblems?
│  └─ YES → Define DP state
│
├─ Type of DP:
│  ├─ One sequence → 1D DP
│  ├─ Two sequences → 2D DP (LCS pattern)
│  ├─ Choices → Knapsack pattern
│  ├─ States/conditions → State Machine
│  └─ Intervals → Interval DP
│
└─ Optimization:
   ├─ Space: Can current depend only on previous few?
   │  └─ YES → Optimize to O(1) or O(k) space
   └─ Time: Can precompute or use data structure?
      └─ Consider memoization vs tabulation
```

---

## Common Problem Patterns

### Pattern 1: Frequency Counting
**Recognition**: "Count", "Frequency", "Anagram", "Duplicate"
**Solution**: Hash Map
**Example**: Most frequent element, Group anagrams

### Pattern 2: Range Query
**Recognition**: "Sum of range", "Query range"
**Solution**: Prefix Sum or Segment Tree
**Example**: Range sum query, Subarray sum = K

### Pattern 3: Interval Overlap
**Recognition**: "Merge intervals", "Meeting rooms"
**Solution**: Sort + Greedy or Sweep Line
**Example**: Merge intervals, Insert interval

### Pattern 4: Top K Elements
**Recognition**: "K largest/smallest", "K most frequent"
**Solution**: Min/Max Heap
**Example**: Kth largest element, Top K frequent

### Pattern 5: Cycle Detection
**Recognition**: "Cycle", "Loop", "Circular dependency"
**Solution**: Fast & Slow Pointers or DFS
**Example**: Linked list cycle, Course schedule

### Pattern 6: In-Place Swap
**Recognition**: "In-place", "Constant space", "Rearrange"
**Solution**: Two Pointers or Cyclic Sort
**Example**: Move zeros, Sort colors

### Pattern 7: Binary Search Variations
**Recognition**: "Search in rotated", "Find peak", "Minimized maximum"
**Solution**: Modified Binary Search
**Example**: Search in rotated array, Find minimum in rotated array

---

## Quick Reference Flowchart

```
INPUT → Is it optimization (max/min)? → YES → Try DP/Greedy
│
NO
│
↓
Need to explore all possibilities? → YES → Backtracking/DFS
│
NO
│
↓
Involves sequences/strings? → YES → Try Two Pointers/Sliding Window
│
NO
│
↓
Involves tree/graph? → YES → BFS/DFS
│
NO
│
↓
Need ordering? → YES → Heap/Sorting
│
NO
│
↓
Need fast lookup? → YES → Hash Map/Set
```

---

## Tips for Pattern Recognition

1. **Read problem 2-3 times** - Don't jump to solution
2. **Identify keywords** - Use the tables above
3. **Check constraints** - Helps narrow down complexity
4. **Think about output** - What needs to be returned?
5. **Consider examples** - Walk through small cases
6. **Similar problems** - Have you solved something similar?
7. **Brute force first** - What's the naive approach? Can we optimize?

---

[← Back to Main README](../README.md)
