# PATTERN 11: Dynamic Programming (Deep Filter)

## Core Idea
- Same problem baar-baar solve ho raha hai → store kar lo
- Optimal substructure + overlapping subproblems

## Mental Model
> "dp[i] ka matlab kya hai?"
> **Agar yeh clear nahi, DP kabhi clear nahi hoga**

## What Interviewers Test
- State definition
- Transition logic
- Space optimization thinking
- **DP interview ka final boss hota hai. Slow + correct = win.**

---

## Problems (15)

### 1. Climbing Stairs
**Hint:** dp[i] = dp[i-1] + dp[i-2]
**Pattern:** Fibonacci-like

### 2. House Robber
**Hint:** dp[i] = max(rob i + dp[i-2], skip i + dp[i-1])
**Pattern:** Include/exclude decision

### 3. House Robber II
**Hint:** Circular → solve twice (0 to n-2, 1 to n-1)
**Pattern:** Circular array DP

### 4. Coin Change
**Hint:** dp[amount] = min(dp[amount - coin] + 1) for all coins
**Pattern:** Unbounded knapsack / minimum coins

### 5. Minimum Cost Climbing Stairs
**Hint:** dp[i] = cost[i] + min(dp[i-1], dp[i-2])
**Pattern:** Path with cost

### 6. Unique Paths
**Hint:** dp[i][j] = dp[i-1][j] + dp[i][j-1]
**Pattern:** 2D grid path counting

### 7. Unique Paths II
**Hint:** Same as Unique Paths, but dp[i][j] = 0 if obstacle
**Pattern:** 2D grid with obstacles

### 8. Longest Increasing Subsequence
**Hint:** dp[i] = max length ending at i, or use binary search
**Pattern:** LIS with O(n log n) optimization

### 9. Longest Common Subsequence
**Hint:** If s1[i] == s2[j], dp[i][j] = 1 + dp[i-1][j-1]
**Pattern:** 2D string matching

### 10. Edit Distance
**Hint:** Insert/delete/replace operations, choose minimum
**Pattern:** Classic 2D DP transformation

### 11. Partition Equal Subset Sum
**Hint:** Subset sum = total/2, use 0/1 knapsack
**Pattern:** 0/1 knapsack variant

### 12. Target Sum
**Hint:** Transform to subset sum problem
**Pattern:** Count ways to reach target

### 13. Decode Ways
**Hint:** dp[i] = dp[i-1] (1-digit) + dp[i-2] (2-digit if valid)
**Pattern:** String decoding with choices

### 14. Word Break
**Hint:** dp[i] = True if any dp[j] and s[j:i] in dict
**Pattern:** String partition with dictionary

### 15. Maximum Product Subarray
**Hint:** Track both max and min (negative × negative = positive)
**Pattern:** Running max/min with sign consideration

---

## DP Patterns

### 1. 1D DP (Linear)
```python
def linear_dp(arr):
    n = len(arr)
    dp = [0] * n
    dp[0] = base_case
    
    for i in range(1, n):
        dp[i] = transition(dp[i-1], dp[i-2], arr[i])
    
    return dp[n-1]
```
**Use**: Climbing stairs, house robber, decode ways

### 2. 2D DP (Grid/Matrix)
```python
def grid_dp(grid):
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    
    # Base case
    dp[0][0] = grid[0][0]
    
    for i in range(m):
        for j in range(n):
            if i > 0:
                dp[i][j] = max(dp[i][j], dp[i-1][j] + grid[i][j])
            if j > 0:
                dp[i][j] = max(dp[i][j], dp[i][j-1] + grid[i][j])
    
    return dp[m-1][n-1]
```
**Use**: Unique paths, minimum path sum, edit distance

### 3. Knapsack (0/1)
```python
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            # Don't take item i-1
            dp[i][w] = dp[i-1][w]
            
            # Take item i-1 if possible
            if weights[i-1] <= w:
                dp[i][w] = max(dp[i][w], 
                              dp[i-1][w - weights[i-1]] + values[i-1])
    
    return dp[n][capacity]
```
**Use**: Subset sum, partition equal subset sum

### 4. Unbounded Knapsack
```python
def unbounded_knapsack(weights, values, capacity):
    dp = [0] * (capacity + 1)
    
    for w in range(capacity + 1):
        for i in range(len(weights)):
            if weights[i] <= w:
                dp[w] = max(dp[w], dp[w - weights[i]] + values[i])
    
    return dp[capacity]
```
**Use**: Coin change, rod cutting

### 5. LCS (Longest Common Subsequence)
```python
def lcs(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = 1 + dp[i-1][j-1]
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    
    return dp[m][n]
```
**Use**: LCS, edit distance, shortest common supersequence

### 6. LIS (Longest Increasing Subsequence)
```python
# O(n²) version
def lis(nums):
    n = len(nums)
    dp = [1] * n  # dp[i] = LIS ending at i
    
    for i in range(n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    
    return max(dp)

# O(n log n) version with binary search
def lis_optimized(nums):
    sub = []
    for num in nums:
        # Find position to insert/replace
        idx = bisect.bisect_left(sub, num)
        if idx == len(sub):
            sub.append(num)
        else:
            sub[idx] = num
    return len(sub)
```

## DP State Definition Examples

