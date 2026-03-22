# 🔢 Bit Manipulation - Complete Guide

## 📋 Basic Operations

```cpp
// AND: Both bits must be 1
a & b;    // 5 & 3 = 1 (101 & 011 = 001)

// OR: At least one bit is 1
a | b;    // 5 | 3 = 7 (101 | 011 = 111)

// XOR: Bits are different
a ^ b;    // 5 ^ 3 = 6 (101 ^ 011 = 110)

// NOT: Flip all bits
~a;       // ~5 = -6

// Left shift: Multiply by 2
a << 1;   // 5 << 1 = 10

// Right shift: Divide by 2
a >> 1;   // 5 >> 1 = 2
```

---

## Common Tricks

### Check if i-th bit is set
```cpp
bool isBitSet(int num, int i) { return (num & (1 << i)) != 0; }
int setBit(int num, int i) { return num | (1 << i); }
int clearBit(int num, int i) { return num & ~(1 << i); }
int toggleBit(int num, int i) { return num ^ (1 << i); }
bool isPowerOfTwo(int n) { return n > 0 && (n & (n - 1)) == 0; }
int countBits(int n) {
    int count = 0;
    while (n) {
        n &= n - 1; // Remove rightmost 1
        count++;
    }
    return count;
}
```

---

## Common Patterns

### 1. **Single Number** (XOR property: a ^ a = 0)

```cpp
int singleNumber(std::vector<int>& nums) {
    int res = 0;
    for (int n : nums) res ^= n;
    return res;
}

int missingNumber(std::vector<int>& nums) {
    int n = nums.size(), res = n;
    for (int i = 0; i < n; i++) res ^= i ^ nums[i];
    return res;
}

uint32_t reverseBits(uint32_t n) {
    uint32_t res = 0;
    for (int i = 0; i < 32; i++) {
        res = (res << 1) | (n & 1);
        n >>= 1;
    }
    return res;
}

std::vector<std::vector<int>> subsets(std::vector<int>& nums) {
    int n = nums.size();
    std::vector<std::vector<int>> res;
    for (int mask = 0; mask < (1 << n); mask++) {
        std::vector<int> sub;
        for (int i = 0; i < n; i++) {
            if (mask & (1 << i)) sub.push_back(nums[i]);
        }
        res.push_back(sub);
    }
    return res;
}
```

**Time**: O(n × 2ⁿ) | **Space**: O(1) excluding output

---

### 6. **Bitwise AND of Range**

```cpp
int rangeBitwiseAnd(int left, int right) {
    int shift = 0;
    while (left < right) {
        left >>= 1;
        right >>= 1;
        shift++;
    }
    return left << shift;
}
```

---

## XOR Properties

```python
a ^ 0 = a
a ^ a = 0
a ^ b = b ^ a  # Commutative
(a ^ b) ^ c = a ^ (b ^ c)  # Associative
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 136: Single Number | XOR |
| LC 268: Missing Number | XOR or sum |
| LC 231: Power of Two | Bit check |
| LC 191: Number of 1 Bits | Count bits |
| LC 190: Reverse Bits | Bit manipulation |
| LC 78: Subsets | Bitmask |
| LC 338: Counting Bits | DP + bits |

---

## Useful Formulas

```python
# Get rightmost 1-bit
x & (-x)

# Remove rightmost 1-bit
x & (x - 1)

# Get all 1-bits
~0

# Check if odd
x & 1

# Multiply by 2^k
x << k

# Divide by 2^k
x >> k

# Swap two numbers without temp
a ^= b
b ^= a
a ^= b
```

---

[← Back to Main README](../README.md)
