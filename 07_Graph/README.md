# 🕸️ Graph - Complete Guide

## 📋 Overview

Graphs represent relationships between objects using vertices (nodes) and edges (connections).

**Types:**
- **Directed vs Undirected**: Edges have/don't have direction
- **Weighted vs Unweighted**: Edges have/don't have weights
- **Cyclic vs Acyclic**: Contains/doesn't contain cycles

**Representation:**
```cpp
// Adjacency List (most common)
std::unordered_map<int, std::vector<int>> graph = {
    {0, {1, 2}},
    {1, {0, 3}},
    {2, {0, 3}},
    {3, {1, 2}}
};

// Adjacency Matrix
std::vector<std::vector<int>> matrix = {
    {0, 1, 1, 0},
    {1, 0, 0, 1},
    {1, 0, 0, 1},
    {0, 1, 1, 0}
};
```

---

## Core Patterns

### 1. **DFS (Depth-First Search)**

**Recursive**:
```cpp
void dfs(std::unordered_map<int, std::vector<int>>& graph, int node, 
         std::unordered_set<int>& visited) {
    if (visited.count(node)) return;
    
    visited.insert(node);
    std::cout << node << std::endl;
    
    for (int neighbor : graph[node]) {
        dfs(graph, neighbor, visited);
    }
}
```

**Iterative**:
```cpp
void dfs_iterative(std::unordered_map<int, std::vector<int>>& graph, int start) {
    std::unordered_set<int> visited;
    std::stack<int> s;
    s.push(start);
    
    while (!s.empty()) {
        int node = s.top();
        s.pop();
        
        if (!visited.count(node)) {
            visited.insert(node);
            std::cout << node << std::endl;
            
            for (int neighbor : graph[node]) {
                if (!visited.count(neighbor)) {
                    s.push(neighbor);
                }
            }
        }
    }
}
```

**Time**: O(V + E) | **Space**: O(V)

---

### 2. **BFS (Breadth-First Search)**

```cpp
#include <queue>
#include <unordered_set>

void bfs(std::unordered_map<int, std::vector<int>>& graph, int start) {
    std::unordered_set<int> visited = {start};
    std::queue<int> q;
    q.push(start);
    
    while (!q.empty()) {
        int node = q.front();
        q.pop();
        std::cout << node << std::endl;
        
        for (int neighbor : graph[node]) {
            if (!visited.count(neighbor)) {
                visited.insert(neighbor);
                q.push(neighbor);
            }
        }
    }
}
```

**Time**: O(V + E) | **Space**: O(V)

**Use BFS for**:
- Shortest path (unweighted)
- Level order traversal
- Connected components

---

### 3. **Cycle Detection**

**Undirected Graph**:
```cpp
bool dfs(int node, int parent, std::unordered_map<int, std::vector<int>>& graph, 
         std::unordered_set<int>& visited) {
    visited.insert(node);
    
    for (int neighbor : graph[node]) {
        if (!visited.count(neighbor)) {
            if (dfs(neighbor, node, graph, visited)) return true;
        } else if (neighbor != parent) {
            return true;
        }
    }
    return false;
}

bool hasCycleUndirected(std::unordered_map<int, std::vector<int>>& graph) {
    std::unordered_set<int> visited;
    for (auto const& [node, _] : graph) {
        if (!visited.count(node)) {
            if (dfs(node, -1, graph, visited)) return true;
        }
    }
    return false;
}
```

**Directed Graph** (using colors):
```cpp
enum Color { WHITE, GRAY, BLACK };

bool dfs(int node, std::unordered_map<int, std::vector<int>>& graph, 
         std::unordered_map<int, Color>& color) {
    color[node] = GRAY;
    for (int neighbor : graph[node]) {
        if (color[neighbor] == GRAY) return true;
        if (color[neighbor] == WHITE && dfs(neighbor, graph, color)) return true;
    }
    color[node] = BLACK;
    return false;
}

bool hasCycleDirected(std::unordered_map<int, std::vector<int>>& graph) {
    std::unordered_map<int, Color> color;
    for (auto const& [node, _] : graph) color[node] = WHITE;
    
    for (auto const& [node, _] : graph) {
        if (color[node] == WHITE) {
            if (dfs(node, graph, color)) return true;
        }
    }
    return false;
}
```

---

### 4. **Topological Sort**

