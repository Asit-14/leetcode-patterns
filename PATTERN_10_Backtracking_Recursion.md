# PATTERN 10: Backtracking / Recursion

## Core Idea
- Try → explore → undo
- Build decision tree, prune invalid branches

## Mental Model
> "Decision lo, agar galat ho toh safely wapas aao."

## What Interviewers Test
- Kya tum duplicate avoid karte ho
- Kya recursion tree explain kar sakte ho
- Kya base cases clean hain
- **Backtracking sahi ho gaya = recursion ka dar khatam**

---

## Problems (15)

### 1. Subsets
**Hint:** For each element, choose to include or exclude
**Pattern:** Binary decision tree

### 2. Subsets II
**Hint:** Sort first, skip duplicates at same level
**Pattern:** Subset with duplicate handling

### 3. Permutations
**Hint:** Try each unused element at each position
**Pattern:** Full permutation generation

### 4. Permutations II
**Hint:** Sort + skip duplicates + used array
**Pattern:** Permutation with duplicates

### 5. Combination Sum
**Hint:** Include current and recurse, or skip (can reuse elements)
**Pattern:** Unbounded combination

### 6. Combination Sum II
**Hint:** Sort, use each element once, skip duplicates
**Pattern:** Bounded combination with duplicates

### 7. Letter Combinations of a Phone Number
**Hint:** Build string character by character
**Pattern:** Cartesian product via backtracking

### 8. Generate Parentheses
**Hint:** Add '(' if open < n, add ')' if close < open
**Pattern:** Constrained generation

### 9. Palindrome Partitioning
**Hint:** Try all possible cuts, recurse if palindrome
**Pattern:** Partition with validation

### 10. N-Queens
**Hint:** Place queen row by row, check column/diagonal conflicts
**Pattern:** Constraint satisfaction problem

### 11. N-Queens II
**Hint:** Same as N-Queens, just count solutions
**Pattern:** Count valid configurations

### 12. Word Search
**Hint:** DFS from each cell, mark visited, backtrack
**Pattern:** 2D grid backtracking

### 13. Restore IP Addresses
**Hint:** Try placing dots at valid positions (0-255)
**Pattern:** Segmentation with validation

### 14. Beautiful Arrangement
**Hint:** Try each number at each position, check divisibility
**Pattern:** Permutation with constraints

### 15. Sudoku Solver
**Hint:** Fill empty cells one by one, backtrack if invalid
**Pattern:** Constraint propagation + backtracking

---

## Backtracking Template

### General Structure
```python
def backtrack(path, choices):
    # Base case: solution found
    if is_solution(path):
        result.append(path[:])  # copy!
        return
    
    # Try each choice
    for choice in choices:
        # Choose
        if is_valid(choice):
            path.append(choice)
            
            # Explore
            backtrack(path, next_choices)
            
            # Unchoose (backtrack)
            path.pop()
```

## Common Patterns

### 1. Subsets (Include/Exclude Decision)
```python
def subsets(nums):
    result = []
    
    def backtrack(start, path):
        result.append(path[:])  # add every state
        
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)  # move to next
            path.pop()
    
    backtrack(0, [])
    return result
```

### 2. Permutations (Choose from Unused)
```python
def permute(nums):
    result = []
    
    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(path[:])
            return
        
        for i in range(len(nums)):
            if not used[i]:
                used[i] = True
                path.append(nums[i])
                
                backtrack(path, used)
                
                path.pop()
                used[i] = False
    
    backtrack([], [False] * len(nums))
    return result
```

### 3. Combinations (Fixed Length)
```python
def combine(n, k):
    result = []
    
    def backtrack(start, path):
        if len(path) == k:
            result.append(path[:])
            return
        
        # Pruning: need (k - len(path)) more elements
        for i in range(start, n - (k - len(path)) + 2):
            path.append(i)
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(1, [])
    return result
```

### 4. Combination Sum (With Target)
```python
def combinationSum(candidates, target):
    result = []
    candidates.sort()  # optional, helps pruning
    
    def backtrack(start, path, total):
        if total == target:
            result.append(path[:])
            return
        if total > target:
            return  # prune
        
        for i in range(start, len(candidates)):
            path.append(candidates[i])
            backtrack(i, path, total + candidates[i])  # can reuse
            path.pop()
    
    backtrack(0, [], 0)
    return result
```

### 5. Handling Duplicates
```python
def subsetsWithDup(nums):
    result = []
    nums.sort()  # MUST sort first
    
    def backtrack(start, path):
        result.append(path[:])
        
        for i in range(start, len(nums)):
            # Skip duplicates at same level
            if i > start and nums[i] == nums[i-1]:
                continue
            
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()
    
    backtrack(0, [])
    return result
```

