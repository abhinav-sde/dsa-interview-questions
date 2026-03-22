# 🔗 Linked List - Code Templates

Quick-reference code snippets for common linked list operations. Copy and modify as needed!

---

## Basic Node Definition

### C++ Implementation
```cpp
struct ListNode {
    int val;
    ListNode *next;
    ListNode() : val(0), next(nullptr) {}
    ListNode(int x) : val(x), next(nullptr) {}
    ListNode(int x, ListNode *next) : val(x), next(next) {}
};
```

---

## Template 1: Traversal

```cpp
void traverse(ListNode* head) {
    ListNode* current = head;
    while (current) {
        // Process current->val
        std::cout << current->val << std::endl;
        current = current->next;
    }
}
```

---

## Template 2: Reverse Linked List (Iterative)

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;
    ListNode* curr = head;
    
    while (curr) {
        ListNode* next_temp = curr->next;  // Save next
        curr->next = prev;                 // Reverse link
        prev = curr;                       // Move prev forward
        curr = next_temp;                  // Move curr forward
    }
    
    return prev;  // New head
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 3: Reverse Linked List (Recursive)

```cpp
ListNode* reverseListRecursive(ListNode* head) {
    if (!head || !head->next) {
        return head;
    }
    
    ListNode* new_head = reverseListRecursive(head->next);
    head->next->next = head;
    head->next = nullptr;
    
    return new_head;
}
```

**Time**: O(n) | **Space**: O(n) recursive stack

---

## Template 4: Fast & Slow Pointers (Find Middle)

```cpp
ListNode* middleNode(ListNode* head) {
    ListNode *slow = head, *fast = head;
    
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    return slow;  // Middle node
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 5: Fast & Slow Pointers (Cycle Detection)

```cpp
bool hasCycle(ListNode* head) {
    if (!head || !head->next) {
        return false;
    }
    
    ListNode *slow = head, *fast = head;
    
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast) {
            return true;
        }
    }
    
    return false;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 6: Find Cycle Start

```cpp
ListNode* detectCycle(ListNode* head) {
    if (!head) return nullptr;
    
    ListNode *slow = head, *fast = head;
    
    // Find if cycle exists
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast) {
            // Cycle found, find start
            slow = head;
            while (slow != fast) {
                slow = slow->next;
                fast = fast->next;
            }
            return slow;
        }
    }
    
    return nullptr;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 7: Remove Nth Node from End

```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode* dummy = new ListNode(0, head);
    ListNode *first = dummy, *second = dummy;
    
    // Move first n+1 steps ahead
    for (int i = 0; i <= n; i++) {
        first = first->next;
    }
    
    // Move both until first reaches end
    while (first) {
        first = first->next;
        second = second->next;
    }
    
    // Remove nth node
    ListNode* to_delete = second->next;
    second->next = second->next->next;
    delete to_delete; // Best practice to free memory
    
    ListNode* new_head = dummy->next;
    delete dummy;
    return new_head;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 8: Merge Two Sorted Lists

