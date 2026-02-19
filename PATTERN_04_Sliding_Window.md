# PATTERN 4: Sliding Window

## Core Idea
- A moving frame over a contiguous subarray/substring
- Window expands (right++) and shrinks (left++) based on rules

## Mental Model
> "Expand to include, shrink to satisfy."

## What Interviewers Test
- Can you define your window state?
- Do you handle expand vs. shrink correctly?
- Can you articulate the invariant?
- **If the window logic looks like two nested for-loops, you're not using the pattern.**

---

## Problems (15)

### 1. Maximum Sum Subarray of Size K (Fixed Window)
**Hint:** Maintain sum of current window, slide by adding right and removing left
**Pattern:** Fixed-size sliding window

#### ✅ Solution 1: Brute Force (Sum Each Subarray)
**Approach:** For each starting index, sum the next k elements and track the maximum.

```java
class Solution {
    public int maxSumSubarray(int[] nums, int k) {
        int maxSum = Integer.MIN_VALUE;
        int n = nums.length;
        
        for (int i = 0; i <= n - k; i++) {
            int sum = 0;
            for (int j = i; j < i + k; j++) {
                sum += nums[j];
            }
            maxSum = Math.max(maxSum, sum);
        }
        
        return maxSum;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k) — sum k elements for each starting position
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window (Fixed)
**Approach:** Compute the sum of the first k elements. Then slide the window: add the new right element, remove the leftmost element. Track the maximum sum.

```java
class Solution {
    public int maxSumSubarray(int[] nums, int k) {
        // Compute initial window sum
        int windowSum = 0;
        for (int i = 0; i < k; i++) {
            windowSum += nums[i];
        }
        
        int maxSum = windowSum;
        
        // Slide: add right, remove left
        for (int i = k; i < nums.length; i++) {
            windowSum += nums[i] - nums[i - k];   // add new, remove old
            maxSum = Math.max(maxSum, windowSum);
        }
        
        return maxSum;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass after initial window
- 💾 Space: O(1)

**Key Methods Used:**
- `nums[i] - nums[i - k]` — sliding trick: add the new element entering the window and subtract the one leaving, O(1) per step instead of recalculating

---

### 2. Longest Substring Without Repeating Characters
**Hint:** Expand right, if duplicate found shrink from left until valid
**Pattern:** Variable-size window with set/map

#### ✅ Solution 1: Brute Force (Check All Substrings)
**Approach:** For every starting position, extend as far as possible while all characters are unique.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        int maxLen = 0;
        
        for (int i = 0; i < s.length(); i++) {
            Set<Character> seen = new HashSet<>();
            for (int j = i; j < s.length(); j++) {
                if (seen.contains(s.charAt(j))) break;
                seen.add(s.charAt(j));
                maxLen = Math.max(maxLen, j - i + 1);
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — nested loops
- 💾 Space: O(min(n, 128)) — set of characters

#### ✅ Solution 2: Sliding Window + HashMap
**Approach:** Maintain a window [left, right]. Use a map to track the last index of each character. When a duplicate is found, jump `left` to `lastIndex + 1` (skip all characters before the duplicate).

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int lengthOfLongestSubstring(String s) {
        Map<Character, Integer> lastIndex = new HashMap<>();
        int maxLen = 0;
        int left = 0;
        
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            
            if (lastIndex.containsKey(c) && lastIndex.get(c) >= left) {
                left = lastIndex.get(c) + 1;   // jump past the duplicate
            }
            
            lastIndex.put(c, right);
            maxLen = Math.max(maxLen, right - left + 1);
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass, each character processed once
- 💾 Space: O(min(n, 128)) — map of characters

**Key Methods Used:**
- `lastIndex.get(c) >= left` — crucial check: only consider the duplicate if it's within our current window. Old duplicates outside the window are irrelevant
- Jumping `left` past the duplicate is more efficient than incrementing `left` one at a time

---

### 3. Minimum Size Subarray Sum
**Hint:** Variable window: expand until sum >= target, then shrink
**Pattern:** Variable-size window, shrink when valid

#### ✅ Solution 1: Brute Force (All Subarrays)
**Approach:** For each starting point, extend until sum reaches target. Track minimum length.

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int minLen = Integer.MAX_VALUE;
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int sum = 0;
            for (int j = i; j < n; j++) {
                sum += nums[j];
                if (sum >= target) {
                    minLen = Math.min(minLen, j - i + 1);
                    break;
                }
            }
        }
        
        return minLen == Integer.MAX_VALUE ? 0 : minLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window (Variable Size)
**Approach:** Expand right to increase sum. Once sum >= target, shrink from left while maintaining the condition. Track the minimum valid window length.

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int left = 0, sum = 0;
        int minLen = Integer.MAX_VALUE;
        
        for (int right = 0; right < nums.length; right++) {
            sum += nums[right];   // expand
            
            while (sum >= target) {
                minLen = Math.min(minLen, right - left + 1);
                sum -= nums[left];   // shrink
                left++;
            }
        }
        
        return minLen == Integer.MAX_VALUE ? 0 : minLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — each element added/removed at most once
- 💾 Space: O(1)

**Key Methods Used:**
- `while (sum >= target)` — shrink loop. We keep shrinking as long as the window is valid, finding the smallest valid window
- The `while` (not `if`) is critical: we might be able to shrink multiple times

---

### 4. Permutation in String
**Hint:** Fixed window of size s1.length(), compare frequency maps
**Pattern:** Fixed-size window with frequency matching

#### ✅ Solution 1: Sort and Check All Windows
**Approach:** For each window of size `s1.length()` in s2, sort the window and compare with sorted s1.

```java
import java.util.Arrays;

class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int len1 = s1.length(), len2 = s2.length();
        if (len1 > len2) return false;
        
        char[] sorted1 = s1.toCharArray();
        Arrays.sort(sorted1);
        
        for (int i = 0; i <= len2 - len1; i++) {
            char[] window = s2.substring(i, i + len1).toCharArray();
            Arrays.sort(window);
            if (Arrays.equals(sorted1, window)) return true;
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k log k) — n windows, each sorted in O(k log k)
- 💾 Space: O(k) — sorted copies

#### ✅ Solution 2: Sliding Window with Frequency Array
**Approach:** Maintain a frequency count of the window. Compare with s1's frequency count. Use a `matches` counter to track how many of the 26 character frequencies match exactly.

```java
class Solution {
    public boolean checkInclusion(String s1, String s2) {
        if (s1.length() > s2.length()) return false;
        
        int[] s1Count = new int[26];
        int[] windowCount = new int[26];
        
        for (char c : s1.toCharArray()) s1Count[c - 'a']++;
        
        int len = s1.length();
        
        for (int i = 0; i < s2.length(); i++) {
            windowCount[s2.charAt(i) - 'a']++;   // add right
            
            if (i >= len) {
                windowCount[s2.charAt(i - len) - 'a']--;   // remove left
            }
            
            if (Arrays.equals(s1Count, windowCount)) return true;
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × 26) = O(n) — comparing 26-element arrays each step
- 💾 Space: O(1) — two fixed 26-element arrays

**Key Methods Used:**
- `Arrays.equals(arr1, arr2)` — compares two arrays element by element, returns true if all match
- Fixed-size window: when `i >= len`, remove the leftmost element (the one that's `len` positions back)

---

### 5. Find All Anagrams in a String
**Hint:** Similar to Permutation in String, collect all start indices
**Pattern:** Fixed-size window, collect matches

#### ✅ Solution 1: Sort and Compare All Windows
**Approach:** For each window of length `p.length()` in s, check if it's an anagram of p.

```java
import java.util.*;

class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> result = new ArrayList<>();
        int pLen = p.length(), sLen = s.length();
        if (pLen > sLen) return result;
        
        char[] sortedP = p.toCharArray();
        Arrays.sort(sortedP);
        
        for (int i = 0; i <= sLen - pLen; i++) {
            char[] window = s.substring(i, i + pLen).toCharArray();
            Arrays.sort(window);
            if (Arrays.equals(sortedP, window)) result.add(i);
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k log k)
- 💾 Space: O(k)

#### ✅ Solution 2: Sliding Window with Frequency Match
**Approach:** Same as Permutation in String (Problem 4), but collect all start indices instead of returning on first match.

```java
import java.util.*;

class Solution {
    public List<Integer> findAnagrams(String s, String p) {
        List<Integer> result = new ArrayList<>();
        if (p.length() > s.length()) return result;
        
        int[] pCount = new int[26];
        int[] windowCount = new int[26];
        
        for (char c : p.toCharArray()) pCount[c - 'a']++;
        
        int len = p.length();
        
        for (int i = 0; i < s.length(); i++) {
            windowCount[s.charAt(i) - 'a']++;
            
            if (i >= len) {
                windowCount[s.charAt(i - len) - 'a']--;
            }
            
            if (Arrays.equals(pCount, windowCount)) {
                result.add(i - len + 1);   // start index of this window
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — sliding window with O(26) comparison
- 💾 Space: O(1) — two fixed arrays

---

### 6. Maximum Average Subarray I
**Hint:** Fixed window of size k, track maximum sum
**Pattern:** Fixed-size sliding window

#### ✅ Solution 1: Brute Force
**Approach:** Sum each subarray of size k, track maximum average.

```java
class Solution {
    public double findMaxAverage(int[] nums, int k) {
        double maxAvg = Double.NEGATIVE_INFINITY;
        
        for (int i = 0; i <= nums.length - k; i++) {
            int sum = 0;
            for (int j = i; j < i + k; j++) {
                sum += nums[j];
            }
            maxAvg = Math.max(maxAvg, (double) sum / k);
        }
        
        return maxAvg;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k)
- 💾 Space: O(1)

#### ✅ Solution 2: Fixed Sliding Window
**Approach:** Compute sum of first k elements. Slide window, updating sum. Return maxSum / k.

```java
class Solution {
    public double findMaxAverage(int[] nums, int k) {
        int windowSum = 0;
        for (int i = 0; i < k; i++) windowSum += nums[i];
        
        int maxSum = windowSum;
        
        for (int i = k; i < nums.length; i++) {
            windowSum += nums[i] - nums[i - k];
            maxSum = Math.max(maxSum, windowSum);
        }
        
        return (double) maxSum / k;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

**Key Methods Used:**
- `(double) maxSum / k` — cast to double before division to avoid integer division truncation

---

### 7. Longest Repeating Character Replacement
**Hint:** Window valid if (window_size - max_count) <= k
**Pattern:** Variable window with character frequency

#### ✅ Solution 1: Brute Force (Check All Substrings)
**Approach:** For each substring, count the most frequent character. If `length - maxFreq <= k`, it's valid.

```java
class Solution {
    public int characterReplacement(String s, int k) {
        int maxLen = 0;
        
        for (int i = 0; i < s.length(); i++) {
            int[] count = new int[26];
            int maxFreq = 0;
            
            for (int j = i; j < s.length(); j++) {
                count[s.charAt(j) - 'A']++;
                maxFreq = Math.max(maxFreq, count[s.charAt(j) - 'A']);
                
                int replacements = (j - i + 1) - maxFreq;
                if (replacements <= k) {
                    maxLen = Math.max(maxLen, j - i + 1);
                } else {
                    break;
                }
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window
**Approach:** Expand window right. Track frequency of each character and the max frequency in the window. If `windowSize - maxFreq > k`, shrink from left. The key insight: `maxFreq` never needs to decrease — we only care about whether we can beat our best.

```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] count = new int[26];
        int left = 0, maxFreq = 0, maxLen = 0;
        
        for (int right = 0; right < s.length(); right++) {
            count[s.charAt(right) - 'A']++;
            maxFreq = Math.max(maxFreq, count[s.charAt(right) - 'A']);
            
            // Window invalid: need more than k replacements
            if ((right - left + 1) - maxFreq > k) {
                count[s.charAt(left) - 'A']--;
                left++;
            }
            
            maxLen = Math.max(maxLen, right - left + 1);
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — 26-element array

**Key Methods Used:**
- `windowSize - maxFreq` = characters that NEED to be replaced. If this exceeds k, window is invalid
- `maxFreq` doesn't decrease on shrink — this is an optimization. We only need a longer valid window to improve our answer

---

### 8. Minimum Window Substring
**Hint:** Expand to include all needed chars, then shrink to find minimum
**Pattern:** Variable window with requirement tracking

#### ✅ Solution 1: Brute Force
**Approach:** Check every substring, verify if it contains all characters of t.

```java
class Solution {
    public String minWindow(String s, String t) {
        int minLen = Integer.MAX_VALUE;
        String result = "";
        
        for (int i = 0; i < s.length(); i++) {
            for (int j = i; j < s.length(); j++) {
                String sub = s.substring(i, j + 1);
                if (containsAll(sub, t) && sub.length() < minLen) {
                    minLen = sub.length();
                    result = sub;
                }
            }
        }
        
        return result;
    }
    
    private boolean containsAll(String s, String t) {
        int[] need = new int[128];
        for (char c : t.toCharArray()) need[c]++;
        for (char c : s.toCharArray()) need[c]--;
        for (int n : need) if (n > 0) return false;
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n³) — n² substrings, each checked in O(n)
- 💾 Space: O(n)

#### ✅ Solution 2: Sliding Window (Optimal)
**Approach:** Use two pointers. Expand right to include characters. Track how many characters are "satisfied" (have enough count in window). When all satisfied, shrink from left to find the minimum valid window.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public String minWindow(String s, String t) {
        if (s.length() < t.length()) return "";
        
        Map<Character, Integer> need = new HashMap<>();
        for (char c : t.toCharArray()) {
            need.put(c, need.getOrDefault(c, 0) + 1);
        }
        
        int required = need.size();   // distinct chars needed
        int formed = 0;               // distinct chars satisfied
        Map<Character, Integer> windowCount = new HashMap<>();
        
        int left = 0;
        int minLen = Integer.MAX_VALUE;
        int minLeft = 0;
        
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            windowCount.put(c, windowCount.getOrDefault(c, 0) + 1);
            
            // Check if this character's count is now satisfied
            if (need.containsKey(c) && windowCount.get(c).intValue() == need.get(c).intValue()) {
                formed++;
            }
            
            // Shrink from left while window is valid
            while (formed == required) {
                if (right - left + 1 < minLen) {
                    minLen = right - left + 1;
                    minLeft = left;
                }
                
                char leftChar = s.charAt(left);
                windowCount.put(leftChar, windowCount.get(leftChar) - 1);
                
                if (need.containsKey(leftChar) && windowCount.get(leftChar) < need.get(leftChar)) {
                    formed--;
                }
                left++;
            }
        }
        
        return minLen == Integer.MAX_VALUE ? "" : s.substring(minLeft, minLeft + minLen);
    }
}
```

**Complexity:**
- ⏱ Time: O(n + m) — n = |s|, m = |t|
- 💾 Space: O(n + m) — two hashmaps

**Key Methods Used:**
- `formed == required` — all distinct required characters are present in sufficient quantity
- `.intValue()` — explicit unboxing for `Integer` comparison. Using `==` on Integer objects compares references, not values (for values outside -128 to 127 cache)
- `s.substring(start, end)` — extracts substring from start (inclusive) to end (exclusive)

---

### 9. Fruit Into Baskets
**Hint:** Longest subarray with at most 2 distinct elements
**Pattern:** Variable window, shrink when > 2 types

#### ✅ Solution 1: Brute Force
**Approach:** Check all subarrays, count distinct types, track longest with ≤ 2 types.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public int totalFruit(int[] fruits) {
        int maxLen = 0;
        
        for (int i = 0; i < fruits.length; i++) {
            Set<Integer> types = new HashSet<>();
            for (int j = i; j < fruits.length; j++) {
                types.add(fruits[j]);
                if (types.size() > 2) break;
                maxLen = Math.max(maxLen, j - i + 1);
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window + HashMap
**Approach:** Maintain a window with at most 2 distinct fruit types. When a third type enters, shrink from the left until only 2 types remain.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int totalFruit(int[] fruits) {
        Map<Integer, Integer> basket = new HashMap<>();   // fruit → count
        int left = 0, maxLen = 0;
        
        for (int right = 0; right < fruits.length; right++) {
            basket.put(fruits[right], basket.getOrDefault(fruits[right], 0) + 1);
            
            while (basket.size() > 2) {
                int leftFruit = fruits[left];
                basket.put(leftFruit, basket.get(leftFruit) - 1);
                if (basket.get(leftFruit) == 0) {
                    basket.remove(leftFruit);
                }
                left++;
            }
            
            maxLen = Math.max(maxLen, right - left + 1);
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — each element added/removed at most once
- 💾 Space: O(1) — map has at most 3 entries

**Key Methods Used:**
- `basket.size() > 2` — triggers shrinking when we have more than 2 fruit types
- `basket.remove(key)` — removes entry when count drops to 0

---

### 10. Subarrays with K Distinct Integers
**Hint:** atMost(k) - atMost(k-1) = exactly(k)
**Pattern:** Exactly K = AtMost(K) - AtMost(K-1)

#### ✅ Solution 1: Brute Force
**Approach:** Check all subarrays, count distinct elements, count those with exactly k distinct.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public int subarraysWithKDistinct(int[] nums, int k) {
        int count = 0;
        
        for (int i = 0; i < nums.length; i++) {
            Set<Integer> distinct = new HashSet<>();
            for (int j = i; j < nums.length; j++) {
                distinct.add(nums[j]);
                if (distinct.size() == k) count++;
                else if (distinct.size() > k) break;
            }
        }
        
        return count;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(n)

#### ✅ Solution 2: Exactly(K) = AtMost(K) - AtMost(K-1)
**Approach:** Counting subarrays with *exactly* k distinct is hard directly. But counting subarrays with *at most* k distinct is easy with sliding window. Use the identity: `exactly(k) = atMost(k) - atMost(k-1)`.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int subarraysWithKDistinct(int[] nums, int k) {
        return atMost(nums, k) - atMost(nums, k - 1);
    }
    
    private int atMost(int[] nums, int k) {
        Map<Integer, Integer> count = new HashMap<>();
        int left = 0, result = 0;
        
        for (int right = 0; right < nums.length; right++) {
            count.put(nums[right], count.getOrDefault(nums[right], 0) + 1);
            
            while (count.size() > k) {
                int leftVal = nums[left];
                count.put(leftVal, count.get(leftVal) - 1);
                if (count.get(leftVal) == 0) count.remove(leftVal);
                left++;
            }
            
            result += right - left + 1;   // all subarrays ending at right within window
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two sliding window passes
- 💾 Space: O(n) — hashmap

**Key Methods Used:**
- `result += right - left + 1` — counts ALL valid subarrays ending at `right`. These are: `[left, right], [left+1, right], ..., [right, right]`
- The `atMost(k) - atMost(k-1)` trick is a GENERAL technique for converting "exactly k" into two "at most" queries

---

### 11. Max Consecutive Ones III
**Hint:** Window with at most k zeros
**Pattern:** Variable window with budget constraint

#### ✅ Solution 1: Brute Force
**Approach:** Try all subarrays, count zeros, find longest with at most k zeros.

```java
class Solution {
    public int longestOnes(int[] nums, int k) {
        int maxLen = 0;
        
        for (int i = 0; i < nums.length; i++) {
            int zeros = 0;
            for (int j = i; j < nums.length; j++) {
                if (nums[j] == 0) zeros++;
                if (zeros > k) break;
                maxLen = Math.max(maxLen, j - i + 1);
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window
**Approach:** Expand the window right. Track zero count. When zeros exceed k, shrink from left until zeros ≤ k again.

```java
class Solution {
    public int longestOnes(int[] nums, int k) {
        int left = 0, zeros = 0, maxLen = 0;
        
        for (int right = 0; right < nums.length; right++) {
            if (nums[right] == 0) zeros++;
            
            while (zeros > k) {
                if (nums[left] == 0) zeros--;
                left++;
            }
            
            maxLen = Math.max(maxLen, right - left + 1);
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

---

### 12. Grumpy Bookstore Owner
**Hint:** Fixed window of size minutes on grumpy array, maximize rescued customers
**Pattern:** Fixed window on selective elements

#### ✅ Solution 1: Brute Force
**Approach:** Try every position for the k-minute secret technique. For each position, calculate total satisfied customers.

```java
class Solution {
    public int maxSatisfied(int[] customers, int[] grumpy, int minutes) {
        int n = customers.length;
        int maxTotal = 0;
        
        for (int start = 0; start <= n - minutes; start++) {
            int total = 0;
            for (int i = 0; i < n; i++) {
                if (grumpy[i] == 0 || (i >= start && i < start + minutes)) {
                    total += customers[i];
                }
            }
            maxTotal = Math.max(maxTotal, total);
        }
        
        return maxTotal;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window (Maximize Rescued Customers)
**Approach:** Compute base satisfaction (all non-grumpy). Then use a sliding window of size `minutes` to find which position rescues the most grumpy customers.

```java
class Solution {
    public int maxSatisfied(int[] customers, int[] grumpy, int minutes) {
        int n = customers.length;
        
        // Base: customers already satisfied (grumpy == 0)
        int baseSatisfied = 0;
        for (int i = 0; i < n; i++) {
            if (grumpy[i] == 0) baseSatisfied += customers[i];
        }
        
        // Sliding window: find max grumpy customers we can rescue
        int rescued = 0;
        for (int i = 0; i < minutes; i++) {
            if (grumpy[i] == 1) rescued += customers[i];
        }
        
        int maxRescued = rescued;
        
        for (int i = minutes; i < n; i++) {
            if (grumpy[i] == 1) rescued += customers[i];             // add right
            if (grumpy[i - minutes] == 1) rescued -= customers[i - minutes]; // remove left
            maxRescued = Math.max(maxRescued, rescued);
        }
        
        return baseSatisfied + maxRescued;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

**Key Methods Used:**
- Decomposition: separate "always satisfied" from "can be rescued". Only the rescue part needs sliding window
- Only add `customers[i]` to `rescued` when `grumpy[i] == 1`

---

### 13. Longest Subarray of 1's After Deleting One Element
**Hint:** Like Max Consecutive Ones III with k=1, but must delete one element
**Pattern:** Variable window with exactly 1 zero allowed

#### ✅ Solution 1: Brute Force
**Approach:** Try deleting each element and find the longest consecutive 1s.

```java
class Solution {
    public int longestSubarray(int[] nums) {
        int maxLen = 0;
        
        for (int skip = 0; skip < nums.length; skip++) {
            int length = 0;
            for (int i = 0; i < nums.length; i++) {
                if (i == skip) continue;
                if (nums[i] == 1) {
                    length++;
                    maxLen = Math.max(maxLen, length);
                } else {
                    length = 0;
                }
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window (At Most 1 Zero)
**Approach:** Same as Max Consecutive Ones III with k=1, but subtract 1 from the answer since we must delete one element.

```java
class Solution {
    public int longestSubarray(int[] nums) {
        int left = 0, zeros = 0, maxLen = 0;
        
        for (int right = 0; right < nums.length; right++) {
            if (nums[right] == 0) zeros++;
            
            while (zeros > 1) {
                if (nums[left] == 0) zeros--;
                left++;
            }
            
            maxLen = Math.max(maxLen, right - left);   // -1 because we must delete one
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

**Key Methods Used:**
- `right - left` instead of `right - left + 1` — we must delete exactly one element, so the result is window size minus 1
- Window allows at most 1 zero (the one we "delete")

---

### 14. Substring with Concatenation of All Words
**Hint:** Fixed window of total_word_length, sliding with word-size steps
**Pattern:** Fixed window with word-level sliding

#### ✅ Solution 1: Brute Force
**Approach:** For each starting position, extract a window of total length, split into word-size chunks, and check if it's a permutation of the words array.

```java
import java.util.*;

class Solution {
    public List<Integer> findSubstring(String s, String[] words) {
        List<Integer> result = new ArrayList<>();
        int wordLen = words[0].length();
        int totalLen = wordLen * words.length;
        
        Map<String, Integer> wordCount = new HashMap<>();
        for (String w : words) wordCount.put(w, wordCount.getOrDefault(w, 0) + 1);
        
        for (int i = 0; i <= s.length() - totalLen; i++) {
            Map<String, Integer> seen = new HashMap<>();
            boolean valid = true;
            
            for (int j = 0; j < words.length; j++) {
                String word = s.substring(i + j * wordLen, i + (j + 1) * wordLen);
                if (!wordCount.containsKey(word)) { valid = false; break; }
                seen.put(word, seen.getOrDefault(word, 0) + 1);
                if (seen.get(word) > wordCount.get(word)) { valid = false; break; }
            }
            
            if (valid) result.add(i);
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × m) — n positions, m words per position
- 💾 Space: O(m) — word maps

#### ✅ Solution 2: Optimized Sliding Window (Word-Level)
**Approach:** Instead of checking every starting position, only check starting positions 0 to wordLen-1 (since words don't overlap). Slide by one word at a time within each group.

```java
import java.util.*;

class Solution {
    public List<Integer> findSubstring(String s, String[] words) {
        List<Integer> result = new ArrayList<>();
        int wordLen = words[0].length();
        int wordCount = words.length;
        int totalLen = wordLen * wordCount;
        
        Map<String, Integer> target = new HashMap<>();
        for (String w : words) target.put(w, target.getOrDefault(w, 0) + 1);
        
        for (int offset = 0; offset < wordLen; offset++) {
            Map<String, Integer> window = new HashMap<>();
            int left = offset;
            int matched = 0;
            
            for (int right = offset; right + wordLen <= s.length(); right += wordLen) {
                String word = s.substring(right, right + wordLen);
                
                if (target.containsKey(word)) {
                    window.put(word, window.getOrDefault(word, 0) + 1);
                    if (window.get(word).equals(target.get(word))) matched++;
                    
                    // Shrink if we have too many of this word
                    while (window.get(word) > target.get(word)) {
                        String leftWord = s.substring(left, left + wordLen);
                        if (window.get(leftWord).equals(target.get(leftWord))) matched--;
                        window.put(leftWord, window.get(leftWord) - 1);
                        left += wordLen;
                    }
                    
                    if (matched == target.size()) result.add(left);
                } else {
                    window.clear();
                    matched = 0;
                    left = right + wordLen;
                }
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × wordLen) — but wordLen is small, effectively O(n)
- 💾 Space: O(m) — word maps

---

### 15. Sliding Window Maximum
**Hint:** Use deque (monotonic decreasing) to track max in window
**Pattern:** Fixed window with monotonic deque

#### ✅ Solution 1: Brute Force
**Approach:** For each window, find the max by scanning all k elements.

```java
class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        int n = nums.length;
        int[] result = new int[n - k + 1];
        
        for (int i = 0; i <= n - k; i++) {
            int max = nums[i];
            for (int j = i + 1; j < i + k; j++) {
                max = Math.max(max, nums[j]);
            }
            result[i] = max;
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k)
- 💾 Space: O(1) — excluding result

#### ✅ Solution 2: Monotonic Deque
**Approach:** Maintain a deque of indices in decreasing order of their values. The front of the deque is always the max for the current window. Remove indices that are out of the window, and remove from back any indices with smaller values than the new element.

```java
import java.util.ArrayDeque;
import java.util.Deque;

class Solution {
    public int[] maxSlidingWindow(int[] nums, int k) {
        Deque<Integer> deque = new ArrayDeque<>();   // stores indices
        int[] result = new int[nums.length - k + 1];
        int idx = 0;
        
        for (int i = 0; i < nums.length; i++) {
            // Remove indices outside the window
            while (!deque.isEmpty() && deque.peekFirst() < i - k + 1) {
                deque.pollFirst();
            }
            
            // Remove smaller elements from back (they'll never be max)
            while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
                deque.pollLast();
            }
            
            deque.offerLast(i);   // add current index
            
            // Window is fully formed
            if (i >= k - 1) {
                result[idx++] = nums[deque.peekFirst()];   // front is the max
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — each element added/removed from deque at most once
- 💾 Space: O(k) — deque holds at most k indices

**Key Methods Used:**
- `ArrayDeque<Integer>` — double-ended queue, supports O(1) operations at both ends
- `peekFirst()` / `pollFirst()` — access/remove from front
- `peekLast()` / `pollLast()` — access/remove from back
- `offerLast(x)` — add to back
- Monotonic decreasing deque: elements are in decreasing order from front to back, so front is always the maximum

---

## Sliding Window Types

### 1. Fixed Size
```java
// Window of size k
int windowSum = 0;
for (int i = 0; i < k; i++) windowSum += nums[i];

for (int i = k; i < nums.length; i++) {
    windowSum += nums[i] - nums[i - k];   // slide
    // process windowSum
}
```

### 2. Variable Size (Shrink When Invalid)
```java
int left = 0;
for (int right = 0; right < n; right++) {
    // expand: add nums[right]
    while (/* window invalid */) {
        // shrink: remove nums[left]
        left++;
    }
    // update answer with window [left, right]
}
```

### 3. Variable Size with Map
```java
Map<Character, Integer> map = new HashMap<>();
int left = 0;
for (int right = 0; right < s.length(); right++) {
    map.put(s.charAt(right), map.getOrDefault(s.charAt(right), 0) + 1);
    while (/* condition on map */) {
        char leftChar = s.charAt(left);
        map.put(leftChar, map.get(leftChar) - 1);
        if (map.get(leftChar) == 0) map.remove(leftChar);
        left++;
    }
}
```

## Common Mistakes
❌ Not maintaining window state correctly when shrinking
❌ Off-by-one in fixed window boundaries
❌ Using `if` instead of `while` for shrinking
❌ Not removing elements with 0 count from map

## Decision Tree
1. **Fixed subarray size?** → Fixed window
2. **Minimize/maximize with constraint?** → Variable window
3. **Need max/min in window?** → Monotonic deque
4. **Exactly K distinct?** → AtMost(K) - AtMost(K-1)

## Practice Strategy
1. Problems 1-5: Master fixed and basic variable windows
2. Problems 6-10: Handle complex window state (maps, counts)
3. Problems 11-15: Advanced patterns (deque, word-level sliding)