### Clear State Definitions
✅ `dp[i]` = maximum profit using first i houses
✅ `dp[i][j]` = number of paths from (0,0) to (i,j)
✅ `dp[i][j]` = edit distance between s1[0:i] and s2[0:j]
✅ `dp[amount]` = minimum coins needed for amount

### Common DP Transitions

#### 1. Include/Exclude
```python
dp[i] = max(include, exclude)
include = arr[i] + dp[i-2]  # take current
exclude = dp[i-1]           # skip current
```

#### 2. Path from Previous States
```python
dp[i][j] = min(
    dp[i-1][j] + cost,    # from top
    dp[i][j-1] + cost,    # from left
    dp[i-1][j-1] + cost   # from diagonal
)
```

#### 3. Substring/Subarray
```python
# For each ending position i
for i in range(n):
    for j in range(i):
        # Check substring [j:i]
        if valid(s[j:i]):
            dp[i] = combine(dp[i], dp[j])
```

## Space Optimization

### Rolling Array (2D → 1D)
```python
# Original: dp[i][j] depends only on dp[i-1][...]
# Optimize to two 1D arrays
prev = [0] * n
curr = [0] * n

for i in range(m):
    for j in range(n):
        curr[j] = transition(prev[j], curr[j-1])
    prev, curr = curr, prev
```

### Single Array Update
```python
# When dp[i] depends on dp[i-1], dp[i-2]
# Can use just two variables
prev2 = base_case_0
prev1 = base_case_1

for i in range(2, n):
    curr = transition(prev1, prev2)
    prev2 = prev1
    prev1 = curr
```

## DP Problem Identification

### Questions to Ask
1. **Can I break into smaller subproblems?**
2. **Do subproblems overlap?** (same calculation repeated)
3. **Is there optimal substructure?** (optimal solution contains optimal subsolutions)
4. **What are the states?** (what changes between subproblems)
5. **What's the recurrence relation?**

### DP vs Greedy
| DP | Greedy |
|----|--------|
| Explores all possibilities | Makes local optimal choice |
| Guarantees global optimum | May or may not be optimal |
| Slower (but still polynomial) | Faster |
| Example: Coin change | Example: Activity selection |

### DP vs Backtracking
| DP | Backtracking |
|----|--------------|
| Find optimal value | Find all solutions |
| Polynomial time (usually) | Exponential time |
| Bottom-up or memoization | Top-down exploration |
| Example: Knapsack | Example: N-Queens |

## Memoization vs Tabulation

### Memoization (Top-Down)
```python
def fib(n, memo={}):
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    
    memo[n] = fib(n-1, memo) + fib(n-2, memo)
    return memo[n]
```
**Pros**: Intuitive, only computes needed states
**Cons**: Recursion overhead, stack space

### Tabulation (Bottom-Up)
```python
def fib(n):
    if n <= 1:
        return n
    
    dp = [0] * (n + 1)
    dp[1] = 1
    
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    
    return dp[n]
```
**Pros**: No recursion, easier to optimize space
**Cons**: Computes all states (even unneeded)

## Common DP Categories

### 1. Linear DP (1D)
- Climbing stairs
- House robber
- Decode ways
- **Pattern**: `dp[i]` depends on previous few states

### 2. Grid DP (2D)
- Unique paths
- Minimum path sum
- Dungeon game
- **Pattern**: `dp[i][j]` depends on neighbors

### 3. Interval DP
- Palindrome problems
- Burst balloons
- **Pattern**: `dp[i][j]` = answer for range [i, j]

### 4. String DP
- LCS, LIS
- Edit distance
- Wildcard matching
- **Pattern**: Compare/match characters

### 5. Knapsack Variants
- 0/1 knapsack
- Unbounded knapsack
- Partition problems
- **Pattern**: Include/exclude item decision

### 6. Tree DP
- House robber III
- Binary tree cameras
- **Pattern**: DP on tree structure

## Common Mistakes
❌ Wrong state definition (unclear what dp[i] represents)
❌ Missing base cases
❌ Wrong transition (not considering all cases)
❌ Not handling edge cases (empty input, single element)
❌ Forgetting to initialize dp array

## Time/Space Complexity

| Pattern | Time | Space | Space Optimized |
|---------|------|-------|-----------------|
| 1D linear | O(n) | O(n) | O(1) (two variables) |
| 2D grid | O(mn) | O(mn) | O(n) (single row) |
| LCS | O(mn) | O(mn) | O(min(m,n)) |
| 0/1 Knapsack | O(nW) | O(nW) | O(W) |
| LIS | O(n²) or O(n log n) | O(n) | O(n) |

## Practice Strategy
1. **Problems 1-5**: Master 1D DP, focus on state definition
2. **Problems 6-10**: Understand 2D transitions
3. **Problems 11-15**: Practice space optimization
4. **Critical Steps**:
   - Write recursive solution first
   - Identify overlapping subproblems
   - Define DP state clearly
   - Write transition equation
   - Code bottom-up solution
   - Optimize space if possible

## The DP Checklist
Before coding, answer these:
1. ✅ What does `dp[i]` (or `dp[i][j]`) represent?
2. ✅ What are the base cases?
3. ✅ What's the recurrence relation?
4. ✅ What's the iteration order?
5. ✅ What's the final answer location?