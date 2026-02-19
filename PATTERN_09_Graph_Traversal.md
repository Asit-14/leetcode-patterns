# PATTERN 9: Graph Traversal

## Core Idea
- BFS: shortest path, level-by-level exploration
- DFS: explore as deep as possible, detect cycles, connected components
- Both need "visited" tracking to avoid infinite loops

## Mental Model
> "Can I model this as nodes and edges? Then BFS/DFS."

---

## Problems (15)

### 1. Number of Islands
**Hint:** DFS/BFS from each '1', mark visited, count components
**Pattern:** Connected component counting

#### ✅ Solution 1: BFS
**Approach:** For each unvisited '1', BFS to mark the entire island.

```java
import java.util.*;

class Solution {
    public int numIslands(char[][] grid) {
        int count = 0;
        int rows = grid.length, cols = grid[0].length;
        
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (grid[i][j] == '1') {
                    count++;
                    bfs(grid, i, j, rows, cols);
                }
            }
        }
        
        return count;
    }
    
    private void bfs(char[][] grid, int r, int c, int rows, int cols) {
        Queue<int[]> queue = new LinkedList<>();
        queue.offer(new int[]{r, c});
        grid[r][c] = '0';
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            for (int[] d : dirs) {
                int nr = cell[0] + d[0], nc = cell[1] + d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == '1') {
                    grid[nr][nc] = '0';
                    queue.offer(new int[]{nr, nc});
                }
            }
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(m × n) — queue in worst case

#### ✅ Solution 2: DFS
**Approach:** For each '1', DFS recursively to mark all connected land as visited.

```java
class Solution {
    public int numIslands(char[][] grid) {
        int count = 0;
        
        for (int i = 0; i < grid.length; i++) {
            for (int j = 0; j < grid[0].length; j++) {
                if (grid[i][j] == '1') {
                    count++;
                    dfs(grid, i, j);
                }
            }
        }
        
        return count;
    }
    
    private void dfs(char[][] grid, int r, int c) {
        if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1')
            return;
        
        grid[r][c] = '0';   // mark visited
        dfs(grid, r + 1, c);
        dfs(grid, r - 1, c);
        dfs(grid, r, c + 1);
        dfs(grid, r, c - 1);
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(m × n) — recursion stack worst case

---

### 2. Clone Graph
**Hint:** BFS/DFS with HashMap (old → clone)
**Pattern:** Graph cloning with visited map

#### ✅ Solution 1: BFS
**Approach:** BFS from the start node. Map old → clone. For each neighbor, clone if not seen.

```java
import java.util.*;

class Solution {
    public Node cloneGraph(Node node) {
        if (node == null) return null;
        
        Map<Node, Node> map = new HashMap<>();
        map.put(node, new Node(node.val));
        Queue<Node> queue = new LinkedList<>();
        queue.offer(node);
        
        while (!queue.isEmpty()) {
            Node curr = queue.poll();
            for (Node neighbor : curr.neighbors) {
                if (!map.containsKey(neighbor)) {
                    map.put(neighbor, new Node(neighbor.val));
                    queue.offer(neighbor);
                }
                map.get(curr).neighbors.add(map.get(neighbor));
            }
        }
        
        return map.get(node);
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V)

#### ✅ Solution 2: DFS
**Approach:** Recursive DFS. Clone node, store in map, recurse on neighbors.

```java
import java.util.*;

class Solution {
    Map<Node, Node> map = new HashMap<>();
    
    public Node cloneGraph(Node node) {
        if (node == null) return null;
        if (map.containsKey(node)) return map.get(node);
        
        Node clone = new Node(node.val);
        map.put(node, clone);
        
        for (Node neighbor : node.neighbors) {
            clone.neighbors.add(cloneGraph(neighbor));
        }
        
        return clone;
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V)

---

### 3. Course Schedule (Cycle Detection)
**Hint:** Detect cycle in directed graph using topological sort or DFS coloring
**Pattern:** Topological sort / cycle detection

#### ✅ Solution 1: DFS with Coloring
**Approach:** Use three states: unvisited (0), in-progress (1), done (2). A cycle exists if we visit an in-progress node.

```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) graph.add(new ArrayList<>());
        for (int[] pre : prerequisites) graph.get(pre[0]).add(pre[1]);
        
        int[] state = new int[numCourses];   // 0=unvisited, 1=in-progress, 2=done
        
        for (int i = 0; i < numCourses; i++) {
            if (hasCycle(graph, i, state)) return false;
        }
        
        return true;
    }
    
    private boolean hasCycle(List<List<Integer>> graph, int node, int[] state) {
        if (state[node] == 1) return true;    // cycle!
        if (state[node] == 2) return false;   // already processed
        
        state[node] = 1;
        for (int neighbor : graph.get(node)) {
            if (hasCycle(graph, neighbor, state)) return true;
        }
        state[node] = 2;
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V + E)

#### ✅ Solution 2: BFS (Kahn's Algorithm)
**Approach:** Compute in-degrees. Start with nodes having in-degree 0. Process and reduce neighbors' in-degree. If all nodes processed, no cycle.

```java
import java.util.*;

class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<List<Integer>> graph = new ArrayList<>();
        int[] inDegree = new int[numCourses];
        
        for (int i = 0; i < numCourses; i++) graph.add(new ArrayList<>());
        for (int[] pre : prerequisites) {
            graph.get(pre[1]).add(pre[0]);
            inDegree[pre[0]]++;
        }
        
        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) queue.offer(i);
        }
        
