# PATTERN 8: Linked List

## Core Idea
- Sequential access only — no random access
- Pointer manipulation is everything
- Draw pictures! Visualize node connections before coding

## Mental Model
> "Where do my pointers need to point next?"

---

## Problems (15)

### 1. Reverse Linked List
**Hint:** Three pointers: prev, curr, next; rewire each link
**Pattern:** Iterative pointer reversal

#### ✅ Solution 1: Using Extra Space (Copy to Array)
**Approach:** Copy all values to an array, create a new list in reverse.

```java
import java.util.*;

class Solution {
    public ListNode reverseList(ListNode head) {
        List<Integer> values = new ArrayList<>();
        ListNode curr = head;
        while (curr != null) {
            values.add(curr.val);
            curr = curr.next;
        }
        
        ListNode dummy = new ListNode(0);
        curr = dummy;
        for (int i = values.size() - 1; i >= 0; i--) {
            curr.next = new ListNode(values.get(i));
            curr = curr.next;
        }
        
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Iterative In-Place
**Approach:** Use three pointers (prev, curr, next). At each step, reverse the current node's pointer.

```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null, curr = head;
        
        while (curr != null) {
            ListNode next = curr.next;   // save next
            curr.next = prev;            // reverse pointer
            prev = curr;                 // advance prev
            curr = next;                 // advance curr
        }
        
        return prev;   // prev is new head
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 2. Merge Two Sorted Lists
**Hint:** Dummy head, compare and attach smaller node
**Pattern:** Two-pointer merge with dummy head

#### ✅ Solution 1: Create New List
**Approach:** Create new nodes (not optimal but clear).

```java
class Solution {
    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = new ListNode(l1.val);
                l1 = l1.next;
            } else {
                curr.next = new ListNode(l2.val);
                l2 = l2.next;
            }
            curr = curr.next;
        }
        
        while (l1 != null) { curr.next = new ListNode(l1.val); l1 = l1.next; curr = curr.next; }
        while (l2 != null) { curr.next = new ListNode(l2.val); l2 = l2.next; curr = curr.next; }
        
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n)
- 💾 Space: O(m + n)

#### ✅ Solution 2: In-Place Merge (Reuse Nodes)
**Approach:** Rewire existing nodes without creating new ones.

```java
class Solution {
    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) {
                curr.next = l1;
                l1 = l1.next;
            } else {
                curr.next = l2;
                l2 = l2.next;
            }
            curr = curr.next;
        }
        
        curr.next = (l1 != null) ? l1 : l2;
        
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n)
- 💾 Space: O(1)

**Key Methods Used:**
- Dummy head: avoids special-casing the first node. At the end, `dummy.next` is the real head
- `curr.next = (l1 != null) ? l1 : l2` — attach remaining nodes in one step

---

### 3. Linked List Cycle
**Hint:** Fast and slow pointers — if they meet, there's a cycle
**Pattern:** Floyd's cycle detection

#### ✅ Solution 1: HashSet
**Approach:** Track visited nodes. If we see a node again, there's a cycle.

```java
import java.util.*;

class Solution {
    public boolean hasCycle(ListNode head) {
        Set<ListNode> visited = new HashSet<>();
        ListNode curr = head;
        
        while (curr != null) {
            if (visited.contains(curr)) return true;
            visited.add(curr);
            curr = curr.next;
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Floyd's Tortoise and Hare
**Approach:** Slow pointer moves 1 step, fast moves 2. If they meet, cycle exists.

```java
class Solution {
    public boolean hasCycle(ListNode head) {
        ListNode slow = head, fast = head;
        
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            
            if (slow == fast) return true;
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 4. Linked List Cycle II (Find Start)
**Hint:** After detection, reset one pointer to head, move both at same speed
**Pattern:** Floyd's algorithm phase 2

#### ✅ Solution 1: HashSet
**Approach:** Track visited nodes. First repeated node is the cycle start.

```java
import java.util.*;

class Solution {
    public ListNode detectCycle(ListNode head) {
        Set<ListNode> visited = new HashSet<>();
        ListNode curr = head;
        
        while (curr != null) {
            if (visited.contains(curr)) return curr;
            visited.add(curr);
            curr = curr.next;
        }
        
        return null;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Floyd's Phase 2
**Approach:** After slow and fast meet, reset one pointer to head. Move both at speed 1. They meet at the cycle start.

```java
class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head, fast = head;
        
        // Phase 1: detect cycle
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            
            if (slow == fast) {
                // Phase 2: find start
                ListNode start = head;
                while (start != slow) {
                    start = start.next;
                    slow = slow.next;
                }
                return start;
            }
        }
        
