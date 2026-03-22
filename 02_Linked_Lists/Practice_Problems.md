# 🔗 Linked Lists - Practice Problems

Problems organized by pattern and difficulty level.

---

## Pattern 1: Core Manipulation

### Traversal & Cleanup
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 1 | Remove Linked List Elements | Easy | [203](https://leetcode.com/problems/remove-linked-list-elements/) | Use dummy node |
| 2 | Delete Node in a Linked List | Medium | [237](https://leetcode.com/problems/delete-node-in-a-linked-list/) | Copy next value |

### Insertion & Deletion
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 3 | Design Linked List | Medium | [707](https://leetcode.com/problems/design-linked-list/) | Full implementation |
| 4 | Delete N Nodes After M Nodes | Easy | [1474](https://leetcode.com/problems/delete-n-nodes-after-m-nodes-of-a-linked-list/) | Count and skip |
| 5 | Merge In Between Linked Lists | Medium | [1669](https://leetcode.com/problems/merge-in-between-linked-lists/) | Link manipulation |

### Reordering
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 6 | Swap Nodes in Pairs | Medium | [24](https://leetcode.com/problems/swap-nodes-in-pairs/) | Classic swap pattern |
| 7 | Rotate List | Medium | [61](https://leetcode.com/problems/rotate-list/) | Find kth from end |
| 8 | Reorder List | Medium | [143](https://leetcode.com/problems/reorder-list/) | Find middle + reverse + merge |

---

## Pattern 2: Reversal Patterns

### Whole List Reversal
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 9 | Reverse Linked List | Easy | [206](https://leetcode.com/problems/reverse-linked-list/) | Master this! |

### Sublist Reversal
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 10 | Reverse Linked List II | Medium | [92](https://leetcode.com/problems/reverse-linked-list-ii/) | Reverse between m and n |
| 11 | Reverse Nodes in k-Group | Hard | [25](https://leetcode.com/problems/reverse-nodes-in-k-group/) | Reverse in groups |
| 12 | Reverse Nodes in Even Length Groups | Medium | [2074](https://leetcode.com/problems/reverse-nodes-in-even-length-groups/) | Conditional reversal |

### Position Swaps
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 13 | Swapping Nodes in a Linked List | Medium | [1721](https://leetcode.com/problems/swapping-nodes-in-a-linked-list/) | Two pointer approach |

---

## Pattern 3: Two-Pointer Strategies

### Fast & Slow Detection
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 14 | Linked List Cycle | Easy | [141](https://leetcode.com/problems/linked-list-cycle/) | Floyd's algorithm |
| 15 | Linked List Cycle II | Medium | [142](https://leetcode.com/problems/linked-list-cycle-ii/) | Find cycle start |
| 16 | Middle of the Linked List | Easy | [876](https://leetcode.com/problems/middle-of-the-linked-list/) | Fast & slow |

### Relative Positioning
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 17 | Remove Nth Node From End | Medium | [19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Two pointer with gap |
| 18 | Delete the Middle Node | Medium | [2095](https://leetcode.com/problems/delete-the-middle-node-of-a-linked-list/) | Fast & slow variant |

### Palindrome & Symmetry
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 19 | Palindrome Linked List | Easy | [234](https://leetcode.com/problems/palindrome-linked-list/) | Find middle + reverse + compare |

---

## Pattern 4: Merge & Partition

### Merge Operations
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 20 | Merge Two Sorted Lists | Easy | [21](https://leetcode.com/problems/merge-two-sorted-lists/) | Classic merge |
| 21 | Merge k Sorted Lists | Hard | [23](https://leetcode.com/problems/merge-k-sorted-lists/) | Use min heap |

### Partition & Split
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 22 | Partition List | Medium | [86](https://leetcode.com/problems/partition-list/) | Two lists approach |
| 23 | Split Linked List in Parts | Medium | [725](https://leetcode.com/problems/split-linked-list-in-parts/) | Calculate sizes |

---

## Pattern 5: Sorting & Ordering

| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 24 | Sort List | Medium | [148](https://leetcode.com/problems/sort-list/) | Merge sort |
| 25 | Insertion Sort List | Medium | [147](https://leetcode.com/problems/insertion-sort-list/) | Insertion sort |
| 26 | Odd Even Linked List | Medium | [328](https://leetcode.com/problems/odd-even-linked-list/) | Separate odd/even |

---

## Pattern 6: Copying & Cloning

| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 27 | Copy List with Random Pointer | Medium | [138](https://leetcode.com/problems/copy-list-with-random-pointer/) | Interleaving or HashMap |

---

## Pattern 7: Structural Variants

### Doubly Linked Lists
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 28 | Flatten Multilevel Doubly Linked List | Medium | [430](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/) | DFS with stack |
| 29 | Design Browser History | Medium | [1472](https://leetcode.com/problems/design-browser-history/) | DLL implementation |

### Circular Linked Lists
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 30 | Insert into Sorted Circular Linked List | Medium | [708](https://leetcode.com/problems/insert-into-a-sorted-circular-linked-list/) | Handle 3 cases |
| 31 | Find Winner of Circular Game | Medium | [1823](https://leetcode.com/problems/find-the-winner-of-the-circular-game/) | Josephus problem |

---

## Pattern 8: List-Backed Data Structures

### Stack & Queue
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 32 | Min Stack | Medium | [155](https://leetcode.com/problems/min-stack/) | Track min at each node |
| 33 | Design Circular Queue | Medium | [622](https://leetcode.com/problems/design-circular-queue/) | Array or LL |

### Cache Strategies
| # | Problem | Difficulty | LeetCode | Notes |
|---|---------|------------|----------|-------|
| 34 | LRU Cache | Medium | [146](https://leetcode.com/problems/lru-cache/) | DLL + HashMap ⭐ |
| 35 | LFU Cache | Hard | [460](https://leetcode.com/problems/lfu-cache/) | Multiple DLLs |

---

## Problem Difficulty Breakdown

### Easy (Master These First) ✅
1. Reverse Linked List (206)
2. Linked List Cycle (141)
3. Middle of the Linked List (876)
4. Merge Two Sorted Lists (21)
5. Palindrome Linked List (234)
6. Remove Linked List Elements (203)

### Medium (Core Interview Questions) 🔥
1. **Reverse Linked List II (92)** - Sublist reversal
2. **Remove Nth Node From End (19)** - Two pointer with gap
3. **Reorder List (143)** - Multiple techniques
4. **LRU Cache (146)** - Very common in interviews
5. **Copy List with Random Pointer (138)** - Clever technique
6. **Swap Nodes in Pairs (24)** - Link manipulation
7. **Partition List (86)** - Two lists
8. **Sort List (148)** - Merge sort
9. **Add Two Numbers (2)** - Carry handling
10. **Linked List Cycle II (142)** - Floyd's extended

### Hard (Advanced) 💪
1. **Reverse Nodes in k-Group (25)** - Complex reversal
2. **Merge k Sorted Lists (23)** - Heap usage
3. **LFU Cache (460)** - Complex data structure

---

## Study Plan

### Week 1: Foundations
- Day 1-2: Traversal, insertion, deletion
- Day 3-4: Reversal (whole list, sublist)
- Day 5-6: Fast & slow pointers
- Day 7: Review and practice

### Week 2: Intermediate
- Day 8-9: Merge operations
- Day 10-11: Two pointer techniques
- Day 12-13: Sorting and partition
- Day 14: Review and practice

### Week 3: Advanced
- Day 15-16: Complex patterns (reorder, copy)
- Day 17-18: Data structures (LRU, stacks)
- Day 19-20: Doubly and circular lists
- Day 21: Mock interview practice

---

## Essential Problems for Interviews (Top 15)

Must-know problems that cover all major patterns:

1. ⭐ Reverse Linked List (206)
2. ⭐ Linked List Cycle (141)
3. ⭐ Merge Two Sorted Lists (21)
4. ⭐ Remove Nth Node From End (19)
5. ⭐ Middle of Linked List (876)
6. ⭐ Palindrome Linked List (234)
7. ⭐ Reverse Linked List II (92)
8. ⭐ Reorder List (143)
9. ⭐ Swap Nodes in Pairs (24)
10. ⭐ Partition List (86)
11. ⭐ Copy List with Random Pointer (138)
12. ⭐ LRU Cache (146)
13. ⭐ Merge k Sorted Lists (23)
14. ⭐ Reverse Nodes in k-Group (25)
15. ⭐ Sort List (148)

---

## Additional Resources

- **NeetCode**: [Linked List Playlist](https://neetcode.io/roadmap)
- **LeetCode**: [Linked List Explore Card](https://leetcode.com/explore/learn/card/linked-list/)
- **AlgoExpert**: Linked List Fundamentals

---

[← Back to Code Templates](./Code_Templates.md) | [Next: Interview FAQs →](./Interview_FAQs.md)
