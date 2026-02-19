# PATTERN 1: Array Scan / Running State

## Core Idea
- You scan once, maintain a "best so far" or "current state"
- No backtracking. No extra memory. Calm thinking.

## Mental Model
> "At index i, what information from the past do I actually need?"

## What Interviewers Test
- Can you compress logic into one pass?
- Do you avoid unnecessary variables?
- Do you understand when to reset state?
- **If you ever use nested loops here, you failed the pattern.**

---

## Problems (15)

### 1. Best Time to Buy and Sell Stock
**Hint:** Track minimum price so far, update max profit
**Pattern:** Running minimum + running max profit

#### ✅ Solution 1: Brute Force (Check All Pairs)
**Approach:** Try every pair of (buy, sell) where buy happens before sell. For each day `i`, check all future days `j > i` and calculate `prices[j] - prices[i]`. Track the maximum profit found.

```java
class Solution {
    public int maxProfit(int[] prices) {
        int maxProfit = 0;
        int n = prices.length;
        
        for (int i = 0; i < n; i++) {           // buy day
            for (int j = i + 1; j < n; j++) {   // sell day
                int profit = prices[j] - prices[i];
                maxProfit = Math.max(maxProfit, profit);
            }
        }
        
        return maxProfit;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — nested loop checks all pairs
- 💾 Space: O(1) — only tracking maxProfit

**Key Methods Used:**
- `Math.max(a, b)` — returns the larger of two values. Part of `java.lang.Math`, no import needed
- `prices.length` — array property that gives the number of elements (not a method, no parentheses)

#### ✅ Solution 2: One-Pass (Running Minimum)
**Approach:** Scan left to right. Track the minimum price seen so far. At each day, the best profit if we sell today is `price_today - minPrice`. Update the answer as we go.

```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;  // smallest price seen so far
        int maxProfit = 0;                 // best profit so far
        
        for (int price : prices) {
            minPrice = Math.min(minPrice, price);            // update running minimum
            maxProfit = Math.max(maxProfit, price - minPrice); // check profit if selling today
        }
        
        return maxProfit;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass through the array
- 💾 Space: O(1) — only two variables

**Key Methods Used:**
- `Integer.MAX_VALUE` — the largest possible `int` value (2,147,483,647). Used as initial minimum so any real price is smaller
- `Math.min(a, b)` — returns the smaller value, keeps track of the cheapest buy price
- Enhanced for-loop `for (int price : prices)` — iterates over each element in the array

---

### 2. Maximum Subarray (Kadane's Algorithm)
**Hint:** If current sum < 0, reset to current element
**Pattern:** Running sum with reset condition

#### ✅ Solution 1: Brute Force (Check All Subarrays)
**Approach:** Try every subarray defined by start index `i` and end index `j`. Calculate the sum of each subarray and track the maximum.

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = Integer.MIN_VALUE;
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int currentSum = 0;
            for (int j = i; j < n; j++) {
                currentSum += nums[j];                     // extend subarray
                maxSum = Math.max(maxSum, currentSum);      // update best
            }
        }
        
        return maxSum;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — two nested loops
- 💾 Space: O(1) — only tracking sums

#### ✅ Solution 2: Kadane's Algorithm (Optimal)
**Approach:** Maintain a running sum. At each element, decide: is it better to extend the previous subarray, or start a new one from here? If `currentSum + nums[i]` is less than `nums[i]` alone, then the previous subarray was hurting us — reset.

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int currentSum = nums[0];   // running sum of current subarray
        int maxSum = nums[0];       // best sum found so far
        
        for (int i = 1; i < nums.length; i++) {
            // Either extend previous subarray or start fresh from nums[i]
            currentSum = Math.max(nums[i], currentSum + nums[i]);
            maxSum = Math.max(maxSum, currentSum);
        }
        
        return maxSum;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — two variables

