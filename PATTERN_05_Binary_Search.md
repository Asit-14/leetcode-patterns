# PATTERN 5: Binary Search

## Core Idea
- Halve the search space with each step
- Works when there's a monotonic condition (sorted, or a boolean function that flips from true to false)

## Mental Model
> "Can I eliminate half the options with one comparison?"

## What Interviewers Test
- Correct boundary handling (left, right, mid)
- Identifying the search space
- Search on values (not just arrays)
- **Off-by-one errors are the #1 killer. Be deliberate.**

---

## Problems (15)

### 1. Binary Search (Classic)
**Hint:** Standard binary search on sorted array
**Pattern:** Textbook binary search

#### ✅ Solution 1: Linear Search
**Approach:** Scan the array from left to right until the target is found.

```java
class Solution {
    public int search(int[] nums, int target) {
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] == target) return i;
        }
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search
**Approach:** Maintain `left` and `right` boundaries. Find `mid`. If target < mid, search left half; if target > mid, search right half; if equal, found it.

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;   // avoid overflow
            
            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1)

**Key Methods Used:**
- `left + (right - left) / 2` — safe way to compute mid. Prevents integer overflow that `(left + right) / 2` can cause when left and right are large
- `left <= right` — inclusive bounds. Loop ends when left > right (search space exhausted)

---

### 2. Search Insert Position
**Hint:** Find leftmost position where nums[mid] >= target
**Pattern:** Lower bound binary search

#### ✅ Solution 1: Linear Search
**Approach:** Scan until we find the target or a number greater than target.

```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] >= target) return i;
        }
        return nums.length;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search (Lower Bound)
**Approach:** Find the leftmost position where `nums[pos] >= target`. This is the insertion point.

```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        int left = 0, right = nums.length;   // note: right = length (exclusive)
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid;   // mid could be the answer
            }
        }
        
        return left;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1)

**Key Methods Used:**
- `left < right` (not `<=`) — loop invariant: answer is always in `[left, right)`
- `right = mid` (not `mid - 1`) — mid might be the answer, don't skip it
- This is the classic "lower bound" template used for finding first position where condition is true

---

### 3. Find First and Last Position of Element in Sorted Array
**Hint:** Two binary searches: lower bound and upper bound
**Pattern:** Double binary search

#### ✅ Solution 1: Linear Scan
**Approach:** Find first by scanning left-to-right and last by scanning right-to-left.

```java
class Solution {
    public int[] searchRange(int[] nums, int target) {
        int first = -1, last = -1;
        
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] == target) {
                if (first == -1) first = i;
                last = i;
            }
        }
        
        return new int[]{first, last};
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Two Binary Searches
**Approach:** Use lower bound to find the first occurrence, and upper bound to find the last. Lower bound: first index where `nums[mid] >= target`. Upper bound: last index where `nums[mid] <= target`.

```java
class Solution {
    public int[] searchRange(int[] nums, int target) {
        int first = lowerBound(nums, target);
        int last = upperBound(nums, target);
        
        if (first > last) return new int[]{-1, -1};
        return new int[]{first, last};
    }
    
    private int lowerBound(int[] nums, int target) {
        int left = 0, right = nums.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] < target) left = mid + 1;
            else right = mid;
        }
        return left;
    }
    
    private int upperBound(int[] nums, int target) {
        int left = 0, right = nums.length;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] <= target) left = mid + 1;
            else right = mid;
        }
        return left - 1;   // last position where nums[pos] == target
    }
}
```

**Complexity:**
- ⏱ Time: O(log n) — two binary searches
- 💾 Space: O(1)

**Key Methods Used:**
- Lower bound: finds first `i` where `nums[i] >= target`
- Upper bound: finds first `i` where `nums[i] > target`, then subtract 1 to get last `i` where `nums[i] <= target`

---

### 4. Search in Rotated Sorted Array
**Hint:** One half is always sorted, determine which and narrow
**Pattern:** Binary search with sorted-half identification

#### ✅ Solution 1: Find Pivot + Two Binary Searches
**Approach:** Find the rotation pivot, then binary search in the correct half.

