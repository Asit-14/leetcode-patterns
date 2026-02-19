# PATTERN 11: Dynamic Programming

## Core Idea
- Break complex problem into overlapping subproblems
- Store results to avoid recomputation
- Build from base cases, express each state in terms of smaller states

## Mental Model
> "What decision do I make at each step, and what's the optimal sub-result I need?"

---

## Problems (15)

### 1. Climbing Stairs
**Hint:** dp[i] = dp[i-1] + dp[i-2]
**Pattern:** Fibonacci-style DP

#### ✅ Solution 1: Recursive with Memoization
```java
class Solution {
    public int climbStairs(int n) {
        return helper(n, new int[n + 1]);
    }
    
    private int helper(int n, int[] memo) {
        if (n <= 2) return n;
        if (memo[n] != 0) return memo[n];
        return memo[n] = helper(n - 1, memo) + helper(n - 2, memo);
    }
}
```

#### ✅ Solution 2: Bottom-Up (O(1) Space)
```java
class Solution {
    public int climbStairs(int n) {
        if (n <= 2) return n;
        int prev2 = 1, prev1 = 2;
        for (int i = 3; i <= n; i++) {
            int curr = prev1 + prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 2. House Robber
**Hint:** dp[i] = max(dp[i-1], dp[i-2] + nums[i])
**Pattern:** Take or skip

#### ✅ Solution 1: DP Array
```java
class Solution {
    public int rob(int[] nums) {
        if (nums.length == 1) return nums[0];
        int[] dp = new int[nums.length];
        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);
        for (int i = 2; i < nums.length; i++) {
            dp[i] = Math.max(dp[i-1], dp[i-2] + nums[i]);
        }
        return dp[nums.length - 1];
    }
}
```

#### ✅ Solution 2: O(1) Space
```java
class Solution {
    public int rob(int[] nums) {
        int prev2 = 0, prev1 = 0;
        for (int num : nums) {
            int curr = Math.max(prev1, prev2 + num);
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 3. Coin Change
**Hint:** dp[amount] = min(dp[amount - coin] + 1) for each coin
**Pattern:** Unbounded knapsack variant

#### ✅ Solution 1: BFS (Shortest Path)
```java
import java.util.*;

class Solution {
    public int coinChange(int[] coins, int amount) {
        if (amount == 0) return 0;
        Queue<Integer> queue = new LinkedList<>();
        boolean[] visited = new boolean[amount + 1];
        queue.offer(0);
        visited[0] = true;
        int level = 0;
        
        while (!queue.isEmpty()) {
            int size = queue.size();
            level++;
            for (int i = 0; i < size; i++) {
                int curr = queue.poll();
                for (int coin : coins) {
                    int next = curr + coin;
                    if (next == amount) return level;
                    if (next < amount && !visited[next]) {
                        visited[next] = true;
                        queue.offer(next);
                    }
                }
            }
        }
        return -1;
    }
}
```

#### ✅ Solution 2: Bottom-Up DP
```java
import java.util.Arrays;

class Solution {
    public int coinChange(int[] coins, int amount) {
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);   // impossible sentinel
        dp[0] = 0;
        
        for (int i = 1; i <= amount; i++) {
            for (int coin : coins) {
                if (coin <= i) {
                    dp[i] = Math.min(dp[i], dp[i - coin] + 1);
                }
            }
        }
        
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

**Complexity:** ⏱ O(amount × coins), 💾 O(amount)

---

### 4. Longest Increasing Subsequence
**Hint:** dp[i] = max length ending at i, or binary search with patience sorting
**Pattern:** LIS

#### ✅ Solution 1: O(n²) DP
```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        int n = nums.length;
        int[] dp = new int[n];
        Arrays.fill(dp, 1);
        int maxLen = 1;
        
        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[j] < nums[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
            }
            maxLen = Math.max(maxLen, dp[i]);
        }
        
        return maxLen;
    }
}
```

#### ✅ Solution 2: Binary Search (Patience Sort)
```java
import java.util.*;

