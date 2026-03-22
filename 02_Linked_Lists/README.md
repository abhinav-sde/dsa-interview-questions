# 🔗 Linked Lists - Complete Guide

## 📋 Table of Contents
- [Overview](#overview)
- [Key Concepts](#key-concepts)
- [When to Use](#when-to-use)
- [Common Patterns](#common-patterns)
- [Files in This Topic](#files-in-this-topic)

---

## Overview

A **Linked List** is a linear data structure where elements are stored in nodes. Each node contains:
- **Data**: The value stored in the node
- **Next Pointer**: Reference to the next node in the sequence

### Types of Linked Lists
1. **Singly Linked List**: Each node points to the next node
2. **Doubly Linked List**: Each node has pointers to both next and previous nodes
3. **Circular Linked List**: Last node points back to the first node

---

## Key Concepts

### Time Complexity
| Operation | Array | Linked List |
|-----------|-------|-------------|
| Access | O(1) | O(n) |
| Search | O(n) | O(n) |
| Insert (beginning) | O(n) | O(1) |
| Insert (end) | O(1) | O(n) or O(1)* |
| Delete (beginning) | O(n) | O(1) |
| Delete (end) | O(1) | O(n) |

*O(1) if tail pointer is maintained

### Space Complexity
- **O(n)** for storing n nodes
- Extra O(n) space for pointers

---

## When to Use

✅ **Use Linked Lists when:**
- Frequent insertions/deletions at the beginning
- You don't know the size in advance
- You don't need random access
- Implementing stacks, queues, or graph adjacency lists

❌ **Avoid Linked Lists when:**
- You need random access to elements
- Memory overhead of pointers is a concern
- Cache locality is important for performance

---

## Common Patterns

### 1. **Fast & Slow Pointers (Floyd's Cycle Detection)**
- Used for: Cycle detection, finding middle, finding nth from end
- Pattern: Two pointers moving at different speeds

### 2. **Reversal**
- Used for: Reversing entire list or sublists, reordering
- Pattern: Iterative or recursive reversal using three pointers

### 3. **Dummy Node**
- Used for: Simplifying edge cases, merge operations
- Pattern: Create a dummy node before the head

### 4. **Two-Pointer (Same Speed)**
- Used for: Finding nth node from end, partition
- Pattern: Maintain gap between two pointers

### 5. **Merge Technique**
- Used for: Merging sorted lists, partition problems
- Pattern: Compare and link nodes from multiple lists

### 6. **In-Place Operations**
- Used for: Space-efficient modifications
- Pattern: Modify links without extra space

---

## Files in This Topic

1. **[Patterns.md](./Patterns.md)** - Detailed explanation of all linked list patterns
2. **[Code_Templates.md](./Code_Templates.md)** - Reusable code snippets for common operations
3. **[Practice_Problems.md](./Practice_Problems.md)** - Categorized problem list with LeetCode links
4. **[Interview_FAQs.md](./Interview_FAQs.md)** - Common interview questions and answers

---

## Quick Reference - Common Operations

### Node Definition
```cpp
struct ListNode {
    int val;
    ListNode *next;
    ListNode(int x) : val(x), next(nullptr) {}
};
```

### Basic Operations
- **Traverse**: `current = current.next`
- **Insert at beginning**: `new_node.next = head; head = new_node`
- **Delete a node**: `prev.next = current.next`

---

## Interview Tips

1. **Always handle edge cases**: Empty list, single node, two nodes
2. **Use dummy node**: Simplifies operations when head might change
3. **Draw it out**: Visualize pointer movements on paper
4. **Track previous node**: Often needed for deletion/insertion
5. **Count nodes if needed**: Sometimes you need the length first

---

**Next Steps**: 
- Study [Patterns.md](./Patterns.md) for detailed pattern explanations
- Review [Code_Templates.md](./Code_Templates.md) for implementation templates
- Practice problems from [Practice_Problems.md](./Practice_Problems.md)

[← Back to Main README](../README.md)