```java
class Solution {
    public int search(int[] nums, int target) {
        int n = nums.length;
        int pivot = findPivot(nums);
        
        int result = binarySearch(nums, 0, pivot - 1, target);
        if (result != -1) return result;
        return binarySearch(nums, pivot, n - 1, target);
    }
    
    private int findPivot(int[] nums) {
        int left = 0, right = nums.length - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] > nums[right]) left = mid + 1;
            else right = mid;
        }
        return left;
    }
    
    private int binarySearch(int[] nums, int left, int right, int target) {
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) return mid;
            else if (nums[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1)

#### ✅ Solution 2: Single Binary Search
**Approach:** At each step, one half (left or right) is guaranteed to be sorted. Check if the target falls within the sorted half. If yes, search there; otherwise search the other half.

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) return mid;
            
            // Left half is sorted
            if (nums[left] <= nums[mid]) {
                if (target >= nums[left] && target < nums[mid]) {
                    right = mid - 1;   // target in sorted left half
                } else {
                    left = mid + 1;    // target in right half
                }
            }
            // Right half is sorted
            else {
                if (target > nums[mid] && target <= nums[right]) {
                    left = mid + 1;    // target in sorted right half
                } else {
                    right = mid - 1;   // target in left half
                }
            }
        }
        
        return -1;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1)

**Key Methods Used:**
- `nums[left] <= nums[mid]` — checks if left half is sorted. In a rotated array, at least one half is always sorted
- The key insight: we can only confidently narrow the search to a half if we know it's sorted AND the target is within its range

---

### 5. Find Minimum in Rotated Sorted Array
**Hint:** Compare mid with right boundary
**Pattern:** Modified binary search

#### ✅ Solution 1: Linear Scan
**Approach:** Simply find the minimum by scanning all elements.

```java
class Solution {
    public int findMin(int[] nums) {
        int min = nums[0];
        for (int num : nums) {
            min = Math.min(min, num);
        }
        return min;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search
**Approach:** The minimum element is at the rotation point. Compare `nums[mid]` with `nums[right]`: if `mid > right`, the minimum is in the right half; otherwise, it's in the left half (including mid).

```java
class Solution {
    public int findMin(int[] nums) {
        int left = 0, right = nums.length - 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] > nums[right]) {
                left = mid + 1;   // min is in the right half
            } else {
                right = mid;      // mid could be the min
            }
        }
        
        return nums[left];
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1)

**Key Methods Used:**
- Compare with `nums[right]` (not `nums[left]`) — this is the standard technique for rotated array minimum
- `right = mid` (not `mid - 1`) — mid might be the answer

---

### 6. Find Peak Element
**Hint:** If nums[mid] < nums[mid+1], peak is in right half
**Pattern:** Binary search on gradient

#### ✅ Solution 1: Linear Scan
**Approach:** Scan for a local peak (element greater than both neighbors).

```java
class Solution {
    public int findPeakElement(int[] nums) {
        for (int i = 0; i < nums.length - 1; i++) {
            if (nums[i] > nums[i + 1]) return i;
        }
        return nums.length - 1;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search
**Approach:** If `nums[mid] < nums[mid + 1]`, there's a peak on the right (values are increasing). Otherwise, there's a peak on the left (including mid).

```java
class Solution {
    public int findPeakElement(int[] nums) {
        int left = 0, right = nums.length - 1;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] < nums[mid + 1]) {
                left = mid + 1;   // ascending → peak is to the right
            } else {
                right = mid;      // descending or peak → answer includes mid
            }
        }
        
        return left;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1)

**Key Methods Used:**
- Works because `nums[-1] = nums[n] = -∞` (problem constraint). If the array is ascending, the last element is a peak. If descending, first is a peak. We always move toward the higher neighbor.

---

### 7. Koko Eating Bananas
**Hint:** Binary search on speed k, check if she can finish in h hours
**Pattern:** Binary search on answer

#### ✅ Solution 1: Linear Search on Speed
**Approach:** Try speed k = 1, 2, 3, ... and find the first one where Koko finishes in time.

```java
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        int maxPile = 0;
        for (int pile : piles) maxPile = Math.max(maxPile, pile);
        
        for (int speed = 1; speed <= maxPile; speed++) {
            if (canFinish(piles, speed, h)) return speed;
        }
        
        return maxPile;
    }
    
    private boolean canFinish(int[] piles, int speed, int h) {
        int hours = 0;
        for (int pile : piles) {
            hours += (pile + speed - 1) / speed;   // ceil division
        }
        return hours <= h;
    }
}
```

**Complexity:**
- ⏱ Time: O(maxPile × n)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search on Answer
**Approach:** The answer (eating speed) is in range [1, maxPile]. Binary search on this range. For each candidate speed, check if Koko can finish within h hours.

```java
class Solution {
    public int minEatingSpeed(int[] piles, int h) {
        int left = 1;
        int right = 0;
        for (int pile : piles) right = Math.max(right, pile);
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (canFinish(piles, mid, h)) {
                right = mid;       // try slower speed
            } else {
                left = mid + 1;    // need faster speed
            }
        }
        
        return left;
    }
    
    private boolean canFinish(int[] piles, int speed, int h) {
        long hours = 0;
        for (int pile : piles) {
            hours += (pile + speed - 1) / speed;   // ceil(pile / speed)
        }
        return hours <= h;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × log(maxPile))
- 💾 Space: O(1)

**Key Methods Used:**
- `(pile + speed - 1) / speed` — ceiling division using integer math. Equivalent to `Math.ceil((double)pile / speed)` but avoids floating point
- Binary search on answer: the "search space" is an abstract range of possible answers, not a concrete array
- `long hours` — prevents overflow when summing hours for many piles

---

### 8. Search a 2D Matrix
**Hint:** Treat 2D matrix as 1D sorted array
**Pattern:** Flattened binary search

#### ✅ Solution 1: Linear Search
**Approach:** Check every cell in the matrix.

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        for (int[] row : matrix) {
            for (int val : row) {
                if (val == target) return true;
            }
        }
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(m × n)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search on Flattened Matrix
**Approach:** The matrix rows are sorted and each row starts greater than the previous row ends. Treat it as a single sorted array of length `m × n`. Map 1D index to 2D: `row = idx / cols`, `col = idx % cols`.

```java
class Solution {
    public boolean searchMatrix(int[][] matrix, int target) {
        int rows = matrix.length, cols = matrix[0].length;
        int left = 0, right = rows * cols - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            int value = matrix[mid / cols][mid % cols];   // 1D → 2D mapping
            
            if (value == target) return true;
            else if (value < target) left = mid + 1;
            else right = mid - 1;
        }
        
        return false;
    }
}
```

**Complexity:**
- ⏱ Time: O(log(m × n))
- 💾 Space: O(1)

**Key Methods Used:**
- `mid / cols` → row index, `mid % cols` → column index. This maps a flat index back to 2D coordinates
- No need to actually flatten the matrix — just use the mapping

---

### 9. Capacity to Ship Packages Within D Days
**Hint:** Binary search on ship capacity
**Pattern:** Binary search on answer

#### ✅ Solution 1: Linear Search on Capacity
**Approach:** Try capacities from max weight to total weight. Return the first capacity that works.

```java
class Solution {
    public int shipWithinDays(int[] weights, int days) {
        int maxWeight = 0, totalWeight = 0;
        for (int w : weights) {
            maxWeight = Math.max(maxWeight, w);
            totalWeight += w;
        }
        
        for (int cap = maxWeight; cap <= totalWeight; cap++) {
            if (canShip(weights, cap, days)) return cap;
        }
        
        return totalWeight;
    }
    
    private boolean canShip(int[] weights, int capacity, int days) {
        int daysNeeded = 1, currentLoad = 0;
        for (int w : weights) {
            if (currentLoad + w > capacity) {
                daysNeeded++;
                currentLoad = 0;
            }
            currentLoad += w;
        }
        return daysNeeded <= days;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × totalWeight)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search on Capacity
**Approach:** Minimum capacity = max single weight. Maximum = total weight. Binary search for the minimum capacity that ships within d days.

```java
class Solution {
    public int shipWithinDays(int[] weights, int days) {
        int left = 0, right = 0;
        for (int w : weights) {
            left = Math.max(left, w);   // min capacity: must fit largest package
            right += w;                 // max capacity: all in one day
        }
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (canShip(weights, mid, days)) {
                right = mid;       // try smaller capacity
            } else {
                left = mid + 1;    // need bigger capacity
            }
        }
        
        return left;
    }
    
    private boolean canShip(int[] weights, int capacity, int days) {
        int daysNeeded = 1, currentLoad = 0;
        for (int w : weights) {
            if (currentLoad + w > capacity) {
                daysNeeded++;
                currentLoad = 0;
            }
            currentLoad += w;
        }
        return daysNeeded <= days;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × log(totalWeight))
- 💾 Space: O(1)

---

### 10. Split Array Largest Sum
**Hint:** Binary search on the largest sum, verify with greedy
**Pattern:** Binary search on answer (minimizing the maximum)

#### ✅ Solution 1: Brute Force (Try All Splits)
**Approach:** Recursively try all ways to split the array into k subarrays and track the minimum of the maximum subarray sum. (Exponential — impractical but conceptually sound.)

```java
class Solution {
    public int splitArray(int[] nums, int k) {
        // Binary search approach directly (brute force is exponential)
        // Showing brute force concept with memoization
        int n = nums.length;
        int[] prefix = new int[n + 1];
        for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] + nums[i];
        
        int[][] dp = new int[n + 1][k + 1];
        for (int[] row : dp) Arrays.fill(row, Integer.MAX_VALUE);
        dp[0][0] = 0;
        
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= Math.min(i, k); j++) {
                for (int prev = j - 1; prev < i; prev++) {
                    int subarraySum = prefix[i] - prefix[prev];
                    dp[i][j] = Math.min(dp[i][j], Math.max(dp[prev][j - 1], subarraySum));
                }
            }
        }
        
        return dp[n][k];
    }
}
```

**Complexity:**
- ⏱ Time: O(n² × k)
- 💾 Space: O(n × k)

#### ✅ Solution 2: Binary Search on Answer
**Approach:** Binary search on the maximum subarray sum. For a given `maxSum`, greedily check if we can split into at most k subarrays where each sum ≤ maxSum.

```java
class Solution {
    public int splitArray(int[] nums, int k) {
        int left = 0, right = 0;
        for (int num : nums) {
            left = Math.max(left, num);   // at least max element
            right += num;                 // at most total sum
        }
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (canSplit(nums, mid, k)) {
                right = mid;       // try smaller max sum
            } else {
                left = mid + 1;    // need larger max sum
            }
        }
        
        return left;
    }
    
    private boolean canSplit(int[] nums, int maxSum, int k) {
        int subarrays = 1, currentSum = 0;
        for (int num : nums) {
            if (currentSum + num > maxSum) {
                subarrays++;
                currentSum = 0;
            }
            currentSum += num;
        }
        return subarrays <= k;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × log(sum))
- 💾 Space: O(1)

---

### 11. First Bad Version
**Hint:** Binary search for leftmost true
**Pattern:** Lower bound binary search

#### ✅ Solution 1: Linear Scan
**Approach:** Check versions one by one from the start.

```java
public class Solution extends VersionControl {
    public int firstBadVersion(int n) {
        for (int i = 1; i <= n; i++) {
            if (isBadVersion(i)) return i;
        }
        return n;
    }
}
```

**Complexity:**
- ⏱ Time: O(n)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search
**Approach:** Find the leftmost version where `isBadVersion(mid)` returns true.

```java
public class Solution extends VersionControl {
    public int firstBadVersion(int n) {
        int left = 1, right = n;
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (isBadVersion(mid)) {
                right = mid;       // this could be the first bad version
            } else {
                left = mid + 1;    // bad version is after mid
            }
        }
        
        return left;
    }
}
```

**Complexity:**
- ⏱ Time: O(log n)
- 💾 Space: O(1)

---

### 12. Sqrt(x)
**Hint:** Binary search for largest n where n*n <= x
**Pattern:** Upper bound binary search

#### ✅ Solution 1: Linear Search
**Approach:** Try numbers 0, 1, 2, ... until `i*i > x`.

```java
class Solution {
    public int mySqrt(int x) {
        if (x < 2) return x;
        
        int i = 1;
        while ((long) i * i <= x) {
            i++;
        }
        
        return i - 1;
    }
}
```

**Complexity:**
- ⏱ Time: O(√x)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search
**Approach:** Binary search for the largest integer `mid` where `mid * mid <= x`.

```java
class Solution {
    public int mySqrt(int x) {
        if (x < 2) return x;
        
        int left = 1, right = x / 2;   // sqrt(x) <= x/2 for x >= 4
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            long square = (long) mid * mid;
            
            if (square == x) return mid;
            else if (square < x) left = mid + 1;
            else right = mid - 1;
        }
        