        return null;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 5. Remove Nth Node From End of List
**Hint:** Two pointers, n apart. When fast reaches end, slow is at target.
**Pattern:** Two-pointer gap technique

#### ✅ Solution 1: Two-Pass (Count Length)
**Approach:** Count the length, then remove the (length - n)th node.

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        int length = 0;
        ListNode curr = head;
        while (curr != null) { length++; curr = curr.next; }
        
        if (length == n) return head.next;   // remove head
        
        curr = head;
        for (int i = 0; i < length - n - 1; i++) curr = curr.next;
        curr.next = curr.next.next;
        
        return head;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two passes
- 💾 Space: O(1)

#### ✅ Solution 2: One-Pass (Two Pointers with Gap)
**Approach:** Fast pointer leads by n+1 steps. When fast reaches null, slow is right before the target.

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0, head);
        ListNode fast = dummy, slow = dummy;
        
        // Advance fast by n+1 steps
        for (int i = 0; i <= n; i++) fast = fast.next;
        
        // Move both until fast reaches end
        while (fast != null) {
            fast = fast.next;
            slow = slow.next;
        }
        
        slow.next = slow.next.next;   // remove target
        
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1)

---

### 6. Middle of the Linked List
**Hint:** Slow moves 1, fast moves 2. When fast ends, slow is at middle.
**Pattern:** Slow/fast pointer

#### ✅ Solution 1: Count and Find
**Approach:** Count total length, then advance to length/2.

