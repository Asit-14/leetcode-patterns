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

#### ✅ Solution 1: Brute Force (Check All Pairs)
**Approach:** For every pair `(i, j)` where `i < j`, check if `nums[i] + nums[j] == target`. Return the first matching pair.

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (nums[i] + nums[j] == target) {
                    return new int[]{i, j};
                }
            }
        }
        
        return new int[]{};   // no solution found
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — check all pairs
- 💾 Space: O(1) — no extra space

#### ✅ Solution 2: HashMap (One-Pass)
**Approach:** Walk through the array. For each number, compute its complement (`target - num`). If the complement is already in our hashmap, we found the pair. Otherwise, store the current number and its index.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> seen = new HashMap<>();   // value → index
        
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            
            if (seen.containsKey(complement)) {
                return new int[]{seen.get(complement), i};
            }
            
            seen.put(nums[i], i);   // store for future lookups
        }
        
        return new int[]{};
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass, each lookup is O(1)
- 💾 Space: O(n) — hashmap stores up to n entries

**Key Methods Used:**
- `HashMap<Integer, Integer>` — Java's hash table implementation. Keys and values must be objects (Integer, not int) due to autoboxing
- `containsKey(key)` — O(1) check if key exists in the map
- `get(key)` — O(1) retrieval of value associated with key
- `put(key, value)` — O(1) insertion/update
- The trick is storing values *before* we need them: when we see a number, we check if its partner was seen earlier

---

### 2. Subarray Sum Equals K
**Hint:** Store (prefix_sum → count), check if (current_sum - k) exists
**Pattern:** Prefix sum + frequency map

#### ✅ Solution 1: Brute Force (All Subarrays)
**Approach:** Check every subarray by trying all (start, end) pairs and computing their sum.

```java
class Solution {
    public int subarraySum(int[] nums, int k) {
        int count = 0;
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int currentSum = 0;
            for (int j = i; j < n; j++) {
                currentSum += nums[j];
                if (currentSum == k) {
                    count++;
                }
            }
        }
        
        return count;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — nested loops
- 💾 Space: O(1)

#### ✅ Solution 2: Prefix Sum + HashMap
**Approach:** If `prefixSum[j] - prefixSum[i] == k`, then the subarray from `i+1` to `j` sums to `k`. So for each position `j`, check how many earlier prefix sums equal `prefixSum[j] - k`. Store prefix sum counts in a hashmap.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> prefixCount = new HashMap<>();
        prefixCount.put(0, 1);   // base case: empty prefix has sum 0
        
        int currentSum = 0;
        int count = 0;
        
        for (int num : nums) {
            currentSum += num;
            
            // How many earlier prefix sums give us a subarray with sum k?
            count += prefixCount.getOrDefault(currentSum - k, 0);
            
            // Store current prefix sum
            prefixCount.put(currentSum, prefixCount.getOrDefault(currentSum, 0) + 1);
        }
        
        return count;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(n) — hashmap of prefix sums

**Key Methods Used:**
- `getOrDefault(key, defaultValue)` — returns the value for `key` if present, otherwise returns `defaultValue`. Avoids null pointer exceptions
- `prefixCount.put(0, 1)` — CRITICAL base case: "there's one prefix sum of 0 before the array starts" (empty prefix). Without this, subarrays starting from index 0 would be missed
- The formula `currentSum - k` checks: "Is there a previous prefix sum such that the subarray between that point and here equals k?"

---

### 3. Group Anagrams
**Hint:** Sorted string or character count as key
**Pattern:** Categorization by canonical form

#### ✅ Solution 1: Sort Each String as Key
**Approach:** Anagrams produce the same string when sorted. Group words by their sorted version using a hashmap.

```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();
        
        for (String word : strs) {
            char[] chars = word.toCharArray();
            Arrays.sort(chars);                       // "eat" → "aet"
            String key = new String(chars);
            
            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(word);
        }
        
        return new ArrayList<>(groups.values());
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k log k) — n words, each sorted in O(k log k) where k = max word length
- 💾 Space: O(n × k) — storing all strings

**Key Methods Used:**
- `toCharArray()` — converts String to char array for sorting
- `Arrays.sort(char[])` — sorts character array in-place, O(k log k)
- `new String(char[])` — creates a String from char array, used as hashmap key
- `computeIfAbsent(key, mappingFunction)` — if key is absent, creates the value using the function and puts it in the map. Cleaner than checking containsKey