class Solution {
    public int lengthOfLIS(int[] nums) {
        List<Integer> tails = new ArrayList<>();
        
        for (int num : nums) {
            int pos = Collections.binarySearch(tails, num);
            if (pos < 0) pos = -(pos + 1);
            
            if (pos == tails.size()) tails.add(num);
            else tails.set(pos, num);
        }
        
        return tails.size();
    }
}
```

**Complexity:** ⏱ O(n log n), 💾 O(n)

**Key Methods Used:**
- `Collections.binarySearch()` — returns index if found, or `-(insertion point) - 1` if not found
- `tails` array: not an actual LIS, but its length equals the LIS length

---

### 5. Unique Paths
**Hint:** dp[i][j] = dp[i-1][j] + dp[i][j-1]
**Pattern:** Grid DP

#### ✅ Solution 1: 2D DP
```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[][] dp = new int[m][n];
        for (int i = 0; i < m; i++) dp[i][0] = 1;
        for (int j = 0; j < n; j++) dp[0][j] = 1;
        
        for (int i = 1; i < m; i++)
            for (int j = 1; j < n; j++)
                dp[i][j] = dp[i-1][j] + dp[i][j-1];
        
        return dp[m-1][n-1];
    }
}
```

#### ✅ Solution 2: 1D DP (Space Optimized)
```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[] dp = new int[n];
        Arrays.fill(dp, 1);
        
        for (int i = 1; i < m; i++)
            for (int j = 1; j < n; j++)
                dp[j] += dp[j-1];
        
        return dp[n-1];
    }
}
```

**Complexity:** ⏱ O(m×n), 💾 O(n)

---

### 6. 0/1 Knapsack
**Hint:** dp[i][w] = max(dp[i-1][w], dp[i-1][w-weight[i]] + value[i])
**Pattern:** 0/1 Knapsack

#### ✅ Solution 1: 2D DP
```java
class Solution {
    public int knapsack(int[] weights, int[] values, int capacity) {
        int n = weights.length;
        int[][] dp = new int[n + 1][capacity + 1];
        
        for (int i = 1; i <= n; i++) {
            for (int w = 0; w <= capacity; w++) {
                dp[i][w] = dp[i-1][w];   // don't take
                if (weights[i-1] <= w) {
                    dp[i][w] = Math.max(dp[i][w], dp[i-1][w - weights[i-1]] + values[i-1]);
                }
            }
        }
        
        return dp[n][capacity];
    }
}
```

#### ✅ Solution 2: 1D DP (Reverse Traversal)
```java
class Solution {
    public int knapsack(int[] weights, int[] values, int capacity) {
        int[] dp = new int[capacity + 1];
        
        for (int i = 0; i < weights.length; i++) {
            for (int w = capacity; w >= weights[i]; w--) {   // reverse!
                dp[w] = Math.max(dp[w], dp[w - weights[i]] + values[i]);
            }
        }
        
        return dp[capacity];
    }
}
```

**Complexity:** ⏱ O(n×W), 💾 O(W)

**Key Methods Used:**
- Reverse traversal in 1D DP ensures each item is used at most once (0/1 constraint)

---

### 7. Longest Common Subsequence
**Hint:** dp[i][j] = dp[i-1][j-1]+1 if match, else max(dp[i-1][j], dp[i][j-1])
**Pattern:** Two-string DP

#### ✅ Solution 1: 2D DP
```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length(), n = text2.length();
        int[][] dp = new int[m + 1][n + 1];
        
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i-1) == text2.charAt(j-1))
                    dp[i][j] = dp[i-1][j-1] + 1;
                else
                    dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]);
            }
        
        return dp[m][n];
    }
}
```

#### ✅ Solution 2: 1D DP
```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length(), n = text2.length();
        int[] dp = new int[n + 1];
        
        for (int i = 1; i <= m; i++) {
            int prev = 0;
            for (int j = 1; j <= n; j++) {
                int temp = dp[j];
                if (text1.charAt(i-1) == text2.charAt(j-1))
                    dp[j] = prev + 1;
                else
                    dp[j] = Math.max(dp[j], dp[j-1]);
                prev = temp;
            }
        }
        
        return dp[n];
    }
}
```

**Complexity:** ⏱ O(m×n), 💾 O(n)

---

### 8. Word Break (DP)
**Hint:** dp[i] = true if s[0..i-1] can be segmented
**Pattern:** String segmentation DP

#### ✅ Solution 1: Recursive with Memo
```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        return solve(s, 0, new HashSet<>(wordDict), new Boolean[s.length()]);
    }
    
    private boolean solve(String s, int start, Set<String> dict, Boolean[] memo) {
        if (start == s.length()) return true;
        if (memo[start] != null) return memo[start];
        
        for (int end = start + 1; end <= s.length(); end++) {
            if (dict.contains(s.substring(start, end)) && solve(s, end, dict, memo))
                return memo[start] = true;
        }
        return memo[start] = false;
    }
}
```

#### ✅ Solution 2: Bottom-Up DP
```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        Set<String> dict = new HashSet<>(wordDict);
        boolean[] dp = new boolean[s.length() + 1];
        dp[0] = true;
        
        for (int i = 1; i <= s.length(); i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && dict.contains(s.substring(j, i))) {
                    dp[i] = true;
                    break;
                }
            }
        }
        
        return dp[s.length()];
    }
}
```

**Complexity:** ⏱ O(n²×m), 💾 O(n)

---

### 9. Edit Distance
**Hint:** dp[i][j] = min of insert, delete, replace operations
**Pattern:** Two-string DP with 3 operations

#### ✅ Solution 1: 2D DP
```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length(), n = word2.length();
        int[][] dp = new int[m + 1][n + 1];
        
        for (int i = 0; i <= m; i++) dp[i][0] = i;
        for (int j = 0; j <= n; j++) dp[0][j] = j;
        
        for (int i = 1; i <= m; i++)
            for (int j = 1; j <= n; j++) {
                if (word1.charAt(i-1) == word2.charAt(j-1))
                    dp[i][j] = dp[i-1][j-1];
                else
                    dp[i][j] = 1 + Math.min(dp[i-1][j-1],   // replace
                                   Math.min(dp[i-1][j],      // delete
                                            dp[i][j-1]));    // insert
            }
        
        return dp[m][n];
    }
}
```

#### ✅ Solution 2: 1D DP
```java
class Solution {
    public int minDistance(String word1, String word2) {
        int m = word1.length(), n = word2.length();
        int[] dp = new int[n + 1];
        for (int j = 0; j <= n; j++) dp[j] = j;
        
        for (int i = 1; i <= m; i++) {
            int prev = dp[0];
            dp[0] = i;
            for (int j = 1; j <= n; j++) {
                int temp = dp[j];
                if (word1.charAt(i-1) == word2.charAt(j-1))
                    dp[j] = prev;
                else
                    dp[j] = 1 + Math.min(prev, Math.min(dp[j], dp[j-1]));
                prev = temp;
            }
        }
        
        return dp[n];
    }
}
```

**Complexity:** ⏱ O(m×n), 💾 O(n)

---

### 10. Maximum Product Subarray
**Hint:** Track both max and min product (negative × negative = positive)
**Pattern:** DP with min/max tracking

#### ✅ Solution 1: Brute Force
```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxProd = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            int prod = 1;
            for (int j = i; j < nums.length; j++) {
                prod *= nums[j];
                maxProd = Math.max(maxProd, prod);
            }
        }
        return maxProd;
    }
}
```

#### ✅ Solution 2: Track Min + Max
```java
class Solution {
    public int maxProduct(int[] nums) {
        int maxProd = nums[0], currMax = nums[0], currMin = nums[0];
        
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] < 0) { int temp = currMax; currMax = currMin; currMin = temp; }
            
            currMax = Math.max(nums[i], currMax * nums[i]);
            currMin = Math.min(nums[i], currMin * nums[i]);
            maxProd = Math.max(maxProd, currMax);
        }
        
        return maxProd;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 11. Decode Ways
