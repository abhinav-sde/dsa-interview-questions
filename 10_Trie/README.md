# 🌲 Trie - Complete Guide

## 📋 Overview

A **Trie** (prefix tree) is a tree-like data structure for storing strings where each path from root to node represents a string prefix.

**Use Cases**:
- Autocomplete
- Spell checker
- IP routing
- Word search

---

## Implementation

```cpp
struct TrieNode {
    std::unordered_map<char, TrieNode*> children;
    bool is_end = false;
};

class Trie {
    TrieNode* root;
public:
    Trie() { root = new TrieNode(); }
    
    void insert(std::string word) {
        TrieNode* curr = root;
        for (char c : word) {
            if (!curr->children.count(c)) {
                curr->children[c] = new TrieNode();
            }
            curr = curr->children[c];
        }
        curr->is_end = true;
    }
    
    bool search(std::string word) {
        TrieNode* curr = root;
        for (char c : word) {
            if (!curr->children.count(c)) return false;
            curr = curr->children[c];
        }
        return curr->is_end;
    }
    
    bool startsWith(std::string prefix) {
        TrieNode* curr = root;
        for (char c : prefix) {
            if (!curr->children.count(c)) return false;
            curr = curr->children[c];
        }
        return true;
    }
};
```

**Time Complexity**:
- Insert: O(m) where m = word length
- Search: O(m)
- Prefix: O(m)

**Space**: O(ALPHABET_SIZE × N × M) worst case

---

## Common Patterns

### 1. **Word Search II** (Grid + Trie)

```cpp
void dfs(int r, int c, int rows, int cols, std::vector<std::vector<char>>& board, 
         TrieNode* node, std::string path, std::unordered_set<std::string>& result) {
    char ch = board[r][c];
    if (!node->children.count(ch)) return;
    
    node = node->children[ch];
    path += ch;
    if (node->is_end) result.insert(path);
    
    board[r][c] = '#'; // Mark visited
    int dr[] = {0, 0, 1, -1}, dc[] = {1, -1, 0, 0};
    for (int i = 0; i < 4; i++) {
        int nr = r + dr[i], nc = c + dc[i];
        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && board[nr][nc] != '#') {
            dfs(nr, nc, rows, cols, board, node, path, result);
        }
    }
    board[r][c] = ch; // Unmark
}

std::vector<std::string> findWords(std::vector<std::vector<char>>& board, 
                                 std::vector<std::string>& words) {
    Trie trie;
    for (auto& w : words) trie.insert(w);
    
    std::unordered_set<std::string> result;
    int rows = board.size(), cols = board[0].size();
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            dfs(r, c, rows, cols, board, trie.getRoot(), "", result);
        }
    }
    return std::vector<std::string>(result.begin(), result.end());
}
```

---

### 2. **Longest Common Prefix**

```cpp
std::string longestCommonPrefix(std::vector<std::string>& strs) {
    if (strs.empty()) return "";
    Trie trie;
    for (auto& s : strs) trie.insert(s);
    
    TrieNode* curr = trie.getRoot();
    std::string prefix = "";
    while (curr->children.size() == 1 && !curr->is_end) {
        auto it = curr->children.begin();
        prefix += it->first;
        curr = it->second;
    }
    return prefix;
}
```

---

### 3. **Maximum XOR Pair** (Bitwise Trie)

```cpp
struct BitNode {
    BitNode* children[2];
    BitNode() { children[0] = children[1] = nullptr; }
};

class BitTrie {
    BitNode* root;
public:
    BitTrie() { root = new BitNode(); }
    
    void insert(int num) {
        BitNode* curr = root;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            if (!curr->children[bit]) curr->children[bit] = new BitNode();
            curr = curr->children[bit];
        }
    }
    
    int findMaxXOR(int num) {
        BitNode* curr = root;
        int max_xor = 0;
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            int toggle = 1 - bit;
            if (curr->children[toggle]) {
                max_xor |= (1 << i);
                curr = curr->children[toggle];
            } else {
                curr = curr->children[bit];
            }
        }
        return max_xor;
    }
};
```

---

## Key Problems

| Problem | Pattern |
|---------|---------|
| LC 208: Implement Trie | Basic trie |
| LC 212: Word Search II | Grid + trie |
| LC 14: Longest Common Prefix | Trie traversal |
| LC 421: Maximum XOR | Bitwise trie |
| LC 211: Add and Search Word | Trie with wildcard |
| LC 720: Longest Word in Dictionary | Trie building |

---

## When to Use Trie

- ✅ **Prefix matching**
- ✅ **Autocomplete**
- ✅ **Dictionary operations**
- ✅ **Word search** in grid
- ✅ **XOR** problems (bitwise trie)

---

[← Back to Main README](../README.md)