#### ✅ Solution 2: Character Count as Key
**Approach:** Instead of sorting, count the frequency of each character. Build a string key from the 26 counts (since sorting a string is O(k log k) but counting is O(k)).

```java
import java.util.*;

class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {
        Map<String, List<String>> groups = new HashMap<>();
        
        for (String word : strs) {
            int[] count = new int[26];
            for (char c : word.toCharArray()) {
                count[c - 'a']++;
            }
            
            // Build key from count: "1#0#0#...#0" format
            StringBuilder sb = new StringBuilder();
            for (int i = 0; i < 26; i++) {
                sb.append(count[i]).append('#');
            }
            String key = sb.toString();
            
            groups.computeIfAbsent(key, k -> new ArrayList<>()).add(word);
        }
        
        return new ArrayList<>(groups.values());
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k) — n words, each counted in O(k) — faster than sorting!
- 💾 Space: O(n × k) — storing all strings

**Key Methods Used:**
- `c - 'a'` — converts a lowercase letter to an index 0-25. `'c' - 'a'` = 2
- `StringBuilder` — efficient mutable string builder. Using `+` would create many temporary String objects
- `sb.append(value).append('#')` — method chaining, appends count followed by separator

---

### 4. Longest Consecutive Sequence
**Hint:** Use set, start from sequence beginning (num-1 not in set)
**Pattern:** Set for O(1) membership + sequence detection

#### ✅ Solution 1: Sort and Scan
**Approach:** Sort the array and scan for consecutive elements. Handle duplicates by skipping.

```java
import java.util.Arrays;

class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums.length == 0) return 0;
        
        Arrays.sort(nums);
        int maxLen = 1, currentLen = 1;
        
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] == nums[i - 1]) {
                continue;   // skip duplicates
            } else if (nums[i] == nums[i - 1] + 1) {
                currentLen++;
                maxLen = Math.max(maxLen, currentLen);
            } else {
                currentLen = 1;   // reset
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n) — sorting dominates
- 💾 Space: O(1) — in-place sort (or O(n) depending on sort implementation)