        return right;   // right is the floor of sqrt
    }
}
```

**Complexity:**
- ⏱ Time: O(log x)
- 💾 Space: O(1)

**Key Methods Used:**
- `(long) mid * mid` — cast to long to prevent integer overflow. `mid` can be up to ~46340 for int, but `x` can be up to 2^31-1
- `right = x / 2` — optimization: sqrt(x) ≤ x/2 for x ≥ 4

---

### 13. Median of Two Sorted Arrays
**Hint:** Binary search on partition position in smaller array
**Pattern:** Partition-based binary search

#### ✅ Solution 1: Merge and Find Median
**Approach:** Merge both sorted arrays into one, then return the median.

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int[] merged = new int[nums1.length + nums2.length];
        int i = 0, j = 0, k = 0;
        
        while (i < nums1.length && j < nums2.length) {
            if (nums1[i] <= nums2[j]) merged[k++] = nums1[i++];
            else merged[k++] = nums2[j++];
        }
        while (i < nums1.length) merged[k++] = nums1[i++];
        while (j < nums2.length) merged[k++] = nums2[j++];
        
        int n = merged.length;
        if (n % 2 == 1) return merged[n / 2];
        return (merged[n / 2 - 1] + merged[n / 2]) / 2.0;
    }
}
```

**Complexity:**
- ⏱ Time: O(m + n)
- 💾 Space: O(m + n)

