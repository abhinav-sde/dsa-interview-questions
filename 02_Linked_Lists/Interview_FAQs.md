# 🔗 Linked Lists - Interview FAQs

Common interview questions and best answers about linked lists.

---

## Conceptual Questions

### Q1: What is a linked list? How does it differ from an array?

**Answer:**
A **linked list** is a linear data structure where elements (nodes) are stored non-contiguously in memory. Each node contains:
- Data value
- Pointer(s) to adjacent node(s)

**Key Differences:**

| Aspect | Array | Linked List |
|--------|-------|-------------|
| **Memory** | Contiguous | Non-contiguous |
| **Access** | O(1) random access | O(n) sequential |
| **Insert/Delete (start)** | O(n) | O(1) |
| **Insert/Delete (end)** | O(1)* | O(n) or O(1)** |
| **Memory overhead** | None | Extra space for pointers |
| **Cache performance** | Better (locality) | Worse (scattered) |

*Amortized | **With tail pointer

---

### Q2: What are the types of linked lists?

**Answer:**

1. **Singly Linked List**: Each node has one pointer to the next node
   - Simple, less memory
   - Can only traverse forward
   
2. **Doubly Linked List**: Each node has pointers to both next and previous
   - Can traverse both directions
   - More memory (two pointers)
   - Easier deletion (no need to track previous)
   
3. **Circular Linked List**: Last node points back to first
   - Useful for round-robin scheduling
   - Can be singly or doubly circular

---

### Q3: When should you use a linked list over an array?

**Answer:**

✅ **Use Linked List when:**
- Frequent insertions/deletions at the beginning
- Dynamic size (unknown in advance)
- No need for random access
- Implementing stacks, queues, or LRU cache

❌ **Use Array when:**
- Need random access (indexing)
- Memory overhead is a concern
- Better cache performance is critical
- Size is known or predictable

---

### Q4: What is the space complexity of a linked list?

**Answer:**
- **O(n)** for storing n nodes
- Each node requires extra space for pointer(s):
  - Singly: 1 pointer per node
  - Doubly: 2 pointers per node
- If pointer is 8 bytes and data is 4 bytes:
  - Singly: 12 bytes per node (33% overhead)
  - Doubly: 16 bytes per node (66% overhead)

---

## Algorithm Questions

### Q5: How do you detect a cycle in a linked list?

**Answer:**
Use **Floyd's Cycle Detection Algorithm** (tortoise and hare):

```cpp
bool hasCycle(ListNode *head) {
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

**Why it works:**
- If there's a cycle, fast will eventually catch up to slow
- Time: O(n), Space: O(1)

**Follow-up: How to find the start of the cycle?**
```cpp
ListNode* detectCycle(ListNode *head) {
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
            return slow;  // Start of cycle
        }
    }
    
    return nullptr;
}
```

---

### Q6: How do you find the middle of a linked list in one pass?

**Answer:**
Use **fast and slow pointers**:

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

- For odd length: returns exact middle
- For even length: returns second middle

---

### Q7: How do you reverse a linked list?

**Answer:**
**Iterative approach** (preferred):

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode *prev = nullptr;
    ListNode *curr = head;
    
    while (curr) {
        ListNode* next_temp = curr->next;  // Save next
        curr->next = prev;                 // Reverse link
        prev = curr;                       // Move prev
        curr = next_temp;                  // Move curr
    }
    
    return prev;  // New head
}
```

**Recursive approach**:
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

- Iterative: O(n) time, O(1) space
- Recursive: O(n) time, O(n) space

---

### Q8: How do you merge two sorted linked lists?

**Answer:**
Use **dummy node** to simplify:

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

- Time: O(n + m)
- Space: O(1)

---

### Q9: How do you remove the nth node from the end?

**Answer:**
Use **two pointers with gap**:

```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode* dummy = new ListNode(0, head);
    ListNode *first = dummy, *second = dummy;
    
    // Create gap of n+1
    for (int i = 0; i <= n; i++) {
        first = first->next;
    }
    
    // Move both until first reaches end
    while (first) {
        first = first->next;
        second = second->next;
    }
    
    // Remove node
    ListNode* to_delete = second->next;
    second->next = second->next->next;
    delete to_delete;
    
    ListNode* result = dummy->next;
    delete dummy;
    return result;
}
```

- One pass solution
- Time: O(n), Space: O(1)

---