        int processed = 0;
        while (!queue.isEmpty()) {
            int course = queue.poll();
            processed++;
            for (int next : graph.get(course)) {
                inDegree[next]--;
                if (inDegree[next] == 0) queue.offer(next);
            }
        }
        
        return processed == numCourses;
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V + E)

---

### 4. Course Schedule II (Topological Order)
**Hint:** Same as Course Schedule, but return the order
**Pattern:** Topological sort with order collection

#### ✅ Solution 1: DFS Post-Order
**Approach:** DFS with cycle detection. Add to result in reverse post-order.

```java
import java.util.*;

class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) graph.add(new ArrayList<>());
        for (int[] pre : prerequisites) graph.get(pre[0]).add(pre[1]);
        
        int[] state = new int[numCourses];
        List<Integer> order = new ArrayList<>();
        
        for (int i = 0; i < numCourses; i++) {
            if (hasCycle(graph, i, state, order)) return new int[0];
        }
        
        return order.stream().mapToInt(i -> i).toArray();
    }
    
    private boolean hasCycle(List<List<Integer>> graph, int node, int[] state, List<Integer> order) {
        if (state[node] == 1) return true;
        if (state[node] == 2) return false;
        
        state[node] = 1;
        for (int neighbor : graph.get(node)) {
            if (hasCycle(graph, neighbor, state, order)) return true;
        }
        state[node] = 2;
        order.add(node);
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V + E)

#### ✅ Solution 2: BFS (Kahn's)
**Approach:** Same as BFS Course Schedule, but collect nodes in processing order.

```java
import java.util.*;

class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> graph = new ArrayList<>();
        int[] inDegree = new int[numCourses];
        
        for (int i = 0; i < numCourses; i++) graph.add(new ArrayList<>());
        for (int[] pre : prerequisites) {
            graph.get(pre[1]).add(pre[0]);
            inDegree[pre[0]]++;
        }
        
        Queue<Integer> queue = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) {
            if (inDegree[i] == 0) queue.offer(i);
        }
        
        int[] result = new int[numCourses];
        int idx = 0;
        
        while (!queue.isEmpty()) {
            int course = queue.poll();
            result[idx++] = course;
            for (int next : graph.get(course)) {
                inDegree[next]--;
                if (inDegree[next] == 0) queue.offer(next);
            }
        }
        
        return idx == numCourses ? result : new int[0];
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V + E)

---

### 5. Rotting Oranges
**Hint:** Multi-source BFS from all rotten oranges simultaneously
**Pattern:** Multi-source BFS

#### ✅ Solution 1: Simulation (Repeated Scans)
**Approach:** Each minute, scan the entire grid and rot adjacent fresh oranges. Repeat until no change.

```java
class Solution {
    public int orangesRotting(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        int minutes = 0;
        boolean changed = true;
        
        while (changed) {
            changed = false;
            int[][] next = new int[rows][cols];
            for (int i = 0; i < rows; i++) System.arraycopy(grid[i], 0, next[i], 0, cols);
            
            for (int i = 0; i < rows; i++) {
                for (int j = 0; j < cols; j++) {
                    if (grid[i][j] == 2) {
                        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
                        for (int[] d : dirs) {
                            int ni = i + d[0], nj = j + d[1];
                            if (ni >= 0 && ni < rows && nj >= 0 && nj < cols && next[ni][nj] == 1) {
                                next[ni][nj] = 2;
                                changed = true;
                            }
                        }
                    }
                }
            }
            
            if (changed) { grid = next; minutes++; }
        }
        
        for (int[] row : grid) for (int c : row) if (c == 1) return -1;
        return minutes;
    }
}
```