**Hint:** dp[i] depends on single digit (s[i]) and two digits (s[i-1..i])
**Pattern:** Fibonacci with conditions

#### ✅ Solution 1: DP Array
```java
class Solution {
    public int numDecodings(String s) {
        if (s.charAt(0) == '0') return 0;
        int n = s.length();
        int[] dp = new int[n + 1];
        dp[0] = 1; dp[1] = 1;
        
        for (int i = 2; i <= n; i++) {
            int oneDigit = Integer.parseInt(s.substring(i-1, i));
            int twoDigit = Integer.parseInt(s.substring(i-2, i));
            if (oneDigit >= 1) dp[i] += dp[i-1];
            if (twoDigit >= 10 && twoDigit <= 26) dp[i] += dp[i-2];
        }
        
        return dp[n];
    }
}
```

#### ✅ Solution 2: O(1) Space
```java
class Solution {
    public int numDecodings(String s) {
        if (s.charAt(0) == '0') return 0;
        int prev2 = 1, prev1 = 1;
        
        for (int i = 1; i < s.length(); i++) {
            int curr = 0;
            if (s.charAt(i) != '0') curr += prev1;
            int twoDigit = (s.charAt(i-1) - '0') * 10 + (s.charAt(i) - '0');
            if (twoDigit >= 10 && twoDigit <= 26) curr += prev2;
            prev2 = prev1;
            prev1 = curr;
        }
        
        return prev1;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 12. Partition Equal Subset Sum
**Hint:** Subset sum DP: can we reach totalSum/2?
**Pattern:** 0/1 Knapsack (boolean)

#### ✅ Solution 1: 2D DP
```java
class Solution {
    public boolean canPartition(int[] nums) {
        int sum = 0;
        for (int num : nums) sum += num;
        if (sum % 2 != 0) return false;
        
        int target = sum / 2;
        boolean[][] dp = new boolean[nums.length + 1][target + 1];
        for (int i = 0; i <= nums.length; i++) dp[i][0] = true;
        
        for (int i = 1; i <= nums.length; i++)
            for (int j = 1; j <= target; j++) {
                dp[i][j] = dp[i-1][j];
                if (j >= nums[i-1]) dp[i][j] = dp[i][j] || dp[i-1][j - nums[i-1]];
            }
        
        return dp[nums.length][target];
    }
}
```

#### ✅ Solution 2: 1D DP
```java
class Solution {
    public boolean canPartition(int[] nums) {
        int sum = 0;
        for (int num : nums) sum += num;
        if (sum % 2 != 0) return false;
        
        int target = sum / 2;
        boolean[] dp = new boolean[target + 1];
        dp[0] = true;
        
        for (int num : nums) {
            for (int j = target; j >= num; j--) {   // reverse to prevent reuse
                dp[j] = dp[j] || dp[j - num];
            }
        }
        
        return dp[target];
    }
}
```

**Complexity:** ⏱ O(n×target), 💾 O(target)

---

### 13. Longest Palindromic Substring
**Hint:** Expand around center, or dp[i][j] = is s[i..j] palindrome?
**Pattern:** Expand around center / interval DP

#### ✅ Solution 1: DP Table
```java
class Solution {
    public String longestPalindrome(String s) {
        int n = s.length();
        boolean[][] dp = new boolean[n][n];
        int start = 0, maxLen = 1;
        
        for (int i = 0; i < n; i++) dp[i][i] = true;
        
        for (int len = 2; len <= n; len++)
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                if (s.charAt(i) == s.charAt(j) && (len == 2 || dp[i+1][j-1])) {
                    dp[i][j] = true;
                    if (len > maxLen) { start = i; maxLen = len; }
                }
            }
        
