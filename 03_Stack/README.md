# 🥞 Stack - Complete Guide

## 📋 Table of Contents
- [Overview](#overview)
- [Key Concepts](#key-concepts)
- [Common Patterns](#common-patterns)
- [Files in This Topic](#files-in-this-topic)

---

## Overview

A **Stack** is a Last-In-First-Out (LIFO) data structure.

**Key Operations:**
- **Push**: Add element to top - O(1)
- **Pop**: Remove element from top - O(1)
- **Peek/Top**: View top element - O(1)
- **IsEmpty**: Check if empty - O(1)

---

## Key Concepts

### Implementation
- **Array-based**: Fixed size, cache-friendly
- **Linked List-based**: Dynamic size

### Time & Space Complexity
| Operation | Time | Space |
|-----------|------|-------|
| Push | O(1) | - |
| Pop | O(1) | - |
| Peek | O(1) | - |
| Search | O(n) | - |
| Space | - | O(n) |

---

## Common Patterns

### 1. **Basic Stack Simulation**
- Parentheses matching
- Expression evaluation
- Undo operations
- **Template**: Stack with push/pop

### 2. **Monotonic Stack**
- **Definition**: Stack where elements are monotonically increasing or decreasing
- **Used for**: Next greater/smaller element, stock span, histogram problems
- **Key**: Pop elements that violate monotonic property
- **Time**: O(n) - each element pushed/popped once

### 3. **Expression Evaluation**
- Infix to postfix/prefix conversion
- Evaluate postfix notation
- Calculator problems
- **Template**: Operator precedence + stack

### 4. **Stack + Greedy**
- Remove k digits
- Remove duplicate letters
- Build optimal sequence
- **Pattern**: Pop elements while condition holds

### 5. **Stack + String Processing**
- Decode strings
- Path simplification
- Remove adjacent duplicates
- **Pattern**: Stack for nested structures

### 6. **Stack + DFS Simulation**
- Iterative tree traversals
- Backtracking without recursion
- **Pattern**: Use stack instead of call stack

---

## Files in This Topic

1. **[Patterns.md](./Patterns.md)** - All stack patterns from your original outline
2. **[Code_Templates.md](./Code_Templates.md)** - Reusable templates
3. **[Practice_Problems.md](./Practice_Problems.md)** - Problem categorization
4. **[Interview_FAQs.md](./Interview_FAQs.md)** - Common questions

---

## Quick Reference

### Basic Stack Implementation
```cpp
#include <stack>
#include <vector>

class Stack {
    std::vector<int> items;
public:
    void push(int item) {
        items.push_back(item);
    }
    
    int pop() {
        if (items.empty()) return -1;
        int top = items.back();
        items.pop_back();
        return top;
    }
    
    int peek() {
        return items.empty() ? -1 : items.back();
    }
    
    bool is_empty() {
        return items.empty();
    }
};
```

### Monotonic Stack Template
```cpp
std::vector<int> nextGreaterElement(std::vector<int>& nums) {
    std::stack<int> s;
    std::vector<int> result(nums.size(), -1);
    
    for (int i = 0; i < nums.size(); i++) {
        while (!s.empty() && nums[s.top()] < nums[i]) {
            int idx = s.top();
            s.pop();
            result[idx] = nums[i];
        }
        s.push(i);
    }
    
    return result;
}
```

---

## Interview Tips

1. **Think LIFO**: Last in, first out - what was most recent?
2. **Monotonic stack**: If you need next greater/smaller, think monotonic stack
3. **Parentheses**: Stack is natural for matching brackets
4. **Nested structures**: Decode strings, path operations
5. **DFS iterative**: Stack simulates recursion

---

[← Back to Main README](../README.md) | [Next: Patterns →](./Patterns.md)