**Complexity:**
- ⏱ Time: O((m × n)²)
- 💾 Space: O(m × n)

#### ✅ Solution 2: Multi-Source BFS
**Approach:** Add all rotten oranges to the queue initially. BFS level by level. Each level = 1 minute.

```java
import java.util.*;

class Solution {
    public int orangesRotting(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        Queue<int[]> queue = new LinkedList<>();
        int fresh = 0;
        
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (grid[i][j] == 2) queue.offer(new int[]{i, j});
                else if (grid[i][j] == 1) fresh++;
            }
        }
        
        if (fresh == 0) return 0;
        
        int minutes = 0;
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            boolean rotted = false;
            
            for (int i = 0; i < size; i++) {
                int[] cell = queue.poll();
                for (int[] d : dirs) {
                    int nr = cell[0] + d[0], nc = cell[1] + d[1];
                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        fresh--;
                        queue.offer(new int[]{nr, nc});
                        rotted = true;
                    }
                }
            }
            
            if (rotted) minutes++;
        }
        
        return fresh == 0 ? minutes : -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(m × n)

---

### 6. Pacific Atlantic Water Flow
**Hint:** BFS/DFS from ocean borders inward, find intersection
**Pattern:** Reverse BFS/DFS from borders

#### ✅ Solution 1: DFS from Each Cell (Brute Force)
**Approach:** For each cell, DFS to check if water can reach both oceans.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        List<List<Integer>> result = new ArrayList<>();
        int rows = heights.length, cols = heights[0].length;
        
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                boolean[] oceans = new boolean[2];
                boolean[][] visited = new boolean[rows][cols];
                dfsCheck(heights, i, j, visited, oceans, rows, cols);
                if (oceans[0] && oceans[1]) result.add(Arrays.asList(i, j));
            }
        }
        return result;
    }
    
    private void dfsCheck(int[][] h, int r, int c, boolean[][] visited, boolean[] oceans, int rows, int cols) {
        if (r < 0 || c < 0) { oceans[0] = true; return; }
        if (r >= rows || c >= cols) { oceans[1] = true; return; }
        if (visited[r][c]) return;
        visited[r][c] = true;
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        for (int[] d : dirs) {
            int nr = r + d[0], nc = c + d[1];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || h[nr][nc] <= h[r][c]) {
                dfsCheck(h, nr, nc, visited, oceans, rows, cols);
            }
        }
    }
}
```

**Complexity:**
- ⏱ Time: O((m×n)²)
- 💾 Space: O(m×n)