        return s.substring(start, start + maxLen);
    }
}
```

#### ✅ Solution 2: Expand Around Center
```java
class Solution {
    int start = 0, maxLen = 0;
    
    public String longestPalindrome(String s) {
        for (int i = 0; i < s.length(); i++) {
            expand(s, i, i);       // odd length
            expand(s, i, i + 1);   // even length
        }
        return s.substring(start, start + maxLen);
    }
    
    private void expand(String s, int left, int right) {
        while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
            if (right - left + 1 > maxLen) {
                start = left;
                maxLen = right - left + 1;
            }
            left--;
            right++;
        }
    }
}
```

**Complexity:** ⏱ O(n²), 💾 O(1)

---

### 14. Target Sum
**Hint:** Subset sum DP: find subsets summing to (total + target) / 2
**Pattern:** Count subset sum (0/1 Knapsack)

#### ✅ Solution 1: Recursive with Memo
```java
import java.util.*;

class Solution {
    public int findTargetSumWays(int[] nums, int target) {
        return dfs(nums, 0, 0, target, new HashMap<>());
    }
    
    private int dfs(int[] nums, int idx, int sum, int target, Map<String, Integer> memo) {
        if (idx == nums.length) return sum == target ? 1 : 0;
        String key = idx + "," + sum;
        if (memo.containsKey(key)) return memo.get(key);
        
        int result = dfs(nums, idx + 1, sum + nums[idx], target, memo)
                   + dfs(nums, idx + 1, sum - nums[idx], target, memo);
        memo.put(key, result);
        return result;
    }
}
```

#### ✅ Solution 2: Subset Sum DP
```java
class Solution {
    public int findTargetSumWays(int[] nums, int target) {
        int sum = 0;
        for (int num : nums) sum += num;
        if ((sum + target) % 2 != 0 || sum + target < 0) return 0;
        
        int subsetSum = (sum + target) / 2;
        int[] dp = new int[subsetSum + 1];
        dp[0] = 1;
        
        for (int num : nums) {
            for (int j = subsetSum; j >= num; j--) {
                dp[j] += dp[j - num];
            }
        }
        
        return dp[subsetSum];
    }
}
```

**Complexity:** ⏱ O(n×sum), 💾 O(sum)

---

### 15. Longest Valid Parentheses
**Hint:** Stack of indices, or dp[i] = length of valid substring ending at i
**Pattern:** DP on strings

#### ✅ Solution 1: Stack
```java
import java.util.*;

