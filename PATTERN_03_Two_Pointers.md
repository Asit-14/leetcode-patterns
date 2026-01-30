# PATTERN 3: Two Pointers

## Core Idea
- Two indices move with rules
- They don't wander. They have purpose.

## Mental Model
> "What invariant am I preserving as pointers move?"

## What Interviewers Test
- Boundary control
- Off-by-one safety
- Logical pointer movement (not guessing)
- **If your pointers move randomly, it shows instantly.**

---

## Problems (15)

### 1. Valid Palindrome
**Hint:** Left and right pointers move inward, skip non-alphanumeric
**Pattern:** Two pointers from ends, convergence

### 2. Container With Most Water
**Hint:** Move pointer with smaller height
**Pattern:** Greedy pointer movement

### 3. Two Sum II – Input Array Is Sorted
**Hint:** If sum too small, move left++; if too large, move right--
**Pattern:** Binary decision for pointer movement

### 4. Remove Duplicates from Sorted Array
**Hint:** Slow pointer for unique position, fast for scanning
**Pattern:** Slow-fast for in-place modification

### 5. Move Zeroes
**Hint:** Slow pointer for non-zero position, fast for scanning
**Pattern:** Partition pattern

### 6. Squares of a Sorted Array
**Hint:** Two pointers from ends, compare absolute values
**Pattern:** Merge-like approach from both ends

### 7. 3Sum
**Hint:** Sort first, fix one element, then two pointers
**Pattern:** Fixed + two pointers

### 8. 3Sum Closest
**Hint:** Similar to 3Sum, track closest sum
**Pattern:** Fixed + two pointers with optimization

### 9. Sort Colors (Dutch National Flag)
**Hint:** Three pointers: left (0s), right (2s), current (scanner)
**Pattern:** Three-way partitioning

### 10. Backspace String Compare
**Hint:** Process from right to left, skip backspaces
**Pattern:** Two pointers from end with skip logic

### 11. Is Subsequence
**Hint:** Pointer in s advances only on match
**Pattern:** Matching subsequence with two pointers

### 12. Remove Element
**Hint:** Slow pointer for valid position, fast for scanning
**Pattern:** In-place filtering

### 13. Partition Labels
**Hint:** Track last occurrence, extend partition when needed
**Pattern:** Greedy extension with pointer

### 14. Boats to Save People
**Hint:** Sort, pair heaviest with lightest if possible
**Pattern:** Greedy pairing from ends

### 15. Trapping Rain Water
**Hint:** Two pointers with max_left and max_right tracking
**Pattern:** Two-pointer with running max

---

## Two Pointer Types

### 1. Opposite Direction (Convergence)
```python
left, right = 0, len(arr) - 1
while left < right:
    # process arr[left] and arr[right]
    if condition:
        left += 1
    else:
        right -= 1
```
**Use**: Palindrome, two sum on sorted array, container with water

### 2. Same Direction (Slow-Fast)
```python
slow = 0
for fast in range(len(arr)):
    if condition:
        arr[slow] = arr[fast]
        slow += 1
return slow  # new length
```
**Use**: Remove duplicates, move zeroes, partition

### 3. Fixed + Two Pointers
```python
for i in range(len(arr)):
    left, right = i + 1, len(arr) - 1
    while left < right:
        # three elements: arr[i], arr[left], arr[right]
        pass
```
**Use**: 3Sum, 4Sum

### 4. Sliding Distance
```python
left = 0
for right in range(len(arr)):
    while right - left > k:  # maintain window size
        left += 1
```
**Use**: Subarray problems with size constraint

## Code Template

```python
def two_pointers(arr):
    left, right = 0, len(arr) - 1
    result = []
    
    while left < right:
        # Calculate current state
        current = process(arr[left], arr[right])
        
        # Decision: which pointer to move?
        if current meets condition:
            result.append(current)
            left += 1
            right -= 1
        elif current < target:
            left += 1  # need larger value
        else:
            right -= 1  # need smaller value
    
    return result
```

## Common Mistakes
❌ Off-by-one errors (left <= right vs left < right)
❌ Moving both pointers when only one should move
❌ Not handling edge cases (empty, single element)
❌ Forgetting to skip duplicates in 3Sum

## Decision Tree
1. **Array sorted?** → Likely two pointers
2. **Need to compare ends?** → Opposite direction
3. **In-place modification?** → Slow-fast
4. **Finding pairs/triplets?** → Fixed + two pointers

## Practice Strategy
1. Problems 1-5: Focus on when to move which pointer
2. Problems 6-10: Handle edge cases (empty, duplicates)
3. Problems 11-15: Explain movement logic clearly