#### ✅ Solution 2: Reverse DFS from Borders
**Approach:** DFS from Pacific border inward (mark cells that can reach Pacific). DFS from Atlantic border inward. Cells in both sets can reach both oceans.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        int rows = heights.length, cols = heights[0].length;
        boolean[][] pacific = new boolean[rows][cols];
        boolean[][] atlantic = new boolean[rows][cols];
        
        for (int i = 0; i < rows; i++) {
            dfs(heights, i, 0, pacific, Integer.MIN_VALUE);
            dfs(heights, i, cols - 1, atlantic, Integer.MIN_VALUE);
        }
        for (int j = 0; j < cols; j++) {
            dfs(heights, 0, j, pacific, Integer.MIN_VALUE);
            dfs(heights, rows - 1, j, atlantic, Integer.MIN_VALUE);
        }
        
        List<List<Integer>> result = new ArrayList<>();
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (pacific[i][j] && atlantic[i][j]) result.add(Arrays.asList(i, j));
            }
        }
        return result;
    }
    
    private void dfs(int[][] heights, int r, int c, boolean[][] visited, int prevHeight) {
        if (r < 0 || r >= heights.length || c < 0 || c >= heights[0].length) return;
        if (visited[r][c] || heights[r][c] < prevHeight) return;
        
        visited[r][c] = true;
        dfs(heights, r + 1, c, visited, heights[r][c]);
        dfs(heights, r - 1, c, visited, heights[r][c]);
        dfs(heights, r, c + 1, visited, heights[r][c]);
        dfs(heights, r, c - 1, visited, heights[r][c]);
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(m × n)

---

### 7. Surrounded Regions
**Hint:** DFS from border 'O's — mark them safe, flip the rest
**Pattern:** Border DFS/BFS

#### ✅ Solution 1: Mark and Flip
**Approach:** DFS from all border 'O's, mark as safe. Then flip remaining 'O' → 'X' and safe → 'O'.

```java
class Solution {
    public void solve(char[][] board) {
        int rows = board.length, cols = board[0].length;
        
        // Mark border-connected Os as safe
        for (int i = 0; i < rows; i++) {
            if (board[i][0] == 'O') dfs(board, i, 0);
            if (board[i][cols-1] == 'O') dfs(board, i, cols-1);
        }
        for (int j = 0; j < cols; j++) {
            if (board[0][j] == 'O') dfs(board, 0, j);
            if (board[rows-1][j] == 'O') dfs(board, rows-1, j);
        }
        
        // Flip: O→X (surrounded), S→O (safe)
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (board[i][j] == 'O') board[i][j] = 'X';
                else if (board[i][j] == 'S') board[i][j] = 'O';
            }
        }
    }
    
    private void dfs(char[][] board, int r, int c) {
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length || board[r][c] != 'O') return;
        board[r][c] = 'S';
        dfs(board, r+1, c); dfs(board, r-1, c); dfs(board, r, c+1); dfs(board, r, c-1);
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(m × n) — recursion stack

#### ✅ Solution 2: BFS from Borders
**Approach:** Same logic with BFS instead of DFS.

```java
import java.util.*;

class Solution {
    public void solve(char[][] board) {
        int rows = board.length, cols = board[0].length;
        Queue<int[]> queue = new LinkedList<>();
        
        for (int i = 0; i < rows; i++) {
            if (board[i][0] == 'O') { board[i][0] = 'S'; queue.offer(new int[]{i, 0}); }
            if (board[i][cols-1] == 'O') { board[i][cols-1] = 'S'; queue.offer(new int[]{i, cols-1}); }
        }
        for (int j = 0; j < cols; j++) {
            if (board[0][j] == 'O') { board[0][j] = 'S'; queue.offer(new int[]{0, j}); }
            if (board[rows-1][j] == 'O') { board[rows-1][j] = 'S'; queue.offer(new int[]{rows-1, j}); }
        }
        
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            for (int[] d : dirs) {
                int nr = cell[0]+d[0], nc = cell[1]+d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && board[nr][nc] == 'O') {
                    board[nr][nc] = 'S';
                    queue.offer(new int[]{nr, nc});
                }
            }
        }
        
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++) {
                if (board[i][j] == 'O') board[i][j] = 'X';
                else if (board[i][j] == 'S') board[i][j] = 'O';
            }
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(m × n)

---

### 8. Word Ladder
**Hint:** BFS, each level change one character, find shortest transformation
**Pattern:** BFS shortest path in implicit graph

#### ✅ Solution 1: BFS with All Transformations
**Approach:** BFS from beginWord. For each word, try all 26 character substitutions at each position. If the result is in the word list, add to queue.

```java
import java.util.*;

class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);
        if (!wordSet.contains(endWord)) return 0;
        
        Queue<String> queue = new LinkedList<>();
        queue.offer(beginWord);
        Set<String> visited = new HashSet<>();
        visited.add(beginWord);
        int level = 1;
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                String word = queue.poll();
                char[] chars = word.toCharArray();
                
                for (int j = 0; j < chars.length; j++) {
                    char original = chars[j];
                    for (char c = 'a'; c <= 'z'; c++) {
                        if (c == original) continue;
                        chars[j] = c;
                        String newWord = String.valueOf(chars);
                        
                        if (newWord.equals(endWord)) return level + 1;
                        if (wordSet.contains(newWord) && !visited.contains(newWord)) {
                            visited.add(newWord);
                            queue.offer(newWord);
                        }
                    }
                    chars[j] = original;
                }
            }
            level++;
        }
        
        return 0;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × m × 26) — n words, m length each
- 💾 Space: O(n)

#### ✅ Solution 2: Bidirectional BFS
**Approach:** BFS from both beginWord and endWord simultaneously. When frontiers meet, we've found the shortest path.

```java
import java.util.*;

class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);
        if (!wordSet.contains(endWord)) return 0;
        
        Set<String> front = new HashSet<>(), back = new HashSet<>(), visited = new HashSet<>();
        front.add(beginWord);
        back.add(endWord);
        int level = 1;
        
        while (!front.isEmpty() && !back.isEmpty()) {
            if (front.size() > back.size()) { Set<String> temp = front; front = back; back = temp; }
            
            Set<String> nextFront = new HashSet<>();
            for (String word : front) {
                char[] chars = word.toCharArray();
                for (int i = 0; i < chars.length; i++) {
                    char orig = chars[i];
                    for (char c = 'a'; c <= 'z'; c++) {
                        chars[i] = c;
                        String newWord = String.valueOf(chars);
                        if (back.contains(newWord)) return level + 1;
                        if (wordSet.contains(newWord) && !visited.contains(newWord)) {
                            nextFront.add(newWord);
                            visited.add(newWord);
                        }
                    }
                    chars[i] = orig;
                }
            }
            front = nextFront;
            level++;
        }
        
        return 0;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × m × 26) — but faster in practice