### 6. 2D Grid Backtracking (Word Search)
```python
def exist(board, word):
    rows, cols = len(board), len(board[0])
    
    def backtrack(r, c, idx):
        if idx == len(word):
            return True
        
        if (r < 0 or r >= rows or c < 0 or c >= cols or
            board[r][c] != word[idx]):
            return False
        
        # Mark visited
        temp = board[r][c]
        board[r][c] = '#'
        
        # Explore 4 directions
        found = (backtrack(r+1, c, idx+1) or
                 backtrack(r-1, c, idx+1) or
                 backtrack(r, c+1, idx+1) or
                 backtrack(r, c-1, idx+1))
        
        # Unmark (backtrack)
        board[r][c] = temp
        
        return found
    
    for r in range(rows):
        for c in range(cols):
            if backtrack(r, c, 0):
                return True
    return False
```

### 7. N-Queens (Constraint Checking)
```python
def solveNQueens(n):
    result = []
    board = [['.'] * n for _ in range(n)]
    cols = set()
    diag1 = set()  # r - c
    diag2 = set()  # r + c
    
    def backtrack(row):
        if row == n:
            result.append([''.join(r) for r in board])
            return
        
        for col in range(n):
            if col in cols or (row-col) in diag1 or (row+col) in diag2:
                continue
            
            # Place queen
            board[row][col] = 'Q'
            cols.add(col)
            diag1.add(row - col)
            diag2.add(row + col)
            
            backtrack(row + 1)
            
            # Remove queen
            board[row][col] = '.'
            cols.remove(col)
            diag1.remove(row - col)
            diag2.remove(row + col)
    
    backtrack(0)
    return result
```

## Key Concepts

### State Space Tree
- Each node = partial solution
- Each edge = decision
- Leaves = complete solutions (valid or invalid)

### Pruning
- Stop exploring if current path can't lead to solution
- Examples:
  - Sum already > target
  - Remaining elements insufficient
  - Constraint violated

### Backtracking vs Recursion
| Aspect | Recursion | Backtracking |
|--------|-----------|--------------|
| Goal | Solve subproblems | Explore all possibilities |
| State | Doesn't modify | Modifies and restores |
| Example | Fibonacci | N-Queens |

## Duplicate Handling Strategies

### Strategy 1: Sort + Skip
```python
nums.sort()
for i in range(start, len(nums)):
    if i > start and nums[i] == nums[i-1]:
        continue  # skip duplicate at same level
```

### Strategy 2: Used Array
```python
used = [False] * len(nums)
# In backtracking:
if i > 0 and nums[i] == nums[i-1] and not used[i-1]:
    continue  # skip if previous same element not used
```

### Strategy 3: Set for Deduplication
```python
seen = set()
for choice in choices:
    if choice in seen:
        continue
    seen.add(choice)
```

## Time Complexity Analysis

| Problem | Time | Space | Why |
|---------|------|-------|-----|
| Subsets | O(2^n × n) | O(n) | 2^n subsets, O(n) to copy |
| Permutations | O(n! × n) | O(n) | n! permutations, O(n) to copy |
| Combinations | O(C(n,k) × k) | O(k) | C(n,k) combinations |
| N-Queens | O(n!) | O(n²) | Pruned by constraints |

## Common Mistakes
❌ Not copying path when adding to result (path[:])
❌ Forgetting to backtrack (pop/restore state)
❌ Wrong duplicate handling (not sorting first)
❌ Not pruning (leading to TLE)
❌ Modifying global state without restoration

## Pattern Recognition
🔍 Keywords for backtracking:
- All possible combinations/permutations/subsets
- Generate all valid configurations
- Find all solutions (not just one)
- Decision tree / state space exploration

## Decision Tree

1. **Generate all?** → Backtracking
2. **Fixed length?** → Combinations
3. **Order matters?** → Permutations
4. **Subset selection?** → Include/exclude pattern
5. **Constraints?** → Add validation in backtracking

## Optimization Techniques

### 1. Early Termination
```python
if total > target:
    return  # no point continuing
```

### 2. Pruning by Remaining Elements
```python
# Need k more elements, but only (n - i) available
if len(path) + (n - i) < k:
    break  # can't reach k elements
```

### 3. Sorting for Pruning
```python
candidates.sort()
for i in range(start, len(candidates)):
    if total + candidates[i] > target:
        break  # all future elements will also exceed
```

## Practice Strategy
1. Problems 1-5: Master basic include/exclude and permutation patterns
2. Problems 6-10: Handle duplicates correctly
3. Problems 11-15: Optimize with pruning
4. **Critical**: Draw the recursion tree for first 3 problems
5. **Important**: Always explain time/space complexity