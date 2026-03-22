# 🎯 Queue - Complete Guide

## 📋 Table of Contents
- [Overview](#overview)
- [Key Concepts](#key-concepts)
- [Common Patterns](#common-patterns)
- [Files in This Topic](#files-in-this-topic)

---

## Overview

A **Queue** is a First-In-First-Out (FIFO) data structure.

**Key Operations:**
- **Enqueue**: Add element to rear - O(1)
- **Dequeue**: Remove element from front - O(1)
- **Peek/Front**: View front element - O(1)
- **IsEmpty**: Check if empty - O(1)

---

## Key Concepts

### Types of Queues
1. **Simple Queue**: Basic FIFO
2. **Circular Queue**: Last position connects to first
3. **Deque (Double-ended)**: Insert/delete from both ends
4. **Priority Queue**: Elements ordered by priority (heap)

### Time & Space Complexity
| Operation | Time | Space |
|-----------|------|-------|
| Enqueue | O(1) | - |
| Dequeue | O(1) | - |
| Peek | O(1) | - |
| Space | - | O(n) |

---

## Common Patterns

### 1. **BFS / Level Order Processing**
- **Core use case** for queues
- Tree level order traversal
- Graph BFS
- Shortest path in unweighted graph
- **Template**: Queue + level tracking

### 2. **Sliding Window + Deque**
- **Deque** (double-ended queue) for optimal sliding window
- Maintain monotonic property
- **Problems**: Sliding window maximum, shortest subarray
- **Time**: O(n) with deque

### 3. **Multi-Source BFS**
- Multiple starting points
- Process all sources simultaneously
- **Problems**: Rotting oranges, 01 Matrix, walls and gates
- **Template**: Add all sources to queue initially

### 4. **Design Problems**
- Implement queue using stacks
- Design circular queue
- Design hit counter
- **Focus**: Understanding queue properties

---

## Files in This Topic

1. **[Patterns.md](./Patterns.md)** - All queue patterns from your outline
2. **[Code_Templates.md](./Code_Templates.md)** - BFS and deque templates
3. **[Practice_Problems.md](./Practice_Problems.md)** - Categorized problems
4. **[Interview_FAQs.md](./Interview_FAQs.md)** - Queue interview questions

---

## Quick Reference

### Basic Queue (using std::deque)
```cpp
#include <deque>

std::deque<int> dq;
dq.push_back(item);   // Enqueue
int front = dq.front(); 
dq.pop_front();       // Dequeue
```

### BFS Template
```cpp
void bfs(TreeNode* root) {
    if (!root) return;
    
    std::queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();
        // Process node
        
        if (node->left) q.push(node->left);
        if (node->right) q.push(node->right);
    }
}
```

### Level Order BFS
```cpp
std::vector<std::vector<int>> levelOrder(TreeNode* root) {
    if (!root) return {};
    
    std::vector<std::vector<int>> result;
    std::queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        int level_size = q.size();
        std::vector<int> level;
        
        for (int i = 0; i < level_size; i++) {
            TreeNode* node = q.front();
            q.pop();
            level.push_back(node->val);
            
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        result.push_back(level);
    }
    
    return result;
}
```

### Sliding Window Maximum (Deque)
```cpp
std::vector<int> maxSlidingWindow(std::vector<int>& nums, int k) {
    std::deque<int> dq; // Store indices
    std::vector<int> result;
    
    for (int i = 0; i < nums.size(); i++) {
        // Remove elements outside window
        if (!dq.empty() && dq.front() < i - k + 1) {
            dq.pop_front();
        }
        
        // Maintain decreasing order
        while (!dq.empty() && nums[dq.back()] < nums[i]) {
            dq.pop_back();
        }
        
        dq.push_back(i);
        
        if (i >= k - 1) {
            result.push_back(nums[dq.front()]);
        }
    }
    
    return result;
}
```

---

## Interview Tips

1. **BFS = Queue**: Almost always use queue for BFS
2. **Level tracking**: Use `len(queue)` to process level by level
3. **Deque for optimization**: When you need both ends
4. **Multi-source**: Add all sources initially
5. **Circular queue**: Modulo operator for wraparound

---

[← Back to Main README](../README.md) | [Next: Patterns →](./Patterns.md)
