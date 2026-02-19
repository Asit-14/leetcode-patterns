# PATTERN 10: Backtracking / Recursion

## Core Idea
- Try a choice → recurse → undo the choice (backtrack)
- Build solutions incrementally, prune invalid paths early

## Mental Model
> "Choose, explore, unchoose."

---

## Problems (15)

### 1. Subsets
**Hint:** Include or exclude each element
**Pattern:** Subset enumeration

#### ✅ Solution 1: Iterative (Bit Manipulation)
**Approach:** For n elements, there are 2^n subsets. Use bitmask 0 to 2^n-1 to generate each.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        int n = nums.length;
        
        for (int mask = 0; mask < (1 << n); mask++) {
            List<Integer> subset = new ArrayList<>();
            for (int i = 0; i < n; i++) {
                if ((mask & (1 << i)) != 0) subset.add(nums[i]);
            }
            result.add(subset);
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × 2^n)
- 💾 Space: O(n × 2^n)

#### ✅ Solution 2: Backtracking
**Approach:** At each index, choose to include or exclude the current element. Recurse.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, int start, List<Integer> current, List<List<Integer>> result) {
        result.add(new ArrayList<>(current));   // add copy of current subset
        
        for (int i = start; i < nums.length; i++) {
            current.add(nums[i]);              // choose
            backtrack(nums, i + 1, current, result);  // explore
            current.remove(current.size() - 1); // unchoose
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n × 2^n)
- 💾 Space: O(n) — recursion depth (excluding output)

---

### 2. Permutations
**Hint:** At each position, try each unused number
**Pattern:** Permutation generation

#### ✅ Solution 1: Swap-Based
**Approach:** Fix element at each position by swapping.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, result);
        return result;
    }
    
    private void backtrack(int[] nums, int start, List<List<Integer>> result) {
        if (start == nums.length) {
            List<Integer> perm = new ArrayList<>();
            for (int num : nums) perm.add(num);
            result.add(perm);
            return;
        }
        
        for (int i = start; i < nums.length; i++) {
            swap(nums, start, i);
            backtrack(nums, start + 1, result);
            swap(nums, start, i);   // undo
        }
    }
    
    private void swap(int[] nums, int i, int j) {
        int temp = nums[i]; nums[i] = nums[j]; nums[j] = temp;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × n!)
- 💾 Space: O(n)

#### ✅ Solution 2: Used Array
**Approach:** Track which elements are used. At each level, try all unused elements.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new boolean[nums.length], new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, boolean[] used, List<Integer> current, List<List<Integer>> result) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            used[i] = true;
            current.add(nums[i]);
            backtrack(nums, used, current, result);
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n × n!)
- 💾 Space: O(n)

---

### 3. Combination Sum
**Hint:** Can reuse elements, start from current index
**Pattern:** Unbounded combination

#### ✅ Solution 1: Backtracking (Allow Reuse)
**Approach:** At each step, either take the current candidate (can reuse) or move to the next.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] candidates, int remaining, int start, 
                           List<Integer> current, List<List<Integer>> result) {
        if (remaining == 0) { result.add(new ArrayList<>(current)); return; }
        if (remaining < 0) return;
        
        for (int i = start; i < candidates.length; i++) {
            current.add(candidates[i]);
            backtrack(candidates, remaining - candidates[i], i, current, result);  // i, not i+1
            current.remove(current.size() - 1);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n^(target/min)) — exponential
- 💾 Space: O(target/min) — recursion depth

#### ✅ Solution 2: With Sorting + Pruning
**Approach:** Sort candidates first so we can break early when remaining becomes negative.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        Arrays.sort(candidates);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] candidates, int remaining, int start,
                           List<Integer> current, List<List<Integer>> result) {
        if (remaining == 0) { result.add(new ArrayList<>(current)); return; }
        
        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > remaining) break;   // pruning!
            current.add(candidates[i]);
            backtrack(candidates, remaining - candidates[i], i, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n^(target/min)) — but prunes more aggressively
- 💾 Space: O(target/min)

---

### 4. Combination Sum II (No Duplicates)
**Hint:** Sort first, skip duplicates at same level
**Pattern:** Bounded combination with dedup

