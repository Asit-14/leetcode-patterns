# PATTERN 8: Linked List (Pointer Discipline)

## Core Idea
- Pointers galat hue → answer galat, confidence bhi
- One-pass solutions with careful pointer manipulation

## Mental Model
> "Har node ko ek baar hi touch karna hai, bina extra memory."

## What Interviewers Test
- Slow/fast pointer ka control
- Dummy node ka sahi use
- Null handling
- **Linked list confidence = calm coding under pressure**

---

## Problems (15)

### 1. Reverse Linked List
**Hint:** Three pointers: prev, curr, next
**Pattern:** Iterative pointer reversal

### 2. Linked List Cycle
**Hint:** Slow-fast pointer (Floyd's)
**Pattern:** Cycle detection

### 3. Linked List Cycle II
**Hint:** After meeting, reset one pointer to head
**Pattern:** Cycle start detection

### 4. Merge Two Sorted Lists
**Hint:** Dummy node + pointer to build result
**Pattern:** Merge with dummy head

### 5. Remove Nth Node From End
**Hint:** Fast pointer moves n steps ahead, then both move
**Pattern:** Two-pointer with gap

### 6. Add Two Numbers
**Hint:** Traverse both, track carry
**Pattern:** Digit-by-digit addition

### 7. Intersection of Two Linked Lists
**Hint:** Two pointers, switch to other list when null
**Pattern:** Equal path lengths by switching

### 8. Palindrome Linked List
**Hint:** Find middle, reverse second half, compare
**Pattern:** Slow-fast + reverse + compare

### 9. Odd Even Linked List
**Hint:** Two separate lists (odd indices, even indices), merge
**Pattern:** Split and merge

### 10. Swap Nodes in Pairs
**Hint:** Use dummy node, swap in groups of 2
**Pattern:** Group reversal

### 11. Reverse Nodes in k-Group
**Hint:** Reverse k nodes at a time, connect groups
**Pattern:** Group reversal with count

### 12. Remove Duplicates from Sorted List
**Hint:** If curr.val == curr.next.val, skip next
**Pattern:** In-place removal

### 13. Copy List with Random Pointer
**Hint:** Interleave original and copy, then separate
**Pattern:** HashMap or interleaving technique

### 14. Reorder List
**Hint:** Find middle, reverse second half, merge alternately
**Pattern:** Split + reverse + merge

### 15. Flatten a Multilevel Doubly Linked List
**Hint:** DFS or stack to traverse child lists
**Pattern:** Recursive flattening

---

## Linked List Patterns

### 1. Dummy Node Pattern
```python
dummy = ListNode(0)
dummy.next = head
curr = dummy

while curr.next:
    # operations
    curr = curr.next

return dummy.next  # new head
```
**Use**: When head might change (merge, remove, insert)

### 2. Slow-Fast Pointer (Floyd's)
```python
slow = fast = head

while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    
    if slow == fast:  # cycle detected
        break

# slow is at middle (when no cycle)
```
**Use**: Find middle, detect cycle

### 3. Reverse Linked List
```python
prev = None
curr = head

while curr:
    next_temp = curr.next
    curr.next = prev
    prev = curr
    curr = next_temp

return prev  # new head
```
**Use**: Reverse entire list or segments

### 4. Two Pointers with Gap
```python
fast = head
for _ in range(n):
    fast = fast.next

slow = head
while fast:
    slow = slow.next
    fast = fast.next

# slow is at (len - n)th node
```
**Use**: Remove nth from end, find kth from end

### 5. Merge Two Lists
```python
dummy = ListNode(0)
tail = dummy

while l1 and l2:
    if l1.val < l2.val:
        tail.next = l1
        l1 = l1.next
    else:
        tail.next = l2
        l2 = l2.next
    tail = tail.next

tail.next = l1 if l1 else l2
return dummy.next
```
**Use**: Merge sorted lists, merge k lists

## Key Techniques

### Finding Middle
```python
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
# slow is at middle
```

### Cycle Detection
```python
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
    if slow == fast:
        return True  # cycle exists
return False
```

### Finding Cycle Start
```python
# After detecting cycle (slow == fast)
slow = head
while slow != fast:
    slow = slow.next
    fast = fast.next
return slow  # cycle start
```

### Intersection Point
```python
pA, pB = headA, headB
while pA != pB:
    pA = pA.next if pA else headB
    pB = pB.next if pB else headA
return pA  # intersection or None
```

## Common Mistakes
❌ Not checking for null before accessing .next
❌ Losing reference to head
❌ Infinite loops (forgetting to move pointers)
❌ Not using dummy node when head changes

## Edge Cases to Handle
- Empty list (head = None)
- Single node
- Two nodes
- Cycle vs no cycle
- Lists of different lengths

## Pattern Recognition
🔍 Keywords for linked list:
- Middle → Slow-fast pointer
- Cycle → Floyd's algorithm
- Reverse → Three pointers (prev, curr, next)
- Merge → Dummy node
- Nth from end → Two pointers with gap

## Code Templates

### Template 1: Single Pointer Traversal
```python
curr = head
while curr:
    # process curr
    curr = curr.next
```

### Template 2: Dummy Node Modification
```python
dummy = ListNode(0)
dummy.next = head
prev = dummy

while prev.next:
    if condition:
        prev.next = prev.next.next  # remove
    else:
        prev = prev.next

return dummy.next
```

### Template 3: Recursive
```python
def recursive(head):
    if not head or not head.next:
        return head
    
    rest = recursive(head.next)
    # process head and rest
    return new_head
```

## Practice Strategy
1. Problems 1-5: Master pointer manipulation without bugs
2. Problems 6-10: Handle edge cases confidently
3. Problems 11-15: Explain space complexity (O(1) in-place)
4. **Critical**: Draw diagrams for every pointer movement