#### ✅ Solution 2: HashSet (Optimal)
**Approach:** Put all numbers in a set for O(1) lookup. For each number, check if it's the START of a sequence (i.e., `num - 1` is NOT in the set). If it is, count how far the sequence extends.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public int longestConsecutive(int[] nums) {
        Set<Integer> numSet = new HashSet<>();
        for (int num : nums) numSet.add(num);
        
        int maxLen = 0;
        
        for (int num : numSet) {
            // Only start counting from sequence beginning
            if (!numSet.contains(num - 1)) {
                int current = num;
                int length = 1;
                
                while (numSet.contains(current + 1)) {
                    current++;
                    length++;
                }
                
                maxLen = Math.max(maxLen, length);
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — each number visited at most twice (once in outer loop, once in while loop)
- 💾 Space: O(n) — set stores all numbers

**Key Methods Used:**
- `HashSet<Integer>` — stores unique elements with O(1) add/contains operations
- `!numSet.contains(num - 1)` — this is the KEY optimization. We only start counting from the beginning of each sequence, so inner `while` loop runs at most n times total across all iterations

---

### 5. Top K Frequent Elements
**Hint:** Count frequency, then bucket sort or heap
**Pattern:** Frequency map + selection

#### ✅ Solution 1: Sorting by Frequency
**Approach:** Count frequencies using a hashmap, then sort by frequency and return the top k elements.

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.put(num, freq.getOrDefault(num, 0) + 1);
        }
        
        // Sort entries by frequency descending
        List<Integer> keys = new ArrayList<>(freq.keySet());
        keys.sort((a, b) -> freq.get(b) - freq.get(a));
        
        int[] result = new int[k];
        for (int i = 0; i < k; i++) {
            result[i] = keys.get(i);
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n) — sorting dominates
- 💾 Space: O(n) — frequency map + sorted list

**Key Methods Used:**
- `keys.sort((a, b) -> freq.get(b) - freq.get(a))` — lambda comparator sorts in descending order of frequency
- `freq.keySet()` — returns all keys as a Set, which we convert to a List for sorting

#### ✅ Solution 2: Bucket Sort (Optimal)
**Approach:** Create buckets where index = frequency. Put elements into their frequency bucket. Then iterate from highest frequency bucket down and collect k elements.

```java
import java.util.*;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> freq = new HashMap<>();
        for (int num : nums) {
            freq.put(num, freq.getOrDefault(num, 0) + 1);
        }
        
        // Create frequency buckets: index = frequency
        List<Integer>[] buckets = new List[nums.length + 1];
        for (int i = 0; i < buckets.length; i++) {
            buckets[i] = new ArrayList<>();
        }
        
        for (Map.Entry<Integer, Integer> entry : freq.entrySet()) {
            buckets[entry.getValue()].add(entry.getKey());
        }
        
        // Collect from highest frequency bucket down
        int[] result = new int[k];
        int idx = 0;
        for (int i = buckets.length - 1; i >= 0 && idx < k; i--) {
            for (int num : buckets[i]) {
                result[idx++] = num;
                if (idx == k) break;
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — counting + bucket creation + collection all O(n)
- 💾 Space: O(n) — buckets + counter

**Key Methods Used:**
- `List<Integer>[] buckets` — array of Lists. Max possible frequency is `n` (all same element), so we create `n+1` buckets
- Bucket sort trade-off: O(n) space for O(n) time, compared to heap-based O(n log k)

---

### 6. First Unique Character in a String
**Hint:** Count frequency, then find first with count = 1
**Pattern:** Frequency map + linear scan

#### ✅ Solution 1: Two-Pass with HashMap
**Approach:** First pass: count character frequencies. Second pass: find the first character with count 1.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int firstUniqChar(String s) {
        Map<Character, Integer> freq = new HashMap<>();
        
        for (char c : s.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }
        
        for (int i = 0; i < s.length(); i++) {
            if (freq.get(s.charAt(i)) == 1) {
                return i;
            }
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two passes
- 💾 Space: O(1) — at most 26 characters (constant alphabet size)

#### ✅ Solution 2: Using Array of Size 26
**Approach:** Use a fixed-size array of 26 integers to count frequencies (since input is only lowercase letters). Then scan the string for the first character with count 1.

```java
class Solution {
    public int firstUniqChar(String s) {
        int[] count = new int[26];   // one slot per lowercase letter
        
        for (char c : s.toCharArray()) {
            count[c - 'a']++;
        }
        
        for (int i = 0; i < s.length(); i++) {
            if (count[s.charAt(i) - 'a'] == 1) {
                return i;
            }
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two passes
- 💾 Space: O(1) — fixed 26-element array (constant)

**Key Methods Used:**
- `c - 'a'` — maps `'a'` to 0, `'b'` to 1, ..., `'z'` to 25. Standard way to index a 26-element array by character
- `s.charAt(i)` — returns the character at index `i`, O(1)

---

### 7. Ransom Note
**Hint:** Count characters in magazine, decrement for ransom
**Pattern:** Frequency matching

#### ✅ Solution 1: Two Frequency Arrays
**Approach:** Count characters in both strings using arrays. Check if magazine has enough of each character.

```java
class Solution {
    public boolean canConstruct(String ransomNote, String magazine) {
        int[] ransomCount = new int[26];
        int[] magCount = new int[26];
        
        for (char c : ransomNote.toCharArray()) ransomCount[c - 'a']++;
        for (char c : magazine.toCharArray()) magCount[c - 'a']++;
        
        for (int i = 0; i < 26; i++) {
            if (ransomCount[i] > magCount[i]) return false;
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n) — count both strings
- 💾 Space: O(1) — fixed 26-element arrays

#### ✅ Solution 2: Single Array (Subtract From Magazine)
**Approach:** Count magazine characters, then "use" them for the ransom note. Decrement each character; if any count goes below zero, magazine doesn't have enough.

```java
class Solution {
    public boolean canConstruct(String ransomNote, String magazine) {
        int[] available = new int[26];   // letters we have
        
        for (char c : magazine.toCharArray()) {
            available[c - 'a']++;   // stock up
        }
        
        for (char c : ransomNote.toCharArray()) {
            available[c - 'a']--;   // use one letter
            if (available[c - 'a'] < 0) return false;   // not enough
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n)
- 💾 Space: O(1) — constant alphabet size

---

### 8. Isomorphic Strings
**Hint:** Two maps: s→t and t→s, ensure bijection
**Pattern:** Bidirectional mapping

#### ✅ Solution 1: Two HashMaps (Bijection Check)
**Approach:** Maintain two mappings: `s→t` and `t→s`. For each pair `(s[i], t[i])`, check that both mappings are consistent.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public boolean isIsomorphic(String s, String t) {
        Map<Character, Character> sToT = new HashMap<>();
        Map<Character, Character> tToS = new HashMap<>();
        
        for (int i = 0; i < s.length(); i++) {
            char c1 = s.charAt(i), c2 = t.charAt(i);
            
            if (sToT.containsKey(c1) && sToT.get(c1) != c2) return false;
            if (tToS.containsKey(c2) && tToS.get(c2) != c1) return false;
            
            sToT.put(c1, c2);
            tToS.put(c2, c1);
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — at most 256 characters (ASCII)

**Key Methods Used:**
- Two maps ensure *bijection*: no two characters in `s` map to the same character in `t`, and vice versa

#### ✅ Solution 2: Transform to Pattern (First-Occurrence Indexing)
**Approach:** Transform each string into a "pattern" by mapping each character to its first-occurrence index. If both strings produce the same pattern, they're isomorphic.

```java
class Solution {
    public boolean isIsomorphic(String s, String t) {
        return toPattern(s).equals(toPattern(t));
    }
    
    private String toPattern(String str) {
        Map<Character, Integer> mapping = new HashMap<>();
        StringBuilder pattern = new StringBuilder();
        int counter = 0;
        
        for (char c : str.toCharArray()) {
            if (!mapping.containsKey(c)) {
                mapping.put(c, counter++);
            }
            pattern.append(mapping.get(c)).append(',');
        }
        
        return pattern.toString();
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two passes (one per string)
- 💾 Space: O(n) — pattern strings

**Key Methods Used:**
- `toPattern("egg")` → `"0,1,1,"`, `toPattern("add")` → `"0,1,1,"` — both match, so isomorphic
- `StringBuilder` — mutable string for efficient concatenation

---

### 9. Contains Duplicate II
**Hint:** Store (value → last_index), check distance
**Pattern:** Index memory with constraint

#### ✅ Solution 1: Brute Force
**Approach:** Check all pairs `(i, j)` where `i < j`, `j - i <= k` and `nums[i] == nums[j]`.

```java
class Solution {
    public boolean containsNearbyDuplicate(int[] nums, int k) {
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < Math.min(i + k + 1, n); j++) {
                if (nums[i] == nums[j]) return true;
            }
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × k) — for each element, check up to k neighbors
- 💾 Space: O(1)

#### ✅ Solution 2: Sliding Window HashSet
**Approach:** Maintain a set of elements in the current window of size k. As we slide, add the new element and remove the old one.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean containsNearbyDuplicate(int[] nums, int k) {
        Set<Integer> window = new HashSet<>();
        
        for (int i = 0; i < nums.length; i++) {
            if (window.contains(nums[i])) return true;
            
            window.add(nums[i]);
            
            // Maintain window size of k
            if (window.size() > k) {
                window.remove(nums[i - k]);   // remove leftmost element
            }
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass, set operations are O(1)
- 💾 Space: O(k) — set holds at most k+1 elements

**Key Methods Used:**
- `HashSet.contains(x)` — O(1) lookup
- `HashSet.remove(x)` — O(1) removal of specific element
- The set acts as a "sliding window" of the last k elements

---

### 10. Happy Number
**Hint:** Store seen sums in set to detect cycle
**Pattern:** Cycle detection with set

#### ✅ Solution 1: HashSet for Cycle Detection
**Approach:** Repeatedly compute the sum of squares of digits. If we reach 1, it's happy. If we see a repeated sum, it's a cycle — not happy.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean isHappy(int n) {
        Set<Integer> seen = new HashSet<>();
        
        while (n != 1) {
            if (seen.contains(n)) return false;   // cycle detected
            seen.add(n);
            n = getNext(n);
        }
        
        return true;
    }
    
    private int getNext(int n) {
        int total = 0;
        while (n > 0) {
            int digit = n % 10;
            total += digit * digit;
            n /= 10;
        }
        return total;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n) per step, total steps bounded by cycle length
- 💾 Space: O(log n) — stores seen numbers

**Key Methods Used:**
- `n % 10` — extracts last digit (e.g., `123 % 10` = 3)
- `n /= 10` — removes last digit (e.g., `123 / 10` = 12, integer division)

#### ✅ Solution 2: Floyd's Cycle Detection (No Extra Space)
**Approach:** Use slow/fast pointers. Slow computes one step, fast computes two. If they meet and value isn't 1, there's a cycle.

```java
class Solution {
    public boolean isHappy(int n) {
        int slow = n;
        int fast = getNext(n);
        
        while (fast != 1 && slow != fast) {
            slow = getNext(slow);               // one step
            fast = getNext(getNext(fast));       // two steps
        }
        
        return fast == 1;
    }
    
    private int getNext(int n) {
        int total = 0;
        while (n > 0) {
            int digit = n % 10;
            total += digit * digit;
            n /= 10;
        }
        return total;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1) — no set needed!

**Key Methods Used:**
- Floyd's cycle detection: same idea as detecting cycles in linked lists — if there's a loop, fast pointer eventually catches slow pointer

---

### 11. Find Duplicate Number
**Hint:** Use array as hashmap OR Floyd's cycle detection
**Pattern:** In-place marking or cycle finding

#### ✅ Solution 1: HashSet
**Approach:** Iterate through the array, adding each number to a set. If a number is already in the set, it's the duplicate.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public int findDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        
        for (int num : nums) {
            if (seen.contains(num)) return num;
            seen.add(num);
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n) — set of seen numbers

#### ✅ Solution 2: Floyd's Cycle Detection (O(1) Space)
**Approach:** Treat the array as a linked list where `nums[i]` points to the next node. Since there's a duplicate, there must be a cycle. Use Floyd's algorithm to find the cycle start.

```java
class Solution {
    public int findDuplicate(int[] nums) {
        // Phase 1: Detect cycle (find meeting point)
        int slow = nums[0];
        int fast = nums[0];
        
        do {
            slow = nums[slow];             // one step
            fast = nums[nums[fast]];       // two steps
        } while (slow != fast);
        
        // Phase 2: Find cycle start (the duplicate)
        slow = nums[0];
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }
        
        return slow;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1) — only two pointers

**Key Methods Used:**
- `nums[slow]` — treats array values as "next pointers". Since values are in range [1, n] and array has n+1 elements, the duplicate creates a cycle
- `do...while` — ensures at least one iteration (we start with slow == fast, so we must move first)

---

### 12. Word Pattern
**Hint:** Similar to Isomorphic Strings, maintain bidirectional map
**Pattern:** Pattern matching with two hashmaps

#### ✅ Solution 1: Two HashMaps (Bijection)
**Approach:** Split the string into words. Map each pattern character to a word and each word back to a character. Both must be consistent.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public boolean wordPattern(String pattern, String s) {
        String[] words = s.split(" ");
        
        if (pattern.length() != words.length) return false;
        
        Map<Character, String> charToWord = new HashMap<>();
        Map<String, Character> wordToChar = new HashMap<>();
        
        for (int i = 0; i < pattern.length(); i++) {
            char c = pattern.charAt(i);
            String w = words[i];
            
            if (charToWord.containsKey(c) && !charToWord.get(c).equals(w)) return false;
            if (wordToChar.containsKey(w) && wordToChar.get(w) != c) return false;
            
            charToWord.put(c, w);
            wordToChar.put(w, c);
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — one pass through pattern and words
- 💾 Space: O(n) — two hashmaps

**Key Methods Used:**
- `s.split(" ")` — splits string by space, returns String array
- `.equals(w)` — compares String content (not reference). NEVER use `==` for String comparison in Java!

#### ✅ Solution 2: Index Encoding
**Approach:** Encode character positions and word positions. If first-occurrence indices match for all positions, the pattern holds.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public boolean wordPattern(String pattern, String s) {
        String[] words = s.split(" ");
        if (pattern.length() != words.length) return false;
        
        Map<Character, Integer> charIndex = new HashMap<>();
        Map<String, Integer> wordIndex = new HashMap<>();
        
        for (int i = 0; i < pattern.length(); i++) {
            // put returns previous value or null if absent
            Integer ci = charIndex.put(pattern.charAt(i), i);
            Integer wi = wordIndex.put(words[i], i);
            
            // Both should be null (first time) or same index (seen at same earlier position)
            if (ci == null ^ wi == null) return false;            // one null, one not
            if (ci != null && !ci.equals(wi)) return false;       // different indices
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(n)

**Key Methods Used:**
- `map.put(key, value)` — returns the PREVIOUS value for the key, or null if absent. This is a clever trick to check when each key was last seen
- `^` (XOR for booleans) — true if exactly one is true. Used to check if one is null and the other isn't

---

### 13. Valid Sudoku
**Hint:** Use sets for rows, cols, boxes
**Pattern:** Membership checking across groups

#### ✅ Solution 1: Brute Force (Check Each Group Separately)
**Approach:** Check each row, column, and 3×3 box separately for duplicates.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean isValidSudoku(char[][] board) {
        // Check rows
        for (int r = 0; r < 9; r++) {
            Set<Character> seen = new HashSet<>();
            for (int c = 0; c < 9; c++) {
                if (board[r][c] != '.' && !seen.add(board[r][c])) return false;
            }
        }
        
        // Check columns
        for (int c = 0; c < 9; c++) {
            Set<Character> seen = new HashSet<>();
            for (int r = 0; r < 9; r++) {
                if (board[r][c] != '.' && !seen.add(board[r][c])) return false;
            }
        }
        
        // Check 3x3 boxes
        for (int boxR = 0; boxR < 3; boxR++) {
            for (int boxC = 0; boxC < 3; boxC++) {
                Set<Character> seen = new HashSet<>();
                for (int r = 0; r < 3; r++) {
                    for (int c = 0; c < 3; c++) {
                        char val = board[boxR * 3 + r][boxC * 3 + c];
                        if (val != '.' && !seen.add(val)) return false;
                    }
                }
            }
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(81) = O(1) — fixed 9×9 board
- 💾 Space: O(9) = O(1)

**Key Methods Used:**
- `set.add(x)` returns `false` if element already exists — this is a neat Java trick to check and add in one step

#### ✅ Solution 2: Single Pass with Encoded Keys
**Approach:** Traverse the board once. For each cell, encode its row, column, and box membership as string keys. Use a single HashSet to track all seen entries.

```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean isValidSudoku(char[][] board) {
        Set<String> seen = new HashSet<>();
        
        for (int r = 0; r < 9; r++) {
            for (int c = 0; c < 9; c++) {
                char val = board[r][c];
                if (val == '.') continue;
                
                int boxIdx = (r / 3) * 3 + (c / 3);
                
                // Create unique encoded strings for row, col, and box
                if (!seen.add("row" + r + val) ||
                    !seen.add("col" + c + val) ||
                    !seen.add("box" + boxIdx + val)) {
                    return false;
                }
            }
        }
        
        return true;
    }
}
```

**Complexity:**
- ⏱ Time: O(81) = O(1) — traverse entire board once
- 💾 Space: O(81) = O(1)

**Key Methods Used:**
- `(r / 3) * 3 + (c / 3)` — maps a 9×9 cell to its box index (0-8). e.g., cell (4, 7) → box `1*3 + 2` = 5
- String encoding trick: `"row0" + '5'` creates a unique key like `"row05"` representing "5 in row 0"

---

### 14. Continuous Subarray Sum
**Hint:** Store (prefix_sum % k → index), check distance ≥ 2
**Pattern:** Modulo arithmetic + index memory

#### ✅ Solution 1: Brute Force (Check All Subarrays)
**Approach:** Try all (i, j) pairs where `j - i >= 2` and check if the subarray sum is a multiple of k.

```java
class Solution {
    public boolean checkSubarraySum(int[] nums, int k) {
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int currentSum = 0;
            for (int j = i; j < n; j++) {
                currentSum += nums[j];
                if (j - i >= 1 && currentSum % k == 0) {   // length >= 2
                    return true;
                }
            }
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Prefix Sum Modulo + HashMap
**Approach:** If two prefix sums have the same remainder when divided by k, then the subarray between them sums to a multiple of k. Store `(remainder → first_index)`. If we see the same remainder again with distance ≥ 2, return true.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public boolean checkSubarraySum(int[] nums, int k) {
        Map<Integer, Integer> remainderMap = new HashMap<>();
        remainderMap.put(0, -1);   // base case: empty prefix at "index -1"
        
        int prefixSum = 0;
        
        for (int i = 0; i < nums.length; i++) {
            prefixSum += nums[i];
            int remainder = prefixSum % k;
            
            if (remainderMap.containsKey(remainder)) {
                if (i - remainderMap.get(remainder) >= 2) {   // length >= 2
                    return true;
                }
            } else {
                remainderMap.put(remainder, i);   // store FIRST occurrence only
            }
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(min(n, k)) — at most k different remainders

**Key Methods Used:**
- `prefixSum % k` — modular arithmetic: if `prefix[j] % k == prefix[i] % k`, then `(prefix[j] - prefix[i]) % k == 0`
- `remainderMap.put(0, -1)` — base case: an empty prefix (before index 0) has remainder 0 at virtual "index -1"
- We store only the FIRST index for each remainder to maximize subarray length

---

### 15. Count Number of Nice Subarrays
**Hint:** Transform: odd → 1, even → 0, then subarray sum = k
**Pattern:** Transformation + prefix sum hashing

#### ✅ Solution 1: Brute Force (Check All Subarrays)
**Approach:** For every subarray, count the number of odd numbers. If it equals k, increment result.

```java
class Solution {
    public int numberOfSubarrays(int[] nums, int k) {
        int count = 0;
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int odds = 0;
            for (int j = i; j < n; j++) {
                if (nums[j] % 2 == 1) odds++;
                if (odds == k) count++;
                else if (odds > k) break;
            }
        }
        
        return count;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²)
- 💾 Space: O(1)

#### ✅ Solution 2: Prefix Sum + HashMap (Same as Subarray Sum = k)
**Approach:** Transform: odd → 1, even → 0. Now the problem becomes "count subarrays with sum = k" — same as Problem 2.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int numberOfSubarrays(int[] nums, int k) {
        Map<Integer, Integer> prefixCount = new HashMap<>();
        prefixCount.put(0, 1);   // base case
        
        int currentSum = 0;
        int count = 0;
        
        for (int num : nums) {
            currentSum += num % 2;   // 1 if odd, 0 if even
            count += prefixCount.getOrDefault(currentSum - k, 0);
            prefixCount.put(currentSum, prefixCount.getOrDefault(currentSum, 0) + 1);
        }
        
        return count;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(n) — prefix sum counts

**Key Methods Used:**
- `num % 2` — converts each number to 1 (odd) or 0 (even). Transforms the problem from "count odd numbers in subarray" to "find subarray with sum = k"
- The rest is identical to the Subarray Sum Equals K pattern (Problem 2)

---

## Hashing Types

### 1. Frequency Map
```java
Map<Integer, Integer> freq = new HashMap<>();
for (int num : arr) {
    freq.put(num, freq.getOrDefault(num, 0) + 1);
}
```

### 2. Index Map
```java
Map<Integer, Integer> indexMap = new HashMap<>();
for (int i = 0; i < arr.length; i++) {
    indexMap.put(arr[i], i);   // store last occurrence
}
```

### 3. Set for Membership
```java
Set<Integer> seen = new HashSet<>(Arrays.asList(arr));
if (seen.contains(target)) {
    // O(1) lookup
}
```

### 4. Prefix Sum Map
```java
Map<Integer, Integer> prefixMap = new HashMap<>();
prefixMap.put(0, 1);   // base case
int currentSum = 0;
for (int num : arr) {
    currentSum += num;
    count += prefixMap.getOrDefault(currentSum - k, 0);
    prefixMap.put(currentSum, prefixMap.getOrDefault(currentSum, 0) + 1);
}
```

## Code Template

```java
public int hashPattern(int[] arr) {
    Map<Integer, Integer> hashmap = new HashMap<>();
    int result = 0;
    
    for (int i = 0; i < arr.length; i++) {
        int complement = calculateComplement(arr[i]);
        
        if (hashmap.containsKey(complement)) {
            result = process(hashmap.get(complement), arr[i]);
        }
        
        hashmap.put(arr[i], storeValue(i, arr[i]));
    }
    
    return result;
}
```

## Common Mistakes
❌ Using list when set is sufficient
❌ Not handling base cases in prefix sum
❌ Forgetting to check before storing
❌ Overcomplicating the key
❌ Using `==` instead of `.equals()` for String/Object comparison

## Decision Tree
1. **Need O(1) lookup?** → Hash
2. **Need frequency?** → HashMap with getOrDefault
3. **Need index?** → Map value to index
4. **Need existence check?** → HashSet

## Practice Strategy
1. Problems 1-5: Focus on what to store
2. Problems 6-10: Optimize space usage
3. Problems 11-15: Explain time-space tradeoff clearly