#### ✅ Solution 1: HashSet Dedup (Simple but Slower)
**Approach:** Generate all combinations, use set to deduplicate.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        Set<List<Integer>> resultSet = new HashSet<>();
        backtrack(candidates, target, 0, new ArrayList<>(), resultSet);
        return new ArrayList<>(resultSet);
    }
    
    private void backtrack(int[] candidates, int remaining, int start,
                           List<Integer> current, Set<List<Integer>> result) {
        if (remaining == 0) { result.add(new ArrayList<>(current)); return; }
        
        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > remaining) break;
            current.add(candidates[i]);
            backtrack(candidates, remaining - candidates[i], i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

#### ✅ Solution 2: Skip Duplicates at Same Level
**Approach:** Sort first. At each recursion level, skip candidates equal to the previous one (at same level).

```java
import java.util.*;

class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] candidates, int remaining, int start,
                           List<Integer> current, List<List<Integer>> result) {
        if (remaining == 0) { result.add(new ArrayList<>(current)); return; }
        
        for (int i = start; i < candidates.length; i++) {
            if (candidates[i] > remaining) break;
            if (i > start && candidates[i] == candidates[i - 1]) continue;   // skip dups
            
            current.add(candidates[i]);
            backtrack(candidates, remaining - candidates[i], i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(2^n)
- 💾 Space: O(n)

**Key Methods Used:**
- `i > start && candidates[i] == candidates[i-1]` — the classic duplicate-skipping trick. Only skip if it's not the first element at this level

---

### 5. Letter Combinations of a Phone Number
**Hint:** Map digits to letters, backtrack through each digit
**Pattern:** Multi-branch recursion

#### ✅ Solution 1: Iterative
**Approach:** Build combinations iteratively, extending each existing combination with the new digit's letters.

```java
import java.util.*;

class Solution {
    public List<String> letterCombinations(String digits) {
        if (digits.isEmpty()) return new ArrayList<>();
        
        String[] mapping = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
        List<String> result = new ArrayList<>();
        result.add("");
        
        for (char digit : digits.toCharArray()) {
            List<String> next = new ArrayList<>();
            for (String combo : result) {
                for (char c : mapping[digit - '0'].toCharArray()) {
                    next.add(combo + c);
                }
            }
            result = next;
        }
        
        return result;
    }
}
```

#### ✅ Solution 2: Backtracking
**Approach:** At each digit position, try all mapped letters.

```java
import java.util.*;

class Solution {
    String[] mapping = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"};
    
    public List<String> letterCombinations(String digits) {
        List<String> result = new ArrayList<>();
        if (digits.isEmpty()) return result;
        backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }
    
    private void backtrack(String digits, int idx, StringBuilder current, List<String> result) {
        if (idx == digits.length()) {
            result.add(current.toString());
            return;
        }
        
        String letters = mapping[digits.charAt(idx) - '0'];
        for (char c : letters.toCharArray()) {
            current.append(c);
            backtrack(digits, idx + 1, current, result);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(4^n) — at most 4 letters per digit
- 💾 Space: O(n) — recursion depth

---

### 6. Generate Parentheses
**Hint:** Add '(' if open < n, add ')' if close < open
**Pattern:** Constrained generation

#### ✅ Solution 1: Generate All and Filter
**Approach:** Generate all 2^(2n) strings of '(' and ')', filter valid ones.

```java
import java.util.*;

class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        generateAll(new char[2 * n], 0, result);
        return result;
    }
    
    private void generateAll(char[] current, int pos, List<String> result) {
        if (pos == current.length) {
            if (isValid(current)) result.add(new String(current));
            return;
        }
        current[pos] = '('; generateAll(current, pos + 1, result);
        current[pos] = ')'; generateAll(current, pos + 1, result);
    }
    
    private boolean isValid(char[] current) {
        int balance = 0;
        for (char c : current) {
            if (c == '(') balance++;
            else balance--;
            if (balance < 0) return false;
        }
        return balance == 0;
    }
}
```

#### ✅ Solution 2: Smart Backtracking
**Approach:** Only add '(' if count < n. Only add ')' if close < open.

```java
import java.util.*;

class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        backtrack(n, 0, 0, new StringBuilder(), result);
        return result;
    }
    
    private void backtrack(int n, int open, int close, StringBuilder current, List<String> result) {
        if (current.length() == 2 * n) {
            result.add(current.toString());
            return;
        }
        
        if (open < n) {
            current.append('(');
            backtrack(n, open + 1, close, current, result);
            current.deleteCharAt(current.length() - 1);
        }
        if (close < open) {
            current.append(')');
            backtrack(n, open, close + 1, current, result);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(4^n / √n) — Catalan number
- 💾 Space: O(n)

---

### 7. Word Search
**Hint:** DFS from each cell, mark visited, backtrack
**Pattern:** Grid DFS with backtracking

#### ✅ Solution 1: DFS with Visited Array
**Approach:** For each cell, start DFS if first character matches. Use visited array.

```java
class Solution {
    public boolean exist(char[][] board, String word) {
        int rows = board.length, cols = board[0].length;
        boolean[][] visited = new boolean[rows][cols];
        
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                if (dfs(board, word, i, j, 0, visited)) return true;
        
        return false;
    }
    
    private boolean dfs(char[][] board, String word, int r, int c, int idx, boolean[][] visited) {
        if (idx == word.length()) return true;
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return false;
        if (visited[r][c] || board[r][c] != word.charAt(idx)) return false;
        
        visited[r][c] = true;
        boolean found = dfs(board, word, r+1, c, idx+1, visited)
                      || dfs(board, word, r-1, c, idx+1, visited)
                      || dfs(board, word, r, c+1, idx+1, visited)
                      || dfs(board, word, r, c-1, idx+1, visited);
        visited[r][c] = false;   // backtrack
        
        return found;
    }
}
```

#### ✅ Solution 2: In-Place Marking (No Extra Space)
**Approach:** Same DFS, but mark visited by modifying the board character (e.g., replace with '#').

```java
class Solution {
    public boolean exist(char[][] board, String word) {
        for (int i = 0; i < board.length; i++)
            for (int j = 0; j < board[0].length; j++)
                if (dfs(board, word, i, j, 0)) return true;
        return false;
    }
    
    private boolean dfs(char[][] board, String word, int r, int c, int idx) {
        if (idx == word.length()) return true;
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return false;
        if (board[r][c] != word.charAt(idx)) return false;
        
        char temp = board[r][c];
        board[r][c] = '#';   // mark visited
        
        boolean found = dfs(board, word, r+1, c, idx+1)
                      || dfs(board, word, r-1, c, idx+1)
                      || dfs(board, word, r, c+1, idx+1)
                      || dfs(board, word, r, c-1, idx+1);
        
        board[r][c] = temp;   // backtrack
        return found;
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n × 4^L) — L = word length
- 💾 Space: O(L) — recursion depth

---

### 8. Palindrome Partitioning
**Hint:** Backtrack: try each prefix, if palindrome, recurse on rest
**Pattern:** Partition backtracking

#### ✅ Solution 1: Backtracking
**Approach:** At each position, try every possible prefix. If it's a palindrome, recurse on the remaining string.

```java
import java.util.*;

class Solution {
    public List<List<String>> partition(String s) {
        List<List<String>> result = new ArrayList<>();
        backtrack(s, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(String s, int start, List<String> current, List<List<String>> result) {
        if (start == s.length()) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int end = start + 1; end <= s.length(); end++) {
            String sub = s.substring(start, end);
            if (isPalindrome(sub)) {
                current.add(sub);
                backtrack(s, end, current, result);
                current.remove(current.size() - 1);
            }
        }
    }
    
    private boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;
        while (left < right) {
            if (s.charAt(left++) != s.charAt(right--)) return false;
        }
        return true;
    }
}
```

#### ✅ Solution 2: With DP Precomputation
**Approach:** Precompute a palindrome table using DP, then backtrack.

```java
import java.util.*;

class Solution {
    public List<List<String>> partition(String s) {
        int n = s.length();
        boolean[][] dp = new boolean[n][n];
        
        // dp[i][j] = true if s[i..j] is palindrome
        for (int len = 1; len <= n; len++) {
            for (int i = 0; i + len - 1 < n; i++) {
                int j = i + len - 1;
                if (s.charAt(i) == s.charAt(j) && (len <= 2 || dp[i+1][j-1])) {
                    dp[i][j] = true;
                }
            }
        }
        
        List<List<String>> result = new ArrayList<>();
        backtrack(s, 0, dp, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(String s, int start, boolean[][] dp, List<String> current, List<List<String>> result) {
        if (start == s.length()) { result.add(new ArrayList<>(current)); return; }
        
        for (int end = start; end < s.length(); end++) {
            if (dp[start][end]) {
                current.add(s.substring(start, end + 1));
                backtrack(s, end + 1, dp, current, result);
                current.remove(current.size() - 1);
            }
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n × 2^n)
- 💾 Space: O(n²) — DP table

---

### 9. N-Queens
**Hint:** Place queen row by row, check column, diagonals
**Pattern:** Constraint-based backtracking

#### ✅ Solution 1: With Explicit Board Check
**Approach:** Place queens row by row. Check column and both diagonals for conflicts.

```java
import java.util.*;

class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        char[][] board = new char[n][n];
        for (char[] row : board) Arrays.fill(row, '.');
        backtrack(board, 0, n, result);
        return result;
    }
    
    private void backtrack(char[][] board, int row, int n, List<List<String>> result) {
        if (row == n) {
            List<String> snapshot = new ArrayList<>();
            for (char[] r : board) snapshot.add(new String(r));
            result.add(snapshot);
            return;
        }
        
        for (int col = 0; col < n; col++) {
            if (isSafe(board, row, col, n)) {
                board[row][col] = 'Q';
                backtrack(board, row + 1, n, result);
                board[row][col] = '.';
            }
        }
    }
    
    private boolean isSafe(char[][] board, int row, int col, int n) {
        for (int i = 0; i < row; i++) if (board[i][col] == 'Q') return false;
        for (int i = row-1, j = col-1; i >= 0 && j >= 0; i--, j--) if (board[i][j] == 'Q') return false;
        for (int i = row-1, j = col+1; i >= 0 && j < n; i--, j++) if (board[i][j] == 'Q') return false;
        return true;
    }
}
```

#### ✅ Solution 2: With Sets for O(1) Conflict Check
**Approach:** Use sets to track occupied columns and diagonals.

```java
import java.util.*;

class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        Set<Integer> cols = new HashSet<>(), diag1 = new HashSet<>(), diag2 = new HashSet<>();
        char[][] board = new char[n][n];
        for (char[] row : board) Arrays.fill(row, '.');
        backtrack(board, 0, n, cols, diag1, diag2, result);
        return result;
    }
    
    private void backtrack(char[][] board, int row, int n, Set<Integer> cols, 
                            Set<Integer> diag1, Set<Integer> diag2, List<List<String>> result) {
        if (row == n) {
            List<String> snapshot = new ArrayList<>();
            for (char[] r : board) snapshot.add(new String(r));
            result.add(snapshot);
            return;
        }
        
        for (int col = 0; col < n; col++) {
            if (cols.contains(col) || diag1.contains(row - col) || diag2.contains(row + col)) continue;
            
            board[row][col] = 'Q';
            cols.add(col); diag1.add(row - col); diag2.add(row + col);
            
            backtrack(board, row + 1, n, cols, diag1, diag2, result);
            
            board[row][col] = '.';
            cols.remove(col); diag1.remove(row - col); diag2.remove(row + col);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n!)
- 💾 Space: O(n²)

**Key Methods Used:**
- `row - col` identifies one diagonal direction, `row + col` identifies the other. Cells on the same diagonal share the same value.

---

### 10. Sudoku Solver
**Hint:** Try 1-9 in each empty cell, validate, backtrack
**Pattern:** Constraint satisfaction

#### ✅ Solution 1: Simple Backtracking
**Approach:** Find next empty cell, try digits 1-9, validate, recurse.

```java
class Solution {
    public void solveSudoku(char[][] board) {
        solve(board);
    }
    
    private boolean solve(char[][] board) {
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                if (board[i][j] == '.') {
                    for (char c = '1'; c <= '9'; c++) {
                        if (isValid(board, i, j, c)) {
                            board[i][j] = c;
                            if (solve(board)) return true;
                            board[i][j] = '.';
                        }
                    }
                    return false;   // no valid digit found
                }
            }
        }
        return true;   // all cells filled
    }
    
    private boolean isValid(char[][] board, int row, int col, char c) {
        for (int i = 0; i < 9; i++) {
            if (board[row][i] == c) return false;
            if (board[i][col] == c) return false;
            if (board[3*(row/3) + i/3][3*(col/3) + i%3] == c) return false;
        }
        return true;
    }
}
```

#### ✅ Solution 2: With Sets for Faster Validation
**Approach:** Pre-populate row/column/box sets for O(1) validation.

```java
import java.util.*;

class Solution {
    Set<Character>[] rows, cols, boxes;
    
    public void solveSudoku(char[][] board) {
        rows = new HashSet[9]; cols = new HashSet[9]; boxes = new HashSet[9];
        for (int i = 0; i < 9; i++) { rows[i] = new HashSet<>(); cols[i] = new HashSet<>(); boxes[i] = new HashSet<>(); }
        
        for (int i = 0; i < 9; i++)
            for (int j = 0; j < 9; j++)
                if (board[i][j] != '.') {
                    char c = board[i][j];
                    rows[i].add(c); cols[j].add(c); boxes[3*(i/3)+(j/3)].add(c);
                }
        
        solve(board, 0, 0);
    }
    
    private boolean solve(char[][] board, int r, int c) {
        if (r == 9) return true;
        int nextR = (c == 8) ? r + 1 : r, nextC = (c == 8) ? 0 : c + 1;
        
        if (board[r][c] != '.') return solve(board, nextR, nextC);
        
        int boxIdx = 3*(r/3)+(c/3);
        for (char ch = '1'; ch <= '9'; ch++) {
            if (!rows[r].contains(ch) && !cols[c].contains(ch) && !boxes[boxIdx].contains(ch)) {
                board[r][c] = ch;
                rows[r].add(ch); cols[c].add(ch); boxes[boxIdx].add(ch);
                if (solve(board, nextR, nextC)) return true;
                board[r][c] = '.';
                rows[r].remove(ch); cols[c].remove(ch); boxes[boxIdx].remove(ch);
            }
        }
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(9^(empty cells)) — heavily pruned
- 💾 Space: O(81) = O(1)

---

### 11. Word Break (Backtracking + Memo)
**Hint:** Try each word from dictionary at current position, recurse on rest
**Pattern:** Recursion with memoization

#### ✅ Solution 1: Backtracking (No Memo — TLE)
**Approach:** At each position, try every dictionary word. If it matches a prefix, recurse on the rest.

```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        return canBreak(s, 0, new HashSet<>(wordDict));
    }
    
    private boolean canBreak(String s, int start, Set<String> dict) {
        if (start == s.length()) return true;
        
        for (int end = start + 1; end <= s.length(); end++) {
            if (dict.contains(s.substring(start, end)) && canBreak(s, end, dict)) return true;
        }
        
        return false;
    }
}
```

#### ✅ Solution 2: Backtracking + Memoization
**Approach:** Add a memo set for positions that have been tried and failed.

```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        return canBreak(s, 0, new HashSet<>(wordDict), new Boolean[s.length()]);
    }
    
    private boolean canBreak(String s, int start, Set<String> dict, Boolean[] memo) {
        if (start == s.length()) return true;
        if (memo[start] != null) return memo[start];
        
        for (int end = start + 1; end <= s.length(); end++) {
            if (dict.contains(s.substring(start, end)) && canBreak(s, end, dict, memo)) {
                return memo[start] = true;
            }
        }
        
        return memo[start] = false;
    }
}
```

**Complexity:**
- ⏱ Time: O(n² × m) — n positions, n prefix checks, m = average word length
- 💾 Space: O(n) — memo array

---

### 12. Restore IP Addresses
**Hint:** Backtrack placing 3 dots, validate each segment 0-255
**Pattern:** Partition with constraints

#### ✅ Solution 1: Three Loops
**Approach:** Try all positions for 3 dots. Validate each segment.

```java
import java.util.*;

