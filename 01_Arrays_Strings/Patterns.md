# 📊 Arrays & Strings Patterns - Detailed Guide

Based on the most common interview patterns.

---

## Pattern 1: Two Pointers

### 1.1 Opposite Direction (Left-Right)

**Concept**: One pointer from start, one from end, move towards each other

**When to Use**:
- Palindrome check
- Two sum in sorted array
- Container with most water
- Trapping rain water

**Template**:
```cpp
std::vector<int> twoSum(std::vector<int>& arr, int target) {
    int left = 0, right = arr.size() - 1;
    
    while (left < right) {
        int current_sum = arr[left] + arr[right];
        
        if (current_sum == target) {
            return {left, right};
        } else if (current_sum < target) {
            left++;
        } else {
            right--;
        }
    }
    
    return {};
}
```

**Time**: O(n) | **Space**: O(1)

**Key Problems**:
- LeetCode 167: Two Sum II
- LeetCode 15: 3Sum
- LeetCode 11: Container With Most Water
- LeetCode 42: Trapping Rain Water

---

### 1.2 Same Direction (Fast-Slow)

**Concept**: Both pointers move forward at different speeds or conditions

**When to Use**:
- Remove duplicates in-place
- Move zeros
- Partition array

**Template** (Remove Duplicates):
```cpp
int removeDuplicates(std::vector<int>& nums) {
    if (nums.empty()) {
        return 0;
    }
    
    int slow = 0;
    for (int fast = 1; fast < nums.size(); fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    
    return slow + 1;
}
```

**Time**: O(n) | **Space**: O(1)

**Key Problems**:
- LeetCode 26: Remove Duplicates from Sorted Array
- LeetCode 27: Remove Element
- LeetCode 283: Move Zeroes
- LeetCode 80: Remove Duplicates II

---

## Pattern 2: Sliding Window

### 2.1 Fixed Size Window

**Concept**: Maintain a window of fixed size k

**Template**:
```cpp
int maxSumSubarray(std::vector<int>& arr, int k) {
    if (arr.size() < k) {
        return 0;
    }
    
    // Initial window
    int window_sum = 0;
    for (int i = 0; i < k; i++) window_sum += arr[i];
    int max_sum = window_sum;
    
    // Slide window
    for (int i = k; i < arr.size(); i++) {
        window_sum += arr[i] - arr[i - k];
        max_sum = std::max(max_sum, window_sum);
    }
    
    return max_sum;
}
```

**Time**: O(n) | **Space**: O(1)

---

### 2.2 Variable Size Window

**Concept**: Window expands/contracts based on condition

**Template** (Longest Substring Without Repeating):
```cpp
int lengthOfLongestSubstring(std::string s) {
    std::unordered_set<char> char_set;
    int left = 0;
    int result = 0;
    
    for (int right = 0; right < s.length(); right++) {
        while (char_set.count(s[right])) {
            char_set.erase(s[left]);
            left++;
        }
        
        char_set.insert(s[right]);
        result = std::max(result, right - left + 1);
    }
    
    return result;
}
```

**Time**: O(n) | **Space**: O(k) where k is character set size

**Key Problems**:
- LeetCode 3: Longest Substring Without Repeating Characters
- LeetCode 76: Minimum Window Substring
- LeetCode 438: Find All Anagrams in a String
- LeetCode 567: Permutation in String
- LeetCode 209: Minimum Size Subarray Sum

---

## Pattern 3: Prefix Sum

### 3.1 Basic Prefix Sum

**Concept**: Precompute cumulative sums for O(1) range queries

**Template**:
```cpp
class RangeSumQuery {
    std::vector<int> prefix;
public:
    RangeSumQuery(std::vector<int>& nums) {
        // Build prefix sum
        prefix.assign(nums.size() + 1, 0);
        for (int i = 0; i < nums.size(); i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
    }
    
    // Query sum from index i to j
    int query(int i, int j) {
        return prefix[j + 1] - prefix[i];
    }
};
```

**Time**: O(n) preprocessing, O(1) query | **Space**: O(n)

---

### 3.2 Prefix Sum + HashMap

**Concept**: Use prefix sum with hashmap for subarray problems

**Template** (Subarray Sum Equals K):
```cpp
int subarraySum(std::vector<int>& nums, int k) {
    int count = 0;
    int prefix_sum = 0;
    std::unordered_map<int, int> sum_freq;
    sum_freq[0] = 1;  // prefix_sum -> frequency
    
    for (int num : nums) {
        prefix_sum += num;
        
        // Check if (prefix_sum - k) exists
        if (sum_freq.count(prefix_sum - k)) {
            count += sum_freq[prefix_sum - k];
        }
        
        sum_freq[prefix_sum]++;
    }
    
    return count;
}
```

