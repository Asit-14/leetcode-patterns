# PATTERN 12: Greedy / Intervals

## Core Idea
- Make locally optimal choices that lead to a globally optimal solution
- Interval problems: sort by start or end, then merge/select
- Often involves sorting + single pass

## Mental Model
> "If I always pick the best option right now, do I get the best overall result?"

---

## Problems (15)

### 1. Meeting Rooms (Can Attend All?)
**Hint:** Sort by start time, check for overlaps
**Pattern:** Sort + overlap check

#### ✅ Solution 1: Brute Force (Check All Pairs)
```java
class Solution {
    public boolean canAttendMeetings(int[][] intervals) {
        for (int i = 0; i < intervals.length; i++)
            for (int j = i + 1; j < intervals.length; j++)
                if (intervals[i][0] < intervals[j][1] && intervals[j][0] < intervals[i][1])
                    return false;
        return true;
    }
}
```

**Complexity:** ⏱ O(n²), 💾 O(1)

#### ✅ Solution 2: Sort and Check Adjacent
```java
import java.util.Arrays;

class Solution {
    public boolean canAttendMeetings(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
        
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < intervals[i-1][1]) return false;
        }
        
        return true;
    }
}
```

**Complexity:** ⏱ O(n log n), 💾 O(1)

---

### 2. Meeting Rooms II (Min Rooms Needed)
**Hint:** Sort starts and ends separately, or use min-heap
**Pattern:** Sweep line / min-heap

#### ✅ Solution 1: Sweep Line (Sort Events)
**Approach:** Create events for starts (+1) and ends (-1). Sort by time. Track concurrent meetings.

```java
import java.util.*;

class Solution {
    public int minMeetingRooms(int[][] intervals) {
        int[] starts = new int[intervals.length];
        int[] ends = new int[intervals.length];
        for (int i = 0; i < intervals.length; i++) {
            starts[i] = intervals[i][0];
            ends[i] = intervals[i][1];
        }
        Arrays.sort(starts);
        Arrays.sort(ends);
        
        int rooms = 0, maxRooms = 0, endPtr = 0;
        for (int i = 0; i < starts.length; i++) {
            if (starts[i] < ends[endPtr]) rooms++;
            else endPtr++;
            maxRooms = Math.max(maxRooms, rooms);
        }
        
        return maxRooms;
    }
}
```

#### ✅ Solution 2: Min-Heap
**Approach:** Sort by start. Use min-heap of end times. If earliest end ≤ current start, reuse room.

```java
import java.util.*;

class Solution {
    public int minMeetingRooms(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
        PriorityQueue<Integer> pq = new PriorityQueue<>();
        
        for (int[] interval : intervals) {
            if (!pq.isEmpty() && pq.peek() <= interval[0]) {
                pq.poll();   // reuse room
            }
            pq.offer(interval[1]);
        }
        
        return pq.size();
    }
}
```

**Complexity:** ⏱ O(n log n), 💾 O(n)

---

### 3. Merge Intervals
**Hint:** Sort by start, merge overlapping
**Pattern:** Sort + merge

#### ✅ Solution 1: Sort and Merge (New List)
```java
import java.util.*;

class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
        List<int[]> result = new ArrayList<>();
        result.add(intervals[0]);
        
        for (int i = 1; i < intervals.length; i++) {
            int[] last = result.get(result.size() - 1);
            if (intervals[i][0] <= last[1]) {
                last[1] = Math.max(last[1], intervals[i][1]);
            } else {
                result.add(intervals[i]);
            }
        }
        
        return result.toArray(new int[result.size()][]);
    }
}
```

#### ✅ Solution 2: In-Place with Counter
```java
import java.util.Arrays;

class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
        int idx = 0;
        
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] <= intervals[idx][1]) {
                intervals[idx][1] = Math.max(intervals[idx][1], intervals[i][1]);
            } else {
                idx++;
                intervals[idx] = intervals[i];
            }
        }
        
        return Arrays.copyOf(intervals, idx + 1);
    }
}
```

**Complexity:** ⏱ O(n log n), 💾 O(1) (in-place version)

---

### 4. Insert Interval
**Hint:** Add all before, merge with overlapping, add all after
**Pattern:** Three-phase processing

