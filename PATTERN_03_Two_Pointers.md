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

#### ✅ Solution 1: Reverse String Compare
**Approach:** Clean the string (keep only alphanumeric, convert to lowercase), then compare it with its reverse. If they match, it's a palindrome.

```java
class Solution {
    public boolean isPalindrome(String s) {
        StringBuilder cleaned = new StringBuilder();
        
        for (char c : s.toCharArray()) {
            if (Character.isLetterOrDigit(c)) {
                cleaned.append(Character.toLowerCase(c));
            }
        }
        
        String original = cleaned.toString();
        String reversed = cleaned.reverse().toString();
        
        return original.equals(reversed);
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — one pass to clean, one to reverse
- 💾 Space: O(n) — cleaned string + reversed copy

**Key Methods Used:**
- `Character.isLetterOrDigit(c)` — checks if character is alphanumeric (letter or digit)
- `Character.toLowerCase(c)` — converts to lowercase for case-insensitive comparison
- `StringBuilder.reverse()` — reverses the string in-place and returns itself

#### ✅ Solution 2: Two Pointers (Optimal)
**Approach:** Use two pointers from both ends. Skip non-alphanumeric characters. Compare the cleaned characters. If all match, it's a palindrome.

```java
class Solution {
    public boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;
        
        while (left < right) {
            // Skip non-alphanumeric from left
            while (left < right && !Character.isLetterOrDigit(s.charAt(left)))
                left++;
            
            // Skip non-alphanumeric from right
            while (left < right && !Character.isLetterOrDigit(s.charAt(right)))
                right--;
            
            // Compare characters (case-insensitive)
            if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right)))
                return false;
            
            left++;
            right--;
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — no extra string created

---

### 2. Container With Most Water
**Hint:** Move pointer with smaller height
**Pattern:** Greedy pointer movement

#### ✅ Solution 1: Brute Force (All Pairs)
**Approach:** Try all pairs of lines and compute the area. Track the maximum.

```java
class Solution {
    public int maxArea(int[] height) {
        int maxWater = 0;
        int n = height.length;
        
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                int area = Math.min(height[i], height[j]) * (j - i);
                maxWater = Math.max(maxWater, area);
            }
        }
        
        return maxWater;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — all pairs
- 💾 Space: O(1)

#### ✅ Solution 2: Two Pointers (Greedy)
**Approach:** Start with widest container (left=0, right=n-1). The area is limited by the shorter line. Moving the taller line inward can never increase the area (width decreases, height stays bounded). So always move the shorter line inward, hoping to find a taller one.

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0, right = height.length - 1;
        int maxWater = 0;
        
        while (left < right) {
            int area = Math.min(height[left], height[right]) * (right - left);
            maxWater = Math.max(maxWater, area);
            
            // Move the shorter pointer inward
            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }
        
        return maxWater;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1)

**Key Methods Used:**
- `Math.min(height[left], height[right])` — water level is limited by the shorter wall
- Moving the shorter pointer is greedy: we can't gain more by moving the taller one since the area is bounded by `min(left, right) × width`

---

### 3. Two Sum II – Input Array Is Sorted
**Hint:** If sum too small, move left++; if too large, move right--
**Pattern:** Binary decision for pointer movement

#### ✅ Solution 1: HashMap (Same as Two Sum)
**Approach:** Use a hashmap to find the complement. Works on any array, not just sorted.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] twoSum(int[] numbers, int target) {
        Map<Integer, Integer> seen = new HashMap<>();
        
        for (int i = 0; i < numbers.length; i++) {
            int complement = target - numbers[i];
            if (seen.containsKey(complement)) {
                return new int[]{seen.get(complement) + 1, i + 1};  // 1-indexed
            }
            seen.put(numbers[i], i);
        }
        
        return new int[]{};
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — hashmap (doesn't use the sorted property!)

#### ✅ Solution 2: Two Pointers (Optimal for Sorted)
**Approach:** Since the array is sorted, use two pointers at both ends. If sum is too small, move left pointer right (get larger). If sum is too big, move right pointer left (get smaller).

```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0, right = numbers.length - 1;
        
        while (left < right) {
            int sum = numbers[left] + numbers[right];
            
            if (sum == target) {
                return new int[]{left + 1, right + 1};   // 1-indexed
            } else if (sum < target) {
                left++;    // need larger sum
            } else {
                right--;   // need smaller sum
            }
        }
        
        return new int[]{};
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — no extra space! Better than hashmap approach

