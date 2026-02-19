# PATTERN 7: Stack / Monotonic Stack

## Core Idea
- Stack: last-in, first-out (LIFO) — process the most recent item first
- Monotonic Stack: maintains elements in sorted order (increasing or decreasing) to answer "next greater/smaller" queries

## Mental Model
> "What's the nearest thing that matters, looking backward?"

## What Interviewers Test
- Matching pairs (parentheses, tags)
- Next greater/smaller element
- Maintaining a useful order

---

## Problems (15)

### 1. Valid Parentheses
**Hint:** Push opening brackets, pop on closing and check match
**Pattern:** Stack for matching

#### ✅ Solution 1: Replace Pairs Until Empty
**Approach:** Repeatedly remove adjacent matching pairs from the string until no more can be removed. If empty, valid.

```java
class Solution {
    public boolean isValid(String s) {
        String prev = "";
        while (!s.equals(prev)) {
            prev = s;
            s = s.replace("()", "").replace("[]", "").replace("{}", "");
        }
        return s.isEmpty();
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — replace is O(n), up to n/2 passes
- 💾 Space: O(n)

#### ✅ Solution 2: Stack
**Approach:** Push opening brackets. On closing, check if top of stack matches. If mismatch or stack empty, invalid.

```java
import java.util.Stack;

class Solution {
    public boolean isValid(String s) {
        Stack<Character> stack = new Stack<>();
        
        for (char c : s.toCharArray()) {
            if (c == '(' || c == '[' || c == '{') {
                stack.push(c);
            } else {
                if (stack.isEmpty()) return false;
                char top = stack.pop();
                if (c == ')' && top != '(') return false;
                if (c == ']' && top != '[') return false;
                if (c == '}' && top != '{') return false;
            }
        }
        
        return stack.isEmpty();
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

---

### 2. Min Stack
**Hint:** Store current min alongside each element, or use two stacks
**Pattern:** Augmented stack

#### ✅ Solution 1: Two Stacks
**Approach:** Main stack for values, min stack tracks the minimum at each level.

```java
import java.util.Stack;

class MinStack {
    Stack<Integer> stack;
    Stack<Integer> minStack;
    
    public MinStack() {
        stack = new Stack<>();
        minStack = new Stack<>();
    }
    
    public void push(int val) {
        stack.push(val);
        int min = minStack.isEmpty() ? val : Math.min(val, minStack.peek());
        minStack.push(min);
    }
    
    public void pop() {
        stack.pop();
        minStack.pop();
    }
    
    public int top() {
        return stack.peek();
    }
    
    public int getMin() {
        return minStack.peek();
    }
}
```

**Complexity:** All operations O(1) time, O(n) space total

#### ✅ Solution 2: Single Stack with Pairs
**Approach:** Store `(value, currentMin)` pairs in a single stack.

```java
import java.util.Stack;

class MinStack {
    Stack<int[]> stack;   // each entry: [value, currentMin]
    
    public MinStack() {
        stack = new Stack<>();
    }
    
    public void push(int val) {
        int min = stack.isEmpty() ? val : Math.min(val, stack.peek()[1]);
        stack.push(new int[]{val, min});
    }
    
    public void pop() {
        stack.pop();
    }
    
    public int top() {
        return stack.peek()[0];
    }
    
    public int getMin() {
        return stack.peek()[1];
    }
}
```

**Complexity:** All operations O(1) time, O(n) space

---

### 3. Daily Temperatures
**Hint:** Monotonic decreasing stack, pop when current > top
**Pattern:** Next greater element

#### ✅ Solution 1: Brute Force
**Approach:** For each day, scan forward to find the next warmer day.

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] result = new int[n];
        
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (temperatures[j] > temperatures[i]) {
                    result[i] = j - i;
                    break;
                }
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Monotonic Stack
**Approach:** Process from left to right. Maintain a stack of indices in decreasing temperature order. When current temp > top, we found the next warmer day for the top. Pop and record the distance.

```java
import java.util.Stack;

class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] result = new int[n];
        Stack<Integer> stack = new Stack<>();   // stores indices
        
        for (int i = 0; i < n; i++) {
            while (!stack.isEmpty() && temperatures[i] > temperatures[stack.peek()]) {
                int prevDay = stack.pop();
                result[prevDay] = i - prevDay;
            }
            stack.push(i);
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — each index pushed and popped at most once
- 💾 Space: O(n)

---

### 4. Next Greater Element I
**Hint:** Precompute next greater for nums2 using monotonic stack, then map
**Pattern:** Next greater + hashmap lookup

#### ✅ Solution 1: Brute Force
**Approach:** For each element in nums1, find it in nums2, then scan right for the next greater.

```java
class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        int[] result = new int[nums1.length];
        
