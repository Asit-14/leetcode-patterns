# PATTERN 2: Hashing (Frequency / Index Memory)

## Core Idea
- Trade memory for speed
- Store just enough information to avoid rework

## Mental Model
> "What do I want to remember about the past?"

## What Interviewers Test
- Do you know what to store (count, index, boolean)?
- Can you explain space–time tradeoffs?
- Do you avoid overengineering?
- **Good hashing solutions look boring. That's a compliment.**

---

## Problems (15)

### 1. Two Sum
**Hint:** Store (value → index) in hashmap, check if target - current exists
**Pattern:** Index memory for O(1) lookup

### 2. Subarray Sum Equals K
**Hint:** Store (prefix_sum → count), check if (current_sum - k) exists
**Pattern:** Prefix sum + frequency map

### 3. Group Anagrams
**Hint:** Sorted string or character count as key
**Pattern:** Categorization by canonical form

### 4. Longest Consecutive Sequence
**Hint:** Use set, start from sequence beginning (num-1 not in set)
**Pattern:** Set for O(1) membership + sequence detection

### 5. Top K Frequent Elements
**Hint:** Count frequency, then bucket sort or heap
**Pattern:** Frequency map + selection

### 6. First Unique Character in a String
**Hint:** Count frequency, then find first with count = 1
**Pattern:** Frequency map + linear scan

### 7. Ransom Note
**Hint:** Count characters in magazine, decrement for ransom
**Pattern:** Frequency matching

### 8. Isomorphic Strings
**Hint:** Two maps: s→t and t→s, ensure bijection
**Pattern:** Bidirectional mapping

### 9. Contains Duplicate II
**Hint:** Store (value → last_index), check distance
**Pattern:** Index memory with constraint

### 10. Happy Number
**Hint:** Store seen sums in set to detect cycle
**Pattern:** Cycle detection with set

### 11. Find Duplicate Number
**Hint:** Use array as hashmap OR Floyd's cycle detection
**Pattern:** In-place marking or cycle finding

### 12. Word Pattern
**Hint:** Similar to Isomorphic Strings, maintain bidirectional map
**Pattern:** Pattern matching with two hashmaps

### 13. Valid Sudoku
**Hint:** Use sets for rows, cols, boxes
**Pattern:** Membership checking across groups

### 14. Continuous Subarray Sum
**Hint:** Store (prefix_sum % k → index), check distance ≥ 2
**Pattern:** Modulo arithmetic + index memory

### 15. Count Number of Nice Subarrays
**Hint:** Transform: odd → 1, even → 0, then subarray sum = k
**Pattern:** Transformation + prefix sum hashing

---

## Hashing Types

### 1. Frequency Map
```python
from collections import Counter
freq = Counter(arr)  # or defaultdict(int)
```

### 2. Index Map
```python
index_map = {}
for i, val in enumerate(arr):
    index_map[val] = i  # store last occurrence
```

### 3. Set for Membership
```python
seen = set(arr)
if target in seen:  # O(1) lookup
    pass
```

### 4. Prefix Sum Map
```python
prefix_sum_map = {0: 1}  # base case
current_sum = 0
for num in arr:
    current_sum += num
    count += prefix_sum_map.get(current_sum - k, 0)
    prefix_sum_map[current_sum] = prefix_sum_map.get(current_sum, 0) + 1
```

## Code Template

```python
def hash_pattern(arr):
    hashmap = {}  # or set, or defaultdict
    result = 0
    
    for i, val in enumerate(arr):
        # Check if complement/target exists
        if complement in hashmap:
            result = process(hashmap[complement], val)
        
        # Store current information
        hashmap[val] = store_value(i, val)
    
    return result
```

## Common Mistakes
❌ Using list when set is sufficient
❌ Not handling base cases in prefix sum
❌ Forgetting to check before storing
❌ Overcomplicating the key

## Decision Tree
1. **Need O(1) lookup?** → Hash
2. **Need frequency?** → Counter or defaultdict(int)
3. **Need index?** → Map value to index
4. **Need existence check?** → Set

## Practice Strategy
1. Problems 1-5: Focus on what to store
2. Problems 6-10: Optimize space usage
3. Problems 11-15: Explain time-space tradeoff clearly