```cpp
ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
    ListNode* dummy = new ListNode(0);
    ListNode* curr = dummy;
    
    while (l1 && l2) {
        if (l1->val <= l2->val) {
            curr->next = l1;
            l1 = l1->next;
        } else {
            curr->next = l2;
            l2 = l2->next;
        }
        curr = curr->next;
    }
    
    // Attach remaining
    curr->next = l1 ? l1 : l2;
    
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(n + m) | **Space**: O(1)

---

## Template 9: Merge K Sorted Lists (Min Heap)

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
        
        if (node->next) {
            min_heap.push(node->next);
        }
    }
    
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(N log k) | **Space**: O(k)

---

## Template 10: Palindrome Check

```cpp
bool isPalindrome(ListNode* head) {
    if (!head || !head->next) return true;
    
    // Find middle
    ListNode *slow = head, *fast = head;
    while (fast->next && fast->next->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    // Reverse second half
    ListNode* second = reverseListInternal(slow->next);
    
    // Compare
    ListNode *p1 = head, *p2 = second;
    while (p2) {
        if (p1->val != p2->val) return false;
        p1 = p1->next;
        p2 = p2->next;
    }
    
    return true;
}

ListNode* reverseListInternal(ListNode* head) {
    ListNode *prev = nullptr;
    while (head) {
        ListNode* next_temp = head->next;
        head->next = prev;
        prev = head;
        head = next_temp;
    }
    return prev;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 11: Reorder List (L0→Ln→L1→Ln-1...)

```cpp
void reorderList(ListNode* head) {
    if (!head || !head->next) return;
    
    // Find middle
    ListNode *slow = head, *fast = head;
    while (fast->next && fast->next->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    // Reverse second half
    ListNode* second = reverseList(slow->next);
    slow->next = nullptr;
    
    // Merge alternately
    ListNode* first = head;
    while (second) {
        ListNode *temp1 = first->next, *temp2 = second->next;
        first->next = second;
        second->next = temp1;
        first = temp1;
        second = temp2;
    }
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 12: Partition List

```cpp
ListNode* partition(ListNode* head, int x) {
    ListNode* before_head = new ListNode(0);
    ListNode* after_head = new ListNode(0);
    ListNode* before = before_head;
    ListNode* after = after_head;
    
    while (head) {
        if (head->val < x) {
            before->next = head;
            before = before->next;
        } else {
            after->next = head;
            after = after->next;
        }
        head = head->next;
    }
    
    after->next = nullptr;
    before->next = after_head->next;
    
    ListNode* result = before_head->next;
    delete before_head;
    delete after_head;
    return result;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 13: Sort List (Merge Sort)

```cpp
ListNode* sortList(ListNode* head) {
    if (!head || !head->next) return head;
    
    // Find middle
    ListNode *slow = head, *fast = head->next;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    // Split
    ListNode* mid = slow->next;
    slow->next = nullptr;
    
    // Recursively sort
    ListNode* left = sortList(head);
    ListNode* right = sortList(mid);
    
    // Merge
    return merge(left, right);
}

ListNode* merge(ListNode* l1, ListNode* l2) {
    ListNode* dummy = new ListNode(0);
    ListNode* curr = dummy;
    
    while (l1 && l2) {
        if (l1->val <= l2->val) {
            curr->next = l1;
            l1 = l1->next;
        } else {
            curr->next = l2;
            l2 = l2->next;
        }
        curr = curr->next;
    }
    
    curr->next = l1 ? l1 : l2;
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(n log n) | **Space**: O(log n)

---

## Template 14: Copy List with Random Pointer

```cpp
struct Node {
    int val;
    Node* next;
    Node* random;
    Node(int _val) : val(_val), next(nullptr), random(nullptr) {}
};

Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    
    // Step 1: Create copy nodes interleaved
    Node* curr = head;
    while (curr) {
        Node* copy = new Node(curr->val);
        copy->next = curr->next;
        curr->next = copy;
        curr = copy->next;
    }
    
    // Step 2: Assign random pointers
    curr = head;
    while (curr) {
        if (curr->random) {
            curr->next->random = curr->random->next;
        }
        curr = curr->next->next;
    }
    
    // Step 3: Separate lists
    curr = head;
    Node* copy_head = head->next;
    while (curr) {
        Node* copy = curr->next;
        curr->next = copy->next;
        curr = curr->next;
        if (curr) {
            copy->next = curr->next;
        }
    }
    
    return copy_head;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 15: Swap Nodes in Pairs

```cpp
ListNode* swapPairs(ListNode* head) {
    ListNode* dummy = new ListNode(0, head);
    ListNode* prev = dummy;
    
    while (prev->next && prev->next->next) {
        ListNode* first = prev->next;
        ListNode* second = prev->next->next;
        
        // Swap
        first->next = second->next;
        second->next = first;
        prev->next = second;
        
        // Move prev
        prev = first;
    }
    
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 16: Reverse Between (m, n)

```cpp
ListNode* reverseBetween(ListNode* head, int left, int right) {
    if (!head || left == right) return head;
    
    ListNode* dummy = new ListNode(0, head);
    ListNode* prev = dummy;
    
    // Move to position before left
    for (int i = 0; i < left - 1; i++) {
        prev = prev->next;
    }
    
    // Reverse from left to right
    ListNode* curr = prev->next;
    for (int i = 0; i < right - left; i++) {
        ListNode* next_temp = curr->next;
        curr->next = next_temp->next;
        next_temp->next = prev->next;
        prev->next = next_temp;
    }
    
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(n) | **Space**: O(1)

---

## Template 17: LRU Cache (Linked List + HashMap)

```cpp
struct CacheNode {
    int key, val;
    CacheNode *prev, *next;
    CacheNode(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
};

class LRUCache {
    int capacity;
    std::unordered_map<int, CacheNode*> cache;
    CacheNode *head, *tail;
    
    void _remove(CacheNode* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }
    
    void _add(CacheNode* node) {
        CacheNode* prev = tail->prev;
        prev->next = node;
        node->prev = prev;
        node->next = tail;
        tail->prev = node;
    }
    
public:
    LRUCache(int cap) : capacity(cap) {
        head = new CacheNode(0, 0);
        tail = new CacheNode(0, 0);
        head->next = tail;
        tail->prev = head;
    }
    
    int get(int key) {
        if (cache.count(key)) {
            CacheNode* node = cache[key];
            _remove(node);
            _add(node);
            return node->val;
        }
        return -1;
    }
    
    void put(int key, int value) {
        if (cache.count(key)) {
            _remove(cache[key]);
            delete cache[key];
        }
        
        CacheNode* node = new CacheNode(key, value);
        _add(node);
        cache[key] = node;
        
        if (cache.size() > capacity) {
            CacheNode* lru = head->next;
            _remove(lru);
            cache.erase(lru->key);
            delete lru;
        }
    }
};
```

---

## Common Edge Cases to Handle

```python
# Always check
if not head:
    return None  # or appropriate default

if not head.next:
    return head  # single node case

# Use dummy node to simplify
dummy = ListNode(0, head)
# ... operations ...
return dummy.next
```

---

## Pro Tips

1. **Dummy Node**: Use when head might change (merge, remove)
2. **Three Pointers**: Standard for reversal (prev, curr, next)
3. **Fast & Slow**: Always for cycle/middle detection
4. **Draw It**: Visualize pointer movements before coding

---

[← Back to Patterns](./Patterns.md) | [Next: Practice Problems →](./Practice_Problems.md)