- 💾 Space: O(n)

---

### 9. Walls and Gates
**Hint:** Multi-source BFS from all gates
**Pattern:** Multi-source BFS

#### ✅ Solution 1: BFS from Each Gate
**Approach:** For each gate, BFS to update distances.

```java
import java.util.*;

class Solution {
    public void wallsAndGates(int[][] rooms) {
        int rows = rooms.length, cols = rooms[0].length;
        
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) {
                if (rooms[i][j] == 0) {
                    bfs(rooms, i, j, rows, cols);
                }
            }
        }
    }
    
    private void bfs(int[][] rooms, int r, int c, int rows, int cols) {
        Queue<int[]> queue = new LinkedList<>();
        queue.offer(new int[]{r, c});
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            for (int[] d : dirs) {
                int nr = cell[0]+d[0], nc = cell[1]+d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && 
                    rooms[nr][nc] > rooms[cell[0]][cell[1]] + 1) {
                    rooms[nr][nc] = rooms[cell[0]][cell[1]] + 1;
                    queue.offer(new int[]{nr, nc});
                }
            }
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(g × m × n) — g gates
- 💾 Space: O(m × n)

#### ✅ Solution 2: Multi-Source BFS (All Gates at Once)
**Approach:** Add all gates to queue initially. BFS level by level — each level is distance + 1.

```java
import java.util.*;

class Solution {
    public void wallsAndGates(int[][] rooms) {
        int rows = rooms.length, cols = rooms[0].length;
        Queue<int[]> queue = new LinkedList<>();
        
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                if (rooms[i][j] == 0) queue.offer(new int[]{i, j});
        
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            for (int[] d : dirs) {
                int nr = cell[0]+d[0], nc = cell[1]+d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && rooms[nr][nc] == Integer.MAX_VALUE) {
                    rooms[nr][nc] = rooms[cell[0]][cell[1]] + 1;
                    queue.offer(new int[]{nr, nc});
                }
            }
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n) — each cell visited once
- 💾 Space: O(m × n)

---

### 10. Graph Valid Tree
**Hint:** A tree has n-1 edges and is connected (no cycles)
**Pattern:** Union-Find or DFS connectivity + edge count

#### ✅ Solution 1: DFS + Edge Count
**Approach:** A graph is a valid tree if it has n-1 edges and is connected.

```java
import java.util.*;

class Solution {
    public boolean validTree(int n, int[][] edges) {
        if (edges.length != n - 1) return false;   // tree must have n-1 edges
        
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int[] e : edges) {
            graph.get(e[0]).add(e[1]);
            graph.get(e[1]).add(e[0]);
        }
        
        boolean[] visited = new boolean[n];
        dfs(graph, 0, visited);
        
        for (boolean v : visited) if (!v) return false;   // check connected
        return true;
    }
    
    private void dfs(List<List<Integer>> graph, int node, boolean[] visited) {
        visited[node] = true;
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) dfs(graph, neighbor, visited);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V + E)

#### ✅ Solution 2: Union-Find
**Approach:** For each edge, union the two nodes. If they're already in the same set, there's a cycle. At end, check one component.

```java
class Solution {
    int[] parent, rank;
    
    public boolean validTree(int n, int[][] edges) {
        if (edges.length != n - 1) return false;
        
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
        
        for (int[] e : edges) {
            if (!union(e[0], e[1])) return false;   // cycle detected
        }
        
        return true;
    }
    
    private int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    
    private boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;   // already connected → cycle
        if (rank[px] < rank[py]) parent[px] = py;
        else if (rank[px] > rank[py]) parent[py] = px;
        else { parent[py] = px; rank[px]++; }
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × α(n)) ≈ O(n) — nearly constant with path compression
- 💾 Space: O(n)

---

### 11. Number of Connected Components
**Hint:** DFS/BFS from each unvisited node, count components
**Pattern:** Connected components (Union-Find or DFS)

#### ✅ Solution 1: DFS
**Approach:** For each unvisited node, DFS to mark its component.

