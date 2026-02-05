# 🏃 15-Minute Practice Problems (Java)

> Solve each in under 15 minutes to be interview-ready!

---

## Problem 1: Anagram Check

**Task**: Check if two strings are anagrams.

```java
public class Solution {
    
    public static boolean areAnagrams(String str1, String str2) {
        // TODO: Implement
        return false;
    }
    
    public static void main(String[] args) {
        System.out.println(areAnagrams("listen", "silent"));  // true
        System.out.println(areAnagrams("hello", "world"));    // false
        System.out.println(areAnagrams("Triangle", "Integral")); // true
    }
}
```

<details>
<summary>💡 Hint</summary>

1. Check length first
2. Use `int[] freq = new int[26]` to count
3. Increment for str1, decrement for str2

</details>

<details>
<summary>✅ Solution</summary>

```java
public static boolean areAnagrams(String str1, String str2) {
    if (str1.length() != str2.length()) return false;
    
    int[] freq = new int[26];
    str1 = str1.toLowerCase();
    str2 = str2.toLowerCase();
    
    for (int i = 0; i < str1.length(); i++) {
        freq[str1.charAt(i) - 'a']++;
        freq[str2.charAt(i) - 'a']--;
    }
    
    for (int count : freq) {
        if (count != 0) return false;
    }
    return true;
}
```

</details>

---

## Problem 2: Reverse Number

**Task**: Reverse a number without converting to string. Handle negatives!

```java
public class Solution {
    
    public static int reverseNumber(int num) {
        // TODO: Implement
        return 0;
    }
    
    public static void main(String[] args) {
        System.out.println(reverseNumber(12345));  // 54321
        System.out.println(reverseNumber(-789));   // -987
        System.out.println(reverseNumber(1000));   // 1
    }
}
```

<details>
<summary>💡 Hint</summary>

- Use `num % 10` to get last digit
- Use `num / 10` to remove last digit
- Build result: `reversed = reversed * 10 + digit`
- Handle negative with `Math.abs()` first

</details>

<details>
<summary>✅ Solution</summary>

```java
public static int reverseNumber(int num) {
    boolean isNeg = num < 0;
    num = Math.abs(num);
    int rev = 0;
    
    while (num > 0) {
        rev = rev * 10 + (num % 10);
        num = num / 10;
    }
    
    return isNeg ? -rev : rev;
}
```

</details>

---

## Problem 3: Character Shift

**Task**: Shift each letter by N positions (wrap around z→a, Z→A).

```java
public class Solution {
    
    public static String shiftString(String str, int n) {
        // TODO: Implement
        return "";
    }
    
    public static void main(String[] args) {
        System.out.println(shiftString("abcD", 2));   // "cdeF"
        System.out.println(shiftString("xyz", 2));    // "zab"
        System.out.println(shiftString("plxY", 2));   // "rnzA"
    }
}
```

<details>
<summary>💡 Hint</summary>

- `'a'` = 97, `'z'` = 122 (lowercase)
- `'A'` = 65, `'Z'` = 90 (uppercase)
- Formula: `((ch - 'a' + shift) % 26) + 'a'`
- Use `StringBuilder` to build result

</details>

<details>
<summary>✅ Solution</summary>

```java
public static String shiftString(String str, int n) {
    StringBuilder result = new StringBuilder();
    
    for (char c : str.toCharArray()) {
        if (c >= 'a' && c <= 'z') {
            int newCode = ((c - 'a' + n) % 26 + 26) % 26 + 'a';
            result.append((char) newCode);
        } else if (c >= 'A' && c <= 'Z') {
            int newCode = ((c - 'A' + n) % 26 + 26) % 26 + 'A';
            result.append((char) newCode);
        } else {
            result.append(c);
        }
    }
    return result.toString();
}
```

</details>

---

## Problem 4: Palindrome String

**Task**: Check if a string is a palindrome.

```java
public class Solution {
    
    public static boolean isPalindrome(String str) {
        // TODO: Implement
        return false;
    }
    
    public static void main(String[] args) {
        System.out.println(isPalindrome("radar"));  // true
        System.out.println(isPalindrome("hello"));  // false
        System.out.println(isPalindrome("Madam"));  // true (case insensitive)
    }
}
```

<details>
<summary>💡 Hint</summary>

- Use two pointers: `left` and `right`
- Compare characters moving towards center
- Convert to lowercase first

</details>

<details>
<summary>✅ Solution</summary>

```java
public static boolean isPalindrome(String str) {
    str = str.toLowerCase();
    int left = 0, right = str.length() - 1;
    
    while (left < right) {
        if (str.charAt(left) != str.charAt(right)) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

</details>

---

## Problem 5: Find Second Largest in Array

**Task**: Find the second largest element in an array.

```java
public class Solution {
    
    public static int secondLargest(int[] arr) {
        // TODO: Implement
        return -1;
    }
    
    public static void main(String[] args) {
        System.out.println(secondLargest(new int[]{5, 2, 8, 1, 9})); // 8
        System.out.println(secondLargest(new int[]{1, 1, 1}));       // -1 (no second largest)
    }
}
```

<details>
<summary>💡 Hint</summary>

- Track `first` and `second` largest
- Update both when finding larger element
- Be careful with duplicates!

</details>

<details>
<summary>✅ Solution</summary>

```java
public static int secondLargest(int[] arr) {
    if (arr.length < 2) return -1;
    
    int first = Integer.MIN_VALUE;
    int second = Integer.MIN_VALUE;
    
    for (int num : arr) {
        if (num > first) {
            second = first;
            first = num;
        } else if (num > second && num != first) {
            second = num;
        }
    }
    
    return second == Integer.MIN_VALUE ? -1 : second;
}
```

</details>

---

## ⏱️ Track Your Time

| Problem | Target | Your Time | Pass? |
|---------|--------|-----------|-------|
| Anagram | 15 min | ___ min | ⬜ |
| Reverse Number | 15 min | ___ min | ⬜ |
| Character Shift | 15 min | ___ min | ⬜ |
| Palindrome | 10 min | ___ min | ⬜ |
| Second Largest | 10 min | ___ min | ⬜ |

**All problems solved within time?** ✅ You're interview-ready!
