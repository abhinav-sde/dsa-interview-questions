# 🔍 Sorting & Searching - Complete Guide

## 📋 Sorting Algorithms

### Quick Reference

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

---

## Binary Search Patterns

### 1. **Basic Binary Search**

```cpp
int binarySearch(std::vector<int>& arr, int target) {
    int left = 0, right = (int)arr.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    
    return -1;
}
```

**Time**: O(log n) | **Space**: O(1)

---

### 2. **Find First/Last Occurrence**

```cpp
int findFirst(std::vector<int>& arr, int target) {
    int left = 0, right = (int)arr.size() - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            result = mid;
            right = mid - 1; // Continue searching left
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}
```

---

### 3. **Search in Rotated Sorted Array**

```cpp
int search(std::vector<int>& nums, int target) {
    int left = 0, right = (int)nums.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) return mid;
        
        // Left half is sorted
        if (nums[left] <= nums[mid]) {
            if (nums[left] <= target && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        } 
        // Right half is sorted
        else {
            if (nums[mid] < target && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    
    return -1;
}
```

---

### 4. **Find Minimum in Rotated Array**

```cpp
int findMin(std::vector<int>& nums) {
    int left = 0, right = (int)nums.size() - 1;
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] > nums[right]) left = mid + 1;
        else right = mid;
    }
    
    return nums[left];
}
```

---

### 5. **Binary Search on Answer Space**

```cpp
#include <numeric>
#include <algorithm>

bool canFinish(std::vector<int>& piles, int speed, int h) {
    long long hours = 0;
    for (int p : piles) {
        hours += (p + speed - 1) / speed;
    }
    return hours <= h;
}

int minEatingSpeed(std::vector<int>& piles, int h) {
    int left = 1, right = *std::max_element(piles.begin(), piles.end());
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (canFinish(piles, mid, h)) right = mid;
        else left = mid + 1;
    }
    
    return left;
}
```

---

## Merge Sort Implementation

```cpp
void merge(std::vector<int>& arr, int l, int m, int r) {
    int n1 = m - l + 1, n2 = r - m;
    std::vector<int> L(n1), R(n2);
    for (int i = 0; i < n1; i++) L[i] = arr[l + i];
    for (int j = 0; j < n2; j++) R[j] = arr[m + 1 + j];
    
    int i = 0, j = 0, k = l;
    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) arr[k++] = L[i++];
        else arr[k++] = R[j++];
    }
    while (i < n1) arr[k++] = L[i++];
    while (j < n2) arr[k++] = R[j++];
}

void mergeSort(std::vector<int>& arr, int l, int r) {
    if (l < r) {
        int m = l + (r - l) / 2;
        mergeSort(arr, l, m);
        mergeSort(arr, m + 1, r);
        merge(arr, l, m, r);
    }
}
```

---

## Quick Sort Implementation

```cpp
int partition(std::vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;
            std::swap(arr[i], arr[j]);
        }
    }
    std::swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quickSort(std::vector<int>& arr, int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 704: Binary Search | Basic binary search |
| LC 33: Search Rotated Array | Modified binary search |
| LC 34: Find First and Last | Binary search variants |
| LC 153: Find Min Rotated | Rotated array |
| LC 875: Koko Eating Bananas | Binary search on answer |
| LC 148: Sort List | Merge sort on linked list |

---

## Binary Search Template Variants

### Variant 1: Find Exact Match
```python
while left <= right:
    mid = left + (right - left) // 2
    ...
```

### Variant 2: Find Boundary
```python
while left < right:
    mid = left + (right - left) // 2
    ...
return left  # or right, they're equal
```

### Variant 3: Find First True
```python
while left < right:
    mid = (left + right) // 2
    if condition(mid):
        right = mid
    else:
        left = mid + 1
```

---

[← Back to Main README](../README.md)
