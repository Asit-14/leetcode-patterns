# PATTERN 6: Trees (DFS / BFS)

## Core Idea
- Recursive structure + clean state passing
- Tree problems are recursive by nature

## Mental Model
> "What does the function return to its parent?"

## What Interviewers Test
- Recursion clarity
- State isolation
- Calm explanation of traversal
- **Tree confidence changes interviewer behavior noticeably.**

---

## Problems (15)

### 1. Maximum Depth of Binary Tree
**Hint:** 1 + max(left_depth, right_depth)
**Pattern:** Post-order DFS

### 2. Invert Binary Tree
**Hint:** Swap left and right children recursively
**Pattern:** Pre-order DFS

### 3. Binary Tree Level Order Traversal
**Hint:** Use queue, process level by level
**Pattern:** BFS

### 4. Validate Binary Search Tree
**Hint:** Pass (min, max) range down recursively
**Pattern:** Pre-order DFS with constraints

### 5. Lowest Common Ancestor of a Binary Tree
**Hint:** If p in left and q in right (or vice versa), current is LCA
**Pattern:** Post-order DFS

### 6. Diameter of Binary Tree
**Hint:** For each node, diameter = left_height + right_height
**Pattern:** Post-order DFS with global variable

### 7. Balanced Binary Tree
**Hint:** Check if |left_height - right_height| <= 1 for all nodes
**Pattern:** Post-order DFS with height tracking

### 8. Path Sum
**Hint:** Subtract current value, check if leaf and sum = 0
**Pattern:** Pre-order DFS

### 9. Path Sum II
**Hint:** DFS with path tracking, add to result when leaf reached
**Pattern:** Backtracking DFS

### 10. Binary Tree Right Side View
**Hint:** BFS, take last element of each level
**Pattern:** BFS with level tracking

### 11. Symmetric Tree
**Hint:** Check if left subtree mirrors right subtree
**Pattern:** Simultaneous DFS on two subtrees

### 12. Count Complete Tree Nodes
**Hint:** Check if subtree is perfect (left_height == right_height)
**Pattern:** DFS with height optimization

### 13. Sum Root to Leaf Numbers
**Hint:** Pass accumulated number down, add at leaf
**Pattern:** Pre-order DFS with state

### 14. Construct Binary Tree from Preorder and Inorder
**Hint:** First element of preorder is root, split inorder
**Pattern:** Recursive construction

### 15. Serialize and Deserialize Binary Tree
**Hint:** Pre-order with null markers for serialization
**Pattern:** DFS serialization + deserialization

---

## Tree Traversal Types

### 1. Pre-order DFS (Root → Left → Right)
```python
def preorder(root):
    if not root:
        return
    
    process(root)       # Process current
    preorder(root.left)  # Go left
    preorder(root.right) # Go right
```
**Use**: Copying tree, prefix expression, serialization

### 2. In-order DFS (Left → Root → Right)
```python
def inorder(root):
    if not root:
        return
    
    inorder(root.left)   # Go left
    process(root)        # Process current
    inorder(root.right)  # Go right
```
**Use**: BST traversal (gives sorted order), validation

### 3. Post-order DFS (Left → Right → Root)
```python
def postorder(root):
    if not root:
        return
    
    postorder(root.left)  # Go left
    postorder(root.right) # Go right
    process(root)         # Process current
```
**Use**: Deleting tree, calculating height, diameter

### 4. BFS (Level Order)
```python
from collections import deque

def bfs(root):
    if not root:
        return
    
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        
        for _ in range(level_size):
            node = queue.popleft()
            process(node)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
```
**Use**: Level order traversal, right side view, shortest path

## Common Patterns

### Height Calculation
```python
def height(root):
    if not root:
        return 0
    return 1 + max(height(root.left), height(root.right))
```

### Passing State Down
```python
def dfs(root, current_sum, target):
    if not root:
        return False
    
    current_sum += root.val
    
    if not root.left and not root.right:  # leaf
        return current_sum == target
    
    return dfs(root.left, current_sum, target) or \
           dfs(root.right, current_sum, target)
```

### Returning State Up
```python
def diameter(root):
    max_diameter = 0
    
    def height(node):
        nonlocal max_diameter
        if not node:
            return 0
        
        left_h = height(node.left)
        right_h = height(node.right)
        
        max_diameter = max(max_diameter, left_h + right_h)
        
        return 1 + max(left_h, right_h)
    
    height(root)
    return max_diameter
```

### BST Validation
```python
def isValidBST(root, min_val=float('-inf'), max_val=float('inf')):
    if not root:
        return True
    
    if not (min_val < root.val < max_val):
        return False
    
    return isValidBST(root.left, min_val, root.val) and \
           isValidBST(root.right, root.val, max_val)
```

## DFS vs BFS Decision

| Use Case | Choice | Reason |
|----------|--------|--------|
| Level-wise processing | BFS | Natural queue-based levels |
| Path finding | DFS | Track path with backtracking |
| Height/depth | DFS | Recursive definition |
| Shortest path (unweighted) | BFS | Explores nearest first |
| All paths | DFS | Need backtracking |
| Memory limited | DFS | O(h) vs O(w) space |

## Common Mistakes
❌ Forgetting null checks
❌ Modifying global state without resetting
❌ Confusing pre/in/post order
❌ Not handling single-node tree

## Pattern Recognition
🔍 Keywords for tree problems:
- Ancestor/descendant → DFS
- Level/layer → BFS
- Path → DFS with backtracking
- Height/depth → Post-order DFS
- Validate → Pre-order with constraints

## Code Templates

### Template 1: Simple Recursion
```python
def solve(root):
    if not root:
        return base_case
    
    left_result = solve(root.left)
    right_result = solve(root.right)
    
    return combine(root.val, left_result, right_result)
```

### Template 2: With Extra Parameters
```python
def solve(root, param1, param2):
    if not root:
        return base_case
    
    # Use or modify params
    new_param = update(param1, root.val)
    
    return solve(root.left, new_param, param2) or \
           solve(root.right, new_param, param2)
```

### Template 3: BFS Level Processing
```python
def solve(root):
    if not root:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            
            if node.left: queue.append(node.left)
            if node.right: queue.append(node.right)
        
        result.append(level)
    
    return result
```

## Practice Strategy
1. Problems 1-5: Master recursion basics
2. Problems 6-10: Handle state passing (up and down)
3. Problems 11-15: Explain space complexity (O(h) for DFS, O(w) for BFS)
4. **Critical**: Draw recursion tree for each problem