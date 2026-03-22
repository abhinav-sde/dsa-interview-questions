# 🔗 Linked List Patterns - Detailed Guide

## Pattern Categories

### 1. Core Manipulation
### 2. Reversal Patterns
### 3. Two-Pointer Strategies
### 4. Merge & Partition
### 5. Sorting & Ordering
### 6. Copying & Cloning
### 7. Structural Variants
### 8. List-Backed Data Structures

---

## Pattern 1: Core Manipulation

### 1.1 Traversal & Cleanup

**Concept**: Basic traversal with conditional node removal

**When to Use**:
- Remove specific values
- Delete nodes based on conditions
- Clean up list

**Template**:
```cpp
ListNode* removeElements(ListNode* head, int val) {
    ListNode* dummy = new ListNode(0, head);
    ListNode *prev = dummy, *curr = head;
    
    while (curr) {
        if (curr->val == val) {
            prev->next = curr->next;
            delete curr; // Free memory
            curr = prev->next;
        } else {
            prev = curr;
            curr = curr->next;
        }
    }
    
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(n) | **Space**: O(1)

**Problems**:
- LeetCode 203: Remove Linked List Elements
- LeetCode 237: Delete Node in a Linked List

---

### 1.2 Insertion & Deletion

**Concept**: Adding/removing nodes at specific positions

**Template**:
```cpp
class LinkedList {
    ListNode* head;
public:
    void addAtIndex(int index, int val) {
        if (index == 0) {
            head = new ListNode(val, head);
            return;
        }
        
        ListNode* curr = head;
        for (int i = 0; i < index - 1; i++) {
            if (!curr) return;
            curr = curr->next;
        }
        
        if (curr) {
            curr->next = new ListNode(val, curr->next);
        }
    }
    
