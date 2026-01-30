# PATTERN 5: Binary Search (including "on answer")

## Core Idea
- Search space is sorted or monotonic, not necessarily the array
- Eliminate half of possibilities each step

## Mental Model
> "If X works, does X+1 always work (or fail)?"

## What Interviewers Test
- Do you recognize monotonicity?
- Can you justify boundaries?
- Can you explain why mid moves?
- **Binary search is logic, not template memorization.**

---

## Problems (15)

### 1. Binary Search
**Hint:** Classic: left = mid + 1 or right = mid - 1
**Pattern:** Direct search on sorted array

### 2. Search Insert Position
**Hint:** Find leftmost position where arr[i] >= target
**Pattern:** Lower bound search

### 3. Find First and Last Position of Element
**Hint:** Two binary searches: leftmost and rightmost
**Pattern:** Boundary finding

### 4. Search in Rotated Sorted Array
**Hint:** Check which half is sorted, then decide direction
**Pattern:** Modified binary search with pivot

### 5. Find Minimum in Rotated Sorted Array
**Hint:** Compare mid with right, adjust accordingly
**Pattern:** Finding inflection point

### 6. Koko Eating Bananas
**Hint:** Binary search on speed (k), check if feasible in h hours
**Pattern:** Binary search on answer

### 7. Capacity To Ship Packages Within D Days
**Hint:** Binary search on capacity, check if fits in D days
**Pattern:** Binary search on answer with feasibility check

### 8. Split Array Largest Sum
**Hint:** Binary search on max sum, check if can split into m parts
**Pattern:** Binary search on answer + greedy validation

### 9. Minimum Number of Days to Make m Bouquets
**Hint:** Binary search on days, check if m bouquets possible
**Pattern:** Binary search on time with simulation

### 10. Aggressive Cows (Classic)
**Hint:** Binary search on minimum distance, greedily place cows
**Pattern:** Binary search on answer + greedy placement

### 11. Peak Index in a Mountain Array
**Hint:** If arr[mid] < arr[mid+1], peak is on right
**Pattern:** Finding local maximum

### 12. Sqrt(x)
**Hint:** Binary search on [0, x], find largest i where i*i <= x
**Pattern:** Integer square root

### 13. Find Kth Smallest Pair Distance
**Hint:** Binary search on distance, count pairs <= mid
**Pattern:** Binary search on answer + counting

### 14. Magnetic Force Between Two Balls
**Hint:** Binary search on force (distance), check if can place m balls
**Pattern:** Binary search on answer + greedy placement

### 15. Median of Two Sorted Arrays
**Hint:** Binary search on partition, ensure left <= right across arrays
**Pattern:** Partition-based binary search

---

## Binary Search Types

### 1. Standard Binary Search (Find Exact)
```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = left + (right - left) // 2
        
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1  # not found
```

### 2. Lower Bound (First >= target)
```python
def lower_bound(arr, target):
    left, right = 0, len(arr)
    
    while left < right:
        mid = left + (right - left) // 2
        
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid  # could be answer, keep searching left
    
    return left
```

### 3. Upper Bound (First > target)
```python
def upper_bound(arr, target):
    left, right = 0, len(arr)
    
    while left < right:
        mid = left + (right - left) // 2
        
        if arr[mid] <= target:
            left = mid + 1
        else:
            right = mid
    
    return left
```

### 4. Binary Search on Answer
```python
def binary_search_on_answer(arr, constraint):
    def is_feasible(mid):
        # Check if mid satisfies constraints
        pass
    
    left, right = min_possible, max_possible
    result = -1
    
    while left <= right:
        mid = left + (right - left) // 2
        
        if is_feasible(mid):
            result = mid  # found valid answer
            # Try to optimize (minimize or maximize)
            right = mid - 1  # for minimization
            # left = mid + 1  # for maximization
        else:
            left = mid + 1  # or right = mid - 1
    
    return result
```

## Key Concepts

### Monotonicity
- If answer X works, all values > X also work (or < X)
- Example: If can finish in 5 hours, can also finish in 6 hours

### Search Space
Not always array elements:
- Speed (Koko bananas)
- Capacity (ship packages)
- Distance (aggressive cows)
- Days (making bouquets)

### Feasibility Function
```python
def is_feasible(mid):
    # Simulate or count
    # Return True if mid satisfies all constraints
    pass
```

## Templates Comparison

| Problem Type | left | right | Condition | Update |
|-------------|------|-------|-----------|--------|
| Find exact | 0 | n-1 | arr[mid] == target | left/right = mid ± 1 |
| Lower bound | 0 | n | arr[mid] < target | right = mid |
| Upper bound | 0 | n | arr[mid] <= target | right = mid |
| On answer | min | max | is_feasible(mid) | Store + adjust |

## Common Mistakes
❌ Wrong initial bounds (off by one)
❌ Infinite loop (forgetting +1 or -1)
❌ Not checking feasibility correctly
❌ Confusing minimize vs maximize in "on answer"

## Pattern Recognition
🔍 Keywords for binary search:
- Sorted array
- Find minimum/maximum value that satisfies condition
- "In at most X days/hours/units"
- Minimize the maximum / Maximize the minimum

## Decision Tree
1. **Is data sorted?** → Direct binary search
2. **Searching for a value that satisfies constraint?** → Binary search on answer
3. **Need first/last occurrence?** → Lower/upper bound
4. **Rotated array?** → Modified binary search

## Practice Strategy
1. Problems 1-5: Master standard templates
2. Problems 6-10: Understand "binary search on answer"
3. Problems 11-15: Explain monotonicity clearly
4. **Critical**: Always prove why search space is monotonic