```java
import java.util.*;

class Solution {
    public int countComponents(int n, int[][] edges) {
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int[] e : edges) {
            graph.get(e[0]).add(e[1]);
            graph.get(e[1]).add(e[0]);
        }
        
        boolean[] visited = new boolean[n];
        int count = 0;
        
        for (int i = 0; i < n; i++) {
            if (!visited[i]) {
                count++;
                dfs(graph, i, visited);
            }
        }
        
        return count;
    }
    
    private void dfs(List<List<Integer>> graph, int node, boolean[] visited) {
        visited[node] = true;
        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) dfs(graph, neighbor, visited);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(V + E)
- 💾 Space: O(V + E)

#### ✅ Solution 2: Union-Find
**Approach:** Start with n components. Each successful union reduces count by 1.

```java
class Solution {
    int[] parent, rank;
    
    public int countComponents(int n, int[][] edges) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
        
        int components = n;
        for (int[] e : edges) {
            if (union(e[0], e[1])) components--;
        }
        
        return components;
    }
    
    private int find(int x) {
        if (parent[x] != x) parent[x] = find(parent[x]);
        return parent[x];
    }
    
    private boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;
        if (rank[px] < rank[py]) parent[px] = py;
        else if (rank[px] > rank[py]) parent[py] = px;
        else { parent[py] = px; rank[px]++; }
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(E × α(n))
- 💾 Space: O(n)

---

### 12. Shortest Path in Binary Matrix
**Hint:** BFS from (0,0), 8-directional movement
**Pattern:** BFS shortest path

#### ✅ Solution 1: BFS (8-Directional)
**Approach:** Standard BFS from top-left to bottom-right, moving in 8 directions.

```java
import java.util.*;

class Solution {
    public int shortestPathBinaryMatrix(int[][] grid) {
        int n = grid.length;
        if (grid[0][0] == 1 || grid[n-1][n-1] == 1) return -1;
        
        Queue<int[]> queue = new LinkedList<>();
        queue.offer(new int[]{0, 0, 1});
        grid[0][0] = 1;
        
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0},{1,1},{1,-1},{-1,1},{-1,-1}};
        
        while (!queue.isEmpty()) {
            int[] cell = queue.poll();
            int r = cell[0], c = cell[1], dist = cell[2];
            
            if (r == n-1 && c == n-1) return dist;
            
            for (int[] d : dirs) {
                int nr = r+d[0], nc = c+d[1];
                if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 0) {
                    grid[nr][nc] = 1;
                    queue.offer(new int[]{nr, nc, dist + 1});
                }
            }
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(n²)

#### ✅ Solution 2: BFS with Level-by-Level
**Approach:** Same BFS but processing level by level for cleaner distance tracking.

```java
import java.util.*;

class Solution {
    public int shortestPathBinaryMatrix(int[][] grid) {
        int n = grid.length;
        if (grid[0][0] == 1 || grid[n-1][n-1] == 1) return -1;
        
        Queue<int[]> queue = new LinkedList<>();
        queue.offer(new int[]{0, 0});
        grid[0][0] = 1;
        int dist = 1;
        
        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0},{1,1},{1,-1},{-1,1},{-1,-1}};
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                int[] cell = queue.poll();
                if (cell[0] == n-1 && cell[1] == n-1) return dist;
                
                for (int[] d : dirs) {
                    int nr = cell[0]+d[0], nc = cell[1]+d[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n && grid[nr][nc] == 0) {
                        grid[nr][nc] = 1;
                        queue.offer(new int[]{nr, nc});
                    }
                }
            }
            dist++;
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(n²)

---

### 13. Minimum Height Trees
**Hint:** Trim leaves layer by layer until 1-2 nodes remain
**Pattern:** Topological peeling (leaf trimming)

#### ✅ Solution 1: BFS from Every Node (Brute Force)
**Approach:** Run BFS from each node to find max distance. Return nodes with minimum max distance.

```java
import java.util.*;

class Solution {
    public List<Integer> findMinHeightTrees(int n, int[][] edges) {
        if (n == 1) return Arrays.asList(0);
        
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) graph.add(new ArrayList<>());
        for (int[] e : edges) {
            graph.get(e[0]).add(e[1]);
            graph.get(e[1]).add(e[0]);
        }
        
        int minHeight = n;
        int[] heights = new int[n];
        
        for (int i = 0; i < n; i++) {
            heights[i] = bfsHeight(graph, i, n);
            minHeight = Math.min(minHeight, heights[i]);
        }
        
        List<Integer> result = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if (heights[i] == minHeight) result.add(i);
        }
        return result;
    }
    
    private int bfsHeight(List<List<Integer>> graph, int root, int n) {
        Queue<Integer> queue = new LinkedList<>();
        boolean[] visited = new boolean[n];
        queue.offer(root);
        visited[root] = true;
        int height = 0;
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {
                int node = queue.poll();
                for (int neighbor : graph.get(node)) {
                    if (!visited[neighbor]) { visited[neighbor] = true; queue.offer(neighbor); }
                }
            }
            height++;
        }
        return height - 1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(n)

#### ✅ Solution 2: Leaf Trimming
**Approach:** Remove leaves layer by layer. The last 1-2 remaining nodes are the roots of minimum height trees.

```java
import java.util.*;

