# #️⃣ Hashing - Complete Guide

## 📋 Overview

**Hash Table** (Hash Map/Set) provides O(1) average-case lookup, insertion, and deletion.

**Key Concepts**:
- **Hash Function**: Maps key to index
- **Collision**: Multiple keys hash to same index
- **Load Factor**: # elements / # buckets

---

## Python Hash Structures

```cpp
#include <unordered_map>
#include <unordered_set>

// Hash Map
std::unordered_map<string, int> hash_map;
hash_map[key] = value;
if (hash_map.count(key)) {
    int val = hash_map[key];
}

// Hash Set
std::unordered_set<int> hash_set;
hash_set.insert(element);
hash_set.erase(element);
if (hash_set.count(element)) {
    ...
}

// Frequency Map (Frequency of elements)
std::unordered_map<int, int> freq;
for (int x : arr) freq[x]++;
```

---

## Common Patterns

### 1. **Two Sum**

```cpp
std::vector<int> twoSum(std::vector<int>& nums, int target) {
    std::unordered_map<int, int> seen; // value -> index
    for (int i = 0; i < nums.size(); i++) {
        int complement = target - nums[i];
        if (seen.count(complement)) {
            return {seen[complement], i};
        }
        seen[nums[i]] = i;
    }
    return {};
}
```

**Time**: O(n) | **Space**: O(n)

---

### 2. **Group Anagrams**

```cpp
std::vector<std::vector<std::string>> groupAnagrams(std::vector<std::string>& strs) {
    std::unordered_map<std::string, std::vector<std::string>> anagrams;
    for (std::string s : strs) {
        std::string key = s;
        std::sort(key.begin(), key.end());
        anagrams[key].push_back(s);
    }
    
    std::vector<std::vector<std::string>> result;
    for (auto const& [key, group] : anagrams) {
        result.push_back(group);
    }
    return result;
}
```

**Time**: O(n × k log k) | **Space**: O(n × k)

---

### 3. **Subarray Sum Equals K** (Prefix Sum + Hash)

```cpp
int subarraySum(std::vector<int>& nums, int k) {
    int count = 0, prefix_sum = 0;
    std::unordered_map<int, int> sum_freq;
    sum_freq[0] = 1;
    
    for (int num : nums) {
        prefix_sum += num;
        if (sum_freq.count(prefix_sum - k)) {
            count += sum_freq[prefix_sum - k];
        }
        sum_freq[prefix_sum]++;
    }
    return count;
}
```

**Time**: O(n) | **Space**: O(n)

---

### 4. **Longest Consecutive Sequence**

```cpp
int longestConsecutive(std::vector<int>& nums) {
    std::unordered_set<int> num_set(nums.begin(), nums.end());
    int longest = 0;
    
    for (int num : num_set) {
        if (!num_set.count(num - 1)) { // Start of sequence
            int current = num;
            int length = 1;
            while (num_set.count(current + 1)) {
                current++;
                length++;
            }
            longest = std::max(longest, length);
        }
    }
    return longest;
}
```

**Time**: O(n) | **Space**: O(n)

---

## Design Problems

### LRU Cache (Hash Map + Doubly Linked List)

```cpp
struct Node {
    int key, val;
    Node *prev, *next;
    Node(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
};

class LRUCache {
    int capacity;
    std::unordered_map<int, Node*> cache;
    Node *head, *tail;
    
    void _remove(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }
    
    void _add(Node* node) {
        Node* p = tail->prev;
        p->next = node;
        node->prev = p;
        node->next = tail;
        tail->prev = node;
    }
    
public:
    LRUCache(int cap) : capacity(cap) {
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head->next = tail;
        tail->prev = head;
    }
    
    int get(int key) {
        if (cache.count(key)) {
            Node* node = cache[key];
            _remove(node);
            _add(node);
            return node->val;
        }
        return -1;
    }
    
    void put(int key, int value) {
        if (cache.count(key)) {
            Node* old = cache[key];
            _remove(old);
            delete old;
        }
        Node* node = new Node(key, value);
        _add(node);
        cache[key] = node;
        
        if (cache.size() > capacity) {
            Node* lru = head->next;
            _remove(lru);
            cache.erase(lru->key);
            delete lru;
        }
    }
};
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 1: Two Sum | Hash lookup |
| LC 49: Group Anagrams | Hash grouping |
| LC 560: Subarray Sum = K | Prefix sum + hash |
| LC 128: Longest Consecutive | Set membership |
| LC 146: LRU Cache | Hash + linked list |
| LC 380: Insert Delete GetRandom | Hash + array |

---

## When to Use Hashing

- ✅ Need **O(1) lookup**
- ✅ **Frequency counting**
- ✅ **Detect duplicates**
- ✅ **Grouping** related items
- ✅ **Caching** results

---

[← Back to Main README](../README.md)
