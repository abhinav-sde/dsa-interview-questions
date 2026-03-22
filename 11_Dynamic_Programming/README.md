# 💎 Dynamic Programming - Complete Guide

## 📋 Overview

**Dynamic Programming** solves problems by breaking them into overlapping subproblems and storing results to avoid recomputation.

**When to Use DP:**
- Problem has **optimal substructure**
- Problem has **overlapping subproblems**
- Keywords: "maximum/minimum", "count ways", "longest/shortest"

**Two Approaches:**
1. **Top-Down (Memoization)**: Recursion + caching
2. **Bottom-Up (Tabulation)**: Iterative with table

---

## Core Patterns

### 1. **Fibonacci Pattern (1D DP)**

**Classic Fibonacci**:
```cpp
int fib(int n) {
    if (n <= 1) return n;
    
    std::vector<int> dp(n + 1);
    dp[1] = 1;
    
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    
    return dp[n];
}
```

**Space Optimized** (O(1) space):
```cpp
int fib_optimized(int n) {
    if (n <= 1) return n;
    
    int prev2 = 0, prev1 = 1;
    
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1;
        prev1 = curr;
    }
    
    return prev1;
}
```

**Problems**: Climbing Stairs, House Robber, Min Cost Climbing Stairs

---

### 2. **Knapsack Pattern**

**0/1 Knapsack**:
```cpp
int knapsack(std::vector<int>& weights, std::vector<int>& values, int capacity) {
    int n = weights.size();
    std::vector<std::vector<int>> dp(n + 1, std::vector<int>(capacity + 1, 0));
    
    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= capacity; w++) {
            if (weights[i - 1] <= w) {
                dp[i][w] = std::max(values[i - 1] + dp[i - 1][w - weights[i - 1]], 
                                    dp[i - 1][w]);
            } else {
                dp[i][w] = dp[i - 1][w];
            }
        }
    }
    
    return dp[n][capacity];
}
```

**Space Optimized** (O(capacity)):
```cpp
int knapsack_optimized(std::vector<int>& weights, std::vector<int>& values, int capacity) {
    std::vector<int> dp(capacity + 1, 0);
    
    for (int i = 0; i < weights.size(); i++) {
        for (int w = capacity; w >= weights[i]; w--) {
            dp[w] = std::max(dp[w], values[i] + dp[w - weights[i]]);
        }
    }
    
    return dp[capacity];
}
```

**Variants**: Subset Sum, Partition Equal Subset Sum, Target Sum

---

### 3. **Longest Common Subsequence (LCS)**

```cpp
int longestCommonSubsequence(std::string text1, std::string text2) {
    int m = text1.length(), n = text2.length();
    std::vector<std::vector<int>> dp(m + 1, std::vector<int>(n + 1, 0));
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i - 1] == text2[j - 1]) {
                dp[i][j] = 1 + dp[i - 1][j - 1];
            } else {
                dp[i][j] = std::max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    
    return dp[m][n];
}
```

**Time**: O(m × n) | **Space**: O(m × n), can optimize to O(n)

**Variants**: Edit Distance, Longest Palindromic Subsequence, Shortest Common Supersequence

---

### 4. **Longest Increasing Subsequence (LIS)**

**DP Approach** (O(n²)):
```cpp
int lengthOfLIS(std::vector<int>& nums) {
    if (nums.empty()) return 0;
    
    std::vector<int> dp(nums.size(), 1);
    
    for (int i = 1; i < nums.size(); i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = std::max(dp[i], dp[j] + 1);
            }
        }
    }
    
    return *std::max_element(dp.begin(), dp.end());
}
```

**Binary Search Approach** (O(n log n)):
```cpp
#include <vector>
#include <algorithm>

int lengthOfLIS_binary(std::vector<int>& nums) {
    std::vector<int> sub;
    
    for (int num : nums) {
        auto it = std::lower_bound(sub.begin(), sub.end(), num);
        
        if (it == sub.end()) {
            sub.push_back(num);
        } else {
            *it = num;
        }
    }
    
    return sub.size();
}
```

**Variants**: Number of LIS, Russian Doll Envelopes

---

### 5. **Matrix Chain Multiplication / Interval DP**

```cpp
int minScoreTriangulation(std::vector<int>& values) {
    int n = values.size();
    std::vector<std::vector<int>> dp(n, std::vector<int>(n, 0));
    
    for (int length = 3; length <= n; length++) {
        for (int i = 0; i <= n - length; i++) {
            int j = i + length - 1;
            dp[i][j] = INT_MAX;
            
            for (int k = i + 1; k < j; k++) {
                int cost = dp[i][k] + dp[k][j] + values[i] * values[k] * values[j];
                dp[i][j] = std::min(dp[i][j], cost);
            }
        }
    }
    
    return dp[0][n - 1];
}
```