---

### 4. Remove Duplicates from Sorted Array
**Hint:** Slow pointer for unique position, fast for scanning
**Pattern:** Slow-fast for in-place modification

#### ✅ Solution 1: Using Extra Array
**Approach:** Copy unique elements to a new array, then copy back.

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public int removeDuplicates(int[] nums) {
        List<Integer> unique = new ArrayList<>();
        unique.add(nums[0]);
        
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] != nums[i - 1]) {
                unique.add(nums[i]);
            }
        }
        
        for (int i = 0; i < unique.size(); i++) {
            nums[i] = unique.get(i);
        }
        
        return unique.size();
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — extra list

#### ✅ Solution 2: Two Pointers (In-Place)
**Approach:** `slow` points to the last unique position. `fast` scans ahead. When `fast` finds a new value, move `slow` forward and copy the value there.

```java
class Solution {
    public int removeDuplicates(int[] nums) {
        if (nums.length == 0) return 0;
        
        int slow = 0;   // last unique position
        
        for (int fast = 1; fast < nums.length; fast++) {
            if (nums[fast] != nums[slow]) {
                slow++;
                nums[slow] = nums[fast];   // place new unique element
            }
        }
        
        return slow + 1;   // length = last index + 1
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — in-place

**Key Methods Used:**
- Slow-fast pointer: `slow` tracks where to write, `fast` tracks where to read. This is the classic in-place array compaction pattern

---

### 5. Move Zeroes
**Hint:** Slow pointer for non-zero position, fast for scanning
**Pattern:** Partition pattern

#### ✅ Solution 1: Extra Array
**Approach:** Collect all non-zero elements, then fill the remaining positions with zeros.

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int[] result = new int[nums.length];   // initialized to all 0s
        int idx = 0;
        
        for (int num : nums) {
            if (num != 0) {
                result[idx++] = num;
            }
        }
        
        System.arraycopy(result, 0, nums, 0, nums.length);
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — extra array

**Key Methods Used:**
- `System.arraycopy(src, srcPos, dest, destPos, length)` — efficient native array copy

#### ✅ Solution 2: Two Pointers (In-Place Swap)
**Approach:** `slow` tracks the next position for a non-zero element. When `fast` finds non-zero, swap it with `slow` position. All zeros naturally drift to the end.

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int slow = 0;
        
        for (int fast = 0; fast < nums.length; fast++) {
            if (nums[fast] != 0) {
                // Swap nums[slow] and nums[fast]
                int temp = nums[slow];
                nums[slow] = nums[fast];
                nums[fast] = temp;
                slow++;
            }
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — in-place

---

### 6. Squares of a Sorted Array
**Hint:** Two pointers from ends, compare absolute values
**Pattern:** Merge-like approach from both ends

#### ✅ Solution 1: Square and Sort
**Approach:** Square every element, then sort. Simple but not optimal.

```java
import java.util.Arrays;

class Solution {
    public int[] sortedSquares(int[] nums) {
        int[] result = new int[nums.length];
        
        for (int i = 0; i < nums.length; i++) {
            result[i] = nums[i] * nums[i];
        }
        
        Arrays.sort(result);
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n) — due to sorting
- 💾 Space: O(n) — result array

#### ✅ Solution 2: Two Pointers from Ends (Optimal)
**Approach:** The largest squares come from the ends (most negative or most positive). Compare absolute values at both ends, place the larger square at the back of the result array, and move that pointer inward.

```java
class Solution {
    public int[] sortedSquares(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        int left = 0, right = n - 1;
        int pos = n - 1;   // fill from back
        
        while (left <= right) {
            int leftSq = nums[left] * nums[left];
            int rightSq = nums[right] * nums[right];
            
            if (leftSq > rightSq) {
                result[pos--] = leftSq;
                left++;
            } else {
                result[pos--] = rightSq;
                right--;
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(n) — result array (required by output)

**Key Methods Used:**
- Filling from back (`pos--`) is the key trick: largest square goes at the end, working towards the front
- Works because input is sorted: largest absolute values are always at the extremes

---

### 7. 3Sum
**Hint:** Sort first, fix one element, then two pointers
**Pattern:** Fixed + two pointers

#### ✅ Solution 1: Brute Force (Three Loops)
**Approach:** Try all triplets. Use a set to avoid duplicates. Sort each triplet to create a canonical form.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        Set<List<Integer>> resultSet = new HashSet<>();
        int n = nums.length;
        Arrays.sort(nums);
        
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                for (int k = j + 1; k < n; k++) {
                    if (nums[i] + nums[j] + nums[k] == 0) {
                        resultSet.add(Arrays.asList(nums[i], nums[j], nums[k]));
                    }
                }
            }
        }
        
        return new ArrayList<>(resultSet);
    }
}
```

**Complexity:**
- ⏱ Time: O(n³) — three nested loops
- 💾 Space: O(n) — set for deduplication

#### ✅ Solution 2: Sort + Two Pointers (Optimal)
**Approach:** Sort the array. Fix one element `nums[i]`, then use two pointers on the remaining elements to find pairs that sum to `-nums[i]`. Skip duplicates at every level.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(nums);
        
