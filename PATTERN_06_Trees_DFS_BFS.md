# PATTERN 6: Trees (DFS / BFS)

## Core Idea
- Trees are recursive structures → solve with recursion or iteration (stack/queue)
- DFS: Go deep first (preorder, inorder, postorder)
- BFS: Go level by level

## Mental Model
> "At this node, what do I need from my children, and what do I return to my parent?"

## What Interviewers Test
- Recursive thinking
- Choosing DFS vs BFS
- Handling null nodes gracefully
- **The return value of your recursive function is the key decision.**

---

## Problems (15)

### 1. Maximum Depth of Binary Tree
**Hint:** Depth = 1 + max(left_depth, right_depth)
**Pattern:** Post-order DFS

#### ✅ Solution 1: BFS (Level-Order Count)
**Approach:** Use BFS with a queue. Count the number of levels — that's the max depth.

```java
import java.util.*;

class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        int depth = 0;
        
        while (!queue.isEmpty()) {
            int size = queue.size();   // nodes at current level
            depth++;
            
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                if (node.left != null) queue.offer(node.left);
                if (node.right != null) queue.offer(node.right);
            }
        }
        
        return depth;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — visit every node
- 💾 Space: O(n) — queue holds up to n/2 nodes at the widest level

#### ✅ Solution 2: DFS (Recursive)
**Approach:** The maximum depth is 1 (for current node) plus the maximum of left and right subtree depths. Base case: null node has depth 0.

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        
        int leftDepth = maxDepth(root.left);
        int rightDepth = maxDepth(root.right);
        
        return 1 + Math.max(leftDepth, rightDepth);
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — visit every node
- 💾 Space: O(h) — recursion stack, h = height (O(log n) balanced, O(n) skewed)

---

### 2. Invert Binary Tree
**Hint:** Swap left and right children recursively
**Pattern:** Preorder or postorder DFS

#### ✅ Solution 1: BFS (Iterative)
**Approach:** Use BFS. For each node, swap its children, then add them to the queue.

```java
import java.util.*;

class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) return null;
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        
        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();
            
            // Swap children
            TreeNode temp = node.left;
            node.left = node.right;
            node.right = temp;
            
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        
        return root;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: DFS (Recursive)
**Approach:** Recursively invert left and right subtrees, then swap them.

```java
class Solution {
    public TreeNode invertTree(TreeNode root) {
        if (root == null) return null;
        
        TreeNode left = invertTree(root.left);
        TreeNode right = invertTree(root.right);
        
        root.left = right;
        root.right = left;
        
        return root;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h) — recursion stack

---

### 3. Symmetric Tree
**Hint:** Compare left.left with right.right and left.right with right.left
**Pattern:** Mirror comparison DFS

#### ✅ Solution 1: BFS (Queue-Based Mirror Check)
**Approach:** Use a queue to compare mirror-position nodes. Enqueue pairs: (left.left, right.right) and (left.right, right.left).

```java
import java.util.*;

class Solution {
    public boolean isSymmetric(TreeNode root) {
        if (root == null) return true;
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root.left);
        queue.offer(root.right);
        
