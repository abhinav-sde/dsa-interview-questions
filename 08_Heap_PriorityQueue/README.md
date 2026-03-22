# ⛰️ Heap & Priority Queue - Complete Guide

## 📋 Overview

A **Heap** is a complete binary tree where each node satisfies the heap property:
- **Min Heap**: Parent ≤ Children
- **Max Heap**: Parent ≥ Children

**Priority Queue**: Abstract data structure typically implemented using heaps.

---

## Core Operations

```cpp
#include <queue>
#include <vector>
#include <functional>

// Min heap (default is Max Heap, use std::greater for Min)
std::priority_queue<int, std::vector<int>, std::greater<int>> min_heap;
min_heap.push(value);     // O(log n)
int min_val = min_heap.top(); // Peek O(1)
min_heap.pop();          // O(log n)

// Max heap 
std::priority_queue<int> max_heap;
max_heap.push(value);
int max_val = max_heap.top();
max_heap.pop();

// Heapify vector
std::vector<int> arr = {3, 1, 4};
std::priority_queue<int, std::vector<int>, std::greater<int>> heap(arr.begin(), arr.end()); // O(n)
```

---

## Common Patterns

### 1. **K-th Largest Element**

```cpp
int findKthLargest(std::vector<int>& nums, int k) {
    std::priority_queue<int, std::vector<int>, std::greater<int>> min_heap;
    for (int num : nums) {
        min_heap.push(num);
        if (min_heap.size() > k) {
            min_heap.pop();
        }
    }
    return min_heap.top();
}
```

**Time**: O(n log k) | **Space**: O(k)

---

### 2. **Merge K Sorted Lists**

```cpp
struct Compare {
    bool operator()(ListNode* a, ListNode* b) {
        return a->val > b->val;
    }
};

ListNode* mergeKLists(std::vector<ListNode*>& lists) {
    std::priority_queue<ListNode*, std::vector<ListNode*>, Compare> min_heap;
    for (ListNode* list : lists) {
        if (list) min_heap.push(list);
    }
    
    ListNode* dummy = new ListNode(0);
    ListNode* curr = dummy;
    while (!min_heap.empty()) {
        ListNode* node = min_heap.top();
        min_heap.pop();
        curr->next = node;
        curr = curr->next;
        if (node->next) min_heap.push(node->next);
    }
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(N log k) | **Space**: O(k)

---

### 3. **Median from Data Stream**

```cpp
class MedianFinder {
    std::priority_queue<int> small; // Max heap (lower half)
    std::priority_queue<int, std::vector<int>, std::greater<int>> large; // Min heap (upper half)
public:
    void addNum(int num) {
        small.push(num);
        large.push(small.top());
        small.pop();
        
        if (large.size() > small.size()) {
            small.push(large.top());
            large.pop();
        }
    }
    
    double findMedian() {
        if (small.size() > large.size()) return small.top();
        return (small.top() + large.top()) / 2.0;
    }
};
```

---

### 4. **Top K Frequent Elements**

```cpp
std::vector<int> topKFrequent(std::vector<int>& nums, int k) {
    std::unordered_map<int, int> count;
    for (int num : nums) count[num]++;
    
    using pii = std::pair<int, int>;
    std::priority_queue<pii, std::vector<pii>, std::greater<pii>> min_heap;
    
    for (auto const& [num, freq] : count) {
        min_heap.push({freq, num});
        if (min_heap.size() > k) min_heap.pop();
    }
    
    std::vector<int> result;
    while (!min_heap.empty()) {
        result.push_back(min_heap.top().second);
        min_heap.pop();
    }
    return result;
}
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 215: Kth Largest Element | Heap selection |
| LC 23: Merge K Sorted Lists | K-way merge |
| LC 295: Median from Data Stream | Two heaps |
| LC 347: Top K Frequent Elements | Frequency + heap |
| LC 253: Meeting Rooms II | Interval management |
| LC 767: Reorganize String | Greedy + heap |

---

## When to Use Heap

- ✅ Need **K-th largest/smallest**
- ✅ **Merge** K sorted arrays/lists
- ✅ **Streaming** median/percentile
- ✅ **Priority scheduling**
- ✅ **Top K** elements

---

[← Back to Main README](../README.md)