### Q10: How do you check if a linked list is a palindrome?

**Answer:**
Find middle → Reverse second half → Compare:

```cpp
bool isPalindrome(ListNode* head) {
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
```

- Time: O(n), Space: O(1)

---

## Design Questions

### Q11: How would you implement an LRU Cache?

**Answer:**
Use **Doubly Linked List + HashMap**:

**Why this combination?**
- HashMap: O(1) access to nodes by key
- DLL: O(1) add/remove at both ends
- Most recent at tail, least recent at head

```cpp
class LRUCache {
    int capacity;
    std::unordered_map<int, Node*> cache;
    Node *head, *tail;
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
            _add(node);  // Move to end (most recent)
            return node->val;
        }
        return -1;
    }
    
    void put(int key, int value) {
        if (cache.count(key)) {
            _remove(cache[key]);
            delete cache[key];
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
private:
    void _remove(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }
    void _add(Node* node) {
        Node* prev = tail->prev;
        prev->next = node;
        node->prev = prev;
        node->next = tail;
        tail->prev = node;
    }
};
```

- Both get and put: O(1)

---

### Q12: Why use a dummy node?

**Answer:**
A **dummy node** simplifies edge cases:

```cpp
// Without dummy:
if (prev == nullptr) {
    head = new_node;
} else {
    prev->next = new_node;
}

// With dummy:
ListNode* dummy = new ListNode(0, head);
// Uniform handling:
prev->next = new_node;
return dummy->next;
```

**Benefits:**
- No special cases for empty list
- No special cases when head changes
- Cleaner, less error-prone code

---

## Optimization Questions

### Q13: How can you optimize space in linked list operations?

**Answer:**

1. **In-place reversal** instead of creating new list
2. **Fast & slow pointers** instead of counting length
3. **Interleaving nodes** (Copy with Random Pointer) instead of HashMap
4. **Dummy node** to avoid extra variables

---

### Q14: What are common mistakes when working with linked lists?

**Answer:**

1. **Not handling null**: Always check `if not head` or `if not head.next`
2. **Losing references**: Save `next` before modifying `curr.next`
3. **Off-by-one errors**: Especially with nth from end
4. **Forgetting to update tail**: In circular or when maintaining tail pointer
5. **Not using dummy node**: Makes code more complex
6. **Modifying while traversing**: Can lose track of nodes

---

### Q15: How do you debug linked list problems?

**Answer:**

**Best practices:**

1. **Draw it out**: Visualize on paper with 3-4 nodes
2. **Test edge cases**:
   - Empty list (`null`)
   - Single node
   - Two nodes
   - Cycle vs no cycle
3. **Print intermediate steps**:
   ```cpp
   void printList(ListNode* head) {
       while (head) {
           std::cout << head->val << " -> ";
           head = head->next;
       }
       std::cout << "null" << std::endl;
   }
   ```
4. **Use debugger**: Step through pointer movements
5. **Check invariants**: Verify conditions at each step

---

## Complexity Questions

### Q16: What's the time complexity of common operations?

**Answer:**

| Operation | Singly LL | Doubly LL | Array |
|-----------|-----------|-----------|-------|
| Access by index | O(n) | O(n) | O(1) |
| Search | O(n) | O(n) | O(n) |
| Insert at head | O(1) | O(1) | O(n) |
| Insert at tail | O(n)* | O(1)** | O(1)*** |
| Insert at index | O(n) | O(n) | O(n) |
| Delete at head | O(1) | O(1) | O(n) |
| Delete at tail | O(n) | O(1)** | O(1) |
| Delete by value | O(n) | O(n) | O(n) |

*O(1) with tail pointer | **If have tail pointer | ***Amortized

---

## Practical Tips for Interviews

1. **Always ask clarifying questions**:
   - Can the list be empty?
   - Can there be duplicates?
   - Is it singly or doubly linked?
   - Can I modify the list or create a new one?

2. **State your approach before coding**:
   - "I'll use fast and slow pointers to find the middle"
   - "I'll use a dummy node to handle edge cases"

3. **Walk through with an example**:
   - Draw 3-4 nodes
   - Show pointer movements step by step

4. **Analyze complexity**:
   - Always state time and space complexity

5. **Handle edge cases**:
   - Mention: empty list, single node, two nodes

---

[← Back to Practice Problems](./Practice_Problems.md) | [Back to README](./README.md)
