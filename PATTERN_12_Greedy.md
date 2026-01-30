# PATTERN 12: Greedy

## Core Idea
- Har step pe best local decision → global solution
- Must prove why greedy works (or counterexample exists)

## Mental Model
> "Is choice ko baad me regret nahi karunga."

## What Interviewers Test
- Proof of correctness
- Counterexample handling
- Confidence in logic
- **Greedy bina proof ke bola → reject vibes**

---

## Problems (15)

### 1. Jump Game
**Hint:** Track farthest reachable position
**Pattern:** Greedy reachability

### 2. Jump Game II
**Hint:** BFS-like, jump to farthest in current range
**Pattern:** Minimum jumps with greedy selection

### 3. Gas Station
**Hint:** If total gas ≥ total cost, solution exists; start from deficit point
**Pattern:** Circular array greedy

### 4. Assign Cookies
**Hint:** Sort both, assign smallest cookie to smallest greed
**Pattern:** Greedy matching

### 5. Candy
**Hint:** Two passes: left-to-right, then right-to-left
**Pattern:** Greedy with two-pass constraint satisfaction

### 6. Non-overlapping Intervals
**Hint:** Sort by end time, greedily select non-overlapping
**Pattern:** Interval scheduling

### 7. Merge Intervals
**Hint:** Sort by start, merge overlapping
**Pattern:** Interval merging

### 8. Insert Interval
**Hint:** Add before, merge overlapping, add after
**Pattern:** Interval insertion

### 9. Task Scheduler
**Hint:** Schedule most frequent task first, fill gaps
**Pattern:** Frequency-based greedy scheduling

### 10. Minimum Number of Arrows to Burst Balloons
**Hint:** Sort by end, shoot arrow when balloon ends
**Pattern:** Interval covering

### 11. Partition Labels
**Hint:** Track last occurrence, extend partition greedily
**Pattern:** Greedy partitioning with boundary extension

### 12. Queue Reconstruction by Height
**Hint:** Sort by height (desc), then insert by k position
**Pattern:** Greedy insertion with sorting

### 13. Lemonade Change
**Hint:** Greedily give largest bills first
**Pattern:** Cashier change greedy

### 14. Boats to Save People
**Hint:** Sort, pair heaviest with lightest
**Pattern:** Two-pointer greedy pairing

### 15. Reorganize String
**Hint:** Use most frequent character first, alternate
**Pattern:** Frequency-based greedy placement

---

## Greedy Patterns

### 1. Interval Scheduling (Activity Selection)
```python
def interval_scheduling(intervals):
    # Sort by end time
    intervals.sort(key=lambda x: x[1])
    
    count = 0
    last_end = float('-inf')
    
    for start, end in intervals:
        if start >= last_end:  # non-overlapping
            count += 1
            last_end = end
    
    return count
```
**Use**: Non-overlapping intervals, minimum arrows

### 2. Merge Intervals
```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])  # sort by start
    merged = [intervals[0]]
    
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:  # overlapping
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    
    return merged
```
**Use**: Merge intervals, insert interval

### 3. Two-Pointer Greedy Matching
```python
def matching(arr1, arr2):
    arr1.sort()
    arr2.sort()
    
    i = j = 0
    count = 0
    
    while i < len(arr1) and j < len(arr2):
        if arr1[i] <= arr2[j]:
            count += 1
            i += 1
            j += 1
        else:
            j += 1  # try next in arr2
    
    return count
```
**Use**: Assign cookies, boats to save people

### 4. Frequency-Based Greedy
```python
from collections import Counter
import heapq

def frequency_greedy(s, k):
    freq = Counter(s)
    max_heap = [-count for count in freq.values()]
    heapq.heapify(max_heap)
    
    # Process most frequent first
    while max_heap:
        # Get k most frequent
        temp = []
        for _ in range(min(k, len(max_heap))):
            count = -heapq.heappop(max_heap)
            if count > 1:
                temp.append(-(count - 1))
        
        # Push back
        for count in temp:
            heapq.heappush(max_heap, count)
```
**Use**: Task scheduler, reorganize string

### 5. Greedy with Two Passes
```python
def two_pass_greedy(arr):
    n = len(arr)
    result = [1] * n
    
    # Left to right
    for i in range(1, n):
        if arr[i] > arr[i-1]:
            result[i] = result[i-1] + 1
    
    # Right to left
    for i in range(n-2, -1, -1):
        if arr[i] > arr[i+1]:
            result[i] = max(result[i], result[i+1] + 1)
    
    return sum(result)
```
**Use**: Candy distribution

### 6. Jump Game Greedy
```python
def can_jump(nums):
    farthest = 0
    
    for i in range(len(nums)):
        if i > farthest:  # can't reach here
            return False
        farthest = max(farthest, i + nums[i])
        if farthest >= len(nums) - 1:
            return True
    
    return True
```