    void deleteAtIndex(int index) {
        if (index == 0) {
            if (head) {
                ListNode* temp = head;
                head = head->next;
                delete temp;
            }
            return;
        }
        
        ListNode* curr = head;
        for (int i = 0; i < index - 1; i++) {
            if (!curr) return;
            curr = curr->next;
        }
        
        if (curr && curr->next) {
            ListNode* temp = curr->next;
            curr->next = curr->next->next;
            delete temp;
        }
    }
};
```

**Problems**:
- LeetCode 707: Design Linked List
- LeetCode 1474: Delete N Nodes After M Nodes
- LeetCode 1669: Merge In Between Linked Lists

---

### 1.3 Reordering

**Concept**: Rearranging nodes in specific patterns

**Template** (Swap Nodes in Pairs):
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

**Problems**:
- LeetCode 24: Swap Nodes in Pairs
- LeetCode 61: Rotate List
- LeetCode 143: Reorder List

---

## Pattern 2: Reversal Patterns

### 2.1 Whole List Reversal

**Concept**: Reverse entire linked list

**Iterative Template**:
```cpp
ListNode* reverseList(ListNode* head) {
    ListNode *prev = nullptr;
    ListNode *curr = head;
    
    while (curr) {
        ListNode* next_temp = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next_temp;
    }
    
    return prev;
}
```

**Recursive Template**:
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

**Time**: O(n) | **Space**: O(1) iterative, O(n) recursive

**Problems**:
- LeetCode 206: Reverse Linked List

---

### 2.2 Sublist Reversal

**Concept**: Reverse only a portion of the list

**Template** (Reverse Between m and n):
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

**Problems**:
- LeetCode 92: Reverse Linked List II
- LeetCode 25: Reverse Nodes in k-Group
- LeetCode 2074: Reverse Nodes in Even Length Groups

---

### 2.3 Position Swaps

**Concept**: Swap specific positioned nodes

**Template**:
```cpp
ListNode* swapNodes(ListNode* head, int k) {
    // Find kth from beginning
    ListNode* first = head;
    for (int i = 0; i < k - 1; i++) {
        first = first->next;
    }
    
    // Find kth from end
    ListNode* second = head;
    ListNode* temp = first;
    while (temp->next) {
        temp = temp->next;
        second = second->next;
    }
    
    // Swap values
    std::swap(first->val, second->val);
    
    return head;
}
```

**Time**: O(n) | **Space**: O(1)

**Problems**:
- LeetCode 1721: Swapping Nodes in a Linked List

---

## Pattern 3: Two-Pointer Strategies

### 3.1 Fast & Slow Detection (Floyd's Algorithm)

**Concept**: Two pointers moving at different speeds

**Cycle Detection Template**:
```cpp
bool hasCycle(ListNode* head) {
    if (!head || !head->next) return false;
    
    ListNode *slow = head, *fast = head;
    
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast) return true;
    }
    
    return false;
}
```

**Finding Cycle Start**:
```cpp
ListNode* detectCycle(ListNode* head) {
    if (!head) return nullptr;
    
    ListNode *slow = head, *fast = head;
    
    // Detect cycle
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        
        if (slow == fast) {
            // Found cycle, find start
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

**Finding Middle**:
```cpp
ListNode* middleNode(ListNode* head) {
    ListNode *slow = head, *fast = head;
    
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    
    return slow;
}
```

**Time**: O(n) | **Space**: O(1)

**Problems**:
- LeetCode 141: Linked List Cycle
- LeetCode 142: Linked List Cycle II
- LeetCode 876: Middle of the Linked List

---

### 3.2 Relative Positioning

**Concept**: Maintain fixed gap between two pointers

**Template** (Remove Nth from End):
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
    delete to_delete;
    
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(n) | **Space**: O(1)

**Problems**:
- LeetCode 19: Remove Nth Node From End of List
- LeetCode 143: Reorder List
- LeetCode 2095: Delete the Middle Node

---

### 3.3 Palindrome & Symmetry

**Concept**: Find middle, reverse second half, compare

**Template**:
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

**Problems**:
- LeetCode 234: Palindrome Linked List

---

## Pattern 4: Merge & Partition

### 4.1 Merge Operations

**Merge Two Sorted Lists**:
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
    
    curr->next = l1 ? l1 : l2;
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Merge K Sorted Lists** (Using Min Heap):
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

**Time**: 
- Merge Two: O(n + m)
- Merge K: O(N log k) where N = total nodes, k = number of lists

**Space**: O(k) for heap

**Problems**:
- LeetCode 21: Merge Two Sorted Lists
- LeetCode 23: Merge k Sorted Lists
- LeetCode 1669: Merge In Between Linked Lists

---

### 4.2 Partition & Split

**Partition List**:
```cpp
ListNode* partition(ListNode* head, int x) {
    ListNode* before_head = new ListNode(0);
    ListNode* after_head = new ListNode(0);
    ListNode *before = before_head, *after = after_head;
    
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
    delete before_head; delete after_head;
    return result;
}
```

**Split Linked List in Parts**:
```cpp
std::vector<ListNode*> splitListToParts(ListNode* head, int k) {
    int length = 0;
    ListNode* curr = head;
    while (curr) {
        length++;
        curr = curr->next;
    }
    
    int part_size = length / k;
    int extra = length % k;
    
    std::vector<ListNode*> result(k, nullptr);
    curr = head;
    
    for (int i = 0; i < k && curr; i++) {
        result[i] = curr;
        int size = part_size + (i < extra ? 1 : 0);
        
        for (int j = 0; j < size - 1; j++) {
            curr = curr->next;
        }
        
        ListNode* next_temp = curr->next;
        curr->next = nullptr;
        curr = next_temp;
    }
    
    return result;
}
```

**Time**: O(n) | **Space**: O(1)

**Problems**:
- LeetCode 86: Partition List
- LeetCode 725: Split Linked List in Parts

---

## Pattern 5: Sorting & Ordering

### 5.1 Sort List (Merge Sort)

**Template**:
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
    
    // Sort halves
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
            curr->next = l1; l1 = l1->next;
        } else {
            curr->next = l2; l2 = l2->next;
        }
        curr = curr->next;
    }
    curr->next = l1 ? l1 : l2;
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

**Time**: O(n log n) | **Space**: O(log n) for recursion

**Problems**:
- LeetCode 148: Sort List
- LeetCode 147: Insertion Sort List
- LeetCode 328: Odd Even Linked List

---

## Pattern 6: Copying & Cloning

### 6.1 Copy List with Random Pointer

**Template** (3-pass approach):
```cpp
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
        if (curr) copy->next = curr->next;
    }
    
    return copy_head;
}
```

