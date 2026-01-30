# PATTERN 4: Sliding Window ⭐ (VERY IMPORTANT)

## Core Idea
- A window expands and contracts while maintaining a condition
- Window slides, doesn't jump randomly

## Mental Model
> "What condition makes the window valid or invalid?"

## What Interviewers Test
- Can you explain why you shrink?
- Do you track counts correctly?
- Can you keep O(n) under pressure?
- **Sliding window mastery makes interviews feel slow (in a good way).**

---

## Problems (15)

### 1. Longest Substring Without Repeating Characters
**Hint:** Expand right, shrink left when duplicate found
**Pattern:** Variable size window + character set

### 2. Minimum Window Substring
**Hint:** Expand until valid, then shrink while valid
**Pattern:** Variable size with frequency matching

### 3. Longest Repeating Character Replacement
**Hint:** Window valid if: window_size - max_freq <= k
**Pattern:** Variable size with replacement budget

### 4. Permutation in String
**Hint:** Fixed window of s1.length, compare frequency
**Pattern:** Fixed size window + frequency match

### 5. Find All Anagrams in a String
**Hint:** Similar to Permutation in String, collect all positions
**Pattern:** Fixed size window, sliding frequency

### 6. Max Consecutive Ones III
**Hint:** Window valid if zeros_count <= k
**Pattern:** Variable size with flip budget

### 7. Fruit Into Baskets
**Hint:** Longest subarray with at most 2 distinct elements
**Pattern:** Variable size with distinct count constraint

### 8. Subarrays with K Different Integers
**Hint:** exactly(k) = atMost(k) - atMost(k-1)
**Pattern:** Two sliding windows trick

### 9. Binary Subarrays With Sum
**Hint:** Count subarrays with sum = goal
**Pattern:** Prefix sum + sliding window

### 10. Sliding Window Maximum
**Hint:** Use deque to maintain decreasing order
**Pattern:** Fixed size + monotonic deque

### 11. Longest Subarray of 1s After Deleting One Element
**Hint:** Window valid if zeros_count <= 1
**Pattern:** Variable size with deletion budget

### 12. Minimum Size Subarray Sum
**Hint:** Expand until sum >= target, then shrink
**Pattern:** Variable size with sum condition

### 13. Replace the Substring for Balanced String
**Hint:** Shrink window where outside chars are balanced
**Pattern:** Variable size with balance condition

### 14. Count Number of Nice Subarrays
**Hint:** Transform odd to 1, even to 0, then sliding window
**Pattern:** Transformation + window counting

### 15. Grumpy Bookstore Owner
**Hint:** Fixed window of size minutes, maximize satisfied customers
**Pattern:** Fixed size optimization

---

## Sliding Window Types

### 1. Fixed Size Window
```python
def fixed_window(arr, k):
    window_sum = sum(arr[:k])  # initial window
    max_sum = window_sum
    
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]  # slide
        max_sum = max(max_sum, window_sum)
    
    return max_sum
```
**Use**: Average of subarrays, max consecutive ones in fixed window

### 2. Variable Size - Expand Until Invalid, Shrink
```python
def variable_window(arr):
    left = 0
    result = 0
    window_state = initialize()
    
    for right in range(len(arr)):
        # Expand: add arr[right] to window
        window_state = add(window_state, arr[right])
        
        # Shrink: while window invalid
        while not is_valid(window_state):
            window_state = remove(window_state, arr[left])
            left += 1
        
        # Update result
        result = max(result, right - left + 1)
    
    return result
```
**Use**: Longest substring without repeating, max consecutive ones with k flips

### 3. Variable Size - Shrink While Valid
```python
def variable_window_min(arr, target):
    left = 0
    min_len = float('inf')
    window_sum = 0
    
    for right in range(len(arr)):
        window_sum += arr[right]
        
        # Shrink while valid (sum >= target)
        while window_sum >= target:
            min_len = min(min_len, right - left + 1)
            window_sum -= arr[left]
            left += 1
    
    return min_len if min_len != float('inf') else 0
```
**Use**: Minimum size subarray sum

### 4. Counting Subarrays
```python
def count_subarrays(arr, k):
    # exactly(k) = atMost(k) - atMost(k-1)
    return at_most(arr, k) - at_most(arr, k - 1)

def at_most(arr, k):
    left = 0
    count = 0
    window_state = 0
    
    for right in range(len(arr)):
        window_state += arr[right]
        
        while window_state > k:
            window_state -= arr[left]
            left += 1
        
        count += right - left + 1  # all subarrays ending at right
    
    return count
```
**Use**: Subarrays with k different integers, binary subarrays with sum

## Window State Tracking

### Frequency Map
```python
from collections import defaultdict
freq = defaultdict(int)
freq[char] += 1  # expand
freq[char] -= 1  # shrink
if freq[char] == 0:
    del freq[char]
```

### Distinct Count
```python
distinct = len(freq)  # number of unique elements in window
```

### Replacement Budget
```python
max_freq = max(freq.values())
replacements_needed = window_size - max_freq
valid = replacements_needed <= k
```

## Common Mistakes
❌ Shrinking when should expand
❌ Not updating window state correctly
❌ Forgetting to remove left element when shrinking
❌ Confusing "at most k" with "exactly k"

## Pattern Recognition
🔍 Keywords that scream "sliding window":
- Longest/shortest substring
- Contiguous subarray
- At most k (distinct/flips/replacements)
- Fixed window size

## Decision Tree
1. **Fixed or variable size?**
   - Fixed → Slide by 1, maintain size
   - Variable → Expand/shrink based on condition
2. **Maximize or minimize?**
   - Maximize → Expand right, shrink when invalid
   - Minimize → Shrink while valid
3. **Counting subarrays?**
   - Use atMost(k) - atMost(k-1) trick

## Practice Strategy
1. Problems 1-5: Master expand/shrink logic
2. Problems 6-10: Handle distinct counts and budgets
3. Problems 11-15: Explain O(n) complexity proof
4. **Critical**: Draw window movement on paper for each problem