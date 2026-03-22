# 📐 Math & Number Theory - Complete Guide

## 📋 Common Operations

### GCD (Greatest Common Divisor)

```cpp
#include <numeric>

int gcd(int a, int b) {
    return std::gcd(a, b);
}

int lcm(int a, int b) {
    return (a == 0 || b == 0) ? 0 : std::abs(a * b) / std::gcd(a, b);
}
```

---

## Prime Numbers

### Check if Prime

```cpp
bool isPrime(int n) {
    if (n <= 1) return false;
    if (n <= 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (int i = 5; i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0) return false;
    }
    return true;
}
```

**Time**: O(√n)

---

### Sieve of Eratosthenes (All Primes ≤ n)

```cpp
std::vector<int> sieveOfEratosthenes(int n) {
    std::vector<bool> is_prime(n + 1, true);
    is_prime[0] = is_prime[1] = false;
    for (int i = 2; i * i <= n; i++) {
        if (is_prime[i]) {
            for (int j = i * i; j <= n; j += i) is_prime[j] = false;
        }
    }
    std::vector<int> primes;
    for (int i = 2; i <= n; i++) if (is_prime[i]) primes.push_back(i);
    return primes;
}
```

**Time**: O(n log log n) | **Space**: O(n)

---

### Prime Factorization

```cpp
std::vector<int> primeFactors(int n) {
    std::vector<int> factors;
    while (n % 2 == 0) {
        factors.push_back(2);
        n /= 2;
    }
    for (int i = 3; i * i <= n; i += 2) {
        while (n % i == 0) {
            factors.push_back(i);
            n /= i;
        }
    }
    if (n > 2) factors.push_back(n);
    return factors;
}
```

**Time**: O(√n)

---

## Modular Arithmetic

### Modular Exponentiation

```cpp
long long modPow(long long base, long long exp, long long mod) {
    long long res = 1;
    base %= mod;
    while (exp > 0) {
        if (exp % 2 == 1) res = (res * base) % mod;
        base = (base * base) % mod;
        exp >>= 1;
    }
    return res;
}
```

**Time**: O(log exp)

---

### Modular Inverse

```cpp
long long modInverse(long long a, long long m) {
    return modPow(a, m - 2, m); // Fermat's Little Theorem
}
```

---

## Combinatorics

### Factorial

```cpp
long long factorial(int n) {
    long long res = 1;
    for (int i = 2; i <= n; i++) res *= i;
    return res;
}
```

---

### Combinations (nCr)

```cpp
long long combination(int n, int r) {
    if (r > n) return 0;
    if (r == 0 || r == n) return 1;
    if (r > n / 2) r = n - r;
    long long res = 1;
    for (int i = 1; i <= r; i++) {
        res = res * (n - i + 1) / i;
    }
    return res;
}
```

**Time**: O(r)

---

### Pascal's Triangle

```cpp
std::vector<std::vector<int>> generatePascal(int numRows) {
    std::vector<std::vector<int>> triangle;
    for (int i = 0; i < numRows; i++) {
        std::vector<int> row(i + 1, 1);
        for (int j = 1; j < i; j++) {
            row[j] = triangle[i - 1][j - 1] + triangle[i - 1][j];
        }
        triangle.push_back(row);
    }
    return triangle;
}
```

---

## Number Conversions

### Integer to Roman

```cpp
std::string intToRoman(int num) {
    std::vector<int> values = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
    std::vector<std::string> symbols = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};
    std::string res = "";
    for (int i = 0; i < values.size(); i++) {
        while (num >= values[i]) {
            res += symbols[i];
            num -= values[i];
        }
    }
    return res;
}
```

---

### Roman to Integer

```cpp
int romanToInt(std::string s) {
    std::unordered_map<char, int> roman = {
        {'I', 1}, {'V', 5}, {'X', 10}, {'L', 50}, 
        {'C', 100}, {'D', 500}, {'M', 1000}
    };
    int total = 0, prev = 0;
    for (int i = s.length() - 1; i >= 0; i--) {
        int curr = roman[s[i]];
        if (curr < prev) total -= curr;
        else total += curr;
        prev = curr;
    }
    return total;
}
```

---

## Geometry

### Distance Between Points

```cpp
double distance(double x1, double y1, double x2, double y2) {
    return std::sqrt(std::pow(x2 - x1, 2) + std::pow(y2 - y1, 2));
}
```

### Check if Triangle is Valid

```cpp
bool isValidTriangle(double a, double b, double c) {
    return a + b > c && b + c > a && c + a > b;
}
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 204: Count Primes | Sieve of Eratosthenes |
| LC 50: Pow(x, n) | Fast exponentiation |
| LC 172: Trailing Zeros | Factorial properties |
| LC 12: Integer to Roman | Greedy conversion |
| LC 13: Roman to Integer | String conversion |
| LC 118: Pascal's Triangle | DP / Combinatorics |
| LC 149: Max Points on Line | GCD for slopes |

---

## Common Formulas

```cpp
// Sum of first n natural numbers
long long sum_n = 1LL * n * (n + 1) / 2;

// Sum of first n squares
long long sum_squares = 1LL * n * (n + 1) * (2 * n + 1) / 6;

// Arithmetic progression sum
long long ap_sum = 1LL * n * (first + last) / 2;

// Geometric progression sum
// gp_sum = a * (pow(r, n) - 1) / (r - 1); // where r != 1

// Number of divisors
// If n = p1^a1 * p2^a2 * ... * pk^ak
// divisors = (a1 + 1) * (a2 + 1) * ... * (ak + 1)
```

---

[← Back to Main README](../README.md)
