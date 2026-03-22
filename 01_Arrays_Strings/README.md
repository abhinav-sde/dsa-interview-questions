# 📊 Arrays & Strings - Complete Guide

## 📋 Table of Contents
- [Overview](#overview)
- [Key Concepts](#key-concepts)
- [Common Patterns](#common-patterns)
- [Files in This Topic](#files-in-this-topic)

---

## Overview

**Arrays** and **Strings** are the most fundamental data structures. They form the basis of many algorithmic problems and patterns.

### Arrays
- Contiguous memory allocation
- Fixed size (in most languages)
- O(1) random access
- Foundation for other data structures

### Strings
- Sequence of characters
- Immutable in many languages (Python, Java)
- Special array with character operations

---

## Key Concepts

### Time Complexity
| Operation | Array | Dynamic Array |
|-----------|-------|---------------|
| Access | O(1) | O(1) |
| Search | O(n) | O(n) |
| Insert (end) | - | O(1) amortized |
| Insert (middle) | O(n) | O(n) |
| Delete | O(n) | O(n) |

### Space Complexity
- **O(n)** for array of size n
- String operations may require O(n) extra space if immutable

---

## Common Patterns

### 1. **Two Pointers**
- One pointer from start, one from end
- Used for: Palindrome, pair sum, container with most water
- Time: O(n), Space: O(1)

### 2. **Sliding Window**
- Maintain a window of elements
- Used for: Subarray sum, longest substring, max consecutive
- Time: O(n), Space: O(1) or O(k)

### 3. **Prefix Sum**
- Precompute cumulative sums
- Used for: Range sum queries, subarray sum
- Time: O(n) preprocessing, O(1) query

### 4. **Kadane's Algorithm**
- Maximum subarray sum
- Dynamic programming approach
- Time: O(n), Space: O(1)

### 5. **Fast & Slow Pointers**
- Like linked lists but on arrays
- Used for: Cycle detection, duplicates
- Time: O(n), Space: O(1)

### 6. **Matrix Traversal**
- Row-wise, column-wise, diagonal, spiral
- Used for: 2D array problems
- Various patterns

### 7. **String Manipulation**
- Reverse, palindrome, anagram, pattern matching
- Character frequency counting
- Substring problems

---

## Files in This Topic

1. **[Patterns.md](./Patterns.md)** - Detailed pattern explanations with examples
2. **[Code_Templates.md](./Code_Templates.md)** - Copy-paste ready templates
3. **[Practice_Problems.md](./Practice_Problems.md)** - Curated problem list
4. **[Interview_FAQs.md](./Interview_FAQs.md)** - Common interview questions

---

## Quick Reference

### Common Array Operations
```cpp
// Initialize
std::vector<int> arr(n, 0);  // Array of size n with zeros

// Two pointers
int left = 0, right = arr.size() - 1;

// Sliding window
int window_sum = 0;
for (int i = 0; i < k; i++) window_sum += arr[i];
for (int i = k; i < arr.size(); i++) {
    window_sum += arr[i] - arr[i - k];
}

// Prefix sum
std::vector<int> prefix(n + 1, 0);
for (int i = 0; i < n; i++) {
    prefix[i + 1] = prefix[i] + arr[i];
}
```

### Common String Operations
```cpp
// Reverse
std::reverse(s.begin(), s.end());

// Palindrome check
bool is_palindrome = std::equal(s.begin(), s.begin() + s.size() / 2, s.rbegin());

// Character frequency
std::unordered_map<char, int> freq;
for (char c : s) freq[c]++;

// Anagram check
std::string s1_sorted = s1, s2_sorted = s2;
std::sort(s1_sorted.begin(), s1_sorted.end());
std::sort(s2_sorted.begin(), s2_sorted.end());
bool is_anagram = (s1_sorted == s2_sorted);
```

---

## Interview Tips

1. **Clarify constraints**: Array size, value range, duplicates allowed?
2. **Consider edge cases**: Empty array, single element, all same elements
3. **Optimize space**: Can you do it in-place?
4. **Two pointers first**: Many problems can be solved with two pointers
5. **Hash map for O(1) lookup**: Trade space for time

---

[← Back to Main README](../README.md) | [Next: Patterns →](./Patterns.md)