### 7. Minimum Jumps
```python
def min_jumps(nums):
    n = len(nums)
    if n <= 1:
        return 0
    
    jumps = 0
    current_end = 0
    farthest = 0
    
    for i in range(n - 1):
        farthest = max(farthest, i + nums[i])
        
        if i == current_end:  # reached end of current jump
            jumps += 1
            current_end = farthest
            
            if current_end >= n - 1:
                break
    
    return jumps
```

## Greedy vs DP Decision

| Problem Type | Greedy | DP |
|-------------|--------|-----|
| Activity selection | ✅ Sort by end time | ❌ Unnecessary |
| Coin change (unlimited supply) | ❌ Doesn't work | ✅ Optimal |
| Fractional knapsack | ✅ Sort by value/weight | ❌ Not needed |
| 0/1 Knapsack | ❌ Doesn't work | ✅ Optimal |
| Jump Game II | ✅ Track farthest | ✅ Also works |

## Proving Greedy Correctness

### Method 1: Exchange Argument
- Assume optimal solution differs from greedy
- Show you can "exchange" to get greedy solution without worse result
- Example: Interval scheduling - if you pick later-ending event, you can always swap for earlier-ending

### Method 2: Stay Ahead
- Show greedy solution is "at least as good" at every step
- Example: Jump Game - greedy always reaches farthest possible

### Method 3: Counterexample
- If you can't prove correctness, find counterexample
- Example: Coin change with coins [1, 3, 4] and target 6
  - Greedy: 4 + 1 + 1 = 3 coins
  - Optimal: 3 + 3 = 2 coins
  - **Greedy fails!**

## Common Greedy Strategies

### 1. Sort First
Most greedy problems require sorting:
- Sort by end time (intervals)
- Sort by value (assignment)
- Sort by frequency (scheduling)

### 2. Process in Order
- Largest/smallest first
- Most frequent first
- Earliest deadline first

### 3. Local Optimal → Global
Ensure local choice doesn't block better global solution

## Pattern Recognition

🔍 Keywords for greedy:
- Minimize/maximize something
- "At least", "at most"
- Scheduling, intervals, activities
- Assign, distribute, allocate
- Earliest, latest, smallest, largest

🔍 When greedy might work:
- Problem has optimal substructure
- Local optimal choice leads to global optimal
- No need to reconsider previous choices

🔍 When greedy won't work:
- Need to explore multiple possibilities
- Local optimal doesn't guarantee global
- Example counterexample exists

## Greedy Interview Tips

### Always Do This:
1. ✅ State greedy strategy clearly
2. ✅ Explain why it works (proof sketch)
3. ✅ Mention time complexity (usually O(n log n) for sorting)
4. ✅ Consider edge cases

### Never Do This:
❌ Say "greedy works" without explanation
❌ Assume greedy works without proof
❌ Ignore counterexamples when they exist

## Common Mistakes
❌ Not sorting when needed
❌ Wrong sorting criterion (sort by start vs end)
❌ Greedy when DP is needed
❌ Not handling edge cases (empty input, single element)

## Code Templates

### Template 1: Interval Problems
```python
def interval_problem(intervals):
    # Sort by appropriate key (usually start or end)
    intervals.sort(key=lambda x: x[1])  # or x[0]
    
    # Process greedily
    result = 0
    last = float('-inf')
    
    for start, end in intervals:
        if start >= last:  # or other condition
            result += 1
            last = end
    
    return result
```

### Template 2: Matching/Assignment
```python
def matching_problem(arr1, arr2):
    arr1.sort()
    arr2.sort()
    
    i = j = 0
    count = 0
    
    while i < len(arr1) and j < len(arr2):
        if condition_met(arr1[i], arr2[j]):
            count += 1
            i += 1
            j += 1
        else:
            j += 1  # or i += 1
    
    return count
```

### Template 3: Frequency-Based
```python
from collections import Counter

def frequency_problem(arr):
    freq = Counter(arr)
    # Sort by frequency (or use heap)
    sorted_freq = sorted(freq.items(), key=lambda x: -x[1])
    
    # Process most/least frequent first
    for item, count in sorted_freq:
        # greedy logic
        pass
```

## Practice Strategy
1. **Problems 1-5**: Master sorting strategies
2. **Problems 6-10**: Practice interval problems
3. **Problems 11-15**: Handle frequency-based greedy
4. **Critical**: For each problem, try to:
   - Find counterexample (if greedy doesn't work)
   - Prove correctness (if greedy works)
   - Compare with DP solution

## Final Checklist
Before submitting greedy solution:
1. ✅ Did I sort appropriately?
2. ✅ Can I prove this greedy choice is safe?
3. ✅ Have I considered a counterexample?
4. ✅ Are edge cases handled?
5. ✅ Is time complexity optimal?