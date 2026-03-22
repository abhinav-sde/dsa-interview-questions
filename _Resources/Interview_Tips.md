# 💡 Interview Tips & Strategies

Proven strategies for acing technical coding interviews.

---

## Before the Interview

### 1. Preparation Strategy

**Study Plan (8 weeks)**:
- **Week 1-2**: Arrays, Strings, Hash Maps
- **Week 3-4**: Linked Lists, Stacks, Queues
- **Week 5-6**: Trees, Graphs, Recursion
- **Week 7**: Dynamic Programming, Greedy
- **Week 8**: Mock interviews, Review weak areas

**Daily Routine**:
- Study 1-2 patterns
- Solve 3-5 problems
- Review previous mistakes
- Note patterns and templates

---

## During the Interview

### 2. Problem-Solving Framework (REACTO)

**R - Repeat**
- Repeat the problem in your own words
- Confirm understanding with interviewer
- Ask about edge cases

**E - Examples**
- Walk through 2-3 examples
- Include edge cases
- Verify expected output

**A - Approach**
- Discuss multiple approaches
- Analyze time/space complexity
- Pick the best approach with interviewer's input

**C - Code**
- Write clean, readable code
- Use meaningful variable names
- Add comments for complex logic

**T - Test**
- Walk through your code with examples
- Check edge cases
- Fix bugs if found

**O - Optimize**
- Discuss potential optimizations
- Consider trade-offs
- Explain why current solution is optimal

---

### 3. Communication Tips

**DO**:
- ✅ Think out loud
- ✅ Explain your thought process
- ✅ Ask clarifying questions
- ✅ Discuss trade-offs
- ✅ Admit when stuck (ask for hints)

**DON'T**:
- ❌ Stay silent for long periods
- ❌ Jump straight to coding
- ❌ Ignore interviewer's hints
- ❌ Get defensive about mistakes
- ❌ Give up easily

---

### 4. Clarifying Questions Checklist

**Always Ask**:
- Input format and constraints?
  - "Can the array be empty?"
  - "What's the range of values?"
  - "Can there be negative numbers?"
  - "Are there duplicates?"
  
- Expected output?
  - "Return index or value?"
  - "Single answer or all answers?"
  - "What if no solution exists?"

- Performance requirements?
  - "Are there time/space constraints?"
  - "Should I optimize for time or space?"

---

### 5. Edge Cases to Consider

**Arrays/Strings**:
- Empty array/string
- Single element
- All elements same
- Duplicates
- Negative numbers
- Very large/small values

**Linked Lists**:
- Empty list (null)
- Single node
- Two nodes
- Cycle exists

**Trees**:
- Empty tree (null)
- Single node
- Skewed tree (all left or all right)
- Balanced vs unbalanced

**Graphs**:
- Disconnected components
- Self-loops
- Cycles
- Directed vs undirected

---

## Common Patterns Quick Reference

### When to Use Each Pattern

**Two Pointers**: Sorted array, palindrome, pair sum
```cpp
int left = 0, right = arr.size() - 1;
while (left < right) {
    // Process
    left++ or right--
}
```

**Sliding Window**: Subarray/substring with condition
```cpp
int left = 0;
for (int right = 0; right < arr.size(); right++) {
    // Expand window
    while (condition_violated) {
        // Shrink window
        left++;
    }
}
```

**Fast & Slow**: Cycle detection, middle element
```cpp
ListNode *slow = head, *fast = head;
while (fast && fast->next) {
    slow = slow->next;
    fast = fast->next->next;
}
```

**BFS**: Shortest path, level order
```cpp
std::queue<Node*> q;
q.push(start);
while (!q.empty()) {
    Node* node = q.front(); q.pop();
    // Process node
}
```

**DFS**: Explore all paths, backtracking
```cpp
void dfs(Node* node) {
    if (!node) return;
    // Process node
    for (Node* child : node->children) {
        dfs(child);
    }
}
```

**DP**: Optimization, counting, longest/shortest
```cpp
std::vector<int> dp(n + 1, 0);
for (int i = 0; i < n; i++) {
    dp[i] = f(dp[i-1], dp[i-2], ...);
}
```