**Time**: O(n) | **Space**: O(n)

**Key Problems**:
- LeetCode 560: Subarray Sum Equals K
- LeetCode 974: Subarray Sums Divisible by K
- LeetCode 523: Continuous Subarray Sum
- LeetCode 525: Contiguous Array

---

## Pattern 4: Kadane's Algorithm

**Concept**: Maximum subarray sum using dynamic programming

**Template**:
```cpp
int maxSubArray(std::vector<int>& nums) {
    int max_ending_here = nums[0];
    int max_so_far = nums[0];
    
    for (size_t i = 1; i < nums.size(); i++) {
        max_ending_here = std::max(nums[i], max_ending_here + nums[i]);
        max_so_far = std::max(max_so_far, max_ending_here);
    }
    
    return max_so_far;
}
```

**Explanation**:
- `max_ending_here`: Max sum ending at current position
- At each position: either extend previous subarray or start new

**Time**: O(n) | **Space**: O(1)

**Variants**:
- Maximum subarray sum
- Maximum circular subarray sum
- Maximum product subarray

**Key Problems**:
- LeetCode 53: Maximum Subarray
- LeetCode 918: Maximum Sum Circular Subarray
- LeetCode 152: Maximum Product Subarray

---

## Pattern 5: Matrix Traversal

### 5.1 Spiral Order

**Template**:
```cpp
std::vector<int> spiralOrder(std::vector<std::vector<int>>& matrix) {
    if (matrix.empty()) return {};
    
    std::vector<int> result;
    int top = 0, bottom = matrix.size() - 1;
    int left = 0, right = matrix[0].size() - 1;
    
    while (top <= bottom && left <= right) {
        // Right
        for (int col = left; col <= right; col++) {
            result.push_back(matrix[top][col]);
        }
        top++;
        
        // Down
        for (int row = top; row <= bottom; row++) {
            result.push_back(matrix[row][right]);
        }
        right--;
        
        if (top <= bottom) {
            // Left
            for (int col = right; col >= left; col--) {
                result.push_back(matrix[bottom][col]);
            }
            bottom--;
        }
        
        if (left <= right) {
            // Up
            for (int row = bottom; row >= top; row--) {
                result.push_back(matrix[row][left]);
            }
            left++;
        }
    }
    
    return result;
}
```

**Key Problems**:
- LeetCode 54: Spiral Matrix
- LeetCode 59: Spiral Matrix II
- LeetCode 48: Rotate Image

---

### 5.2 Diagonal Traversal

**Template**:
```cpp
std::vector<int> findDiagonalOrder(std::vector<std::vector<int>>& matrix) {
    if (matrix.empty()) return {};
    
    int rows = matrix.size(), cols = matrix[0].size();
    std::vector<int> result;
    
    for (int d = 0; d < rows + cols - 1; d++) {
        std::vector<int> intermediate;
        
        // Determine starting point
        int row = (d < cols) ? 0 : d - cols + 1;
        int col = (d < cols) ? d : cols - 1;
        
        // Traverse diagonal
        while (row < rows && col >= 0) {
            intermediate.push_back(matrix[row][col]);
            row++;
            col--;
        }
        
        // Reverse every other diagonal
        if (d % 2 == 0) {
            std::reverse(intermediate.begin(), intermediate.end());
        }
        result.insert(result.end(), intermediate.begin(), intermediate.end());
    }
    
    return result;
}
```

---

## Pattern 6: String Algorithms

### 6.1 Palindrome

**Template** (Two Pointers):
```cpp
bool isPalindrome(std::string s) {
    int left = 0, right = s.length() - 1;
    
    while (left < right) {
        if (s[left] != s[right]) {
            return false;
        }
        left++;
        right--;
    }
    
    return true;
}
```

**Template** (Expand Around Center):
```cpp
std::string longestPalindrome(std::string s) {
    auto expandAroundCenter = [&](int left, int right) {
        while (left >= 0 && right < s.length() && s[left] == s[right]) {
            left--;
            right++;
        }
        return right - left - 1;
    };
    
    int start = 0, max_len = 0;
    
    for (int i = 0; i < s.length(); i++) {
        // Odd length palindrome
        int len1 = expandAroundCenter(i, i);
        // Even length palindrome
        int len2 = expandAroundCenter(i, i + 1);
        
        int len = std::max(len1, len2);
        if (len > max_len) {
            max_len = len;
            start = i - (len - 1) / 2;
        }
    }
    
    return s.substr(start, max_len);
}
```