```java
class Solution {
    public ListNode middleNode(ListNode head) {
        int count = 0;
        ListNode curr = head;
        while (curr != null) { count++; curr = curr.next; }
        
        curr = head;
        for (int i = 0; i < count / 2; i++) curr = curr.next;
        
        return curr;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Slow/Fast Pointer
**Approach:** When fast reaches the end, slow is at the middle.

```java
class Solution {
    public ListNode middleNode(ListNode head) {
        ListNode slow = head, fast = head;
        
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        return slow;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 7. Reorder List
**Hint:** Find middle, reverse second half, merge alternately
**Pattern:** Split + reverse + merge

#### ✅ Solution 1: Using Array
**Approach:** Store nodes in array, reorder using two pointers.

```java
import java.util.*;

class Solution {
    public void reorderList(ListNode head) {
        List<ListNode> nodes = new ArrayList<>();
        ListNode curr = head;
        while (curr != null) { nodes.add(curr); curr = curr.next; }
        
        int left = 0, right = nodes.size() - 1;
        while (left < right) {
            nodes.get(left).next = nodes.get(right);
            left++;
            if (left == right) break;
            nodes.get(right).next = nodes.get(left);
            right--;
        }
        nodes.get(left).next = null;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: In-Place (Three Steps)
**Approach:** 1) Find middle. 2) Reverse second half. 3) Merge two halves alternately.

```java
class Solution {
    public void reorderList(ListNode head) {
        if (head == null || head.next == null) return;
        
        // Step 1: Find middle
        ListNode slow = head, fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        // Step 2: Reverse second half
        ListNode second = slow.next;
        slow.next = null;
        ListNode prev = null;
        while (second != null) {
            ListNode next = second.next;
            second.next = prev;
            prev = second;
            second = next;
        }
        second = prev;
        
        // Step 3: Merge alternately
        ListNode first = head;
        while (second != null) {
            ListNode tmp1 = first.next, tmp2 = second.next;
            first.next = second;
            second.next = tmp1;
            first = tmp1;
            second = tmp2;
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 8. Add Two Numbers
**Hint:** Add digit by digit with carry
**Pattern:** Parallel traversal with carry

#### ✅ Solution 1: Convert to Numbers (Overflow Risk)
**Approach:** Convert lists to numbers, add, convert back. (Note: doesn't work for very large numbers.)

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        // This approach has overflow issues for large numbers
        // Shown for conceptual understanding only
        long num1 = 0, num2 = 0, mult = 1;
        while (l1 != null) { num1 += l1.val * mult; mult *= 10; l1 = l1.next; }
        mult = 1;
        while (l2 != null) { num2 += l2.val * mult; mult *= 10; l2 = l2.next; }
        
        long sum = num1 + num2;
        if (sum == 0) return new ListNode(0);
        
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        while (sum > 0) {
            curr.next = new ListNode((int)(sum % 10));
            sum /= 10;
            curr = curr.next;
        }
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Digit-by-Digit with Carry
**Approach:** Process both lists simultaneously, adding digits with carry.

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        int carry = 0;
        
        while (l1 != null || l2 != null || carry != 0) {
            int sum = carry;
            if (l1 != null) { sum += l1.val; l1 = l1.next; }
            if (l2 != null) { sum += l2.val; l2 = l2.next; }
            
            carry = sum / 10;
            curr.next = new ListNode(sum % 10);
            curr = curr.next;
        }
        
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(max(m, n))
- 💾 Space: O(max(m, n))

**Key Methods Used:**
- `carry != 0` in the while condition handles the case where the final sum produces an extra digit (e.g., 999 + 1 = 1000)
- `sum / 10` = carry, `sum % 10` = current digit

---

### 9. Palindrome Linked List
**Hint:** Find middle, reverse second half, compare
**Pattern:** Slow/fast + reverse + compare

#### ✅ Solution 1: Copy to Array
**Approach:** Copy values to array, use two-pointer palindrome check.

```java
import java.util.*;

class Solution {
    public boolean isPalindrome(ListNode head) {
        List<Integer> values = new ArrayList<>();
        ListNode curr = head;
        while (curr != null) { values.add(curr.val); curr = curr.next; }
        
        int left = 0, right = values.size() - 1;
        while (left < right) {
            if (!values.get(left).equals(values.get(right))) return false;
            left++;
            right--;
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Reverse Second Half In-Place
**Approach:** Find middle with slow/fast. Reverse second half. Compare both halves.

```java
class Solution {
    public boolean isPalindrome(ListNode head) {
        // Find middle
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        // Reverse second half
        ListNode prev = null;
        while (slow != null) {
            ListNode next = slow.next;
            slow.next = prev;
            prev = slow;
            slow = next;
        }
        
        // Compare
        ListNode left = head, right = prev;
        while (right != null) {
            if (left.val != right.val) return false;
            left = left.next;
            right = right.next;
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 10. Odd Even Linked List
**Hint:** Separate into odd-indexed and even-indexed lists, then connect
**Pattern:** Two-list split

#### ✅ Solution 1: Using Array
**Approach:** Collect values, rearrange with odds first then evens.

```java
import java.util.*;

class Solution {
    public ListNode oddEvenList(ListNode head) {
        if (head == null) return null;
        
        List<Integer> odds = new ArrayList<>(), evens = new ArrayList<>();
        ListNode curr = head;
        int idx = 1;
        while (curr != null) {
            if (idx % 2 == 1) odds.add(curr.val);
            else evens.add(curr.val);
            curr = curr.next;
            idx++;
        }
        
        curr = head;
        for (int val : odds) { curr.val = val; curr = curr.next; }
        for (int val : evens) { curr.val = val; curr = curr.next; }
        
        return head;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: In-Place Rewiring
**Approach:** Maintain two separate chains (odd and even). At the end, connect odd's tail to even's head.

```java
class Solution {
    public ListNode oddEvenList(ListNode head) {
        if (head == null) return null;
        
        ListNode odd = head;
        ListNode even = head.next;
        ListNode evenHead = even;
        
        while (even != null && even.next != null) {
            odd.next = even.next;
            odd = odd.next;
            even.next = odd.next;
            even = even.next;
        }
        
        odd.next = evenHead;   // connect odd tail to even head
        
        return head;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 11. Intersection of Two Linked Lists
**Hint:** Two pointers, when one ends switch to other list's head
**Pattern:** Length equalization

#### ✅ Solution 1: HashSet
**Approach:** Store all nodes of list A in a set. Walk list B and check.

```java
import java.util.*;

class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        Set<ListNode> visited = new HashSet<>();
        ListNode curr = headA;
        while (curr != null) { visited.add(curr); curr = curr.next; }
        
        curr = headB;
        while (curr != null) {
            if (visited.contains(curr)) return curr;
            curr = curr.next;
        }
        
        return null;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n)
- 💾 Space: O(m)

#### ✅ Solution 2: Two-Pointer Length Equalization
**Approach:** Pointer A walks listA then listB. Pointer B walks listB then listA. They meet at the intersection (or both reach null).

```java
class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        ListNode a = headA, b = headB;
        
        while (a != b) {
            a = (a != null) ? a.next : headB;
            b = (b != null) ? b.next : headA;
        }
        
        return a;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n)
- 💾 Space: O(1)

**Key Methods Used:**
- After switching lists, both pointers travel the same total distance (m + n), so they align at the intersection point

---

### 12. Sort List
**Hint:** Merge sort — find middle, split, sort each half, merge
**Pattern:** Merge sort on linked list

#### ✅ Solution 1: Copy to Array, Sort, Rebuild
**Approach:** Copy values to array, sort, write back.

```java
import java.util.*;

class Solution {
    public ListNode sortList(ListNode head) {
        List<Integer> values = new ArrayList<>();
        ListNode curr = head;
        while (curr != null) { values.add(curr.val); curr = curr.next; }
        
        Collections.sort(values);
        
        curr = head;
        for (int val : values) { curr.val = val; curr = curr.next; }
        
        return head;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n)
- 💾 Space: O(n)

#### ✅ Solution 2: Merge Sort (In-Place)
**Approach:** Find middle (slow/fast), split, recursively sort both halves, merge.

```java
class Solution {
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;
        
        // Find middle
        ListNode slow = head, fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        ListNode right = slow.next;
        slow.next = null;   // split
        
        ListNode leftSorted = sortList(head);
        ListNode rightSorted = sortList(right);
        
        return merge(leftSorted, rightSorted);
    }
    
    private ListNode merge(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) { curr.next = l1; l1 = l1.next; }
            else { curr.next = l2; l2 = l2.next; }
            curr = curr.next;
        }
        
        curr.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n)
- 💾 Space: O(log n) — recursion stack

---

### 13. Copy List with Random Pointer
**Hint:** HashMap old→copy, or interleave copies
**Pattern:** Clone with reference mapping

#### ✅ Solution 1: Two-Pass with HashMap
**Approach:** First pass: create all cloned nodes, map old→new. Second pass: set next and random pointers.

```java
import java.util.*;

class Solution {
    public Node copyRandomList(Node head) {
        if (head == null) return null;
        
        Map<Node, Node> map = new HashMap<>();
        
        // Pass 1: create clones
        Node curr = head;
        while (curr != null) {
            map.put(curr, new Node(curr.val));
            curr = curr.next;
        }
        
        // Pass 2: set pointers
        curr = head;
        while (curr != null) {
            map.get(curr).next = map.get(curr.next);
            map.get(curr).random = map.get(curr.random);
            curr = curr.next;
        }
        
        return map.get(head);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Interleaving (O(1) space)
**Approach:** 1) Insert cloned nodes next to originals. 2) Set random pointers. 3) Separate the two lists.

```java
class Solution {
    public Node copyRandomList(Node head) {
        if (head == null) return null;
        
        // Step 1: Interleave A→A'→B→B'→...
        Node curr = head;
        while (curr != null) {
            Node clone = new Node(curr.val);
            clone.next = curr.next;
            curr.next = clone;
            curr = clone.next;
        }
        
        // Step 2: Set random pointers
        curr = head;
        while (curr != null) {
            if (curr.random != null) {
                curr.next.random = curr.random.next;
            }
            curr = curr.next.next;
        }
        
        // Step 3: Separate lists
        Node dummy = new Node(0);
        Node copyCurr = dummy;
        curr = head;
        while (curr != null) {
            copyCurr.next = curr.next;
            copyCurr = copyCurr.next;
            curr.next = copyCurr.next;
            curr = curr.next;
        }
        
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1) — no map needed

---

### 14. Merge K Sorted Lists
**Hint:** Use a min-heap (priority queue) of list heads
**Pattern:** Priority queue merge

#### ✅ Solution 1: Merge One by One
**Approach:** Merge lists pairwise: merge list 0 with 1, result with 2, etc.

```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists == null || lists.length == 0) return null;
        
        ListNode result = lists[0];
        for (int i = 1; i < lists.length; i++) {
            result = merge(result, lists[i]);
        }
        
        return result;
    }
    
    private ListNode merge(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0), curr = dummy;
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) { curr.next = l1; l1 = l1.next; }
            else { curr.next = l2; l2 = l2.next; }
            curr = curr.next;
        }
        curr.next = (l1 != null) ? l1 : l2;
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k) — k lists, n total nodes
- 💾 Space: O(1)

#### ✅ Solution 2: Priority Queue (Min-Heap)
**Approach:** Add all list heads to a min-heap. Pop the smallest, add its next to the heap.

```java
import java.util.*;

class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        PriorityQueue<ListNode> pq = new PriorityQueue<>((a, b) -> a.val - b.val);
        
        for (ListNode head : lists) {
            if (head != null) pq.offer(head);
        }
        
        ListNode dummy = new ListNode(0);
        ListNode curr = dummy;
        
        while (!pq.isEmpty()) {
            ListNode smallest = pq.poll();
            curr.next = smallest;
            curr = curr.next;
            
            if (smallest.next != null) {
                pq.offer(smallest.next);
            }
        }
        
        return dummy.next;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log k) — n total nodes, each heap op is O(log k)
- 💾 Space: O(k) — heap of k list heads

**Key Methods Used:**
- `PriorityQueue<>((a, b) -> a.val - b.val)` — min-heap ordered by node value
- `pq.offer()` / `pq.poll()` — insert / extract-min

---

### 15. LRU Cache
**Hint:** HashMap + doubly linked list for O(1) get/put
**Pattern:** HashMap + DLL

#### ✅ Solution 1: LinkedHashMap (Java Built-in)
**Approach:** Java's `LinkedHashMap` with access-order mode directly supports LRU behavior.

```java
import java.util.*;

class LRUCache extends LinkedHashMap<Integer, Integer> {
    int capacity;
    
    public LRUCache(int capacity) {
        super(capacity, 0.75f, true);   // accessOrder = true
        this.capacity = capacity;
    }
    
    public int get(int key) {
        return super.getOrDefault(key, -1);
    }
    
    public void put(int key, int value) {
        super.put(key, value);
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}
```

**Complexity:** O(1) get/put

#### ✅ Solution 2: HashMap + Doubly Linked List (From Scratch)
**Approach:** HashMap maps key → DLL node. DLL maintains order: most recently used at tail, least recently used at head.

```java
import java.util.*;

class LRUCache {
    class Node {
        int key, value;
        Node prev, next;
        Node(int k, int v) { key = k; value = v; }
    }
    
    int capacity;
    Map<Integer, Node> map;
    Node head, tail;   // sentinel nodes
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        map = new HashMap<>();
        head = new Node(0, 0);
        tail = new Node(0, 0);
        head.next = tail;
        tail.prev = head;
    }
    
    public int get(int key) {
        if (!map.containsKey(key)) return -1;
        Node node = map.get(key);
        remove(node);
        addToTail(node);
        return node.value;
    }
    
    public void put(int key, int value) {
        if (map.containsKey(key)) {
            remove(map.get(key));
        }
        
        Node node = new Node(key, value);
        addToTail(node);
        map.put(key, node);
        
        if (map.size() > capacity) {
            Node lru = head.next;
            remove(lru);
            map.remove(lru.key);
        }
    }
    
    private void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
    
    private void addToTail(Node node) {
        node.prev = tail.prev;
        node.next = tail;
        tail.prev.next = node;
        tail.prev = node;
    }
}
```

**Complexity:**
- ⏱ Time: O(1) for both get and put
- 💾 Space: O(capacity)

**Key Methods Used:**
- Sentinel head/tail nodes eliminate null checks and simplify edge cases
- HashMap gives O(1) access to any node, DLL gives O(1) insertion/deletion

---

## Common Mistakes
❌ Losing reference to next node before rewiring
❌ Forgetting to handle null head or single-node lists
❌ Not using dummy head when new head might change
❌ Infinite loops from cycle-creating bugs

## Decision Tree
1. **Need to traverse once?** → Two pointers (gap or slow/fast)
2. **Modify structure?** → Multiple pointers, draw the rewiring
3. **Detect cycle?** → Floyd's algorithm
4. **Random access needed?** → Copy to array or use HashMap

## Practice Strategy
1. Problems 1-5: Core pointer manipulation
2. Problems 6-10: Slow/fast and split techniques
3. Problems 11-15: Advanced (merge K, LRU)