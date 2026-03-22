# 🌳 Tree - Complete Guide

## 📋 Overview

Trees are hierarchical data structures with a root node and child nodes.

**Key Concepts:**
- **Binary Tree**: Each node has at most 2 children
- **Binary Search Tree (BST)**: Left < Root < Right
- **Balanced Tree**: Height difference ≤ 1
- **Complete Tree**: All levels filled except possibly the last

**Node Definition:**
```cpp
struct TreeNode {
    int val;
    TreeNode *left, *right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};
```

---

## Common Patterns

### 1. **DFS Traversals**

**Inorder (Left-Root-Right)** - For BST, gives sorted order
```cpp
void dfs(TreeNode* node, std::vector<int>& result) {
    if (!node) return;
    dfs(node->left, result);
    result.push_back(node->val);
    dfs(node->right, result);
}

std::vector<int> inorder(TreeNode* root) {
    std::vector<int> result;
    dfs(root, result);
    return result;
}
```

**Preorder (Root-Left-Right)** - For tree construction
```cpp
void dfs(TreeNode* node, std::vector<int>& result) {
    if (!node) return;
    result.push_back(node->val);
    dfs(node->left, result);
    dfs(node->right, result);
}

std::vector<int> preorder(TreeNode* root) {
    std::vector<int> result;
    dfs(root, result);
    return result;
}
```

**Postorder (Left-Right-Root)** - For tree deletion
```cpp
void dfs(TreeNode* node, std::vector<int>& result) {
    if (!node) return;
    dfs(node->left, result);
    dfs(node->right, result);
    result.push_back(node->val);
}

std::vector<int> postorder(TreeNode* root) {
    std::vector<int> result;
    dfs(root, result);
    return result;
}
```

---

### 2. **BFS / Level Order**

```cpp
#include <queue>
#include <vector>

std::vector<std::vector<int>> levelOrder(TreeNode* root) {
    if (!root) return {};
    
    std::vector<std::vector<int>> result;
    std::queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        int level_size = q.size();
        std::vector<int> level;
        
        for (int i = 0; i < level_size; i++) {
            TreeNode* node = q.front();
            q.pop();
            level.push_back(node->val);
            
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        result.push_back(level);
    }
    
    return result;
}
```

---

### 3. **Binary Search Tree (BST) Operations**

**Search in BST**:
```cpp
TreeNode* searchBST(TreeNode* root, int val) {
    if (!root || root->val == val) return root;
    
    if (val < root->val) return searchBST(root->left, val);
    else return searchBST(root->right, val);
}
```

**Insert in BST**:
```cpp
TreeNode* insertBST(TreeNode* root, int val) {
    if (!root) return new TreeNode(val);
    
    if (val < root->val) root->left = insertBST(root->left, val);
    else root->right = insertBST(root->right, val);
    
    return root;
}
```

**Validate BST**:
```cpp
bool validate(TreeNode* node, long long min_val, long long max_val) {
    if (!node) return true;
    if (node->val <= min_val || node->val >= max_val) return false;
    
    return validate(node->left, min_val, node->val) &&
           validate(node->right, node->val, max_val);
}

bool isValidBST(TreeNode* root) {
    return validate(root, LLONG_MIN, LLONG_MAX);
}
```

---

### 4. **Path Problems**

**Path Sum**:
```cpp
bool hasPathSum(TreeNode* root, int targetSum) {
    if (!root) return false;
    
    if (!root->left && !root->right) {
        return root->val == targetSum;
    }
    
    return hasPathSum(root->left, targetSum - root->val) ||
           hasPathSum(root->right, targetSum - root->val);
}
```

**Maximum Path Sum**:
```cpp
int max_sum = INT_MIN;

int maxGain(TreeNode* node) {
    if (!node) return 0;
    
    int left_gain = std::max(maxGain(node->left), 0);
    int right_gain = std::max(maxGain(node->right), 0);
    
    int current_path = node->val + left_gain + right_gain;
    max_sum = std::max(max_sum, current_path);
    
    return node->val + std::max(left_gain, right_gain);
}

int maxPathSum(TreeNode* root) {
    max_sum = INT_MIN;
    maxGain(root);
    return max_sum;
}
```

---

### 5. **Tree Construction**

**Build from Inorder and Preorder**:
```cpp
TreeNode* build(std::vector<int>& preorder, int p_start, int p_end,
                std::vector<int>& inorder, int i_start, int i_end,
                std::unordered_map<int, int>& map) {
    if (p_start > p_end || i_start > i_end) return nullptr;
    
    TreeNode* root = new TreeNode(preorder[p_start]);
    int root_idx = map[root->val];
    int left_size = root_idx - i_start;
    
    root->left = build(preorder, p_start + 1, p_start + left_size,
                       inorder, i_start, root_idx - 1, map);
    root->right = build(preorder, p_start + left_size + 1, p_end,
                        inorder, root_idx + 1, i_end, map);
                        
    return root;
}

TreeNode* buildTree(std::vector<int>& preorder, std::vector<int>& inorder) {
    std::unordered_map<int, int> map;
    for (int i = 0; i < inorder.size(); i++) map[inorder[i]] = i;
    return build(preorder, 0, preorder.size() - 1, 
                 inorder, 0, inorder.size() - 1, map);
}
```

---

### 6. **Lowest Common Ancestor (LCA)**

**For BST**:
```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (p->val < root->val && q->val < root->val) {
        return lowestCommonAncestor(root->left, p, q);
    } else if (p->val > root->val && q->val > root->val) {
        return lowestCommonAncestor(root->right, p, q);
    } else {
        return root;
    }
}
```

**For Binary Tree**:
```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    
    TreeNode* left = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);
    
    if (left && right) return root;
    return left ? left : right;
}
```

---

### 7. **Tree DP**

**House Robber III**:
```cpp
std::pair<int, int> dfs(TreeNode* node) {
    if (!node) return {0, 0}; // {rob, not_rob}
    
    auto left = dfs(node->left);
    auto right = dfs(node->right);
    
    int rob = node->val + left.second + right.second;
    int not_rob = std::max(left.first, left.second) + 
                  std::max(right.first, right.second);
                  
    return {rob, not_rob};
}

int rob(TreeNode* root) {
    auto res = dfs(root);
    return std::max(res.first, res.second);
}
```

---

## Key Problems by Pattern

| Pattern | Problems |
|---------|----------|
| **Traversal** | LC 94, 144, 145, 102 |
| **BST** | LC 98, 230, 450, 235 |
| **Path** | LC 112, 113, 124, 543 |
| **Construction** | LC 105, 106, 297 |
| **LCA** | LC 235, 236 |
| **Tree DP** | LC 337, 968 |

---

[← Back to Main README](../README.md)