#### ✅ Solution 2: Binary Search on Partition (O(log min(m,n)))
**Approach:** Binary search on a partition of the smaller array. For a valid partition, all elements on the left side ≤ all elements on the right side.

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        // Ensure nums1 is the smaller array
        if (nums1.length > nums2.length) return findMedianSortedArrays(nums2, nums1);
        
        int m = nums1.length, n = nums2.length;
        int left = 0, right = m;
        
        while (left <= right) {
            int partX = left + (right - left) / 2;   // partition of nums1
            int partY = (m + n + 1) / 2 - partX;     // partition of nums2
            
            int maxLeftX = (partX == 0) ? Integer.MIN_VALUE : nums1[partX - 1];
            int minRightX = (partX == m) ? Integer.MAX_VALUE : nums1[partX];
            int maxLeftY = (partY == 0) ? Integer.MIN_VALUE : nums2[partY - 1];
            int minRightY = (partY == n) ? Integer.MAX_VALUE : nums2[partY];
            
            if (maxLeftX <= minRightY && maxLeftY <= minRightX) {
                // Found correct partition
                if ((m + n) % 2 == 1) {
                    return Math.max(maxLeftX, maxLeftY);
                }
                return (Math.max(maxLeftX, maxLeftY) + Math.min(minRightX, minRightY)) / 2.0;
            } else if (maxLeftX > minRightY) {
                right = partX - 1;   // move partition left
            } else {
                left = partX + 1;    // move partition right
            }
        }
        
        return 0.0;
    }
}
```

**Complexity:**
- ⏱ Time: O(log(min(m, n)))
- 💾 Space: O(1)

**Key Methods Used:**
- `partY = (m + n + 1) / 2 - partX` — ensures equal(ish) elements on both sides of the partition
- `Integer.MIN_VALUE` / `Integer.MAX_VALUE` — sentinels for empty partition sides

---

### 14. Find the Smallest Divisor Given a Threshold
**Hint:** Binary search on divisor, compute ceiling divisions
**Pattern:** Binary search on answer

#### ✅ Solution 1: Linear Search
**Approach:** Try divisors from 1 upward until the sum of divisions is within threshold.

```java
class Solution {
    public int smallestDivisor(int[] nums, int threshold) {
        int maxVal = 0;
        for (int num : nums) maxVal = Math.max(maxVal, num);
        
        for (int d = 1; d <= maxVal; d++) {
            if (computeSum(nums, d) <= threshold) return d;
        }
        
        return maxVal;
    }
    
