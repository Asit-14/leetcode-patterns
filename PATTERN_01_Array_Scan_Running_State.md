# PATTERN 1: Array Scan / Running State

## Core Idea
- You scan once, maintain a "best so far" or "current state"
- No backtracking. No extra memory. Calm thinking.

## Mental Model
> "At index i, what information from the past do I actually need?"

## What Interviewers Test
- Can you compress logic into one pass?
- Do you avoid unnecessary variables?
- Do you understand when to reset state?
- **If you ever use nested loops here, you failed the pattern.**

---

## Problems (15)

### 1. Best Time to Buy and Sell Stock
**Hint:** Track minimum price so far, update max profit
**Pattern:** Running minimum + running max profit

### 2. Maximum Subarray (Kadane's Algorithm)
**Hint:** If current sum < 0, reset to current element
**Pattern:** Running sum with reset condition

### 3. Find Pivot Index
**Hint:** Total sum - left sum - current = right sum
**Pattern:** Running left sum, calculate right on the fly

### 4. Running Sum of 1D Array
**Hint:** result[i] = result[i-1] + nums[i]
**Pattern:** Prefix sum accumulation

### 5. Majority Element
**Hint:** Boyer-Moore Voting Algorithm
**Pattern:** Running candidate + running count

### 6. Find the Difference
**Hint:** XOR or sum difference between two strings
**Pattern:** Cumulative XOR or sum

### 7. Find All Numbers Disappeared in an Array
**Hint:** Mark presence using index as key (negate values)
**Pattern:** In-place marking without extra space

### 8. Missing Number
**Hint:** Expected sum - actual sum OR XOR all indices and values
**Pattern:** Mathematical property or XOR

### 9. Maximum Product Subarray
**Hint:** Track both max and min (negative × negative = positive)
**Pattern:** Running max and min product

### 10. Find the Town Judge
**Hint:** Count in-degree and out-degree
**Pattern:** Single-pass counting

### 11. Largest Number At Least Twice of Others
**Hint:** Track largest and second largest in one pass
**Pattern:** Running top-2 tracking

### 12. Longest Continuous Increasing Subsequence
**Hint:** Reset counter when arr[i] <= arr[i-1]
**Pattern:** Running length with reset

### 13. Check If Array Is Sorted and Rotated
**Hint:** Count number of "breaks" (arr[i] > arr[i+1])
**Pattern:** Running count of violations

### 14. Can Place Flowers
**Hint:** Check if current and neighbors are 0
**Pattern:** Single-pass with neighbor checking

### 15. Minimum Value to Get Positive Step by Step Sum
**Hint:** Track minimum prefix sum
**Pattern:** Running sum + tracking minimum

---

## Code Template

```python
def single_pass_scan(arr):
    n = len(arr)
    
    # Initialize state variables
    result = 0  # or float('inf'), float('-inf')
    running_state = 0
    
    for i in range(n):
        # Update running state
        running_state = update_function(running_state, arr[i])
        
        # Update result based on state
        result = max(result, running_state)  # or min, or other logic
        
        # Optional: reset state if condition met
        if reset_condition:
            running_state = reset_value
    
    return result
```

## Common Mistakes
❌ Using nested loops (O(n²))
❌ Creating extra arrays unnecessarily
❌ Not understanding when to reset state
❌ Overthinking simple accumulation

## Decision Tree
1. **Can I solve this in one pass?** → Yes? Use this pattern
2. **What do I need to remember?** → Only current state
3. **When do I update?** → Every iteration
4. **When do I reset?** → When condition breaks

## Practice Strategy
1. Solve problems 1-3 slowly, write down state transitions
2. Problems 4-8: Focus on identifying what state to track
3. Problems 9-15: Explain why O(n) is sufficient