#### ✅ Solution 1: Linear Scan
```java
import java.util.*;

class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> result = new ArrayList<>();
        int i = 0;
        
        // Add all before
        while (i < intervals.length && intervals[i][1] < newInterval[0]) {
            result.add(intervals[i++]);
        }
        
        // Merge overlapping
        while (i < intervals.length && intervals[i][0] <= newInterval[1]) {
            newInterval[0] = Math.min(newInterval[0], intervals[i][0]);
            newInterval[1] = Math.max(newInterval[1], intervals[i][1]);
            i++;
        }
        result.add(newInterval);
        
        // Add all after
        while (i < intervals.length) result.add(intervals[i++]);
        
        return result.toArray(new int[result.size()][]);
    }
}
```

#### ✅ Solution 2: Binary Search for Position
```java
import java.util.*;

class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> list = new ArrayList<>(Arrays.asList(intervals));
        
        // Binary search for insertion position
        int pos = 0;
        int lo = 0, hi = list.size() - 1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid)[0] < newInterval[0]) { pos = mid + 1; lo = mid + 1; }
            else hi = mid - 1;
        }
        list.add(pos, newInterval);
        
        // Merge
        List<int[]> result = new ArrayList<>();
        for (int[] interval : list) {
            if (!result.isEmpty() && interval[0] <= result.get(result.size()-1)[1]) {
                result.get(result.size()-1)[1] = Math.max(result.get(result.size()-1)[1], interval[1]);
            } else {
                result.add(interval);
            }
        }
        
        return result.toArray(new int[result.size()][]);
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(n)

---

### 5. Non-overlapping Intervals (Min Removals)
**Hint:** Sort by end time, greedily keep earliest-ending non-overlapping
**Pattern:** Activity selection

#### ✅ Solution 1: Sort by Start, Count Overlaps
```java
import java.util.Arrays;

class Solution {
    public int eraseOverlapIntervals(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);
        int removals = 0;
        int prevEnd = intervals[0][1];
        
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] < prevEnd) {
                removals++;
                prevEnd = Math.min(prevEnd, intervals[i][1]);   // keep smaller end
            } else {
                prevEnd = intervals[i][1];
            }
        }
        
        return removals;
    }
}
```

#### ✅ Solution 2: Sort by End (Classic Activity Selection)
```java
import java.util.Arrays;