        for (int i = 0; i < nums1.length; i++) {
            boolean found = false;
            result[i] = -1;
            
            for (int j = 0; j < nums2.length; j++) {
                if (nums2[j] == nums1[i]) found = true;
                if (found && nums2[j] > nums1[i]) {
                    result[i] = nums2[j];
                    break;
                }
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(1)

#### ✅ Solution 2: Monotonic Stack + HashMap
**Approach:** Precompute next greater element for every element in nums2 using a monotonic stack. Store results in a map. Then look up each element of nums1.

```java
import java.util.*;

class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        Map<Integer, Integer> nextGreater = new HashMap<>();
        Stack<Integer> stack = new Stack<>();
        
        for (int num : nums2) {
            while (!stack.isEmpty() && stack.peek() < num) {
                nextGreater.put(stack.pop(), num);
            }
            stack.push(num);
        }
        
        int[] result = new int[nums1.length];
        for (int i = 0; i < nums1.length; i++) {
            result[i] = nextGreater.getOrDefault(nums1[i], -1);
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n)
- 💾 Space: O(n) — map + stack

---

### 5. Evaluate Reverse Polish Notation
**Hint:** Push numbers, on operator pop two and push result
**Pattern:** Stack for expression evaluation

#### ✅ Solution 1: Stack Evaluation
**Approach:** Process tokens left to right. Push numbers. On operator, pop two operands, compute, push result.

```java
import java.util.Stack;

class Solution {
    public int evalRPN(String[] tokens) {
        Stack<Integer> stack = new Stack<>();
        
        for (String token : tokens) {
            if (token.equals("+") || token.equals("-") || 
                token.equals("*") || token.equals("/")) {
                int b = stack.pop();   // second operand (popped first)
                int a = stack.pop();   // first operand
                
                switch (token) {
                    case "+": stack.push(a + b); break;
                    case "-": stack.push(a - b); break;
                    case "*": stack.push(a * b); break;
                    case "/": stack.push(a / b); break;
                }
            } else {
                stack.push(Integer.parseInt(token));
            }
        }
        
        return stack.pop();
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

**Key Methods Used:**
- `Integer.parseInt(token)` — converts string to integer
- `switch` statement — cleaner than multiple if-else for operators
- Pop order matters: `b` is popped first (top), `a` second. For subtraction/division, order is `a op b`

#### ✅ Solution 2: Array as Stack (Faster)
**Approach:** Same logic but use an array as a stack (avoids Stack overhead).

```java
class Solution {
    public int evalRPN(String[] tokens) {
        int[] stack = new int[tokens.length];
        int top = -1;
        
        for (String token : tokens) {
            switch (token) {
                case "+": stack[--top] = stack[top] + stack[top + 1]; break;
                case "-": stack[--top] = stack[top] - stack[top + 1]; break;
                case "*": stack[--top] = stack[top] * stack[top + 1]; break;
                case "/": stack[--top] = stack[top] / stack[top + 1]; break;
                default: stack[++top] = Integer.parseInt(token);
            }
        }
        
        return stack[0];
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — but with less overhead than Stack class

---

### 6. Largest Rectangle in Histogram
**Hint:** Monotonic increasing stack, calculate area when height decreases
**Pattern:** Monotonic increasing stack

#### ✅ Solution 1: Brute Force (Expand from Each Bar)
**Approach:** For each bar, expand left and right to find the widest rectangle with that bar's height.

```java
class Solution {
    public int largestRectangleArea(int[] heights) {
        int maxArea = 0;
        int n = heights.length;
        
        for (int i = 0; i < n; i++) {
            int left = i, right = i;
            while (left > 0 && heights[left - 1] >= heights[i]) left--;
            while (right < n - 1 && heights[right + 1] >= heights[i]) right++;
            maxArea = Math.max(maxArea, heights[i] * (right - left + 1));
        }
        
        return maxArea;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Monotonic Stack
**Approach:** Maintain a stack of indices with increasing heights. When a shorter bar appears, pop taller bars and compute their rectangle area (they can't extend further right).

```java
import java.util.Stack;

class Solution {
    public int largestRectangleArea(int[] heights) {
        Stack<Integer> stack = new Stack<>();
        int maxArea = 0;
        int n = heights.length;
        
        for (int i = 0; i <= n; i++) {
            int currentHeight = (i == n) ? 0 : heights[i];
            
            while (!stack.isEmpty() && currentHeight < heights[stack.peek()]) {
                int height = heights[stack.pop()];
                int width = stack.isEmpty() ? i : i - stack.peek() - 1;
                maxArea = Math.max(maxArea, height * width);
            }
            
            stack.push(i);
        }
        
        return maxArea;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

**Key Methods Used:**
- Sentinel value `i == n → height = 0`: forces all remaining bars to be processed
- Width: if stack is empty after pop, the popped bar extends from index 0 to i-1 (width = i). Otherwise width = i - stack.peek() - 1

---

### 7. Decode String
**Hint:** Stack of (currentString, repeatCount)
**Pattern:** Nested structure processing

#### ✅ Solution 1: Recursive
**Approach:** Recursively process nested brackets, using an index pointer.

```java
class Solution {
    int idx = 0;
    
    public String decodeString(String s) {
        StringBuilder result = new StringBuilder();
        
        while (idx < s.length() && s.charAt(idx) != ']') {
            if (Character.isDigit(s.charAt(idx))) {
                int num = 0;
                while (idx < s.length() && Character.isDigit(s.charAt(idx))) {
                    num = num * 10 + (s.charAt(idx) - '0');
                    idx++;
                }
                idx++;   // skip '['
                String nested = decodeString(s);
                idx++;   // skip ']'
                
                while (num-- > 0) result.append(nested);
            } else {
                result.append(s.charAt(idx++));
            }
        }
        
        return result.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n × maxRepeat)
- 💾 Space: O(n)

#### ✅ Solution 2: Stack
**Approach:** Use two stacks (or one stack of pairs): one for repeat counts and one for accumulated strings. On `[`, push current state. On `]`, pop and repeat.

```java
import java.util.Stack;

class Solution {
    public String decodeString(String s) {
        Stack<StringBuilder> stringStack = new Stack<>();
        Stack<Integer> countStack = new Stack<>();
        StringBuilder current = new StringBuilder();
        int num = 0;
        
        for (char c : s.toCharArray()) {
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');   // build multi-digit number
            } else if (c == '[') {
                countStack.push(num);
                stringStack.push(current);
                current = new StringBuilder();
                num = 0;
            } else if (c == ']') {
                int repeat = countStack.pop();
                StringBuilder prev = stringStack.pop();
                for (int i = 0; i < repeat; i++) {
                    prev.append(current);
                }
                current = prev;
            } else {
                current.append(c);
            }
        }
        
        return current.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n × maxRepeat)
- 💾 Space: O(n)

---

### 8. Asteroid Collision
**Hint:** Stack: push right-moving, pop when left-moving collides
**Pattern:** Stack with collision simulation

#### ✅ Solution 1: Simulation with List
**Approach:** Process asteroids one by one. Handle collisions by comparing with the last surviving asteroid.

```java
import java.util.*;

class Solution {
    public int[] asteroidCollision(int[] asteroids) {
        List<Integer> result = new ArrayList<>();
        
        for (int ast : asteroids) {
            boolean alive = true;
            
            while (alive && ast < 0 && !result.isEmpty() && result.get(result.size() - 1) > 0) {
                int top = result.get(result.size() - 1);
                if (top < -ast) {
                    result.remove(result.size() - 1);   // right-moving destroyed
                } else if (top == -ast) {
                    result.remove(result.size() - 1);   // both destroyed
                    alive = false;
                } else {
                    alive = false;   // left-moving destroyed
                }
            }
            
            if (alive) result.add(ast);
        }
        
        return result.stream().mapToInt(i -> i).toArray();
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Stack
**Approach:** Use a stack. Push right-moving asteroids. When left-moving asteroid comes, resolve collisions with stack top.

```java
import java.util.Stack;

class Solution {
    public int[] asteroidCollision(int[] asteroids) {
        Stack<Integer> stack = new Stack<>();
        
        for (int ast : asteroids) {
            boolean alive = true;
            
            while (alive && ast < 0 && !stack.isEmpty() && stack.peek() > 0) {
                if (stack.peek() < -ast) {
                    stack.pop();       // right-moving destroyed
                } else if (stack.peek() == -ast) {
                    stack.pop();       // both destroyed
                    alive = false;
                } else {
                    alive = false;     // left-moving destroyed
                }
            }
            
            if (alive) stack.push(ast);
        }
        
        int[] result = new int[stack.size()];
        for (int i = result.length - 1; i >= 0; i--) {
            result[i] = stack.pop();
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

---

### 9. Remove All Adjacent Duplicates in String
**Hint:** Stack: push char, pop if top matches current
**Pattern:** Stack for adjacent pair removal

#### ✅ Solution 1: Iterative Replacement
**Approach:** Repeatedly scan and remove adjacent duplicates until no more exist.

```java
class Solution {
    public String removeDuplicates(String s) {
        StringBuilder sb = new StringBuilder(s);
        boolean changed = true;
        
        while (changed) {
            changed = false;
            for (int i = 0; i < sb.length() - 1; i++) {
                if (sb.charAt(i) == sb.charAt(i + 1)) {
                    sb.delete(i, i + 2);
                    changed = true;
                    break;
                }
            }
        }
        
        return sb.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(n)

#### ✅ Solution 2: Stack (StringBuilder as Stack)
**Approach:** Process characters one by one. If current matches the top of the stack, pop (remove). Otherwise push.

```java
class Solution {
    public String removeDuplicates(String s) {
        StringBuilder stack = new StringBuilder();   // using SB as a stack
        
        for (char c : s.toCharArray()) {
            if (stack.length() > 0 && stack.charAt(stack.length() - 1) == c) {
                stack.deleteCharAt(stack.length() - 1);   // pop matching
            } else {
                stack.append(c);   // push
            }
        }
        
        return stack.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

**Key Methods Used:**
- `StringBuilder` used as a stack: `append` = push, `deleteCharAt(length-1)` = pop, `charAt(length-1)` = peek
- More efficient than `Stack<Character>` due to less overhead

---

### 10. Online Stock Span
**Hint:** Monotonic stack: pop all smaller prices, accumulate spans
**Pattern:** Monotonic decreasing stack with span accumulation

#### ✅ Solution 1: Brute Force (Store All Prices)
**Approach:** Store all prices. For each query, scan backward until a higher price is found.

```java
import java.util.*;

class StockSpanner {
    List<Integer> prices;
    
    public StockSpanner() {
        prices = new ArrayList<>();
    }
    
    public int next(int price) {
        prices.add(price);
        int span = 1;
        
        for (int i = prices.size() - 2; i >= 0; i--) {
            if (prices.get(i) <= price) span++;
            else break;
        }
        
        return span;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) per call worst case
- 💾 Space: O(n)

#### ✅ Solution 2: Monotonic Stack
**Approach:** Stack stores `(price, span)` pairs. For each new price, pop all entries with smaller prices and accumulate their spans.

```java
import java.util.Stack;

class StockSpanner {
    Stack<int[]> stack;   // [price, span]
    
    public StockSpanner() {
        stack = new Stack<>();
    }
    
    public int next(int price) {
        int span = 1;
        
        while (!stack.isEmpty() && stack.peek()[0] <= price) {
            span += stack.pop()[1];   // absorb span of smaller prices
        }
        
        stack.push(new int[]{price, span});
        return span;
    }
}
```

**Complexity:**
- ⏱ Time: O(1) amortized per call — each element pushed/popped at most once
- 💾 Space: O(n)

---

### 11. Car Fleet
**Hint:** Sort by position descending, use stack for arrival times
**Pattern:** Monotonic stack on computed values

#### ✅ Solution 1: Sort + Linear Check
**Approach:** Sort cars by start position (closest to target first). Calculate arrival time. If current car arrives slower or equal to previous, it joins the fleet.

```java
import java.util.*;

class Solution {
    public int carFleet(int target, int[] position, int[] speed) {
        int n = position.length;
        int[][] cars = new int[n][2];
        for (int i = 0; i < n; i++) cars[i] = new int[]{position[i], speed[i]};
        
        Arrays.sort(cars, (a, b) -> b[0] - a[0]);   // sort by position desc
        
        int fleets = 0;
        double prevTime = 0;
        
        for (int[] car : cars) {
            double time = (double)(target - car[0]) / car[1];
            if (time > prevTime) {
                fleets++;
                prevTime = time;
            }
        }
        
        return fleets;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n) — sorting
- 💾 Space: O(n)

#### ✅ Solution 2: Stack Based
**Approach:** Same sorting, but explicitly use a stack of arrival times. A car forms a new fleet if its arrival time > stack top.

```java
import java.util.*;

class Solution {
    public int carFleet(int target, int[] position, int[] speed) {
        int n = position.length;
        int[][] cars = new int[n][2];
        for (int i = 0; i < n; i++) cars[i] = new int[]{position[i], speed[i]};
        
        Arrays.sort(cars, (a, b) -> b[0] - a[0]);
        
        Stack<Double> stack = new Stack<>();
        
        for (int[] car : cars) {
            double time = (double)(target - car[0]) / car[1];
            
            if (stack.isEmpty() || time > stack.peek()) {
                stack.push(time);   // new fleet
            }
            // else: joins existing fleet (slower car ahead)
        }
        
        return stack.size();
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n)
- 💾 Space: O(n)

---

### 12. Trapping Rain Water (Stack Approach)
**Hint:** Monotonic stack: process horizontal layers when height increases
**Pattern:** Monotonic stack for trapped water

#### ✅ Solution 1: Brute Force (Per Column)
**Approach:** For each column, find max height to its left and right. Water = min(maxLeft, maxRight) - height.

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        int water = 0;
        
        for (int i = 0; i < n; i++) {
            int maxLeft = 0, maxRight = 0;
            for (int j = 0; j <= i; j++) maxLeft = Math.max(maxLeft, height[j]);
            for (int j = i; j < n; j++) maxRight = Math.max(maxRight, height[j]);
            water += Math.min(maxLeft, maxRight) - height[i];
        }
        
        return water;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Monotonic Stack (Horizontal Layers)
**Approach:** Use a monotonic decreasing stack. When we encounter a bar taller than the stack top, water is trapped between them. Pop the top and compute the trapped water layer.

```java
import java.util.Stack;

class Solution {
    public int trap(int[] height) {
        Stack<Integer> stack = new Stack<>();
        int water = 0;
        
        for (int i = 0; i < height.length; i++) {
            while (!stack.isEmpty() && height[i] > height[stack.peek()]) {
                int bottom = stack.pop();
                if (stack.isEmpty()) break;
                
                int width = i - stack.peek() - 1;
                int h = Math.min(height[i], height[stack.peek()]) - height[bottom];
                water += width * h;
            }
            stack.push(i);
        }
        
        return water;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

---

### 13. Basic Calculator II
**Hint:** Stack for numbers, handle * and / immediately, + and - defer
**Pattern:** Stack with operator precedence

#### ✅ Solution 1: Stack with Deferred Addition
**Approach:** Process numbers and operators. For + and -, push to stack (deferred). For * and /, compute immediately with stack top.

```java
import java.util.Stack;

class Solution {
    public int calculate(String s) {
        Stack<Integer> stack = new Stack<>();
        int num = 0;
        char operator = '+';
        
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            }
            
            if ((!Character.isDigit(c) && c != ' ') || i == s.length() - 1) {
                switch (operator) {
                    case '+': stack.push(num); break;
                    case '-': stack.push(-num); break;
                    case '*': stack.push(stack.pop() * num); break;
                    case '/': stack.push(stack.pop() / num); break;
                }
                operator = c;
                num = 0;
            }
        }
        
        int result = 0;
        for (int val : stack) result += val;
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Without Stack (Track Previous and Current)
**Approach:** Track the previous number and current operation. Only commit to result when seeing + or -.

```java
class Solution {
    public int calculate(String s) {
        int result = 0, prev = 0, num = 0;
        char operator = '+';
        
        for (int i = 0; i < s.length(); i++) {
            char c = s.charAt(i);
            
            if (Character.isDigit(c)) {
                num = num * 10 + (c - '0');
            }
            
            if ((!Character.isDigit(c) && c != ' ') || i == s.length() - 1) {
                switch (operator) {
                    case '+': result += prev; prev = num; break;
                    case '-': result += prev; prev = -num; break;
                    case '*': prev *= num; break;
                    case '/': prev /= num; break;
                }
                operator = c;
                num = 0;
            }
        }
        
        return result + prev;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1) — no stack!

---

### 14. Remove K Digits
**Hint:** Monotonic increasing stack, remove larger digits from left
**Pattern:** Greedy with monotonic stack

#### ✅ Solution 1: Try All Combinations (Brute Force Concept + Greedy)
**Approach:** Greedily remove the first digit that is larger than the next digit. Repeat k times.

```java
class Solution {
    public String removeKdigits(String num, int k) {
        StringBuilder sb = new StringBuilder(num);
        
        while (k > 0) {
            int i = 0;
            while (i < sb.length() - 1 && sb.charAt(i) <= sb.charAt(i + 1)) {
                i++;
            }
            sb.deleteCharAt(i);
            k--;
        }
        
        // Remove leading zeros
        while (sb.length() > 0 && sb.charAt(0) == '0') sb.deleteCharAt(0);
        
        return sb.length() == 0 ? "0" : sb.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k)
- 💾 Space: O(n)

#### ✅ Solution 2: Monotonic Stack (Optimal)
**Approach:** Build the smallest number using a monotonic increasing stack. For each digit, while the stack top > current digit and we still have removals left, pop the stack top.

```java
class Solution {
    public String removeKdigits(String num, int k) {
        StringBuilder stack = new StringBuilder();
        
        for (char c : num.toCharArray()) {
            while (k > 0 && stack.length() > 0 && stack.charAt(stack.length() - 1) > c) {
                stack.deleteCharAt(stack.length() - 1);
                k--;
            }
            stack.append(c);
        }
        
        // Remove remaining k digits from end
        while (k > 0) {
            stack.deleteCharAt(stack.length() - 1);
            k--;
        }
        
        // Remove leading zeros
        while (stack.length() > 0 && stack.charAt(0) == '0') {
            stack.deleteCharAt(0);
        }
        
        return stack.length() == 0 ? "0" : stack.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

---

### 15. Next Greater Element II (Circular Array)
**Hint:** Iterate twice (simulate circular), use monotonic stack
**Pattern:** Monotonic stack + circular traversal

#### ✅ Solution 1: Brute Force with Modulo
**Approach:** For each element, check the next n-1 elements (with wraparound using modulo).

```java
class Solution {
    public int[] nextGreaterElements(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        Arrays.fill(result, -1);
        
        for (int i = 0; i < n; i++) {
            for (int j = 1; j < n; j++) {
                if (nums[(i + j) % n] > nums[i]) {
                    result[i] = nums[(i + j) % n];
                    break;
                }
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Monotonic Stack (Double Pass)
**Approach:** Iterate through the array twice (using `i % n`) to simulate circularity. Use a monotonic decreasing stack of indices.

```java
import java.util.*;

class Solution {
    public int[] nextGreaterElements(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        Arrays.fill(result, -1);
        Stack<Integer> stack = new Stack<>();
        
        for (int i = 0; i < 2 * n; i++) {
            int num = nums[i % n];
            
            while (!stack.isEmpty() && nums[stack.peek()] < num) {
                result[stack.pop()] = num;
            }
            
            if (i < n) stack.push(i);   // only push indices from first pass
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

**Key Methods Used:**
- `2 * n` iterations with `i % n`: simulates going through the array twice (circular behavior)
- Only push indices from the first pass (`i < n`) to avoid duplicate results

---

## Common Mistakes
❌ Forgetting to check if stack is empty before peeking/popping
❌ Wrong pop order for binary operators (a op b, not b op a)
❌ Not handling edge cases (empty input, single element)
❌ Using Stack when StringBuilder is more efficient

## Decision Tree
1. **Matching pairs?** → Stack
2. **Next greater/smaller?** → Monotonic stack
3. **Nested structure?** → Stack (push on open, pop on close)
4. **Expression evaluation?** → Stack for operands

## Practice Strategy
1. Problems 1-5: Basic stack operations
2. Problems 6-10: Monotonic stack pattern
3. Problems 11-15: Advanced applications