        while (!queue.isEmpty()) {
            TreeNode left = queue.poll();
            TreeNode right = queue.poll();
            
            if (left == null && right == null) continue;
            if (left == null || right == null) return false;
            if (left.val != right.val) return false;
            
            queue.offer(left.left);
            queue.offer(right.right);
            queue.offer(left.right);
            queue.offer(right.left);
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: DFS (Recursive Mirror Check)
**Approach:** Two nodes are mirrors if their values match and their opposite children are mirrors.

```java
class Solution {
    public boolean isSymmetric(TreeNode root) {
        if (root == null) return true;
        return isMirror(root.left, root.right);
    }
    
    private boolean isMirror(TreeNode left, TreeNode right) {
        if (left == null && right == null) return true;
        if (left == null || right == null) return false;
        
        return left.val == right.val
            && isMirror(left.left, right.right)
            && isMirror(left.right, right.left);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h)

---

### 4. Binary Tree Level Order Traversal
**Hint:** BFS with queue, process level by level
**Pattern:** BFS with level grouping

#### ✅ Solution 1: DFS with Depth Tracking
**Approach:** Use DFS, passing the current depth. Add each node's value to the list for its depth.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        dfs(root, 0, result);
        return result;
    }
    
    private void dfs(TreeNode node, int depth, List<List<Integer>> result) {
        if (node == null) return;
        
        if (depth == result.size()) {
            result.add(new ArrayList<>());   // new level
        }
        
        result.get(depth).add(node.val);
        dfs(node.left, depth + 1, result);
        dfs(node.right, depth + 1, result);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h) — recursion stack (result doesn't count as extra)

#### ✅ Solution 2: BFS (Classic)
**Approach:** Use a queue. Process all nodes at the current level, then move to the next.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();
        if (root == null) return result;
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            List<Integer> level = new ArrayList<>();
            
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                level.add(node.val);
                
                if (node.left != null) queue.offer(node.left);
                if (node.right != null) queue.offer(node.right);
            }
            
            result.add(level);
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — queue can hold up to n/2 nodes

**Key Methods Used:**
- `queue.size()` — MUST capture size before the inner for-loop, because queue size changes as we add children
- `Queue<TreeNode> queue = new LinkedList<>()` — LinkedList implements Queue interface

---

### 5. Validate Binary Search Tree
**Hint:** Inorder traversal should produce sorted sequence, or pass min/max bounds
**Pattern:** Range-based DFS

#### ✅ Solution 1: Inorder Traversal (Check Sorted)
**Approach:** Inorder traversal of a BST produces sorted values. Collect values and verify they're strictly increasing.

```java
import java.util.*;

class Solution {
    public boolean isValidBST(TreeNode root) {
        List<Integer> values = new ArrayList<>();
        inorder(root, values);
        
        for (int i = 1; i < values.size(); i++) {
            if (values.get(i) <= values.get(i - 1)) return false;
        }
        
        return true;
    }
    
    private void inorder(TreeNode node, List<Integer> values) {
        if (node == null) return;
        inorder(node.left, values);
        values.add(node.val);
        inorder(node.right, values);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — list of values

#### ✅ Solution 2: DFS with Min/Max Bounds
**Approach:** At each node, verify its value is within valid bounds (min, max). Left child must be less than current, right child must be greater.

```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }
    
    private boolean validate(TreeNode node, long min, long max) {
        if (node == null) return true;
        
        if (node.val <= min || node.val >= max) return false;
        
        return validate(node.left, min, node.val)      // left must be < node
            && validate(node.right, node.val, max);    // right must be > node
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h) — recursion stack

**Key Methods Used:**
- `Long.MIN_VALUE` / `Long.MAX_VALUE` — use long bounds to handle edge case where node values are Integer.MIN_VALUE or Integer.MAX_VALUE
- Bounds narrow as we recurse: left subtree's max becomes parent's value, right subtree's min becomes parent's value

---

### 6. Lowest Common Ancestor of a Binary Tree
**Hint:** If p and q are in different subtrees, current node is LCA
**Pattern:** Post-order DFS with return value

#### ✅ Solution 1: Path Finding
**Approach:** Find paths from root to p and q. The last common node in both paths is the LCA.

```java
import java.util.*;

class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        List<TreeNode> pathP = new ArrayList<>(), pathQ = new ArrayList<>();
        findPath(root, p, pathP);
        findPath(root, q, pathQ);
        
        TreeNode lca = root;
        for (int i = 0; i < Math.min(pathP.size(), pathQ.size()); i++) {
            if (pathP.get(i) == pathQ.get(i)) lca = pathP.get(i);
            else break;
        }
        
        return lca;
    }
    
    private boolean findPath(TreeNode node, TreeNode target, List<TreeNode> path) {
        if (node == null) return false;
        path.add(node);
        if (node == target) return true;
        if (findPath(node.left, target, path) || findPath(node.right, target, path)) return true;
        path.remove(path.size() - 1);
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — two paths

#### ✅ Solution 2: Recursive DFS (Optimal)
**Approach:** If current node is p or q, return it. Recursively search left and right. If both return non-null, current node is LCA. If only one returns non-null, propagate it up.

```java
class Solution {
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null || root == p || root == q) return root;
        
        TreeNode left = lowestCommonAncestor(root.left, p, q);
        TreeNode right = lowestCommonAncestor(root.right, p, q);
        
        if (left != null && right != null) return root;   // p and q in different subtrees
        
        return left != null ? left : right;   // both in same subtree
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h) — recursion stack

---

### 7. Path Sum
**Hint:** Subtract current value from target, check if leaf reaches 0
**Pattern:** DFS with running target

#### ✅ Solution 1: BFS with Running Sum
**Approach:** Use BFS, tracking the remaining target sum for each node.

```java
import java.util.*;

class Solution {
    public boolean hasPathSum(TreeNode root, int targetSum) {
        if (root == null) return false;
        
        Queue<TreeNode> nodeQueue = new LinkedList<>();
        Queue<Integer> sumQueue = new LinkedList<>();
        nodeQueue.offer(root);
        sumQueue.offer(targetSum - root.val);
        
        while (!nodeQueue.isEmpty()) {
            TreeNode node = nodeQueue.poll();
            int remaining = sumQueue.poll();
            
            if (node.left == null && node.right == null && remaining == 0)
                return true;
            
            if (node.left != null) {
                nodeQueue.offer(node.left);
                sumQueue.offer(remaining - node.left.val);
            }
            if (node.right != null) {
                nodeQueue.offer(node.right);
                sumQueue.offer(remaining - node.right.val);
            }
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: DFS (Recursive)
**Approach:** Subtract current node's value from target. At a leaf, check if remaining is 0.

```java
class Solution {
    public boolean hasPathSum(TreeNode root, int targetSum) {
        if (root == null) return false;
        
        // Leaf node check
        if (root.left == null && root.right == null) {
            return root.val == targetSum;
        }
        
        int remaining = targetSum - root.val;
        return hasPathSum(root.left, remaining) || hasPathSum(root.right, remaining);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h)

---

### 8. Diameter of Binary Tree
**Hint:** Diameter = max(left_height + right_height) for any node
**Pattern:** Post-order DFS with global max tracking

#### ✅ Solution 1: Height at Each Node (Two Functions)
**Approach:** For each node, compute left height + right height. Track the maximum. Separate height function.

```java
class Solution {
    int maxDiameter = 0;
    
    public int diameterOfBinaryTree(TreeNode root) {
        height(root);
        return maxDiameter;
    }
    
    private int height(TreeNode node) {
        if (node == null) return 0;
        
        int leftH = height(node.left);
        int rightH = height(node.right);
        
        maxDiameter = Math.max(maxDiameter, leftH + rightH);   // update diameter
        
        return 1 + Math.max(leftH, rightH);   // return height
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — visit each node once
- 💾 Space: O(h) — recursion stack

#### ✅ Solution 2: Same Logic, Cleaner (Using int array to avoid instance variable)
**Approach:** Same post-order logic, but pass an array to avoid instance variable (cleaner for interviews).

```java
class Solution {
    public int diameterOfBinaryTree(TreeNode root) {
        int[] maxDiameter = new int[]{0};
        height(root, maxDiameter);
        return maxDiameter[0];
    }
    
    private int height(TreeNode node, int[] maxDiameter) {
        if (node == null) return 0;
        
        int leftH = height(node.left, maxDiameter);
        int rightH = height(node.right, maxDiameter);
        
        maxDiameter[0] = Math.max(maxDiameter[0], leftH + rightH);
        
        return 1 + Math.max(leftH, rightH);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h)

**Key Methods Used:**
- `int[] maxDiameter` — using a 1-element array to pass a mutable reference. Java passes primitives by value, so `int` wouldn't work for updating in recursive calls
- Diameter at any node = left height + right height = longest path through that node

---

### 9. Same Tree
**Hint:** Both null → true, one null → false, values differ → false, recurse
**Pattern:** Parallel DFS comparison

#### ✅ Solution 1: BFS (Parallel Traversal)
**Approach:** Use two queues, process both trees in parallel.

```java
import java.util.*;

class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(p);
        queue.offer(q);
        
        while (!queue.isEmpty()) {
            TreeNode n1 = queue.poll();
            TreeNode n2 = queue.poll();
            
            if (n1 == null && n2 == null) continue;
            if (n1 == null || n2 == null) return false;
            if (n1.val != n2.val) return false;
            
            queue.offer(n1.left);
            queue.offer(n2.left);
            queue.offer(n1.right);
            queue.offer(n2.right);
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: DFS (Recursive)
**Approach:** Both null → true. One null → false. Values differ → false. Otherwise recurse on both children.

```java
class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) return true;
        if (p == null || q == null) return false;
        
        return p.val == q.val
            && isSameTree(p.left, q.left)
            && isSameTree(p.right, q.right);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h)

---

### 10. Subtree of Another Tree
**Hint:** For each node in main tree, check if subtree rooted there matches
**Pattern:** DFS + isSameTree check

#### ✅ Solution 1: Preorder Serialization
**Approach:** Serialize both trees using preorder traversal with null markers. Check if subRoot's serialization is a substring of root's.

```java
class Solution {
    public boolean isSubtree(TreeNode root, TreeNode subRoot) {
        String tree = serialize(root);
        String sub = serialize(subRoot);
        return tree.contains(sub);
    }
    
    private String serialize(TreeNode node) {
        if (node == null) return "#";
        return "," + node.val + "," + serialize(node.left) + "," + serialize(node.right);
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n) — substring search
- 💾 Space: O(m + n) — serialized strings

#### ✅ Solution 2: DFS + isSameTree
**Approach:** For each node in the main tree, check if the subtree rooted there is identical to subRoot.

```java
class Solution {
    public boolean isSubtree(TreeNode root, TreeNode subRoot) {
        if (root == null) return false;
        
        if (isSame(root, subRoot)) return true;
        
        return isSubtree(root.left, subRoot) || isSubtree(root.right, subRoot);
    }
    
    private boolean isSame(TreeNode p, TreeNode q) {
        if (p == null && q == null) return true;
        if (p == null || q == null) return false;
        
        return p.val == q.val
            && isSame(p.left, q.left)
            && isSame(p.right, q.right);
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n) — for each of m nodes in root, check n nodes in subRoot
- 💾 Space: O(h) — recursion stack

---

### 11. Binary Tree Right Side View
**Hint:** BFS, take last node of each level; or DFS, visit right first
**Pattern:** BFS last-in-level or DFS right-first

#### ✅ Solution 1: BFS (Last Node Per Level)
**Approach:** Standard level-order traversal. The last node at each level is visible from the right side.

```java
import java.util.*;

class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        if (root == null) return result;
        
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            
            for (int i = 0; i < size; i++) {
                TreeNode node = queue.poll();
                
                if (i == size - 1) result.add(node.val);   // rightmost at this level
                
                if (node.left != null) queue.offer(node.left);
                if (node.right != null) queue.offer(node.right);
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: DFS (Right-First, Depth Tracking)
**Approach:** Visit right child before left. The first node we see at each depth is the rightmost.

```java
import java.util.*;

class Solution {
    public List<Integer> rightSideView(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        dfs(root, 0, result);
        return result;
    }
    
    private void dfs(TreeNode node, int depth, List<Integer> result) {
        if (node == null) return;
        
        if (depth == result.size()) {
            result.add(node.val);   // first node at this depth (rightmost since we go right first)
        }
        
        dfs(node.right, depth + 1, result);   // right first!
        dfs(node.left, depth + 1, result);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h)

---

### 12. Count Good Nodes in Binary Tree
**Hint:** Track max value from root to current node
**Pattern:** DFS with running max

#### ✅ Solution 1: BFS with Max Tracking
**Approach:** Use BFS, storing (node, max_so_far) pairs. A node is "good" if its value ≥ max_so_far.

```java
import java.util.*;

class Solution {
    public int goodNodes(TreeNode root) {
        if (root == null) return 0;
        
        int count = 0;
        Queue<Object[]> queue = new LinkedList<>();
        queue.offer(new Object[]{root, root.val});
        
        while (!queue.isEmpty()) {
            Object[] pair = queue.poll();
            TreeNode node = (TreeNode) pair[0];
            int maxSoFar = (int) pair[1];
            
            if (node.val >= maxSoFar) count++;
            int newMax = Math.max(maxSoFar, node.val);
            
            if (node.left != null) queue.offer(new Object[]{node.left, newMax});
            if (node.right != null) queue.offer(new Object[]{node.right, newMax});
        }
        
        return count;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: DFS (Recursive)
**Approach:** Pass the max value seen on the path from root. If current node ≥ max, it's a good node.

```java
class Solution {
    public int goodNodes(TreeNode root) {
        return dfs(root, Integer.MIN_VALUE);
    }
    
    private int dfs(TreeNode node, int maxSoFar) {
        if (node == null) return 0;
        
        int count = (node.val >= maxSoFar) ? 1 : 0;
        int newMax = Math.max(maxSoFar, node.val);
        
        count += dfs(node.left, newMax);
        count += dfs(node.right, newMax);
        
        return count;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(h)

---

### 13. Construct Binary Tree from Preorder and Inorder Traversal
**Hint:** Preorder first = root, inorder splits left/right subtrees
**Pattern:** Divide and conquer with index mapping

#### ✅ Solution 1: Subarray Approach (Simple but Slower)
**Approach:** First element of preorder is the root. Find it in inorder to split into left/right. Recursively build subtrees.

```java
import java.util.*;

class Solution {
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        if (preorder.length == 0) return null;
        
        int rootVal = preorder[0];
        TreeNode root = new TreeNode(rootVal);
        
        int rootIdx = 0;
        for (int i = 0; i < inorder.length; i++) {
            if (inorder[i] == rootVal) { rootIdx = i; break; }
        }
        
        root.left = buildTree(
            Arrays.copyOfRange(preorder, 1, rootIdx + 1),
            Arrays.copyOfRange(inorder, 0, rootIdx)
        );
        root.right = buildTree(
            Arrays.copyOfRange(preorder, rootIdx + 1, preorder.length),
            Arrays.copyOfRange(inorder, rootIdx + 1, inorder.length)
        );
        
        return root;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — copying arrays
- 💾 Space: O(n²) — copied arrays

#### ✅ Solution 2: HashMap + Index Tracking (Optimal)
**Approach:** Use a hashmap for O(1) root lookup in inorder. Track indices instead of copying arrays.

```java
import java.util.*;

class Solution {
    int preIdx = 0;
    Map<Integer, Integer> inorderMap = new HashMap<>();
    
    public TreeNode buildTree(int[] preorder, int[] inorder) {
        for (int i = 0; i < inorder.length; i++) {
            inorderMap.put(inorder[i], i);
        }
        return build(preorder, 0, inorder.length - 1);
    }
    
    private TreeNode build(int[] preorder, int inLeft, int inRight) {
        if (inLeft > inRight) return null;
        
        int rootVal = preorder[preIdx++];
        TreeNode root = new TreeNode(rootVal);
        int inIdx = inorderMap.get(rootVal);
        
        root.left = build(preorder, inLeft, inIdx - 1);
        root.right = build(preorder, inIdx + 1, inRight);
        
        return root;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — hashmap + recursion stack

**Key Methods Used:**
- `inorderMap` — maps value → index for O(1) lookup of root position in inorder array
- `preIdx` — global pointer that advances through preorder array. Preorder always visits root first, then left subtree, then right subtree

---

### 14. Kth Smallest Element in a BST
**Hint:** Inorder traversal of BST gives sorted order, return kth
**Pattern:** Inorder DFS with counter

#### ✅ Solution 1: Inorder to Array
**Approach:** Perform inorder traversal, collect all values in sorted order, return the kth.

```java
import java.util.*;

class Solution {
    public int kthSmallest(TreeNode root, int k) {
        List<Integer> values = new ArrayList<>();
        inorder(root, values);
        return values.get(k - 1);   // 1-indexed
    }
    
    private void inorder(TreeNode node, List<Integer> values) {
        if (node == null) return;
        inorder(node.left, values);
        values.add(node.val);
        inorder(node.right, values);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Inorder with Early Termination
**Approach:** Inorder traversal, counting nodes visited. Stop at the kth node.

```java
class Solution {
    int count = 0;
    int result = 0;
    
    public int kthSmallest(TreeNode root, int k) {
        inorder(root, k);
        return result;
    }
    
    private void inorder(TreeNode node, int k) {
        if (node == null) return;
        
        inorder(node.left, k);
        
        count++;
        if (count == k) {
            result = node.val;
            return;
        }
        
        inorder(node.right, k);
    }
}
```

**Complexity:**
- ⏱ Time: O(k) — stops after finding kth element (best case O(h+k))
- 💾 Space: O(h) — recursion stack

---

### 15. Serialize and Deserialize Binary Tree
**Hint:** Preorder traversal with null markers
**Pattern:** Preorder serialization

#### ✅ Solution 1: BFS Serialization
**Approach:** Level-order serialization: encode nulls as "null", nodes as their values.

```java
import java.util.*;

public class Codec {
    public String serialize(TreeNode root) {
        if (root == null) return "null";
        
        StringBuilder sb = new StringBuilder();
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        
        while (!queue.isEmpty()) {
            TreeNode node = queue.poll();
            
            if (node == null) {
                sb.append("null,");
            } else {
                sb.append(node.val).append(",");
                queue.offer(node.left);
                queue.offer(node.right);
            }
        }
        
        return sb.toString();
    }
    
    public TreeNode deserialize(String data) {
        String[] nodes = data.split(",");
        if (nodes[0].equals("null")) return null;
        
        TreeNode root = new TreeNode(Integer.parseInt(nodes[0]));
        Queue<TreeNode> queue = new LinkedList<>();
        queue.offer(root);
        int i = 1;
        
        while (!queue.isEmpty() && i < nodes.length) {
            TreeNode node = queue.poll();
            
            if (!nodes[i].equals("null")) {
                node.left = new TreeNode(Integer.parseInt(nodes[i]));
                queue.offer(node.left);
            }
            i++;
            
            if (i < nodes.length && !nodes[i].equals("null")) {
                node.right = new TreeNode(Integer.parseInt(nodes[i]));
                queue.offer(node.right);
            }
            i++;
        }
        
        return root;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: DFS Preorder Serialization
**Approach:** Preorder traversal with "null" markers for absent children. Deserialize by consuming tokens in preorder.

```java
import java.util.*;

public class Codec {
    public String serialize(TreeNode root) {
        StringBuilder sb = new StringBuilder();
        serializeHelper(root, sb);
        return sb.toString();
    }
    
    private void serializeHelper(TreeNode node, StringBuilder sb) {
        if (node == null) {
            sb.append("null,");
            return;
        }
        sb.append(node.val).append(",");
        serializeHelper(node.left, sb);
        serializeHelper(node.right, sb);
    }
    
    public TreeNode deserialize(String data) {
        Queue<String> tokens = new LinkedList<>(Arrays.asList(data.split(",")));
        return deserializeHelper(tokens);
    }
    
    private TreeNode deserializeHelper(Queue<String> tokens) {
        String val = tokens.poll();
        if (val.equals("null")) return null;
        
        TreeNode node = new TreeNode(Integer.parseInt(val));
        node.left = deserializeHelper(tokens);
        node.right = deserializeHelper(tokens);
        
        return node;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — string + recursion stack

**Key Methods Used:**
- `Queue<String>` for deserialization — `poll()` consumes tokens in order, naturally matching preorder traversal
- `Integer.parseInt(string)` — converts string to int

---

## DFS vs BFS Decision

| Criteria | DFS | BFS |
|----------|-----|-----|
| Level-by-level processing | ❌ | ✅ |
| Finding shortest path | ❌ | ✅ |
| Memory (balanced tree) | O(log n) | O(n) |
| Memory (skewed tree) | O(n) | O(1) |
| Simpler code | Usually ✅ | Sometimes |

## Common Mistakes
❌ Forgetting null checks
❌ Confusing preorder, inorder, postorder
❌ Not capturing queue.size() before inner loop in BFS
❌ Returning wrong value from recursion (height vs count vs node)

## Practice Strategy
1. Problems 1-5: Master DFS recursion patterns
2. Problems 6-10: Practice BFS and mixed approaches
3. Problems 11-15: Advanced tree problems (construction, serialization)