class Solution {
    public int eraseOverlapIntervals(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[1] - b[1]);
        int kept = 1, prevEnd = intervals[0][1];
        
        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] >= prevEnd) {
                kept++;
                prevEnd = intervals[i][1];
            }
        }
        
        return intervals.length - kept;
    }
}
```

**Complexity:** ⏱ O(n log n), 💾 O(1)

**Key Methods Used:**
- Sorting by end time is the classic greedy choice for activity selection: always pick the event that finishes earliest

---

### 6. Jump Game
**Hint:** Track the farthest index reachable
**Pattern:** Greedy reachability

#### ✅ Solution 1: DP (Bottom-Up)
```java
class Solution {
    public boolean canJump(int[] nums) {
        boolean[] canReach = new boolean[nums.length];
        canReach[0] = true;
        
        for (int i = 1; i < nums.length; i++) {
            for (int j = 0; j < i; j++) {
                if (canReach[j] && j + nums[j] >= i) {
                    canReach[i] = true;
                    break;
                }
            }
        }
        
        return canReach[nums.length - 1];
    }
}
```

#### ✅ Solution 2: Greedy
```java
class Solution {
    public boolean canJump(int[] nums) {
        int farthest = 0;
        
        for (int i = 0; i < nums.length; i++) {
            if (i > farthest) return false;
            farthest = Math.max(farthest, i + nums[i]);
        }
        
        return true;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 7. Jump Game II
**Hint:** BFS levels = jumps. Track current and next farthest reach.
**Pattern:** BFS / greedy levels

#### ✅ Solution 1: DP
```java
import java.util.Arrays;

class Solution {
    public int jump(int[] nums) {
        int[] dp = new int[nums.length];
        Arrays.fill(dp, Integer.MAX_VALUE);
        dp[0] = 0;
        
        for (int i = 0; i < nums.length; i++) {
            for (int j = 1; j <= nums[i] && i + j < nums.length; j++) {
                dp[i + j] = Math.min(dp[i + j], dp[i] + 1);
            }
        }
        
        return dp[nums.length - 1];
    }
}
```

#### ✅ Solution 2: Greedy (BFS-Style)
```java
class Solution {
    public int jump(int[] nums) {
        int jumps = 0, curEnd = 0, farthest = 0;
        
        for (int i = 0; i < nums.length - 1; i++) {
            farthest = Math.max(farthest, i + nums[i]);
            
            if (i == curEnd) {
                jumps++;
                curEnd = farthest;
            }
        }
        
        return jumps;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 8. Gas Station
**Hint:** If total gas ≥ total cost, solution exists. Track running surplus.
**Pattern:** Greedy with running sum

#### ✅ Solution 1: Brute Force
```java
class Solution {
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int n = gas.length;
        for (int start = 0; start < n; start++) {
            int tank = 0;
            boolean valid = true;
            for (int j = 0; j < n; j++) {
                int idx = (start + j) % n;
                tank += gas[idx] - cost[idx];
                if (tank < 0) { valid = false; break; }
            }
            if (valid) return start;
        }
        return -1;
    }
}
```

#### ✅ Solution 2: Greedy (Single Pass)
```java
class Solution {
    public int canCompleteCircuit(int[] gas, int[] cost) {
        int totalSurplus = 0, currentSurplus = 0, start = 0;
        
        for (int i = 0; i < gas.length; i++) {
            totalSurplus += gas[i] - cost[i];
            currentSurplus += gas[i] - cost[i];
            
            if (currentSurplus < 0) {
                start = i + 1;
                currentSurplus = 0;
            }
        }
        
        return totalSurplus >= 0 ? start : -1;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 9. Task Scheduler
**Hint:** Most frequent task determines minimum length. Fill gaps with other tasks.
**Pattern:** Greedy frequency scheduling

#### ✅ Solution 1: Sorting (Simulate Rounds)
```java
import java.util.Arrays;

class Solution {
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for (char t : tasks) freq[t - 'A']++;
        Arrays.sort(freq);
        
        int intervals = 0;
        while (freq[25] > 0) {
            int i = 0;
            while (i <= n) {
                if (freq[25] == 0) break;
                if (i < 26 && freq[25 - i] > 0) freq[25 - i]--;
                intervals++;
                i++;
            }
            Arrays.sort(freq);
        }
        
        return intervals;
    }
}
```

#### ✅ Solution 2: Math Formula
**Approach:** `(maxFreq - 1) * (n + 1) + countOfMax`. Take max with total tasks.

```java
class Solution {
    public int leastInterval(char[] tasks, int n) {
        int[] freq = new int[26];
        for (char t : tasks) freq[t - 'A']++;
        
        int maxFreq = 0, countMax = 0;
        for (int f : freq) maxFreq = Math.max(maxFreq, f);
        for (int f : freq) if (f == maxFreq) countMax++;
        
        int result = (maxFreq - 1) * (n + 1) + countMax;
        return Math.max(result, tasks.length);
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 10. Minimum Number of Arrows to Burst Balloons
**Hint:** Sort by end, shoot at end of first unpopped balloon
**Pattern:** Activity selection (greedy)

#### ✅ Solution 1: Sort by Start
```java
import java.util.Arrays;

class Solution {
    public int findMinArrowShots(int[][] points) {
        Arrays.sort(points, (a, b) -> Integer.compare(a[0], b[0]));
        int arrows = 1;
        int prevEnd = points[0][1];
        
        for (int i = 1; i < points.length; i++) {
            if (points[i][0] > prevEnd) {
                arrows++;
                prevEnd = points[i][1];
            } else {
                prevEnd = Math.min(prevEnd, points[i][1]);
            }
        }
        
        return arrows;
    }
}
```

#### ✅ Solution 2: Sort by End
```java
import java.util.Arrays;

class Solution {
    public int findMinArrowShots(int[][] points) {
        Arrays.sort(points, (a, b) -> Integer.compare(a[1], b[1]));
        int arrows = 1;
        int arrowPos = points[0][1];
        
        for (int i = 1; i < points.length; i++) {
            if (points[i][0] > arrowPos) {
                arrows++;
                arrowPos = points[i][1];
            }
        }
        
        return arrows;
    }
}
```

**Complexity:** ⏱ O(n log n), 💾 O(1)

**Key Methods Used:**
- `Integer.compare(a, b)` — safe comparison that avoids integer overflow (unlike `a - b`)

---

### 11. Partition Labels
**Hint:** Track last occurrence of each character, extend partition to cover all chars
**Pattern:** Greedy partitioning

#### ✅ Solution 1: Map Last Occurrence + Extend
```java
import java.util.*;

class Solution {
    public List<Integer> partitionLabels(String s) {
        int[] last = new int[26];
        for (int i = 0; i < s.length(); i++) {
            last[s.charAt(i) - 'a'] = i;
        }
        
        List<Integer> result = new ArrayList<>();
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

#### ✅ Solution 2: Convert to Intervals, Then Merge
**Approach:** Convert each character to an interval [first, last], merge intervals, compute lengths.

```java
import java.util.*;

class Solution {
    public List<Integer> partitionLabels(String s) {
        int[] first = new int[26], lastOcc = new int[26];
        Arrays.fill(first, -1);
        
        for (int i = 0; i < s.length(); i++) {
            int c = s.charAt(i) - 'a';
            if (first[c] == -1) first[c] = i;
            lastOcc[c] = i;
        }
        
        List<int[]> intervals = new ArrayList<>();
        for (int c = 0; c < 26; c++) {
            if (first[c] != -1) intervals.add(new int[]{first[c], lastOcc[c]});
        }
        intervals.sort((a, b) -> a[0] - b[0]);
        
        // Merge intervals
        List<Integer> result = new ArrayList<>();
        int start = intervals.get(0)[0], end = intervals.get(0)[1];
        for (int i = 1; i < intervals.size(); i++) {
            if (intervals.get(i)[0] <= end) {
                end = Math.max(end, intervals.get(i)[1]);
            } else {
                result.add(end - start + 1);
                start = intervals.get(i)[0];
                end = intervals.get(i)[1];
            }
        }
        result.add(end - start + 1);
        
        return result;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 12. Valid Parenthesis String
**Hint:** Track min and max possible open count
**Pattern:** Greedy range tracking

#### ✅ Solution 1: Two-Pass
**Approach:** Left-to-right: treat '*' as '('. Right-to-left: treat '*' as ')'. Both must be valid.

```java
class Solution {
    public boolean checkValidString(String s) {
        int balance = 0;
        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) == '(' || s.charAt(i) == '*') balance++;
            else balance--;
            if (balance < 0) return false;
        }
        
        balance = 0;
        for (int i = s.length() - 1; i >= 0; i--) {
            if (s.charAt(i) == ')' || s.charAt(i) == '*') balance++;
            else balance--;
            if (balance < 0) return false;
        }
        
        return true;
    }
}
```

#### ✅ Solution 2: Min/Max Open Count
**Approach:** Track the range [minOpen, maxOpen]. '*' expands the range.

```java
class Solution {
    public boolean checkValidString(String s) {
        int minOpen = 0, maxOpen = 0;
        
        for (char c : s.toCharArray()) {
            if (c == '(') { minOpen++; maxOpen++; }
            else if (c == ')') { minOpen--; maxOpen--; }
            else { minOpen--; maxOpen++; }   // '*' can be (, ), or empty
            
            if (maxOpen < 0) return false;
            minOpen = Math.max(minOpen, 0);
        }
        
        return minOpen == 0;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 13. Hand of Straights
**Hint:** Sort or use TreeMap, greedily form groups from smallest
**Pattern:** Greedy grouping

#### ✅ Solution 1: Sort + Greedy
```java
import java.util.*;

class Solution {
    public boolean isNStraightHand(int[] hand, int groupSize) {
        if (hand.length % groupSize != 0) return false;
        
        TreeMap<Integer, Integer> count = new TreeMap<>();
        for (int card : hand) count.merge(card, 1, Integer::sum);
        
        while (!count.isEmpty()) {
            int first = count.firstKey();
            for (int i = first; i < first + groupSize; i++) {
                if (!count.containsKey(i)) return false;
                count.merge(i, -1, Integer::sum);
                if (count.get(i) == 0) count.remove(i);
            }
        }
        
        return true;
    }
}
```

#### ✅ Solution 2: HashMap + Sorted Keys
```java
import java.util.*;

class Solution {
    public boolean isNStraightHand(int[] hand, int groupSize) {
        if (hand.length % groupSize != 0) return false;
        
        Map<Integer, Integer> count = new HashMap<>();
        for (int card : hand) count.merge(card, 1, Integer::sum);
        
        Arrays.sort(hand);
        
        for (int card : hand) {
            if (count.get(card) == 0) continue;
            
            for (int i = card; i < card + groupSize; i++) {
                if (count.getOrDefault(i, 0) == 0) return false;
                count.merge(i, -1, Integer::sum);
            }
        }
        
        return true;
    }
}
```

**Complexity:** ⏱ O(n log n), 💾 O(n)

---

### 14. Maximum Subarray (Kadane's)
**Hint:** dp[i] = max(nums[i], dp[i-1] + nums[i])
**Pattern:** Kadane's algorithm (greedy DP)

#### ✅ Solution 1: Brute Force
```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            int sum = 0;
            for (int j = i; j < nums.length; j++) {
                sum += nums[j];
                maxSum = Math.max(maxSum, sum);
            }
        }
        return maxSum;
    }
}
```

#### ✅ Solution 2: Kadane's Algorithm
```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = nums[0], currentSum = nums[0];
        
        for (int i = 1; i < nums.length; i++) {
            currentSum = Math.max(nums[i], currentSum + nums[i]);
            maxSum = Math.max(maxSum, currentSum);
        }
        
        return maxSum;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(1)

---

### 15. Candy
**Hint:** Two passes: left-to-right for ascending, right-to-left for descending
**Pattern:** Two-pass greedy

#### ✅ Solution 1: Two Arrays
```java
class Solution {
    public int candy(int[] ratings) {
        int n = ratings.length;
        int[] left = new int[n], right = new int[n];
        Arrays.fill(left, 1);
        Arrays.fill(right, 1);
        
        for (int i = 1; i < n; i++)
            if (ratings[i] > ratings[i-1]) left[i] = left[i-1] + 1;
        for (int i = n-2; i >= 0; i--)
            if (ratings[i] > ratings[i+1]) right[i] = right[i+1] + 1;
        
        int total = 0;
        for (int i = 0; i < n; i++) total += Math.max(left[i], right[i]);
        return total;
    }
}
```

#### ✅ Solution 2: Single Array (Two-Pass)
```java
class Solution {
    public int candy(int[] ratings) {
        int n = ratings.length;
        int[] candies = new int[n];
        Arrays.fill(candies, 1);
        
        // Left to right
        for (int i = 1; i < n; i++)
            if (ratings[i] > ratings[i-1]) candies[i] = candies[i-1] + 1;
        
        // Right to left
        for (int i = n-2; i >= 0; i--)
            if (ratings[i] > ratings[i+1]) candies[i] = Math.max(candies[i], candies[i+1] + 1);
        
        int total = 0;
        for (int c : candies) total += c;
        return total;
    }
}
```

**Complexity:** ⏱ O(n), 💾 O(n)

---

## Greedy vs DP Decision

| Use Greedy When | Use DP When |
|----------------|-------------|
| Locally optimal = globally optimal | Choices affect future subproblems |
| No need to enumerate all solutions | Need to try multiple choices |
| Sorting gives natural order | Overlapping subproblems |

## Common Mistakes
❌ Using `a - b` for comparator with large integers (overflow → use `Integer.compare`)
❌ Not considering edge cases (empty input, single element)
❌ Greedy when DP is needed (or vice versa)
❌ Wrong sort key (start vs end matters!)

## Decision Tree
1. **Interval overlaps?** → Sort by start or end
2. **Min rooms/arrows?** → Sweep line or heap
3. **Select max non-overlapping?** → Sort by end, greedily pick
4. **Partition/grouping?** → Track boundaries greedily

## Practice Strategy
1. Problems 1-5: Interval problems
2. Problems 6-10: Classic greedy
3. Problems 11-15: Advanced greedy with constraints