class Solution {
    public List<String> restoreIpAddresses(String s) {
        List<String> result = new ArrayList<>();
        int n = s.length();
        
        for (int i = 1; i < 4 && i < n; i++)
            for (int j = i+1; j < i+4 && j < n; j++)
                for (int k = j+1; k < j+4 && k < n; k++) {
                    String s1 = s.substring(0, i), s2 = s.substring(i, j);
                    String s3 = s.substring(j, k), s4 = s.substring(k);
                    if (isValid(s1) && isValid(s2) && isValid(s3) && isValid(s4))
                        result.add(s1+"."+s2+"."+s3+"."+s4);
                }
        
        return result;
    }
    
    private boolean isValid(String s) {
        if (s.length() > 3 || s.isEmpty()) return false;
        if (s.length() > 1 && s.charAt(0) == '0') return false;
        return Integer.parseInt(s) <= 255;
    }
}
```

#### ✅ Solution 2: Backtracking
**Approach:** Backtrack, placing one segment at a time (4 total).

```java
import java.util.*;

class Solution {
    public List<String> restoreIpAddresses(String s) {
        List<String> result = new ArrayList<>();
        backtrack(s, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(String s, int start, List<String> segments, List<String> result) {
        if (segments.size() == 4) {
            if (start == s.length()) result.add(String.join(".", segments));
            return;
        }
        
        for (int len = 1; len <= 3 && start + len <= s.length(); len++) {
            String seg = s.substring(start, start + len);
            if ((seg.length() > 1 && seg.charAt(0) == '0') || Integer.parseInt(seg) > 255) continue;
            
            segments.add(seg);
            backtrack(s, start + len, segments, result);
            segments.remove(segments.size() - 1);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(1) — at most 27 combinations (3^3)
- 💾 Space: O(1)

---

### 13. Subsets II (With Duplicates)
**Hint:** Sort first, skip duplicates at same recursion level
**Pattern:** Subset enumeration with dedup

#### ✅ Solution 1: HashSet Dedup
**Approach:** Generate all subsets, deduplicate with a set.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);
        Set<List<Integer>> resultSet = new HashSet<>();
        backtrack(nums, 0, new ArrayList<>(), resultSet);
        return new ArrayList<>(resultSet);
    }
    
    private void backtrack(int[] nums, int start, List<Integer> current, Set<List<Integer>> result) {
        result.add(new ArrayList<>(current));
        for (int i = start; i < nums.length; i++) {
            current.add(nums[i]);
            backtrack(nums, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

#### ✅ Solution 2: Skip Duplicates
**Approach:** Sort and skip duplicates at the same recursion level.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, int start, List<Integer> current, List<List<Integer>> result) {
        result.add(new ArrayList<>(current));
        
        for (int i = start; i < nums.length; i++) {
            if (i > start && nums[i] == nums[i - 1]) continue;   // skip dup
            current.add(nums[i]);
            backtrack(nums, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n × 2^n)
- 💾 Space: O(n)

---

### 14. Permutations II (With Duplicates)
**Hint:** Sort, skip duplicates: skip if same as prev AND prev was not used
**Pattern:** Permutation with dedup

#### ✅ Solution 1: HashSet Dedup
```java
import java.util.*;

class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        Set<List<Integer>> resultSet = new HashSet<>();
        Arrays.sort(nums);
        backtrack(nums, new boolean[nums.length], new ArrayList<>(), resultSet);
        return new ArrayList<>(resultSet);
    }
    
    private void backtrack(int[] nums, boolean[] used, List<Integer> current, Set<List<Integer>> result) {
        if (current.size() == nums.length) { result.add(new ArrayList<>(current)); return; }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            used[i] = true;
            current.add(nums[i]);
            backtrack(nums, used, current, result);
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

#### ✅ Solution 2: Skip Duplicates Inline
**Approach:** Sort. Skip `nums[i]` if it equals `nums[i-1]` and `nums[i-1]` is not currently used.

```java
import java.util.*;

class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new boolean[nums.length], new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, boolean[] used, List<Integer> current, List<List<Integer>> result) {
        if (current.size() == nums.length) { result.add(new ArrayList<>(current)); return; }
        
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;
            if (i > 0 && nums[i] == nums[i-1] && !used[i-1]) continue;   // skip dup
            
            used[i] = true;
            current.add(nums[i]);
            backtrack(nums, used, current, result);
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

**Complexity:**
- ⏱ Time: O(n × n!)
- 💾 Space: O(n)

---

### 15. Word Search II
**Hint:** Trie + backtracking on grid
**Pattern:** Trie-optimized grid DFS

#### ✅ Solution 1: Word Search for Each Word
**Approach:** Run Word Search (Problem 7) for each word in the list.

```java
import java.util.*;

class Solution {
    public List<String> findWords(char[][] board, String[] words) {
        List<String> result = new ArrayList<>();
        for (String word : words) {
            if (exist(board, word)) result.add(word);
        }
        return result;
    }
    
    private boolean exist(char[][] board, String word) {
        for (int i = 0; i < board.length; i++)
            for (int j = 0; j < board[0].length; j++)
                if (dfs(board, word, i, j, 0)) return true;
        return false;
    }
    
    private boolean dfs(char[][] board, String word, int r, int c, int idx) {
        if (idx == word.length()) return true;
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return false;
        if (board[r][c] != word.charAt(idx)) return false;
        char temp = board[r][c];
        board[r][c] = '#';
        boolean found = dfs(board, word, r+1, c, idx+1) || dfs(board, word, r-1, c, idx+1)
                      || dfs(board, word, r, c+1, idx+1) || dfs(board, word, r, c-1, idx+1);
        board[r][c] = temp;
        return found;
    }
}
```

#### ✅ Solution 2: Trie + Backtracking
**Approach:** Build a Trie from all words. DFS on the grid, moving through the Trie simultaneously. This checks all words in one traversal.

```java
import java.util.*;

class Solution {
    class TrieNode {
        TrieNode[] children = new TrieNode[26];
        String word = null;
    }
    
    public List<String> findWords(char[][] board, String[] words) {
        TrieNode root = new TrieNode();
        for (String word : words) {
            TrieNode node = root;
            for (char c : word.toCharArray()) {
                if (node.children[c - 'a'] == null) node.children[c - 'a'] = new TrieNode();
                node = node.children[c - 'a'];
            }
            node.word = word;
        }
        
        List<String> result = new ArrayList<>();
        for (int i = 0; i < board.length; i++)
            for (int j = 0; j < board[0].length; j++)
                dfs(board, i, j, root, result);
        
        return result;
    }
    
    private void dfs(char[][] board, int r, int c, TrieNode node, List<String> result) {
        if (r < 0 || r >= board.length || c < 0 || c >= board[0].length) return;
        char ch = board[r][c];
        if (ch == '#' || node.children[ch - 'a'] == null) return;
        
        node = node.children[ch - 'a'];
        if (node.word != null) {
            result.add(node.word);
            node.word = null;   // avoid duplicates
        }
        
        board[r][c] = '#';
        dfs(board, r+1, c, node, result);
        dfs(board, r-1, c, node, result);
        dfs(board, r, c+1, node, result);
        dfs(board, r, c-1, node, result);
        board[r][c] = ch;
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n × 4^L) — but Trie prunes heavily
- 💾 Space: O(total chars in words) — Trie

---

## Common Mistakes
❌ Forgetting to undo the choice (backtrack)
❌ Not making a copy of the current list when adding to result
❌ Not handling duplicates → generating duplicate solutions
❌ Wrong base case or off-by-one in index

## Decision Tree
1. **All subsets?** → Subset backtracking
2. **All permutations?** → Permutation backtracking with used array
3. **Combinations summing to target?** → Combination sum backtracking
4. **Constrained placement?** → N-Queens style backtracking
5. **Has duplicates?** → Sort + skip duplicates at same level

## Practice Strategy
1. Problems 1-5: Master the three templates (subset, permutation, combination)
2. Problems 6-10: Constrained backtracking
3. Problems 11-15: Advanced (memoization, Trie optimization)