class Solution {
    public List<Integer> findMinHeightTrees(int n, int[][] edges) {
        if (n == 1) return Arrays.asList(0);
        
        List<Set<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < n; i++) graph.add(new HashSet<>());
        for (int[] e : edges) {
            graph.get(e[0]).add(e[1]);
            graph.get(e[1]).add(e[0]);
        }
        
        List<Integer> leaves = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if (graph.get(i).size() == 1) leaves.add(i);
        }
        
        int remaining = n;
        while (remaining > 2) {
            remaining -= leaves.size();
            List<Integer> newLeaves = new ArrayList<>();
            
            for (int leaf : leaves) {
                int neighbor = graph.get(leaf).iterator().next();
                graph.get(neighbor).remove(leaf);
                if (graph.get(neighbor).size() == 1) newLeaves.add(neighbor);
            }
            
            leaves = newLeaves;
        }
        
        return leaves;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

---

### 14. Accounts Merge
**Hint:** Union-Find or DFS on email graph
**Pattern:** Union-Find with string mapping

#### ✅ Solution 1: DFS on Email Graph
**Approach:** Build graph connecting emails. DFS to find connected components.

```java
import java.util.*;

class Solution {
    public List<List<String>> accountsMerge(List<List<String>> accounts) {
        Map<String, Set<String>> graph = new HashMap<>();
        Map<String, String> emailToName = new HashMap<>();
        
        for (List<String> account : accounts) {
            String name = account.get(0);
            for (int i = 1; i < account.size(); i++) {
                emailToName.put(account.get(i), name);
                graph.computeIfAbsent(account.get(i), k -> new HashSet<>());
                if (i > 1) {
                    graph.get(account.get(1)).add(account.get(i));
                    graph.get(account.get(i)).add(account.get(1));
                }
            }
        }
        
        Set<String> visited = new HashSet<>();
        List<List<String>> result = new ArrayList<>();
        
        for (String email : graph.keySet()) {
            if (!visited.contains(email)) {
                List<String> component = new ArrayList<>();
                dfs(graph, email, visited, component);
                Collections.sort(component);
                component.add(0, emailToName.get(email));
                result.add(component);
            }
        }
        
        return result;
    }
    
    private void dfs(Map<String, Set<String>> graph, String email, Set<String> visited, List<String> component) {
        visited.add(email);
        component.add(email);
        for (String neighbor : graph.getOrDefault(email, new HashSet<>())) {
            if (!visited.contains(neighbor)) dfs(graph, neighbor, visited, component);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k × log(n × k)) — sorting emails
- 💾 Space: O(n × k)

#### ✅ Solution 2: Union-Find
**Approach:** Map each email to an ID. Union emails within the same account. Group by root parent.

```java
import java.util.*;

class Solution {
    Map<String, String> parent = new HashMap<>();
    
    public List<List<String>> accountsMerge(List<List<String>> accounts) {
        Map<String, String> emailToName = new HashMap<>();
        
        for (List<String> account : accounts) {
            String name = account.get(0);
            for (int i = 1; i < account.size(); i++) {
                emailToName.put(account.get(i), name);
                parent.putIfAbsent(account.get(i), account.get(i));
                if (i > 1) union(account.get(1), account.get(i));
            }
        }
        
        Map<String, TreeSet<String>> groups = new HashMap<>();
        for (String email : parent.keySet()) {
            String root = find(email);
            groups.computeIfAbsent(root, k -> new TreeSet<>()).add(email);
        }
        
        List<List<String>> result = new ArrayList<>();
        for (Map.Entry<String, TreeSet<String>> entry : groups.entrySet()) {
            List<String> merged = new ArrayList<>(entry.getValue());
            merged.add(0, emailToName.get(entry.getKey()));
            result.add(merged);
        }
        
        return result;
    }
    
    private String find(String x) {
        if (!parent.get(x).equals(x)) parent.put(x, find(parent.get(x)));
        return parent.get(x);
    }
    