---

## Complexity Analysis Shortcuts

### Quick Time Complexity Rules

1. **Loop → O(n)**
2. **Nested loop → O(n²)**  
3. **Halving (binary search) → O(log n)**
4. **Sorting → O(n log n)**
5. **Recursion with branching → O(2ⁿ) or O(n!)**

### Space Complexity Tips

1. **Few variables → O(1)**
2. **Array/Hash of size n → O(n)**
3. **2D matrix → O(n²)**
4. **Recursion depth → O(depth)**

---

##Coding Best Practices

### 1. Write Clean Code

```cpp
// GOOD
std::vector<int> filterEvenNumbers(const std::vector<int>& numbers) {
    std::vector<int> even_numbers;
    for (int num : numbers) {
        if (num % 2 == 0) {
            even_numbers.push_back(num);
        }
    }
    return even_numbers;
}
```

### 2. Use Meaningful Names

- ✅ `left_pointer`, `right_pointer`
- ❌ `i`, `j`, `a`, `b`

### 3. Handle Edge Cases First

```cpp
if (!root) return nullptr;
if (arr.size() < 2) return arr;
```

### 4. Add Comments for Complex Logic

```cpp
// Use Floyd's cycle detection algorithm
ListNode *slow = head, *fast = head;
while (fast && fast->next) {
    slow = slow->next;
    fast = fast->next->next;
    if (slow == fast) return true; // Cycle detected
}
```

---

## Common Mistakes to Avoid

### 1. Off-by-One Errors
- Double-check loop boundaries
- Verify ` i < n` vs `i <= n`
- Test with size 1 and 2

### 2. Null/Empty Checks
- Always check `if not array` or `if not root`
- Handle empty input gracefully

### 3. Modifying While Iterating
```cpp
// GOOD
auto it = arr.begin();
while (it != arr.end()) {
    if (condition) it = arr.erase(it);
    else ++it;
}
```

### 4. Integer Overflow
- Use `float('inf')` instead of large constants
- Consider overflow in multiplication

### 5. Not Testing Code
- Walk through with example
- Test edge cases
- Verify logic step-by-step

---

## What to Do When Stuck

1. **Restate the problem** - Sometimes you miss details
2. **Try simpler version** - Solve for small input first
3. **Draw it out** - Visualize with examples
4. **Think about similar problems** - Have you seen this pattern?
5. **Brute force** - What's the naive solution? Can you optimize?
6. **Ask for hint** - "I'm thinking about using X approach, is that the right direction?"

---

## Language-Specific Tips (C++)

```cpp
// Containers
#include <vector>
#include <unordered_map>
#include <unordered_set>
#include <queue>
#include <stack>
#include <deque>

// Infinity
int pos_inf = INT_MAX;
int neg_inf = INT_MIN;

// Reverse
std::reverse(arr.begin(), arr.end());

// Sorting
std::sort(arr.begin(), arr.end());

// Lambda Sorting
std::sort(arr.begin(), arr.end(), [](const auto& a, const auto& b) {
    return a[1] < b[1];
});
```

---

## Mock Interview Checklist

**Before Starting**:
- [ ] Repeat problem
- [ ] Ask clarifying questions
- [ ] Discuss example inputs/outputs

**While Solving**:
- [ ] Think out loud
- [ ] Discuss approach before coding
- [ ] Write clean, readable code
- [ ] Add comments

**Before Finishing**:
- [ ] Walk through code with example
- [ ] Test edge cases
- [ ] Analyze time/space complexity
- [ ] Discuss optimizations

---

## Final Tips

1. **Practice consistently** - 3-5 problems daily
2. **Review mistakes** - Understand why you got it wrong
3. **Time yourself** - Most problems should take 20-30 minutes
4. **Mock interviews** - Practice with peers or platforms
5. **Stay calm** - It's okay to not know immediately
6. **Learn patterns** - Master patterns, not individual problems

**Remember**: Interviewers want to see:
- Problem-solving approach
- Communication skills
- Code quality
- Ability to handle feedback

Good luck! 🚀

---

[← Back to Main README](../README.md)
