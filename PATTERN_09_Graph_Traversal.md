# PATTERN 9: Graph Traversal (DFS / BFS)

## Core Idea
- Graph = tree + visited control
- Manage state carefully to avoid infinite loops

## Mental Model
> "Kaun sa node dekha, kaun sa baaki hai?"

## What Interviewers Test
- Visited array ka discipline
- BFS vs DFS ka decision
- Cycles ko kaise handle karte ho
- **Graphs = tree problems in disguise. Panic nahi, structure chahiye.**

---

## Problems (15)

### 1. Number of Islands
**Hint:** DFS/BFS from each unvisited '1', mark connected as visited
**Pattern:** Connected components counting

### 2. Max Area of Island
**Hint:** DFS/BFS, count size of each component
**Pattern:** Connected component size

### 3. Rotting Oranges
**Hint:** Multi-source BFS, track time level by level
**Pattern:** Multi-source BFS with time tracking

### 4. Clone Graph
**Hint:** HashMap to store (original → clone), DFS/BFS to traverse
**Pattern:** Graph cloning with mapping

### 5. Course Schedule
**Hint:** Detect cycle in directed graph (topological sort)
**Pattern:** Cycle detection in directed graph

### 6. Course Schedule II
**Hint:** Topological sort using DFS or Kahn's algorithm
**Pattern:** Topological ordering

### 7. Pacific Atlantic Water Flow
**Hint:** Reverse thinking: BFS/DFS from oceans inward
**Pattern:** Reverse graph traversal

### 8. Surrounded Regions
**Hint:** DFS/BFS from border 'O's, mark safe, flip rest
**Pattern:** Border-first traversal

### 9. Word Ladder
**Hint:** BFS on word transformations, each word is a node
**Pattern:** Shortest path in unweighted graph

### 10. Keys and Rooms
**Hint:** DFS/BFS to visit rooms using available keys
**Pattern:** Reachability problem

### 11. All Paths From Source to Target
**Hint:** DFS with path tracking, backtracking
**Pattern:** Path enumeration

### 12. Network Delay Time
**Hint:** Dijkstra's algorithm for shortest path in weighted graph
**Pattern:** Single-source shortest path

### 13. Is Graph Bipartite?
**Hint:** BFS/DFS with 2-coloring, check for conflicts
**Pattern:** Graph coloring / bipartiteness check

### 14. Reorder Routes to Make All Paths Lead to City Zero
**Hint:** Build bidirectional graph, DFS/BFS from 0, count flips
**Pattern:** Directed graph analysis

### 15. Minimum Height Trees
**Hint:** Remove leaves iteratively (topological sort)
**Pattern:** Tree center finding

---

## Graph Traversal Types

### 1. DFS (Depth-First Search)
```python
def dfs(graph, start, visited):
    visited.add(start)
    
    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
```
**Use**: Path finding, cycle detection, topological sort

### 2. BFS (Breadth-First Search)
```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    queue = deque([start])
    
    while queue:
        node = queue.popleft()
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```
**Use**: Shortest path, level-by-level processing

### 3. Multi-Source BFS
```python
from collections import deque

def multi_source_bfs(graph, sources):
    visited = set(sources)
    queue = deque(sources)
    level = 0
    
    while queue:
        for _ in range(len(queue)):
            node = queue.popleft()
            
            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        level += 1
    
    return level
```
**Use**: Rotting oranges, 01 Matrix

### 4. Topological Sort (DFS-based)
```python
def topological_sort(graph, n):
    visited = set()
    result = []
    
    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)
        result.append(node)  # post-order
    
    for i in range(n):
        if i not in visited:
            dfs(i)
    
    return result[::-1]  # reverse
```
**Use**: Course schedule, task ordering

### 5. Topological Sort (Kahn's Algorithm - BFS)
```python
from collections import deque

def topological_sort_bfs(graph, n):
    in_degree = [0] * n
    for node in range(n):
        for neighbor in graph[node]:
            in_degree[neighbor] += 1
    
    queue = deque([i for i in range(n) if in_degree[i] == 0])
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        
        for neighbor in graph[node]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return result if len(result) == n else []  # cycle check
```

## Graph Representations

### 1. Adjacency List
```python
# Most common
graph = {
    0: [1, 2],
    1: [2],
    2: [3],
    3: []
}

# Or with defaultdict
from collections import defaultdict
graph = defaultdict(list)
```

### 2. Adjacency Matrix
```python
# For dense graphs
n = 4
graph = [[0] * n for _ in range(n)]
graph[0][1] = 1  # edge from 0 to 1
```

### 3. Edge List
```python
edges = [(0, 1), (1, 2), (2, 3)]

# Convert to adjacency list
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    # graph[v].append(u)  # for undirected
```

## Common Patterns

### Connected Components
```python
def count_components(graph, n):
    visited = set()
    count = 0
    
    def dfs(node):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs(neighbor)
    
    for i in range(n):
        if i not in visited:
            dfs(i)
            count += 1
    
    return count
```

### Cycle Detection (Undirected)
```python
def has_cycle(graph, n):
    visited = set()
    
    def dfs(node, parent):
        visited.add(node)
        for neighbor in graph[node]:
            if neighbor not in visited:
                if dfs(neighbor, node):
                    return True
            elif neighbor != parent:  # back edge
                return True
        return False
    
    for i in range(n):
        if i not in visited:
            if dfs(i, -1):
                return True
    return False
```

### Cycle Detection (Directed)
```python
def has_cycle_directed(graph, n):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n
    
    def dfs(node):
        color[node] = GRAY
        for neighbor in graph[node]:
            if color[neighbor] == GRAY:  # back edge
                return True
            if color[neighbor] == WHITE and dfs(neighbor):
                return True
        color[node] = BLACK
        return False
    
    for i in range(n):
        if color[i] == WHITE:
            if dfs(i):
                return True
    return False
```

### Shortest Path (Unweighted)
```python
def shortest_path(graph, start, end):
    from collections import deque
    queue = deque([(start, 0)])
    visited = {start}
    
    while queue:
        node, dist = queue.popleft()
        if node == end:
            return dist
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, dist + 1))
    
    return -1  # no path
```

## DFS vs BFS Decision

| Problem Type | Choice | Reason |
|-------------|--------|--------|
| Shortest path (unweighted) | BFS | Level-by-level guarantees shortest |
| All paths | DFS | Need backtracking |
| Connected components | Either | Both work equally well |
| Cycle detection | DFS | Easier state management |
| Topological sort | DFS or BFS | Both have clean implementations |
| Minimum steps | BFS | Shortest path variant |

## Common Mistakes
❌ Forgetting to mark visited before adding to queue (BFS)
❌ Not handling disconnected graphs
❌ Confusing directed vs undirected cycle detection
❌ Stack overflow in DFS (use iterative for large graphs)

## Pattern Recognition
🔍 Keywords for graphs:
- Connected → DFS/BFS
- Shortest path → BFS
- All paths → DFS with backtracking
- Dependencies → Topological sort
- Bipartite/2-coloring → BFS/DFS with coloring

## Practice Strategy
1. Problems 1-5: Master visited control
2. Problems 6-10: Understand cycle detection and topological sort
3. Problems 11-15: Optimize space (iterative DFS, in-place marking)
4. **Critical**: Always clarify if graph is directed or undirected