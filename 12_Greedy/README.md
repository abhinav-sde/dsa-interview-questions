# 💰 Greedy Algorithms - Complete Guide

## 📋 Overview

**Greedy** algorithms make locally optimal choices at each step, hoping to find a global optimum.

**Key Property**: **Greedy Choice Property** - A global optimum can be arrived at by selecting a local optimum.

---

## Common Patterns

### 1. **Activity Selection / Interval Scheduling**

```cpp
int eraseOverlapIntervals(std::vector<std::vector<int>>& intervals) {
    if (intervals.empty()) return 0;
    
    // Sort by end time
    std::sort(intervals.begin(), intervals.end(), [](const std::vector<int>& a, const std::vector<int>& b) {
        return a[1] < b[1];
    });
    
    int count = 0;
    int end = intervals[0][1];
    
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i][0] < end) {
            count++; // Overlapping, remove
        } else {
            end = intervals[i][1];
        }
    }
    
    return count;
}
```

**Time**: O(n log n) | **Space**: O(1)

---

### 2. **Jump Game**

```cpp
bool canJump(std::vector<int>& nums) {
    int max_reach = 0;
    for (int i = 0; i < nums.size(); i++) {
        if (i > max_reach) return false;
        max_reach = std::max(max_reach, i + nums[i]);
    }
    return true;
}
```

**Time**: O(n) | **Space**: O(1)

---

### 3. **Gas Station**

```cpp
int canCompleteCircuit(std::vector<int>& gas, std::vector<int>& cost) {
    int total_gas = 0, total_cost = 0;
    for (int g : gas) total_gas += g;
    for (int c : cost) total_cost += c;
    if (total_gas < total_cost) return -1;
    
    int start = 0, tank = 0;
    for (int i = 0; i < gas.size(); i++) {
        tank += gas[i] - cost[i];
        if (tank < 0) {
            start = i + 1;
            tank = 0;
        }
    }
    return start;
}
```

---

### 4. **Partition Labels**

```cpp
std::vector<int> partitionLabels(std::string s) {
    std::unordered_map<char, int> last;
    for (int i = 0; i < s.length(); i++) last[s[i]] = i;
    
    std::vector<int> result;
    int start = 0, end = 0;
    for (int i = 0; i < s.length(); i++) {
        end = std::max(end, last[s[i]]);
        if (i == end) {
            result.push_back(end - start + 1);
            start = i + 1;
        }
    }
    return result;
}
```

**Time**: O(n) | **Space**: O(1) (26 letters)

---

### 5. **Huffman Coding Pattern**

```cpp
#include <vector>
#include <unordered_map>
#include <queue>

int leastInterval(std::vector<char>& tasks, int n) {
    std::unordered_map<char, int> freq;
    for (char t : tasks) freq[t]++;
    
    std::priority_queue<int> max_heap;
    for (auto const& [ch, count] : freq) max_heap.push(count);
    
    int time = 0;
    while (!max_heap.empty()) {
        std::vector<int> temp;
        for (int i = 0; i <= n; i++) {
            if (!max_heap.empty()) {
                temp.push_back(max_heap.top());
                max_heap.pop();
            }
        }
        
        for (int count : temp) {
            if (count - 1 > 0) {
                max_heap.push(count - 1);
            }
        }
        
        time += max_heap.empty() ? temp.size() : (n + 1);
    }
    return time;
}
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 435: Non-overlapping Intervals | Activity selection |
| LC 55: Jump Game | Greedy traversal |
| LC 134: Gas Station | Greedy start point |
| LC 763: Partition Labels | Greedy partitioning |
| LC 621: Task Scheduler | Frequency + greedy |
| LC 406: Queue Reconstruction | Sort + greedy insert |
| LC 452: Minimum Arrows | Interval merging |

---

## Greedy vs DP

**Use Greedy when**:
- ✅ Greedy choice property holds
- ✅ Optimal substructure exists
- ✅ Local optimum → global optimum

**Use DP when**:
- Overlapping subproblems
- Need to explore multiple choices
- Greedy doesn't work

**Tip**: Try greedy first (simpler). If counterexample exists, use DP.

---

## Common Greedy Strategies

1. **Sort then process**: Intervals, scheduling
2. **Frequency first**: Task scheduler, Huffman
3. **Track maximum/minimum**: Jump game, stocks
4. **Two pointers after sort**: Assign problem

---

[← Back to Main README](../README.md)
