# PATTERN 7: Stack & Monotonic Stack

## Core Idea
- Stack sirf push–pop nahi hota
- Yeh "future ke answers delay karke rakhna" hota hai

## Mental Model
> "Jab tak current element rule todta nahi, tab tak past ko pending rakho."
> **Monotonic stack = stack jo hamesha increasing ya decreasing rahe**

## What Interviewers Test
- Kya tum samajhte ho kab pop karna hai
- Kya tum O(n²) se bach paate ho
- Kya tum intuition explain kar sakte ho
- **Monotonic stack samajh aa gaya = hard Medium easy lagne lagte hain**

---

## Problems (15)

### 1. Valid Parentheses
**Hint:** Push opening brackets, pop and match on closing brackets
**Pattern:** Stack for matching pairs

### 2. Min Stack
**Hint:** Two stacks or stack of (value, current_min) pairs
**Pattern:** Track minimum alongside values

### 3. Daily Temperatures
**Hint:** Monotonic stack (decreasing), store indices
**Pattern:** Pop when current > stack top, answer = current_index - popped_index

### 4. Next Greater Element I
**Hint:** Monotonic stack on nums2, build map of next greater
**Pattern:** Stack stores elements waiting for next greater

### 5. Next Greater Element II
**Hint:** Circular array → iterate twice (2n elements)
**Pattern:** Same as NGE I, but wrap around

### 6. Largest Rectangle in Histogram
**Hint:** For each bar as height, find left and right boundaries
**Pattern:** Monotonic increasing stack stores indices

### 7. Maximal Rectangle
**Hint:** Convert to multiple "largest histogram" problems
**Pattern:** Each row becomes histogram base

### 8. Evaluate Reverse Polish Notation
**Hint:** Push numbers, pop two on operator, push result
**Pattern:** Stack for operand storage

### 9. Remove K Digits
**Hint:** Monotonic increasing stack, remove larger digits
**Pattern:** Keep smallest digits in order

### 10. Simplify Path
**Hint:** Split by '/', use stack for directory navigation
**Pattern:** '..' pops, '.' skips, name pushes

### 11. Decode String
**Hint:** Stack stores (count, string_so_far) pairs
**Pattern:** Nested encoding handled by stack

### 12. Online Stock Span
**Hint:** Monotonic decreasing stack of (price, span) pairs
**Pattern:** Pop smaller prices, accumulate spans

### 13. Asteroid Collision
**Hint:** Stack for asteroids, pop on collision based on size
**Pattern:** Simulate collision with stack state

### 14. Sum of Subarray Minimums
**Hint:** For each element, find range where it's minimum
**Pattern:** Two monotonic stacks (previous/next smaller)

### 15. Trapping Rain Water (Stack Version)
**Hint:** Stack stores indices, calculate water when popping
**Pattern:** Monotonic stack identifies boundaries

---

## Stack Types

### 1. Basic Stack (Matching/Pairing)
```python
stack = []
for element in data:
    if opening_condition:
        stack.append(element)
    elif closing_condition:
        if stack:
            stack.pop()  # match pair
```
**Use**: Parentheses, brackets, tag matching

### 2. Monotonic Increasing Stack
```python
stack = []  # stores indices or values
for i in range(n):
    while stack and arr[stack[-1]] > arr[i]:
        stack.pop()  # maintain increasing order
    # process with stack top
    stack.append(i)
```
**Use**: Next smaller element, largest rectangle

### 3. Monotonic Decreasing Stack
```python
stack = []  # stores indices or values
for i in range(n):
    while stack and arr[stack[-1]] < arr[i]:
        idx = stack.pop()  # found next greater
        # calculate answer for arr[idx]
    stack.append(i)
```
**Use**: Next greater element, daily temperatures

### 4. Stack with Extra State
```python
stack = []  # stores tuples (value, extra_info)
for element in data:
    extra = calculate_extra(element, stack)
    stack.append((element, extra))
```
**Use**: Min stack, stock span

## Monotonic Stack Patterns

### Next Greater Element
```python
def nextGreater(arr):
    n = len(arr)
    result = [-1] * n
    stack = []  # decreasing stack of indices
    
    for i in range(n):
        while stack and arr[stack[-1]] < arr[i]:
            idx = stack.pop()
            result[idx] = arr[i]  # found next greater
        stack.append(i)
    
    return result
```

### Previous Smaller Element
```python
def previousSmaller(arr):
    n = len(arr)
    result = [-1] * n
    stack = []  # increasing stack
    
    for i in range(n):
        while stack and arr[stack[-1]] >= arr[i]:
            stack.pop()
        if stack:
            result[i] = arr[stack[-1]]
        stack.append(i)
    
    return result
```

### Count Subarrays (Range of Influence)
```python
# For each element, find range where it's min/max
left_smaller = [0] * n   # distance to previous smaller
right_smaller = [0] * n  # distance to next smaller

# contribution = arr[i] * left_smaller[i] * right_smaller[i]
```

## Key Concepts
- **Monotonic**: Maintaining increasing/decreasing order
- **When to Pop**: When current element breaks monotonicity
- **What to Store**: Indices (not values) for distance calculation
- **Time Complexity**: O(n) - each element pushed and popped once

## Common Mistakes
❌ Storing values instead of indices
❌ Not checking stack empty before accessing top
❌ Wrong monotonic order (increasing vs decreasing)
❌ Forgetting to handle remaining elements in stack

## Decision Tree

### When to use stack?
✅ Matching pairs (parentheses)
✅ "Next greater/smaller" element
✅ Range queries with min/max
✅ Parsing expressions
✅ Simulating process with undo/backtrack

### Monotonic Stack Recognition
- **Next Greater/Smaller**: Use monotonic stack
- **Range of Influence**: Element is min/max in how many subarrays
- **Rectangle Problems**: Histogram-based thinking

## Practice Strategy
1. Understand why O(n²) brute force exists
2. Identify what information past elements need from future
3. Choose monotonic order (increasing/decreasing)
4. Trace with small example
5. Explain why each element touched at most twice (push + pop)