**Alternative** (Using HashMap):
```cpp
Node* copyRandomList(Node* head) {
    if (!head) return nullptr;
    
    std::unordered_map<Node*, Node*> old_to_new;
    
    // First pass: create all nodes
    Node* curr = head;
    while (curr) {
        old_to_new[curr] = new Node(curr->val);
        curr = curr->next;
    }
    
    // Second pass: assign next and random
    curr = head;
    while (curr) {
        if (curr->next) old_to_new[curr]->next = old_to_new[curr->next];
        if (curr->random) old_to_new[curr]->random = old_to_new[curr->random];
        curr = curr->next;
    }
    
    return old_to_new[head];
}
```

**Time**: O(n) | **Space**: O(1) for 3-pass, O(n) for HashMap

**Problems**:
- LeetCode 138: Copy List with Random Pointer

---

## Pattern 7: Structural Variants

### 7.1 Doubly Linked Lists

**Node Definition**:
```cpp
struct Node {
    int val;
    Node *prev, *next, *child;
    Node(int _val) : val(_val), prev(nullptr), next(nullptr), child(nullptr) {}
};
```

**Flatten Multilevel List**:
```cpp
Node* flatten(Node* head) {
    if (!head) return nullptr;
    
    std::stack<Node*> stack;
    Node* curr = head;
    while (curr) {
        if (curr->child) {
            if (curr->next) stack.push(curr->next);
            curr->next = curr->child;
            if (curr->next) curr->next->prev = curr;
            curr->child = nullptr;
        }
        
        if (!curr->next && !stack.empty()) {
            Node* next_node = stack.top(); stack.pop();
            curr->next = next_node;
            if (next_node) next_node->prev = curr;
        }
        curr = curr->next;
    }
    return head;
}
```

**Problems**:
- LeetCode 430: Flatten a Multilevel Doubly Linked List
- LeetCode 1472: Design Browser History

---

### 7.2 Circular Linked Lists

**Insert into Sorted Circular List**:
```cpp
Node* insert(Node* head, int insertVal) {
    Node* newNode = new Node(insertVal);
    if (!head) {
        newNode->next = newNode; return newNode;
    }
    
    Node *prev = head, *curr = head->next;
    while (true) {
        if (prev->val <= insertVal && insertVal <= curr->val) break;
        if (prev->val > curr->val) {
            if (insertVal >= prev->val || insertVal <= curr->val) break;
        }
        if (curr == head) break;
        prev = curr; curr = curr->next;
    }
    prev->next = newNode;
    newNode->next = curr;
    return head;
}
```

**Problems**:
- LeetCode 708: Insert into a Sorted Circular Linked List
- LeetCode 1823: Find the Winner of the Circular Game

---

## Pattern 8: List-Backed Data Structures

### 8.1 Stack & Queue Implementations

**Min Stack** (Using Linked List):
```cpp
struct StackNode {
    int val, min_val;
    StackNode* next;
    StackNode(int v, int m, StackNode* n) : val(v), min_val(m), next(n) {}
};

class MinStack {
    StackNode* head = nullptr;
public:
    void push(int val) {
        if (!head) head = new StackNode(val, val, nullptr);
        else head = new StackNode(val, std::min(val, head->min_val), head);
    }
    void pop() {
        if (head) {
            StackNode* temp = head; head = head->next; delete temp;
        }
    }
    int top() { return head ? head->val : -1; }
    int getMin() { return head ? head->min_val : -1; }
};
```

**Problems**:
- LeetCode 155: Min Stack
- LeetCode 622: Design Circular Queue

---

### 8.2 Cache Strategies

**LRU Cache** (Doubly Linked List + HashMap):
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

**Time**: O(1) for get and put | **Space**: O(capacity)

**Problems**:
- LeetCode 146: LRU Cache
- LeetCode 460: LFU Cache

---

## Summary Table

| Pattern | Time | Space | Key Technique |
|---------|------|-------|---------------|
| Traversal | O(n) | O(1) | Dummy node |
| Reversal | O(n) | O(1) | Three pointers |
| Fast & Slow | O(n) | O(1) | Two speeds |
| Merge | O(n+m) | O(1) | Dummy node + comparison |
| Sort | O(n log n) | O(log n) | Merge sort |
| Copy | O(n) | O(1) or O(n) | Interleaving or HashMap |

---

[← Back to Linked Lists README](./README.md) | [Next: Code Templates →](./Code_Templates.md)