    private void union(String x, String y) {
        String px = find(x), py = find(y);
        if (!px.equals(py)) parent.put(px, py);
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k × α(n×k))
- 💾 Space: O(n × k)

---

### 15. Alien Dictionary
**Hint:** Build directed graph from adjacent word pairs, topological sort
**Pattern:** Topological sort on character graph

#### ✅ Solution 1: DFS Topological Sort
**Approach:** Compare adjacent words to build edges. DFS topological sort with cycle detection.

```java
import java.util.*;

class Solution {
    public String alienOrder(String[] words) {
        Map<Character, Set<Character>> graph = new HashMap<>();
        Map<Character, Integer> state = new HashMap<>();   // 0=unvisited, 1=in-progress, 2=done
        
        for (String word : words)
            for (char c : word.toCharArray())
                graph.putIfAbsent(c, new HashSet<>());
        
        for (int i = 0; i < words.length - 1; i++) {
            String w1 = words[i], w2 = words[i + 1];
            if (w1.length() > w2.length() && w1.startsWith(w2)) return "";
            for (int j = 0; j < Math.min(w1.length(), w2.length()); j++) {
                if (w1.charAt(j) != w2.charAt(j)) {
                    graph.get(w1.charAt(j)).add(w2.charAt(j));
                    break;
                }
            }
        }
        
        StringBuilder result = new StringBuilder();
        for (char c : graph.keySet()) state.put(c, 0);
        
        for (char c : graph.keySet()) {
            if (state.get(c) == 0 && hasCycle(graph, c, state, result)) return "";
        }
        
        return result.reverse().toString();
    }
    
    private boolean hasCycle(Map<Character, Set<Character>> graph, char c, Map<Character, Integer> state, StringBuilder result) {
        if (state.get(c) == 1) return true;
        if (state.get(c) == 2) return false;
        state.put(c, 1);
        for (char neighbor : graph.getOrDefault(c, new HashSet<>())) {
            if (hasCycle(graph, neighbor, state, result)) return true;
        }
        state.put(c, 2);
        result.append(c);
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(C) — total characters across all words
- 💾 Space: O(U + E) — unique chars + edges

#### ✅ Solution 2: BFS (Kahn's Algorithm)
**Approach:** Build graph and in-degrees from adjacent word comparisons. BFS topological sort.

```java
import java.util.*;

class Solution {
    public String alienOrder(String[] words) {
        Map<Character, Set<Character>> graph = new HashMap<>();
        Map<Character, Integer> inDegree = new HashMap<>();
        
        for (String word : words)
            for (char c : word.toCharArray()) {
                graph.putIfAbsent(c, new HashSet<>());
                inDegree.putIfAbsent(c, 0);
            }
        
        for (int i = 0; i < words.length - 1; i++) {
            String w1 = words[i], w2 = words[i + 1];
            if (w1.length() > w2.length() && w1.startsWith(w2)) return "";
            for (int j = 0; j < Math.min(w1.length(), w2.length()); j++) {
                if (w1.charAt(j) != w2.charAt(j)) {
                    if (graph.get(w1.charAt(j)).add(w2.charAt(j))) {
                        inDegree.put(w2.charAt(j), inDegree.get(w2.charAt(j)) + 1);
                    }
                    break;
                }
            }
        }
        
        Queue<Character> queue = new LinkedList<>();
        for (char c : inDegree.keySet()) {
            if (inDegree.get(c) == 0) queue.offer(c);
        }
        
        StringBuilder result = new StringBuilder();
        while (!queue.isEmpty()) {
            char c = queue.poll();
            result.append(c);
            for (char neighbor : graph.get(c)) {
                inDegree.put(neighbor, inDegree.get(neighbor) - 1);
                if (inDegree.get(neighbor) == 0) queue.offer(neighbor);
            }
        }
        
        return result.length() == inDegree.size() ? result.toString() : "";
    }
}
```

**Complexity:**
- ⏱ Time: O(C)
- 💾 Space: O(U + E)

---

## Common Mistakes
❌ Forgetting visited set → infinite loops
❌ Not marking as visited BEFORE adding to queue (causes duplicates)
❌ Confusing directed vs undirected edges
❌ Missing edge cases (disconnected components, self-loops)

## Decision Tree
1. **Shortest path (unweighted)?** → BFS
2. **Connected components?** → DFS or Union-Find
3. **Cycle detection?** → DFS coloring or topological sort
4. **Dependency ordering?** → Topological sort (Kahn's or DFS)

## Practice Strategy
1. Problems 1-5: Grid-based BFS/DFS
2. Problems 6-10: Graph properties (cycles, connectivity)
3. Problems 11-15: Advanced (Union-Find, topo sort)