**Key Methods Used:**
- `Math.max(nums[i], currentSum + nums[i])` — this is the core of Kadane's: if adding nums[i] to current subarray gives less than nums[i] alone, we start a new subarray at nums[i]
- `Integer.MIN_VALUE` — the smallest possible `int` value (-2,147,483,648), used when we need to handle all-negative arrays

---

### 3. Find Pivot Index
**Hint:** Total sum - left sum - current = right sum
**Pattern:** Running left sum, calculate right on the fly

#### ✅ Solution 1: Brute Force (Calculate Left and Right Sums)
**Approach:** For each index, compute the sum of all elements to its left and all elements to its right. If they're equal, return that index.

```java
class Solution {
    public int pivotIndex(int[] nums) {
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int leftSum = 0, rightSum = 0;
            
            for (int j = 0; j < i; j++)
                leftSum += nums[j];
            
            for (int j = i + 1; j < n; j++)
                rightSum += nums[j];
            
            if (leftSum == rightSum)
                return i;
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — nested summation for each index
- 💾 Space: O(1) — no extra space

#### ✅ Solution 2: Prefix Sum (One Pass)
**Approach:** Compute total sum first. Then scan left-to-right, maintaining a running left sum. At each index: `rightSum = total - leftSum - nums[i]`. If `leftSum == rightSum`, that's the pivot.

```java
class Solution {
    public int pivotIndex(int[] nums) {
        int total = 0;
        for (int num : nums) total += num;
        
        int leftSum = 0;
        for (int i = 0; i < nums.length; i++) {
            int rightSum = total - leftSum - nums[i];
            
            if (leftSum == rightSum)
                return i;
            
            leftSum += nums[i];   // add current to left sum for next iteration
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — one pass to compute total, one pass to find pivot
- 💾 Space: O(1) — only `total` and `leftSum`

**Key Methods Used:**
- The formula `rightSum = total - leftSum - nums[i]` avoids computing right sum from scratch each time
- Enhanced for-loop `for (int num : nums)` — clean way to compute total sum

---

### 4. Running Sum of 1D Array
**Hint:** result[i] = result[i-1] + nums[i]
**Pattern:** Prefix sum accumulation

#### ✅ Solution 1: New Array with Prefix Sum
**Approach:** Create a new result array. The running sum at index `i` is the sum of all elements from index 0 to i.

```java
class Solution {
    public int[] runningSum(int[] nums) {
        int[] result = new int[nums.length];
        result[0] = nums[0];
        
        for (int i = 1; i < nums.length; i++) {
            result[i] = result[i - 1] + nums[i];   // accumulate sum
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(n) — new result array

#### ✅ Solution 2: In-Place Modification
**Approach:** Modify the array in-place. Each element becomes the sum of itself and all previous elements. No extra memory needed.

```java
class Solution {
    public int[] runningSum(int[] nums) {
        for (int i = 1; i < nums.length; i++) {
            nums[i] += nums[i - 1];   // add previous running sum to current
        }
        
        return nums;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — modifies input in-place

**Key Methods Used:**
- `+=` operator — adds `nums[i-1]` to `nums[i]` and stores the result back. In-place modification saves memory

---

### 5. Majority Element
**Hint:** Boyer-Moore Voting Algorithm
**Pattern:** Running candidate + running count

#### ✅ Solution 1: HashMap Counting
**Approach:** Count the frequency of each element using a HashMap. Return the element whose count exceeds `n / 2`.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int majorityElement(int[] nums) {
        Map<Integer, Integer> counts = new HashMap<>();
        
        for (int num : nums) {
            counts.put(num, counts.getOrDefault(num, 0) + 1);
        }
        
        for (Map.Entry<Integer, Integer> entry : counts.entrySet()) {
            if (entry.getValue() > nums.length / 2) {
                return entry.getKey();
            }
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — one pass to count, one pass to check
- 💾 Space: O(n) — hashmap stores all unique elements

**Key Methods Used:**
- `HashMap<Integer, Integer>` — stores key-value pairs with O(1) average put/get
- `getOrDefault(key, defaultValue)` — returns the value for `key` if it exists, otherwise returns `defaultValue`. Avoids null checks
- `entrySet()` — returns all key-value pairs as `Map.Entry` objects for iteration

#### ✅ Solution 2: Boyer-Moore Voting Algorithm
**Approach:** Maintain a `candidate` and a `count`. Walk through the array: if count is 0, pick current element as new candidate. If current matches candidate, increment count; otherwise decrement. The majority element will always survive because it appears more than n/2 times.

```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate = 0;
        int count = 0;
        
        for (int num : nums) {
            if (count == 0) {
                candidate = num;    // pick new candidate
            }
            
            if (num == candidate) {
                count++;            // same as candidate
            } else {
                count--;            // different, cancel out
            }
        }
        
        return candidate;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — only `candidate` and `count`

**Key Methods Used:**
- The algorithm works on the principle of "cancellation": pairs of different elements cancel each other out, and the majority element has more occurrences than all others combined

---

### 6. Find the Difference
**Hint:** XOR or sum difference between two strings
**Pattern:** Cumulative XOR or sum

#### ✅ Solution 1: Sum Difference
**Approach:** Sum the ASCII values of all characters in both strings. The difference gives the ASCII value of the extra character.

```java
class Solution {
    public char findTheDifference(String s, String t) {
        int sumS = 0, sumT = 0;
        
        for (char c : s.toCharArray()) sumS += c;
        for (char c : t.toCharArray()) sumT += c;
        
        return (char) (sumT - sumS);   // cast int back to char
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — traverse both strings
- 💾 Space: O(1) — only two integer sums

**Key Methods Used:**
- `s.toCharArray()` — converts String to char array, allowing use of enhanced for-loop
- `(char)` — type cast. In Java, chars are implicitly treated as int values (ASCII). We cast back to char for the return
- Adding a `char` to an `int` automatically uses the ASCII value

#### ✅ Solution 2: XOR
**Approach:** XOR all characters in both strings. Since `x XOR x = 0` and `x XOR 0 = x`, all matching characters cancel out, leaving only the extra character.

```java
class Solution {
    public char findTheDifference(String s, String t) {
        int result = 0;
        
        for (char c : s.toCharArray()) result ^= c;   // XOR each char in s
        for (char c : t.toCharArray()) result ^= c;   // XOR each char in t
        
        return (char) result;   // remaining value is the extra character
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — traverse both strings
- 💾 Space: O(1) — single integer variable

**Key Methods Used:**
- `^=` (XOR assignment) — XOR is a bitwise operation. Key properties: `a ^ a = 0`, `a ^ 0 = a`, and XOR is commutative & associative
- This trick is also used in "Missing Number" and "Single Number" problems

---

### 7. Find All Numbers Disappeared in an Array
**Hint:** Mark presence using index as key (negate values)
**Pattern:** In-place marking without extra space

#### ✅ Solution 1: Using a HashSet
**Approach:** Put all numbers present in the array into a set. Then check which numbers from 1 to n are missing.

```java
import java.util.*;

class Solution {
    public List<Integer> findDisappearedNumbers(int[] nums) {
        Set<Integer> present = new HashSet<>();
        for (int num : nums) present.add(num);
        
        List<Integer> result = new ArrayList<>();
        for (int i = 1; i <= nums.length; i++) {
            if (!present.contains(i)) {
                result.add(i);
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — set creation + one pass
- 💾 Space: O(n) — set stores all present numbers

**Key Methods Used:**
- `HashSet<Integer>` — stores elements with O(1) add/contains operations
- `ArrayList<Integer>` — dynamic array that grows as needed, used for result list

#### ✅ Solution 2: In-Place Marking (Negation Trick)
**Approach:** Use the array itself as a "hash table". For each value `v`, mark index `v-1` as visited by negating it. After marking, any index still positive means that number was never present.

```java
import java.util.*;

class Solution {
    public List<Integer> findDisappearedNumbers(int[] nums) {
        // Step 1: Mark indices corresponding to each value
        for (int num : nums) {
            int index = Math.abs(num) - 1;            // 1-indexed → 0-indexed
            nums[index] = -Math.abs(nums[index]);     // mark as visited (make negative)
        }
        
        // Step 2: Collect indices that are still positive
        List<Integer> result = new ArrayList<>();
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] > 0) {
                result.add(i + 1);   // convert back to 1-indexed
            }
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — two passes
- 💾 Space: O(1) — no extra space (modifies input in-place; result list doesn't count)

**Key Methods Used:**
- `Math.abs(x)` — returns absolute value. We use it because a number may have been negated already
- Negation trick: using sign of `nums[i]` as a boolean flag — negative = "number (i+1) exists"

---

### 8. Missing Number
**Hint:** Expected sum - actual sum OR XOR all indices and values
**Pattern:** Mathematical property or XOR

#### ✅ Solution 1: Sum Formula
**Approach:** The sum of 0 to n is `n * (n + 1) / 2`. Subtract the actual sum of the array. The difference is the missing number.

```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length;
        int expectedSum = n * (n + 1) / 2;   // Gauss's formula
        int actualSum = 0;
        
        for (int num : nums) actualSum += num;
        
        return expectedSum - actualSum;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass to compute actualSum
- 💾 Space: O(1) — just two integers

**Key Methods Used:**
- `n * (n + 1) / 2` — Gauss's formula for sum of first n natural numbers. Integer division works correctly here since `n*(n+1)` is always even

#### ✅ Solution 2: XOR
**Approach:** XOR all numbers in `[0, n]` with all numbers in the array. Matching numbers cancel out (a ^ a = 0), leaving only the missing number.

```java
class Solution {
    public int missingNumber(int[] nums) {
        int result = nums.length;   // start with n (loop covers 0 to n-1)
        
        for (int i = 0; i < nums.length; i++) {
            result ^= i ^ nums[i];   // XOR index and value
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — one variable

**Key Methods Used:**
- `^` XOR operator — cancels matching pairs. We start with `n` because the loop covers indices 0 to n-1, but we need to include n in our XOR chain

---

### 9. Maximum Product Subarray
**Hint:** Track both max and min (negative × negative = positive)
**Pattern:** Running max and min product

#### ✅ Solution 1: Brute Force
**Approach:** Check every possible subarray. For each starting index, extend the subarray and track the product.

```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxProd = Integer.MIN_VALUE;
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int currentProd = 1;
            for (int j = i; j < n; j++) {
                currentProd *= nums[j];
                maxProd = Math.max(maxProd, currentProd);
            }
        }
        
        return maxProd;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — nested loops
- 💾 Space: O(1) — only tracking products

#### ✅ Solution 2: Running Max and Min
**Approach:** Keep track of both the maximum and minimum product ending at the current position. We track minimum because a negative min × a negative number can give a large positive product.

```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxProd = nums[0];   // global maximum
        int curMax = nums[0];     // max product ending here
        int curMin = nums[0];     // min product ending here (for neg × neg)
        
        for (int i = 1; i < nums.length; i++) {
            // When multiplying by negative, max and min swap roles
            if (nums[i] < 0) {
                int temp = curMax;
                curMax = curMin;
                curMin = temp;
            }
            
            curMax = Math.max(nums[i], curMax * nums[i]);   // extend or reset
            curMin = Math.min(nums[i], curMin * nums[i]);   // extend or reset
            
            maxProd = Math.max(maxProd, curMax);
        }
        
        return maxProd;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — three variables

**Key Methods Used:**
- Swap trick: when `nums[i]` is negative, multiplying by current max gives minimum and vice versa, so we swap them first
- We track both max and min because a very negative product can become the largest product when multiplied by another negative number

---

### 10. Find the Town Judge
**Hint:** Count in-degree and out-degree
**Pattern:** Single-pass counting

#### ✅ Solution 1: Two Arrays (In-degree, Out-degree)
**Approach:** The judge is trusted by everyone but trusts nobody. Track how many people trust each person (in-degree) and how many each person trusts (out-degree). The judge has in-degree = n-1 and out-degree = 0.

```java
class Solution {
    public int findJudge(int n, int[][] trust) {
        if (n == 1) return 1;
        
        int[] inDegree = new int[n + 1];    // how many people trust person i
        int[] outDegree = new int[n + 1];   // how many people person i trusts
        
        for (int[] t : trust) {
            outDegree[t[0]]++;   // t[0] trusts someone
            inDegree[t[1]]++;    // t[1] is trusted by someone
        }
        
        for (int i = 1; i <= n; i++) {
            if (inDegree[i] == n - 1 && outDegree[i] == 0)
                return i;
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(E + n) — E = number of trust relationships
- 💾 Space: O(n) — two arrays of size n

#### ✅ Solution 2: Single Array (Net Trust Score)
**Approach:** Combine in-degree and out-degree into a single "trust score". If person i is trusted, increment their score. If person i trusts someone, decrement their score. Judge has score exactly `n - 1`.

```java
class Solution {
    public int findJudge(int n, int[][] trust) {
        int[] trustScore = new int[n + 1];
        
        for (int[] t : trust) {
            trustScore[t[0]]--;   // trusts someone → penalize
            trustScore[t[1]]++;   // is trusted → reward
        }
        
        for (int i = 1; i <= n; i++) {
            if (trustScore[i] == n - 1)
                return i;
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(E + n) — process all edges + check all people
- 💾 Space: O(n) — single array

**Key Methods Used:**
- `int[][] trust` — 2D array where each `trust[i]` is `[a, b]` meaning a trusts b
- Net trust score trick: `score[judge] = (n-1) - 0 = n-1` because judge is trusted by everyone (n-1 increments) and trusts nobody (0 decrements)

---

### 11. Largest Number At Least Twice of Others
**Hint:** Track largest and second largest in one pass
**Pattern:** Running top-2 tracking

#### ✅ Solution 1: Sort and Compare
**Approach:** Find the maximum element and check if it's at least twice every other element. Sorting helps compare with the second-largest.

```java
import java.util.Arrays;

class Solution {
    public int dominantIndex(int[] nums) {
        if (nums.length == 1) return 0;
        
        int maxIdx = 0;
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] > nums[maxIdx]) maxIdx = i;
        }
        
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        
        // Check if largest >= 2 * second largest
        if (sorted[sorted.length - 1] >= 2 * sorted[sorted.length - 2])
            return maxIdx;
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n log n) — due to sorting
- 💾 Space: O(n) — sorted copy

**Key Methods Used:**
- `Arrays.sort(array)` — sorts array in ascending order using dual-pivot quicksort, O(n log n)
- `nums.clone()` — creates a shallow copy of the array to avoid modifying the original

#### ✅ Solution 2: One-Pass (Track Top 2)
**Approach:** Find the largest and second-largest in a single pass. Then check if largest >= 2 × second-largest.

```java
class Solution {
    public int dominantIndex(int[] nums) {
        int maxVal = -1, secondMax = -1, maxIdx = 0;
        
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] > maxVal) {
                secondMax = maxVal;      // demote current max
                maxVal = nums[i];
                maxIdx = i;
            } else if (nums[i] > secondMax) {
                secondMax = nums[i];
            }
        }
        
        if (maxVal >= 2 * secondMax)
            return maxIdx;
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — three variables

---

### 12. Longest Continuous Increasing Subsequence
**Hint:** Reset counter when arr[i] <= arr[i-1]
**Pattern:** Running length with reset

#### ✅ Solution 1: Brute Force (Check All Subarrays)
**Approach:** For each starting position, extend the subarray as long as it's strictly increasing. Track the longest found.

```java
class Solution {
    public int findLengthOfLCIS(int[] nums) {
        if (nums.length == 0) return 0;
        
        int maxLen = 1;
        int n = nums.length;
        
        for (int i = 0; i < n; i++) {
            int length = 1;
            int j = i + 1;
            while (j < n && nums[j] > nums[j - 1]) {
                length++;
                j++;
            }
            maxLen = Math.max(maxLen, length);
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — worst case with nested loops
- 💾 Space: O(1) — only tracking lengths

#### ✅ Solution 2: One-Pass with Counter Reset
**Approach:** Walk through the array. If current > previous, increment length. Otherwise, reset length to 1. Track the maximum length throughout.

```java
class Solution {
    public int findLengthOfLCIS(int[] nums) {
        if (nums.length == 0) return 0;
        
        int maxLen = 1;
        int currentLen = 1;
        
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] > nums[i - 1]) {
                currentLen++;                              // still increasing
                maxLen = Math.max(maxLen, currentLen);
            } else {
                currentLen = 1;                            // reset: sequence broken
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — two variables

---

### 13. Check If Array Is Sorted and Rotated
**Hint:** Count number of "breaks" (arr[i] > arr[i+1])
**Pattern:** Running count of violations

#### ✅ Solution 1: Check All Rotations
**Approach:** Try all n rotations of the array and check if any results in a sorted array.

```java
class Solution {
    public boolean check(int[] nums) {
        int n = nums.length;
        
        for (int rotation = 0; rotation < n; rotation++) {
            boolean sorted = true;
            for (int i = 0; i < n - 1; i++) {
                if (nums[(rotation + i) % n] > nums[(rotation + i + 1) % n]) {
                    sorted = false;
                    break;
                }
            }
            if (sorted) return true;
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n²) — n rotations, each checked in O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Count Breaks
**Approach:** In a sorted-and-rotated array, there can be at most one "break point" where `nums[i] > nums[i+1]`. Also check the wrap-around: `nums[n-1] <= nums[0]`. If there's 0 or 1 break, it's valid.

```java
class Solution {
    public boolean check(int[] nums) {
        int n = nums.length;
        int count = 0;
        
        for (int i = 0; i < n; i++) {
            if (nums[i] > nums[(i + 1) % n]) {   // compare with next (circular)
                count++;
            }
        }
        
        return count <= 1;   // at most one break allowed
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1)

**Key Methods Used:**
- `% n` (modulo) — wraps the index around for circular comparison. `(n-1+1) % n` = 0, connecting the last element back to the first

---

### 14. Can Place Flowers
**Hint:** Check if current and neighbors are 0
**Pattern:** Single-pass with neighbor checking

#### ✅ Solution 1: Check and Plant Greedily (Modify Array)
**Approach:** Scan through the flowerbed. If a spot and both its neighbors are empty (or it's at a boundary), plant a flower there. This greedy approach works because planting as early as possible never blocks a valid arrangement.

```java
class Solution {
    public boolean canPlaceFlowers(int[] flowerbed, int n) {
        int count = 0;
        int length = flowerbed.length;
        
        for (int i = 0; i < length; i++) {
            if (flowerbed[i] == 0) {
                boolean leftEmpty = (i == 0) || (flowerbed[i - 1] == 0);
                boolean rightEmpty = (i == length - 1) || (flowerbed[i + 1] == 0);
                
                if (leftEmpty && rightEmpty) {
                    flowerbed[i] = 1;   // plant flower
                    count++;
                }
            }
        }
        
        return count >= n;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass through flowerbed
- 💾 Space: O(1) — modifies in-place

#### ✅ Solution 2: Without Modifying Array (Count Consecutive Zeros)
**Approach:** Count consecutive zeros between flowers. For `k` consecutive zeros between planted flowers, we can fit `(k - 1) / 2` flowers. Handle edges specially.

```java
class Solution {
    public boolean canPlaceFlowers(int[] flowerbed, int n) {
        int count = 0;
        int zeros = 1;   // imaginary flower before start → start with 1 zero gap
        
        for (int spot : flowerbed) {
            if (spot == 0) {
                zeros++;
            } else {
                count += (zeros - 1) / 2;   // flowers that fit in this gap
                zeros = 0;
            }
        }
        
        // Handle right boundary (imaginary flower after end)
        zeros++;
        count += (zeros - 1) / 2;
        
        return count >= n;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — doesn't modify input

**Key Methods Used:**
- `(zeros - 1) / 2` — formula for how many flowers fit in a gap of `zeros` empty slots. We subtract 1 because adjacent flowers need space, and integer division `/` in Java truncates (floors for positive numbers)

---

### 15. Minimum Value to Get Positive Step by Step Sum
**Hint:** Track minimum prefix sum
**Pattern:** Running sum + tracking minimum

#### ✅ Solution 1: Try All Starting Values (Simulation)
**Approach:** Try startValue = 1, 2, 3, ... and simulate the step-by-step sum. Return the first value where the sum never drops below 1.

```java
class Solution {
    public int minStartValue(int[] nums) {
        int start = 1;
        
        while (true) {
            int runningSum = start;
            boolean valid = true;
            
            for (int num : nums) {
                runningSum += num;
                if (runningSum < 1) {
                    valid = false;
                    break;
                }
            }
            
            if (valid) return start;
            start++;
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n × |minPrefix|) — worst case tries many starting values
- 💾 Space: O(1)

#### ✅ Solution 2: Math (Find Minimum Prefix Sum)
**Approach:** Compute the minimum prefix sum. If it dips to some value `minPrefix`, we need `startValue + minPrefix >= 1`, so `startValue >= 1 - minPrefix`. Return `max(1, 1 - minPrefix)`.

```java
class Solution {
    public int minStartValue(int[] nums) {
        int prefixSum = 0;
        int minPrefix = 0;   // track worst prefix sum
        
        for (int num : nums) {
            prefixSum += num;
            minPrefix = Math.min(minPrefix, prefixSum);
        }
        
        // We need: startValue + minPrefix >= 1
        return 1 - minPrefix;
    }
}
```

**Complexity:**
- ⏱ Time: O(n) — single pass
- 💾 Space: O(1) — two variables

**Key Methods Used:**
- The insight is mathematical: if the minimum prefix sum is `-5`, then we need `startValue >= 6` so that `6 + (-5) = 1 >= 1`
- `1 - minPrefix` always gives the correct answer because `minPrefix <= 0` (we initialize it to 0)

---

## Code Template

```java
public int singlePassScan(int[] arr) {
    int n = arr.length;
    
    // Initialize state variables
    int result = 0;          // or Integer.MAX_VALUE, Integer.MIN_VALUE
    int runningState = 0;
    
    for (int i = 0; i < n; i++) {
        // Update running state
        runningState = updateFunction(runningState, arr[i]);
        
        // Update result based on state
        result = Math.max(result, runningState);  // or Math.min, or other logic
        
        // Optional: reset state if condition met
        if (resetCondition) {
            runningState = resetValue;
        }
    }
    
    return result;
}
```

## Common Mistakes
❌ Using nested loops (O(n²))
❌ Creating extra arrays unnecessarily
❌ Not understanding when to reset state
❌ Overthinking simple accumulation

## Decision Tree
1. **Can I solve this in one pass?** → Yes? Use this pattern
2. **What do I need to remember?** → Only current state
3. **When do I update?** → Every iteration
4. **When do I reset?** → When condition breaks

## Practice Strategy
1. Solve problems 1-3 slowly, write down state transitions
2. Problems 4-8: Focus on identifying what state to track
3. Problems 9-15: Explain why O(n) is sufficient