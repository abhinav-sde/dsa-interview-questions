# 🔄 Recursion & Backtracking - Complete Guide

## 📋 Overview

**Recursion**: A function that calls itself to solve smaller instances of the same problem.

**Backtracking**: Systematic way to explore all possible solutions by trying partial solutions and abandoning them if they don't lead to a valid complete solution.

---

## Core Concepts

### Recursion Template

```cpp
ReturnType recursion(params) {
    // Base case
    if (base_condition) {
        return base_value;
    }
    
    // Recursive case
    return recursion(modified_params);
}
```

### Backtracking Template

```cpp
void backtrack(std::vector<T>& path, std::vector<T>& choices) {
    if (is_solution(path)) {
        result.push_back(path);
        return;
    }
    
    for (T choice : choices) {
        if (is_valid(choice)) {
            // Make choice
            path.push_back(choice);
            
            // Recurse
            backtrack(path, remaining_choices);
            
            // Undo choice (backtrack)
            path.pop_back();
        }
    }
}
```

---

## Common Patterns

### 1. **Permutations**

```cpp
void backtrack(std::vector<int>& nums, std::vector<bool>& used, 
               std::vector<int>& path, std::vector<std::vector<int>>& result) {
    if (path.size() == nums.size()) {
        result.push_back(path);
        return;
    }
    
    for (int i = 0; i < nums.size(); i++) {
        if (used[i]) continue;
        
        used[i] = true;
        path.push_back(nums[i]);
        backtrack(nums, used, path, result);
        path.pop_back();
        used[i] = false;
    }
}

std::vector<std::vector<int>> permute(std::vector<int>& nums) {
    std::vector<std::vector<int>> result;
    std::vector<int> path;
    std::vector<bool> used(nums.size(), false);
    backtrack(nums, used, path, result);
    return result;
}
```

**Time**: O(n × n!) | **Space**: O(n)

---

### 2. **Combinations**

```cpp
void backtrack(int n, int k, int start, std::vector<int>& path, 
               std::vector<std::vector<int>>& result) {
    if (path.size() == k) {
        result.push_back(path);
        return;
    }
    
    for (int i = start; i <= n; i++) {
        path.push_back(i);
        backtrack(n, k, i + 1, path, result);
        path.pop_back();
    }
}

std::vector<std::vector<int>> combine(int n, int k) {
    std::vector<std::vector<int>> result;
    std::vector<int> path;
    backtrack(n, k, 1, path, result);
    return result;
}
```

**Time**: O(C(n,k) × k) | **Space**: O(k)

---

### 3. **Subsets**

```cpp
void backtrack(std::vector<int>& nums, int start, std::vector<int>& path, 
               std::vector<std::vector<int>>& result) {
    result.push_back(path);
    
    for (int i = start; i < nums.size(); i++) {
        path.push_back(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.pop_back();
    }
}

std::vector<std::vector<int>> subsets(std::vector<int>& nums) {
    std::vector<std::vector<int>> result;
    std::vector<int> path;
    backtrack(nums, 0, path, result);
    return result;
}
```

**Time**: O(2ⁿ × n) | **Space**: O(n)

---

### 4. **N-Queens**

```cpp
std::vector<std::vector<std::string>> solveNQueens(int n) {
    std::vector<std::vector<std::string>> result;
    std::vector<std::string> board(n, std::string(n, '.'));
    
    auto is_valid = [&](int row, int col) {
        for (int i = 0; i < row; i++)
            if (board[i][col] == 'Q') return false;
        
        for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--)
            if (board[i][j] == 'Q') return false;
            
        for (int i = row - 1, j = col + 1; i >= 0 && j < n; i--, j++)
            if (board[i][j] == 'Q') return false;
            
        return true;
    };
    
    std::function<void(int)> backtrack = [&](int row) {
        if (row == n) {
            result.push_back(board);
            return;
        }
        for (int col = 0; col < n; col++) {
            if (is_valid(row, col)) {
                board[row][col] = 'Q';
                backtrack(row + 1);
                board[row][col] = '.';
            }
        }
    };
    
    backtrack(0);
    return result;
}
```

---

### 5. **Word Search**

```cpp
bool exist(std::vector<std::vector<char>>& board, std::string word) {
    int rows = board.size(), cols = board[0].size();
    
    std::function<bool(int, int, int)> backtrack = [&](int r, int c, int idx) {
        if (idx == word.length()) return true;
        if (r < 0 || r >= rows || c < 0 || c >= cols || board[r][c] != word[idx])
            return false;
            
        char temp = board[r][c];
        board[r][c] = '#';  // Mark visited
        
        bool found = backtrack(r + 1, c, idx + 1) ||
                     backtrack(r - 1, c, idx + 1) ||
                     backtrack(r, c + 1, idx + 1) ||
                     backtrack(r, c - 1, idx + 1);
                     
        board[r][c] = temp; // Unmark
        return found;
    };
    
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++)
            if (backtrack(r, c, 0)) return true;
            
    return false;
}
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 46: Permutations | Basic backtracking |
| LC 77: Combinations | Combination generation |
| LC 78: Subsets | Subset generation |
| LC 51: N-Queens | Constraint satisfaction |
| LC 79: Word Search | Grid backtracking |
| LC 39: Combination Sum | Backtracking with repetition |
| LC 22: Generate Parentheses | String generation |
| LC 17: Letter Combinations | Phone number problem |

---

## Tips

1. **Draw recursion tree** - Visualize calls
2. **Identify base case** - When to stop?
3. **Make/unmake choice** - Core of backtracking
4. **Pruning** - Skip invalid paths early
5. **Avoid duplicates** - Sort + skip same elements

---

[← Back to Main README](../README.md)