        for (int i = 0; i < nums.length - 2; i++) {
            // Skip duplicate for first element
            if (i > 0 && nums[i] == nums[i - 1]) continue;
            
            int left = i + 1, right = nums.length - 1;
            int target = -nums[i];
            
            while (left < right) {
                int sum = nums[left] + nums[right];
                
                if (sum == target) {
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                    
                    // Skip duplicates for second and third elements
                    while (left < right && nums[left] == nums[left + 1]) left++;
                    while (left < right && nums[right] == nums[right - 1]) right--;
                    
                    left++;
                    right--;
                } else if (sum < target) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — outer loop O(n) × inner two-pointer O(n)
- 💾 Space: O(1) — excluding output

**Key Methods Used:**
- `Arrays.sort(nums)` — sorting is essential for both deduplication and two-pointer logic
- `Arrays.asList(a, b, c)` — creates a fixed-size list from elements
- Duplicate skipping: `if (i > 0 && nums[i] == nums[i-1]) continue` prevents identical triplets

---

### 8. 3Sum Closest
**Hint:** Similar to 3Sum, track closest sum
**Pattern:** Fixed + two pointers with optimization

#### ✅ Solution 1: Brute Force
**Approach:** Try all triplets, track the one with sum closest to target.

```java
import java.util.Arrays;

class Solution {
    public int threeSumClosest(int[] nums, int target) {
        int closest = nums[0] + nums[1] + nums[2];
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                for (int k = j + 1; k < n; k++) {
                    int sum = nums[i] + nums[j] + nums[k];
                    if (Math.abs(sum - target) < Math.abs(closest - target)) {
                        closest = sum;
                    }
                }
            }
        }
        
        return closest;
    }
}
```

**Complexity:**
- ⏱ Time: O(n³)
- 💾 Space: O(1)

#### ✅ Solution 2: Sort + Two Pointers
**Approach:** Sort the array. Fix one element, use two pointers for the remaining. Track the closest sum to target. Move pointers based on comparison with target.

```java
import java.util.Arrays;

class Solution {
    public int threeSumClosest(int[] nums, int target) {
        Arrays.sort(nums);
        int closest = nums[0] + nums[1] + nums[2];
        
        for (int i = 0; i < nums.length - 2; i++) {
            int left = i + 1, right = nums.length - 1;
            
            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];
                
                if (Math.abs(sum - target) < Math.abs(closest - target)) {
                    closest = sum;
                }
                
                if (sum < target) {
                    left++;       // need larger sum
                } else if (sum > target) {
                    right--;      // need smaller sum
                } else {
                    return sum;   // exact match, can't get closer
                }
            }
        }
        
        return closest;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

**Key Methods Used:**
- `Math.abs(sum - target)` — distance from target. We minimize this distance
- Early return when `sum == target` — can't get closer than 0 distance

---

### 9. Sort Colors (Dutch National Flag)
**Hint:** Three pointers: left (0s), right (2s), current (scanner)
**Pattern:** Three-way partitioning

#### ✅ Solution 1: Counting Sort
**Approach:** Count 0s, 1s, and 2s, then overwrite the array.

```java
class Solution {
    public void sortColors(int[] nums) {
        int count0 = 0, count1 = 0, count2 = 0;
        
        for (int num : nums) {
            if (num == 0) count0++;
            else if (num == 1) count1++;
            else count2++;
        }
        
        int idx = 0;
        while (count0-- > 0) nums[idx++] = 0;
        while (count1-- > 0) nums[idx++] = 1;
        while (count2-- > 0) nums[idx++] = 2;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two passes
- 💾 Space: O(1)

#### ✅ Solution 2: Dutch National Flag (One-Pass, Three Pointers)
**Approach:** Three pointers: `low` (boundary of 0s), `mid` (current scanner), `high` (boundary of 2s). Move 0s to front, 2s to back, 1s stay in middle.

```java
class Solution {
    public void sortColors(int[] nums) {
        int low = 0, mid = 0, high = nums.length - 1;
        
        while (mid <= high) {
            if (nums[mid] == 0) {
                // Swap with low, both advance
                int temp = nums[low];
                nums[low] = nums[mid];
                nums[mid] = temp;
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                mid++;   // 1 is in correct middle section
            } else {   // nums[mid] == 2
                // Swap with high, only high decreases
                int temp = nums[mid];
                nums[mid] = nums[high];
                nums[high] = temp;
                high--;
                // Don't advance mid! The swapped value needs checking
            }
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — in-place

**Key Methods Used:**
- Three-way partition: `[0...low-1]` are 0s, `[low...mid-1]` are 1s, `[high+1...n-1]` are 2s
- When swapping with `high`, don't advance `mid` because the swapped element hasn't been checked yet

---

### 10. Backspace String Compare
**Hint:** Process from right to left, skip backspaces
**Pattern:** Two pointers from end with skip logic

#### ✅ Solution 1: Stack Simulation
**Approach:** Use a stack to build the final string. Push characters, pop on '#'. Compare final results.

```java
import java.util.Stack;

class Solution {
    public boolean backspaceCompare(String s, String t) {
        return buildString(s).equals(buildString(t));
    }
    
    private String buildString(String str) {
        Stack<Character> stack = new Stack<>();
        
        for (char c : str.toCharArray()) {
            if (c != '#') {
                stack.push(c);
            } else if (!stack.isEmpty()) {
                stack.pop();
            }
        }
        
        return stack.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n + m)
- 💾 Space: O(n + m) — two stacks

#### ✅ Solution 2: Two Pointers from End (O(1) Space)
**Approach:** Process both strings from right to left. Count backspaces and skip characters accordingly. Compare the next valid characters from each string.

```java
class Solution {
    public boolean backspaceCompare(String s, String t) {
        int i = s.length() - 1, j = t.length() - 1;
        int skipS = 0, skipT = 0;
        
        while (i >= 0 || j >= 0) {
            // Find next valid char in s
            while (i >= 0) {
                if (s.charAt(i) == '#') { skipS++; i--; }
                else if (skipS > 0) { skipS--; i--; }
                else break;
            }
            
            // Find next valid char in t
            while (j >= 0) {
                if (t.charAt(j) == '#') { skipT++; j--; }
                else if (skipT > 0) { skipT--; j--; }
                else break;
            }
            
            // Compare characters
            if (i >= 0 && j >= 0 && s.charAt(i) != t.charAt(j)) return false;
            if ((i >= 0) != (j >= 0)) return false;   // one ended early
            
            i--;
            j--;
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n + m) — single pass each
- 💾 Space: O(1) — no extra space

**Key Methods Used:**
- Processing from right-to-left: backspaces delete the character to their LEFT, so scanning right-to-left lets us "skip" characters naturally
- `(i >= 0) != (j >= 0)` — checks if one string ended but the other didn't

---

### 11. Is Subsequence
**Hint:** Pointer in s advances only on match
**Pattern:** Matching subsequence with two pointers

#### ✅ Solution 1: Recursive Check
**Approach:** Recursively check if `s[0:]` is a subsequence of `t[0:]`. If characters match, advance both; otherwise advance only in t.

```java
class Solution {
    public boolean isSubsequence(String s, String t) {
        return helper(s, t, 0, 0);
    }
    
    private boolean helper(String s, String t, int i, int j) {
        if (i == s.length()) return true;    // all of s matched
        if (j == t.length()) return false;   // t exhausted
        
        if (s.charAt(i) == t.charAt(j)) {
            return helper(s, t, i + 1, j + 1);   // both advance
        }
        return helper(s, t, i, j + 1);            // only t advances
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — n = length of t
- 💾 Space: O(n) — recursion stack

#### ✅ Solution 2: Two Pointers (Iterative)
**Approach:** Pointer `i` in `s`, pointer `j` in `t`. When characters match, advance both. Otherwise advance only `j`. If `i` reaches end of `s`, it's a subsequence.

```java
class Solution {
    public boolean isSubsequence(String s, String t) {
        int i = 0, j = 0;
        
        while (i < s.length() && j < t.length()) {
            if (s.charAt(i) == t.charAt(j)) {
                i++;   // match found, advance s pointer
            }
            j++;   // always advance t pointer
        }
        
        return i == s.length();   // did we match all of s?
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass through t
- 💾 Space: O(1) — two pointers

---

### 12. Remove Element
**Hint:** Slow pointer for valid position, fast for scanning
**Pattern:** In-place filtering

#### ✅ Solution 1: Extra Array
**Approach:** Copy all non-target elements to a new array, then copy back.

```java
class Solution {
    public int removeElement(int[] nums, int val) {
        int[] temp = new int[nums.length];
        int idx = 0;
        
        for (int num : nums) {
            if (num != val) temp[idx++] = num;
        }
        
        System.arraycopy(temp, 0, nums, 0, idx);
        return idx;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Two Pointers (In-Place)
**Approach:** `slow` marks next write position. `fast` scans all elements. If element != val, write it at `slow` and advance.

```java
class Solution {
    public int removeElement(int[] nums, int val) {
        int slow = 0;
        
        for (int fast = 0; fast < nums.length; fast++) {
            if (nums[fast] != val) {
                nums[slow] = nums[fast];
                slow++;
            }
        }
        
        return slow;   // new length
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — in-place

---

### 13. Partition Labels
**Hint:** Track last occurrence, extend partition when needed
**Pattern:** Greedy extension with pointer

#### ✅ Solution 1: Brute Force (Check Each Partition)
**Approach:** For each starting position, find the smallest partition by tracking the last occurrence of each character within the current partition.

```java
import java.util.*;

class Solution {
    public List<Integer> partitionLabels(String s) {
        List<Integer> result = new ArrayList<>();
        int[] last = new int[26];
        
        // Record last occurrence of each character
        for (int i = 0; i < s.length(); i++) {
            last[s.charAt(i) - 'a'] = i;
        }
        
        int start = 0, end = 0;
        
        for (int i = 0; i < s.length(); i++) {
            end = Math.max(end, last[s.charAt(i) - 'a']);
            
            if (i == end) {
                result.add(end - start + 1);
                start = end + 1;
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two passes
- 💾 Space: O(1) — 26-element array

**Key Methods Used:**
- `last[c - 'a']` — stores the rightmost index where character `c` appears
- When `i == end`, the current partition is complete: all characters in this partition don't appear later

#### ✅ Solution 2: Merged Intervals Approach
**Approach:** Convert each character to an interval `[first occurrence, last occurrence]`. Merge overlapping intervals. Each merged interval is a partition.

```java
import java.util.*;

class Solution {
    public List<Integer> partitionLabels(String s) {
        int[] first = new int[26], last = new int[26];
        Arrays.fill(first, -1);
        
        for (int i = 0; i < s.length(); i++) {
            int c = s.charAt(i) - 'a';
            if (first[c] == -1) first[c] = i;
            last[c] = i;
        }
        
        // Merge intervals
        List<Integer> result = new ArrayList<>();
        int start = 0, end = 0;
        
        for (int i = 0; i < s.length(); i++) {
            int c = s.charAt(i) - 'a';
            end = Math.max(end, last[c]);
            
            if (i == end) {
                result.add(end - start + 1);
                start = i + 1;
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 14. Boats to Save People
**Hint:** Sort, pair heaviest with lightest if possible
**Pattern:** Greedy pairing from ends

#### ✅ Solution 1: Greedy without Sorting (Less Efficient)
**Approach:** Use a counting/bucket approach — but sorting + two pointers is more natural and comparable.

```java
import java.util.Arrays;

class Solution {
    public int numRescueBoats(int[] people, int limit) {
        Arrays.sort(people);
        int boats = 0;
        boolean[] used = new boolean[people.length];
        
        for (int i = people.length - 1; i >= 0; i--) {
            if (used[i]) continue;
            used[i] = true;
            boats++;
            
            // Try to pair with lightest unused person
            for (int j = 0; j < i; j++) {
                if (!used[j] && people[j] + people[i] <= limit) {
                    used[j] = true;
                    break;
                }
            }
        }
        
        return boats;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — nested search for partner
- 💾 Space: O(n) — used array

#### ✅ Solution 2: Sort + Two Pointers (Optimal)
**Approach:** Sort people by weight. Try to pair the heaviest person with the lightest. If they fit together, great — move both pointers. If not, the heaviest goes alone. Each boat carries at most 2 people.

```java
import java.util.Arrays;

class Solution {
    public int numRescueBoats(int[] people, int limit) {
        Arrays.sort(people);
        int left = 0, right = people.length - 1;
        int boats = 0;
        
        while (left <= right) {
            if (people[left] + people[right] <= limit) {
                left++;    // lightest person fits with heaviest
            }
            right--;       // heaviest always goes on a boat
            boats++;
        }
        
        return boats;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n) — sorting dominates
- 💾 Space: O(1) — in-place

**Key Methods Used:**
- `right--` always happens because heaviest person must go on a boat regardless
- `left++` only happens if lightest can ride with heaviest — greedy pairing always optimal

---

### 15. Trapping Rain Water
**Hint:** Two pointers with max_left and max_right tracking
**Pattern:** Two-pointer with running max

#### ✅ Solution 1: Precompute Left Max and Right Max Arrays
**Approach:** For each position, water stored = `min(maxLeft, maxRight) - height[i]`. Precompute arrays of max height from left and right.

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        if (n <= 2) return 0;
        
        int[] leftMax = new int[n];
        int[] rightMax = new int[n];
        
        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.max(leftMax[i - 1], height[i]);
        }
        
        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.max(rightMax[i + 1], height[i]);
        }
        
        int water = 0;
        for (int i = 0; i < n; i++) {
            water += Math.min(leftMax[i], rightMax[i]) - height[i];
        }
        
        return water;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — three passes
- 💾 Space: O(n) — two extra arrays

#### ✅ Solution 2: Two Pointers (O(1) Space)
**Approach:** Use two pointers from both ends with running `leftMax` and `rightMax`. Process the side with the smaller max, since that side determines the water level. Water at any position = min(leftMax, rightMax) - height.

```java
class Solution {
    public int trap(int[] height) {
        int left = 0, right = height.length - 1;
        int leftMax = 0, rightMax = 0;
        int water = 0;
        
        while (left < right) {
            if (height[left] < height[right]) {
                // Left side is limiting
                leftMax = Math.max(leftMax, height[left]);
                water += leftMax - height[left];   // water at this position
                left++;
            } else {
                // Right side is limiting
                rightMax = Math.max(rightMax, height[right]);
                water += rightMax - height[right]; // water at this position
                right--;
            }
        }
        
        return water;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — four variables

**Key Methods Used:**
- When `height[left] < height[right]`, we know `leftMax <= rightMax` (implied), so water is bounded by `leftMax`. We can safely compute water at the left position
- This is one of the most elegant two-pointer solutions in DSA

---

## Two Pointer Types

### 1. Opposite Direction (Convergence)
```java
int left = 0, right = arr.length - 1;
while (left < right) {
    if (condition) left++;
    else right--;
}
```
**Use**: Palindrome, two sum on sorted array, container with water

### 2. Same Direction (Slow-Fast)
```java
int slow = 0;
for (int fast = 0; fast < arr.length; fast++) {
    if (condition) {
        arr[slow] = arr[fast];
        slow++;
    }
}
return slow;  // new length
```
**Use**: Remove duplicates, move zeroes, partition

### 3. Fixed + Two Pointers
```java
for (int i = 0; i < arr.length; i++) {
    int left = i + 1, right = arr.length - 1;
    while (left < right) {
        // three elements: arr[i], arr[left], arr[right]
    }
}
```
**Use**: 3Sum, 4Sum

### 4. Sliding Distance
```java
int left = 0;
for (int right = 0; right < arr.length; right++) {
    while (right - left > k) {
        left++;
    }
}
```
**Use**: Subarray problems with size constraint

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