**Pattern**: Process all intervals of increasing length

**Problems**: Burst Balloons, Minimum Score Triangulation, Palindrome Partitioning

---

### 6. **State Machine DP**

**Best Time to Buy/Sell Stock with Cooldown**:
```cpp
int maxProfit(std::vector<int>& prices) {
    if (prices.empty()) return 0;
    
    int hold = -prices[0];
    int sold = 0;
    int rest = 0;
    
    for (int i = 1; i < prices.size(); i++) {
        int prev_hold = hold;
        int prev_sold = sold;
        int prev_rest = rest;
        
        hold = std::max(prev_hold, prev_rest - prices[i]);
        sold = prev_hold + prices[i];
        rest = std::max(prev_rest, prev_sold);
    }
    
    return std::max(sold, rest);
}
```

**Pattern**: Define states, transitions between states

**Problems**: Stock trading problems, House Robber variants

---

### 7. **Grid DP (Path Problems)**

**Unique Paths**:
```cpp
int uniquePaths(int m, int n) {
    std::vector<std::vector<int>> dp(m, std::vector<int>(n, 1));
    
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
        }
    }
    
    return dp[m - 1][n - 1];
}
```

**Minimum Path Sum**:
```cpp
int minPathSum(std::vector<std::vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    
    for (int i = 0; i < m; i++) {
        for (int j = 0; j < n; j++) {
            if (i == 0 && j == 0) continue;
            else if (i == 0) grid[i][j] += grid[i][j - 1];
            else if (j == 0) grid[i][j] += grid[i - 1][j];
            else grid[i][j] += std::min(grid[i - 1][j], grid[i][j - 1]);
        }
    }
    
    return grid[m - 1][n - 1];
}
```

---

### 8. **Palindrome DP**

**Longest Palindromic Substring**:
```cpp
std::string longestPalindrome(std::string s) {
    int n = s.length();
    if (n == 0) return "";
    std::vector<std::vector<bool>> dp(n, std::vector<bool>(n, false));
    int start = 0, max_len = 1;
    
    for (int i = 0; i < n; i++) dp[i][i] = true;
    
    for (int i = 0; i < n - 1; i++) {
        if (s[i] == s[i + 1]) {
            dp[i][i + 1] = true;
            start = i;
            max_len = 2;
        }
    }
    
    for (int length = 3; length <= n; length++) {
        for (int i = 0; i <= n - length; i++) {
            int j = i + length - 1;
            if (s[i] == s[j] && dp[i + 1][j - 1]) {
                dp[i][j] = true;
                start = i;
                max_len = length;
            }
        }
    }
    
    return s.substr(start, max_len);
}
```

---

## DP Problem Recognition

| Keywords | Pattern |
|----------|---------|
| "Count ways", "How many" | Combination DP |
| "Maximum/Minimum" | Optimization DP |
| "Longest/Shortest" | Sequence DP |
| "Subset", "Partition" | Knapsack |
| "Two strings" | 2D DP (LCS, Edit Distance) |
| "Buy/Sell stock" | State machine |
| "Path in grid" | Grid DP |
| "Palindrome" | Palindrome DP |
| "Split array" | Interval DP |

---

## DP Strategy

1. **Identify DP**: Optimal substructure + overlapping subproblems
2. **Define state**: What information do I need to remember?
3. **State transition**: How do states relate?
4. **Base cases**: What are the trivial cases?
5. **Optimize space**: Can I reduce dimensions?

---

## Top 20 DP Problems

1. ⭐ LC 70: Climbing Stairs
2. ⭐ LC 198: House Robber
3. ⭐ LC 322: Coin Change
4. ⭐ LC 300: Longest Increasing Subsequence
5. ⭐ LC 1143: Longest Common Subsequence
6. ⭐ LC 5: Longest Palindromic Substring
7. ⭐ LC 72: Edit Distance
8. ⭐ LC 416: Partition Equal Subset Sum
9. ⭐ LC 494: Target Sum
10. ⭐ LC 139: Word Break
11. ⭐ LC 121: Best Time to Buy/Sell Stock
12. ⭐ LC 62: Unique Paths
13. ⭐ LC 64: Minimum Path Sum
14. ⭐ LC 91: Decode Ways
15. ⭐ LC 518: Coin Change II
16. ⭐ LC 279: Perfect Squares
17. ⭐ LC 96: Unique Binary Search Trees
18. ⭐ LC 221: Maximal Square
19. ⭐ LC 312: Burst Balloons
20. ⭐ LC 1105: Filling Bookcase Shelves

---

[← Back to Main README](../README.md)