**Key Problems**:
- LeetCode 5: Longest Palindromic Substring
- LeetCode 647: Palindromic Substrings
- LeetCode 125: Valid Palindrome

---

### 6.2 Anagram

**Template**:
```cpp
std::vector<std::vector<std::string>> groupAnagrams(std::vector<std::string>& strs) {
    std::unordered_map<std::string, std::vector<std::string>> anagrams;
    
    for (const std::string& s : strs) {
        std::string key = s;
        std::sort(key.begin(), key.end());
        anagrams[key].push_back(s);
    }
    
    std::vector<std::vector<std::string>> result;
    for (auto& pair : anagrams) {
        result.push_back(pair.second);
    }
    return result;
}
```

**Alternative** (Character count):
```cpp
bool isAnagram(std::string s, std::string t) {
    if (s.length() != t.length()) return false;
    std::unordered_map<char, int> count;
    for (char c : s) count[c]++;
    for (char c : t) {
        if (--count[c] < 0) return false;
    }
    return true;
}
```

**Key Problems**:
- LeetCode 242: Valid Anagram
- LeetCode 49: Group Anagrams
- LeetCode 438: Find All Anagrams

---

### 6.3 Pattern Matching (KMP Algorithm)

**Template**:
```cpp
int strStr(std::string haystack, std::string needle) {
    if (needle.empty()) return 0;
    
    // Build LPS array
    std::vector<int> lps(needle.length(), 0);
    int j = 0;
    for (int i = 1; i < needle.length(); i++) {
        while (j > 0 && needle[i] != needle[j]) {
            j = lps[j - 1];
        }
        if (needle[i] == needle[j]) {
            j++;
            lps[i] = j;
        }
    }
    
    // Search
    j = 0;
    for (int i = 0; i < haystack.length(); i++) {
        while (j > 0 && haystack[i] != needle[j]) {
            j = lps[j - 1];
        }
        if (haystack[i] == needle[j]) {
            j++;
        }
        if (j == needle.length()) {
            return i - j + 1;
        }
    }
    
    return -1;
}
```

**Time**: O(n + m) | **Space**: O(m)

---

## Pattern 7: In-Place Modification

### 7.1 Reverse Array

```cpp
void reverse(std::vector<int>& arr) {
    int left = 0, right = arr.size() - 1;
    while (left < right) {
        std::swap(arr[left], arr[right]);
        left++;
        right--;
    }
}
```

### 7.2 Rotate Array

```cpp
void reverse(std::vector<int>& nums, int left, int right) {
    while (left < right) {
        std::swap(nums[left], nums[right]);
        left++;
        right--;
    }
}

void rotate(std::vector<int>& nums, int k) {
    if (nums.empty()) return;
    k %= nums.size();
    // Reverse entire array
    reverse(nums, 0, nums.size() - 1);
    // Reverse first k elements
    reverse(nums, 0, k - 1);
    // Reverse remaining
    reverse(nums, k, nums.size() - 1);
}
```

**Key Problems**:
- LeetCode 189: Rotate Array
- LeetCode 151: Reverse Words in a String

---

## Summary Table

| Pattern | Key Technique | Time | Space | Common Use Cases |
|---------|---------------|------|-------|------------------|
| Two Pointers (Opposite) | Left-right convergence | O(n) | O(1) | Two sum, palindrome |
| Two Pointers (Same) | Fast-slow | O(n) | O(1) | Remove duplicates |
| Sliding Window (Fixed) | Add right, remove left | O(n) | O(1) | Max sum subarray |
| Sliding Window (Variable) | Expand/contract | O(n) | O(k) | Longest substring |
| Prefix Sum | Cumulative sum | O(n) | O(n) | Range sum query |
| Prefix Sum + HashMap | Sum to count mapping | O(n) | O(n) | Subarray sum = k |
| Kadane's Algorithm | DP on subarray | O(n) | O(1) | Max subarray sum |
| Matrix Spiral | Boundary shrinking | O(mn) | O(1) | Spiral traversal |
| Palindrome | Expand from center | O(n²) | O(1) | Longest palindrome |
| Anagram | Sorting or counting | O(n log n) | O(n) | Group anagrams |

---

[← Back to README](./README.md) | [Next: Code Templates →](./Code_Templates.md)