class Solution {
    public int longestValidParentheses(String s) {
        Stack<Integer> stack = new Stack<>();
        stack.push(-1);
        int maxLen = 0;
        
        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) == '(') {
                stack.push(i);
            } else {
                stack.pop();
                if (stack.isEmpty()) stack.push(i);
                else maxLen = Math.max(maxLen, i - stack.peek());
            }
        }
        
        return maxLen;
    }
}
```

#### ✅ Solution 2: DP
```java
class Solution {
    public int longestValidParentheses(String s) {
        int[] dp = new int[s.length()];
        int maxLen = 0;
        
        for (int i = 1; i < s.length(); i++) {
            if (s.charAt(i) == ')') {
                if (s.charAt(i-1) == '(') {
                    dp[i] = (i >= 2 ? dp[i-2] : 0) + 2;
                } else if (dp[i-1] > 0) {
                    int j = i - dp[i-1] - 1;
                    if (j >= 0 && s.charAt(j) == '(') {
                        dp[i] = dp[i-1] + 2 + (j >= 1 ? dp[j-1] : 0);
                    }
                }
                maxLen = Math.max(maxLen, dp[i]);
            }
        }
        
        return maxLen;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(n)

---

## DP Patterns Summary

| Pattern | Recurrence | Examples |
|---------|-----------|----------|
| Linear | dp[i] = f(dp[i-1], dp[i-2]) | Climbing Stairs, House Robber |
| Grid | dp[i][j] = f(dp[i-1][j], dp[i][j-1]) | Unique Paths, Edit Distance |
| Knapsack | dp[w] = max(dp[w], dp[w-wt]+val) | Coin Change, Partition Sum |
| LIS | Binary search on tails | Longest Increasing Subsequence |
| Interval | dp[i][j] = f(dp[i+1][j-1]) | Palindromic Substring |

## Common Mistakes
❌ Wrong base case
❌ Wrong iteration direction (especially 1D knapsack)
❌ Not handling negative numbers (product subarray)
❌ Off-by-one in string indices

## Practice Strategy
1. Problems 1-5: Linear and grid DP
2. Problems 6-10: Knapsack variants
3. Problems 11-15: String and advanced DP