**DFS-based (Kahn's Algorithm)**:
```cpp
#include <queue>
#include <vector>

std::vector<int> topologicalSort(std::unordered_map<int, std::vector<int>>& graph, int n) {
    std::vector<int> indegree(n, 0);
    for (auto const& [node, neighbors] : graph) {
        for (int neighbor : neighbors) {
            indegree[neighbor]++;
        }
    }
    
    std::queue<int> q;
    for (int i = 0; i < n; i++) if (indegree[i] == 0) q.push(i);
    
    std::vector<int> result;
    while (!q.empty()) {
        int node = q.front(); q.pop();
        result.push_back(node);
        for (int neighbor : graph[node]) {
            indegree[neighbor]--;
            if (indegree[neighbor] == 0) q.push(neighbor);
        }
    }
    return result.size() == n ? result : std::vector<int>();
}
```

**Problems**: Course Schedule, Course Schedule II, Alien Dictionary

---

### 5. **Shortest Path - Dijkstra's Algorithm**

```cpp
#include <queue>
#include <vector>
#include <climits>
#include <unordered_map>

std::unordered_map<int, int> dijkstra(std::unordered_map<int, std::vector<std::pair<int, int>>>& graph, int start) {
    std::unordered_map<int, int> distances;
    for (auto const& [node, _] : graph) distances[node] = INT_MAX;
    distances[start] = 0;
    
    using pii = std::pair<int, int>;
    std::priority_queue<pii, std::vector<pii>, std::greater<pii>> pq;
    pq.push({0, start});
    
    while (!pq.empty()) {
        auto [curr_dist, node] = pq.top(); pq.pop();
        
        if (curr_dist > distances[node]) continue;
        
        for (auto [neighbor, weight] : graph[node]) {
            int distance = curr_dist + weight;
            if (distance < distances[neighbor]) {
                distances[neighbor] = distance;
                pq.push({distance, neighbor});
            }
        }
    }
    return distances;
}
```

**Time**: O((V + E) log V) with min heap

**Note**: Works only for **non-negative weights**

---

### 6. **Shortest Path - Bellman-Ford**

```cpp
std::vector<int> bellmanFord(std::vector<std::vector<int>>& edges, int V, int start) {
    std::vector<int> distances(V, INT_MAX);
    distances[start] = 0;
    
    for (int i = 0; i < V - 1; i++) {
        for (auto& edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            if (distances[u] != INT_MAX && distances[u] + w < distances[v]) {
                distances[v] = distances[u] + w;
            }
        }
    }
    
    for (auto& edge : edges) {
        int u = edge[0], v = edge[1], w = edge[2];
        if (distances[u] != INT_MAX && distances[u] + w < distances[v]) {
            return {}; // Negative cycle
        }
    }
    return distances;
}
```

**Time**: O(VE)

**Advantage**: Works with **negative weights**, detects negative cycles

---

### 7. **Union Find (Disjoint Set Union)**

```cpp
class UnionFind {
    std::vector<int> parent, rank;
public:
    UnionFind(int n) {
        parent.resize(n);
        for (int i = 0; i < n; i++) parent[i] = i;
        rank.resize(n, 0);
    }
    
    int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    
    bool unite(int x, int y) {
        int rootX = find(x);
        int rootY = find(y);
        if (rootX == rootY) return false;
        
        if (rank[rootX] < rank[rootY]) parent[rootX] = rootY;
        else if (rank[rootX] > rank[rootY]) parent[rootY] = rootX;
        else {
            parent[rootY] = rootX;
            rank[rootX]++;
        }
        return true;
    }
};
```

**Time**: O(α(n)) ≈ O(1) amortized

**Use cases**: Connected components, cycle detection, MST

---

### 8. **Minimum Spanning Tree - Kruskal's**

```cpp
std::pair<std::vector<std::vector<int>>, int> kruskal(std::vector<std::vector<int>>& edges, int n) {
    std::sort(edges.begin(), edges.end(), [](const std::vector<int>& a, const std::vector<int>& b) {
        return a[2] < b[2];
    });
    
    UnionFind uf(n);
    std::vector<std::vector<int>> mst;
    int totalWeight = 0;
    
    for (auto& edge : edges) {
        if (uf.unite(edge[0], edge[1])) {
            mst.push_back(edge);
            totalWeight += edge[2];
        }
    }
    return {mst, totalWeight};
}
```

**Time**: O(E log E)

---

### 9. **Minimum Spanning Tree - Prim's**

```cpp
#include <queue>
#include <vector>
#include <tuple>
#include <unordered_set>

std::vector<std::tuple<int, int, int>> prim(std::unordered_map<int, std::vector<std::pair<int, int>>>& graph, int start) {
    std::vector<std::tuple<int, int, int>> mst;
    std::unordered_set<int> visited = {start};
    
    using Edge = std::tuple<int, int, int>; // {weight, from, to}
    std::priority_queue<Edge, std::vector<Edge>, std::greater<Edge>> pq;
    
    for (auto& [neighbor, weight] : graph[start]) {
        pq.push({weight, start, neighbor});
    }
    
    while (!pq.empty()) {
        auto [weight, from, to] = pq.top(); pq.pop();
        if (visited.count(to)) continue;
        
        visited.insert(to);
        mst.push_back({from, to, weight});
        for (auto& [neighbor, w] : graph[to]) {
            if (!visited.count(neighbor)) pq.push({w, to, neighbor});
        }
    }
    return mst;
}
```

**Time**: O(E log V)

---

### 10. **Number of Islands (Grid DFS/BFS)**

```cpp
void dfs(int r, int c, int rows, int cols, std::vector<std::vector<char>>& grid) {
    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '0') return;
    
    grid[r][c] = '0'; // Mark as visited in-place
    dfs(r + 1, c, rows, cols, grid);
    dfs(r - 1, c, rows, cols, grid);
    dfs(r, c + 1, rows, cols, grid);
    dfs(r, c - 1, rows, cols, grid);
}

int numIslands(std::vector<std::vector<char>>& grid) {
    if (grid.empty()) return 0;
    int rows = grid.size(), cols = grid[0].size();
    int count = 0;
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] == '1') {
                count++;
                dfs(r, c, rows, cols, grid);
            }
        }
    }
    return count;
}
```

---

## Problem Categories

| Pattern | Key Problems |
|---------|--------------|
| **DFS/BFS** | LC 200, 133, 207, 210 |
| **Cycle Detection** | LC 207, 684 |
| **Topological Sort** | LC 210, 269 |
| **Shortest Path** | LC 743, 787, 1334 |
| **Union Find** | LC 684, 547, 721 |
| **MST** | LC 1135, 1584 |
| **Grid Problems** | LC 200, 695, 994 |

---

## Key Takeaways

1. **Use DFS for**: Pathfinding, cycle detection, topological sort
2. **Use BFS for**: Shortest path (unweighted), level order
3. **Use Dijkstra for**: Shortest path with non-negative weights
4. **Use Bellman-Ford for**: Negative weights, negative cycle detection
5. **Use Union Find for**: Dynamic connectivity, MST
6. **Grid = Graph**: Treat grid problems as graph problems

---

[← Back to Main README](../README.md)