    private int computeSum(int[] nums, int divisor) {
        int sum = 0;
        for (int num : nums) {
            sum += (num + divisor - 1) / divisor;
        }
        return sum;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × maxVal)
- 💾 Space: O(1)

#### ✅ Solution 2: Binary Search on Divisor
**Approach:** Binary search on the divisor value. For each candidate divisor, compute the sum of `ceil(nums[i] / divisor)`. If sum ≤ threshold, we can try a smaller divisor.

```java
class Solution {
    public int smallestDivisor(int[] nums, int threshold) {
        int left = 1, right = 0;
        for (int num : nums) right = Math.max(right, num);
        
        while (left < right) {
            int mid = left + (right - left) / 2;
            
            if (computeSum(nums, mid) <= threshold) {
                right = mid;       // try smaller divisor
            } else {
                left = mid + 1;    // need larger divisor
            }
        }
        
        return left;
    }
    
    private int computeSum(int[] nums, int divisor) {
        int sum = 0;
        for (int num : nums) {
            sum += (num + divisor - 1) / divisor;   // ceil division
        }
        return sum;
    }
}
```

**Complexity:**
- ⏱ Time: O(n × log(maxVal))
- 💾 Space: O(1)

---

### 15. Time Based Key-Value Store
**Hint:** Store list of (timestamp, value), binary search for largest timestamp ≤ given
**Pattern:** Binary search on stored timestamps

#### ✅ Solution 1: Linear Search in Values
**Approach:** Store all (timestamp, value) pairs. On get, scan from the end for the latest timestamp ≤ given.

```java
import java.util.*;

class TimeMap {
    Map<String, List<int[]>> map;   // key → list of [timestamp, valueIdx]
    List<String> values;
    
    public TimeMap() {
        map = new HashMap<>();
        values = new ArrayList<>();
    }
    
    public void set(String key, String value, int timestamp) {
        map.computeIfAbsent(key, k -> new ArrayList<>());
        values.add(value);
        map.get(key).add(new int[]{timestamp, values.size() - 1});
    }
    
    public String get(String key, int timestamp) {
        if (!map.containsKey(key)) return "";
        
        List<int[]> entries = map.get(key);
        String result = "";
        
        for (int[] entry : entries) {
            if (entry[0] <= timestamp) result = values.get(entry[1]);
            else break;
        }
        
        return result;
    }
}
```

**Complexity:**
- ⏱ set: O(1), get: O(n) per key

#### ✅ Solution 2: Binary Search on Timestamps
**Approach:** Since timestamps are strictly increasing per key, use binary search to find the largest timestamp ≤ given timestamp.

```java
import java.util.*;

class TimeMap {
    Map<String, List<String>> valuesMap;
    Map<String, List<Integer>> timestampsMap;
    
    public TimeMap() {
        valuesMap = new HashMap<>();
        timestampsMap = new HashMap<>();
    }
    
    public void set(String key, String value, int timestamp) {
        valuesMap.computeIfAbsent(key, k -> new ArrayList<>()).add(value);
        timestampsMap.computeIfAbsent(key, k -> new ArrayList<>()).add(timestamp);
    }
    
    public String get(String key, int timestamp) {
        if (!timestampsMap.containsKey(key)) return "";
        
        List<Integer> timestamps = timestampsMap.get(key);
        
        // Binary search: largest timestamp <= given
        int left = 0, right = timestamps.size() - 1;
        int result = -1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (timestamps.get(mid) <= timestamp) {
                result = mid;
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return result == -1 ? "" : valuesMap.get(key).get(result);
    }
}
```

**Complexity:**
- ⏱ set: O(1), get: O(log n)
- 💾 Space: O(n) total

**Key Methods Used:**
- `computeIfAbsent(key, k -> new ArrayList<>())` — creates list for key if absent, avoids null checks
- Binary search for "largest value ≤ target": when `timestamps.get(mid) <= timestamp`, store mid as a candidate and search right for a larger one

---

## Binary Search Types

### 1. Standard Binary Search
```java
while (left <= right) {
    int mid = left + (right - left) / 2;
    if (nums[mid] == target) return mid;
    else if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
return -1;
```

### 2. Lower Bound (First True)
```java
while (left < right) {
    int mid = left + (right - left) / 2;
    if (condition(mid)) right = mid;
    else left = mid + 1;
}
return left;  // first position where condition is true
```

### 3. Binary Search on Answer
```java
while (left < right) {
    int mid = left + (right - left) / 2;
    if (feasible(mid)) right = mid;
    else left = mid + 1;
}
return left;  // minimum feasible answer
```

## Common Mistakes
❌ Off-by-one: `left < right` vs `left <= right`
❌ `right = mid` vs `right = mid - 1` (depends on template)
❌ Integer overflow in `(left + right) / 2`
❌ Not handling empty arrays
❌ Wrong comparison direction

## Decision Tree
1. **Sorted array lookup?** → Standard binary search
2. **Find first/last occurrence?** → Lower/upper bound
3. **Minimize/maximize an answer?** → Binary search on answer
4. **Rotated array?** → Identify sorted half

## Practice Strategy
1. Problems 1-5: Master the three templates
2. Problems 6-10: Binary search on answer
3. Problems 11-15: Complex applications