# 🎯 First Round Interview - Complete Revision Guide (Java)

> **Goal**: Pass the elimination round by demonstrating clear thinking, basic logic, and calm execution.

---

## 📋 Quick Navigation

- [What They're Really Testing](#what-theyre-really-testing)
- [Behavioral Questions (5-10 min)](#part-a-behavioral-questions)
- [DSA Questions - Strings](#string-questions)
- [DSA Questions - Numbers](#numbersmath-questions)  
- [DSA Questions - Arrays](#array-questions)
- [Tips & Tricks](#tips--tricks)
- [Common Mistakes to Avoid](#common-mistakes-to-avoid)

---

## 🎯 What They're Really Testing

| Skill | What They Look For |
|-------|-------------------|
| **Communication** | Clear, structured sentences |
| **Basic Logic** | Loops, conditions, simple operations |
| **Composure** | Staying calm under 15-min time pressure |

> [!IMPORTANT]
> This round is **elimination**, not selection. Average prepared students pass. Those who fail usually panicked or didn't practice basics.

---

## 📝 Part A: Behavioral Questions

### 1. "Introduce Yourself"

**Template**:
```
"I'm [Name], a [Year] student at [College], pursuing [Degree].
I enjoy [1-2 technical interests].
I've worked on [1 key project/internship].
I'm here because [genuine reason]."
```

**Example**:
```
"I'm Asit, a final-year B.Tech student in Computer Science.
I enjoy backend development and solving algorithmic problems.
I built a lead management system using Node.js and MongoDB.
I'm excited about this role because it aligns with my interest in building scalable systems."
```

---

### 2. "Explain One Project"

**Structure**: Problem → What You Did → Result

```
"The problem was [X].
I built [solution] using [technologies].
The result was [measurable outcome]."
```

---

### 3. "What Was Challenging? How Did You Solve It?"

```
"The challenge was [specific technical problem].
I researched [approach] and implemented [solution].
I learned [key takeaway]."
```

---

## 💻 String Questions

### ✅ Q1: Check if Two Strings are Anagrams

> **What they test**: Frequency counting, loop usage, edge cases

**Approach**:
1. Check if lengths are equal (if not → false)
2. Count character frequencies
3. Compare frequencies

```java
import java.util.HashMap;

public class Anagram {
    
    public static boolean areAnagrams(String str1, String str2) {
        // Edge case: different lengths
        if (str1.length() != str2.length()) {
            return false;
        }
        
        // Convert to lowercase for case-insensitive comparison
        str1 = str1.toLowerCase();
        str2 = str2.toLowerCase();
        
        // Count frequency using HashMap
        HashMap<Character, Integer> freq = new HashMap<>();
        
        for (char c : str1.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }
        
        for (char c : str2.toCharArray()) {
            if (!freq.containsKey(c) || freq.get(c) == 0) {
                return false;
            }
            freq.put(c, freq.get(c) - 1);
        }
        
        return true;
    }
    
    public static void main(String[] args) {
        System.out.println(areAnagrams("listen", "silent")); // true
        System.out.println(areAnagrams("hello", "world"));   // false
        System.out.println(areAnagrams("Triangle", "Integral")); // true
    }
}
```

**Alternative: Using Array (Faster)**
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

**Edge Cases to Mention**:
- Different lengths → false immediately
- Case sensitivity (ask interviewer!)
- Spaces (ask if they should be ignored)

**Time Complexity**: O(n) | **Space**: O(1) - only 26 letters max

---

### ✅ Q2: Reverse a String

```java
public class ReverseString {
    
    // Approach 1: StringBuilder (Simple)
    public static String reverseString1(String str) {
        return new StringBuilder(str).reverse().toString();
    }
    
    // Approach 2: Loop (PREFERRED in interviews)
    public static String reverseString2(String str) {
        StringBuilder result = new StringBuilder();
        for (int i = str.length() - 1; i >= 0; i--) {
            result.append(str.charAt(i));
        }
        return result.toString();
    }
    
    // Approach 3: Two Pointers (for char array)
    public static char[] reverseInPlace(char[] arr) {
        int left = 0, right = arr.length - 1;
        while (left < right) {
            char temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;
            left++;
            right--;
        }
        return arr;
    }
    
    public static void main(String[] args) {
        System.out.println(reverseString2("hello")); // "olleh"
    }
}
```

---

### ✅ Q3: String Character Shifting (Alphabet Rotation)

> Shift each letter by N positions: `abc` → `cde` (shift by 2)

**Critical Logic**:
- Handle wrap-around: `z` + 2 = `b`
- Preserve case: uppercase stays uppercase
- Non-letters stay unchanged

```java
public class CharacterShift {
    
    public static String shiftString(String str, int n) {
        StringBuilder result = new StringBuilder();
        
        for (char c : str.toCharArray()) {
            if (c >= 'a' && c <= 'z') {
                // Lowercase: a=97, z=122
                int newCode = ((c - 'a' + n) % 26 + 26) % 26 + 'a';
                result.append((char) newCode);
            } else if (c >= 'A' && c <= 'Z') {
                // Uppercase: A=65, Z=90
                int newCode = ((c - 'A' + n) % 26 + 26) % 26 + 'A';
                result.append((char) newCode);
            } else {
                // Non-letter, keep as is
                result.append(c);
            }
        }
        
        return result.toString();
    }
    
    public static void main(String[] args) {
        System.out.println(shiftString("abcD", 2));  // "cdeF"
        System.out.println(shiftString("xyz", 2));   // "zab" (wrap-around)
        System.out.println(shiftString("plxY", 2));  // "rnzA"
    }
}
```

**Key Formula**: `(currentPos + shift) % 26` handles wrap-around

---

### ✅ Q4: Check if String is Palindrome

```java
public class Palindrome {
    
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
    
    public static void main(String[] args) {
        System.out.println(isPalindrome("radar"));  // true
        System.out.println(isPalindrome("hello"));  // false
    }
}
```

---

### ✅ Q5: First Non-Repeating Character

```java
import java.util.HashMap;

public class FirstNonRepeating {
    
    public static Character firstNonRepeating(String str) {
        HashMap<Character, Integer> freq = new HashMap<>();
        
        // Count frequencies
        for (char c : str.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }
        
        // Find first with frequency 1
        for (char c : str.toCharArray()) {
            if (freq.get(c) == 1) {
                return c;
            }
        }
        
        return null;
    }
    
    public static void main(String[] args) {
        System.out.println(firstNonRepeating("aabbccd"));  // 'd'
        System.out.println(firstNonRepeating("aabbcc"));   // null
    }
}
```

---

### ✅ Q6: Count Character Frequency

```java
import java.util.HashMap;

public class CharFrequency {
    
    public static void countFrequency(String str) {
        HashMap<Character, Integer> freq = new HashMap<>();
        
        for (char c : str.toCharArray()) {
            freq.put(c, freq.getOrDefault(c, 0) + 1);
        }
        
        for (char c : freq.keySet()) {
            System.out.println(c + " : " + freq.get(c));
        }
    }
    
    public static void main(String[] args) {
        countFrequency("hello");
        // h : 1, e : 1, l : 2, o : 1
    }
}
```

---

### ✅ Q7: Remove Duplicate Characters

```java
import java.util.LinkedHashSet;

public class RemoveDuplicates {
    
    public static String removeDuplicates(String str) {
        LinkedHashSet<Character> set = new LinkedHashSet<>();
        
        for (char c : str.toCharArray()) {
            set.add(c);
        }
        
        StringBuilder result = new StringBuilder();
        for (char c : set) {
            result.append(c);
        }
        
        return result.toString();
    }
    
    public static void main(String[] args) {
        System.out.println(removeDuplicates("programming")); // "progamin"
    }
}
```

---

## 🔢 Numbers/Math Questions

### ✅ Q1: Reverse a Number (WITHOUT String Conversion)

> **Most common question!** They watch for: `%`, `/`, loop control, negative handling

```java
public class ReverseNumber {
    
    public static int reverseNumber(int num) {
        boolean isNegative = num < 0;
        num = Math.abs(num);
        
        int reversed = 0;
        
        while (num > 0) {
            int digit = num % 10;           // Extract last digit
            reversed = reversed * 10 + digit; // Build reversed number
            num = num / 10;                  // Remove last digit
        }
        
        return isNegative ? -reversed : reversed;
    }
    
    public static void main(String[] args) {
        System.out.println(reverseNumber(12345));   // 54321
        System.out.println(reverseNumber(-789));    // -987
        System.out.println(reverseNumber(1000));    // 1
    }
}
```

> [!WARNING]
> **Don't forget negative numbers!** Interviewers specifically watch for this.

---

### ✅ Q2: Check Prime Number

```java
public class PrimeNumber {
    
    public static boolean isPrime(int n) {
        if (n <= 1) return false;
        if (n <= 3) return true;
        if (n % 2 == 0 || n % 3 == 0) return false;
        
        // Only check up to sqrt(n)
        for (int i = 5; i * i <= n; i += 6) {
            if (n % i == 0 || n % (i + 2) == 0) {
                return false;
            }
        }
        return true;
    }
    
    public static void main(String[] args) {
        System.out.println(isPrime(17));  // true
        System.out.println(isPrime(15));  // false
    }
}
```

---

### ✅ Q3: Sum of Digits

```java
public class SumOfDigits {
    
    public static int sumOfDigits(int num) {
        num = Math.abs(num);
        int sum = 0;
        
        while (num > 0) {
            sum += num % 10;
            num = num / 10;
        }
        
        return sum;
    }
    
    public static void main(String[] args) {
        System.out.println(sumOfDigits(12345));  // 15
    }
}
```

---

### ✅ Q4: Count Digits in a Number

```java
public class CountDigits {
    
    public static int countDigits(int num) {
        num = Math.abs(num);
        if (num == 0) return 1;
        
        int count = 0;
        while (num > 0) {
            count++;
            num = num / 10;
        }
        return count;
    }
    
    public static void main(String[] args) {
        System.out.println(countDigits(12345));  // 5
    }
}
```

---

### ✅ Q5: Check Palindrome Number

```java
public class PalindromeNumber {
    
    public static boolean isPalindromeNumber(int num) {
        if (num < 0) return false;
        
        int original = num;
        int reversed = 0;
        
        while (num > 0) {
            reversed = reversed * 10 + (num % 10);
            num = num / 10;
        }
        
        return original == reversed;
    }
    
    public static void main(String[] args) {
        System.out.println(isPalindromeNumber(12321)); // true
        System.out.println(isPalindromeNumber(12345)); // false
    }
}
```

---

### ✅ Q6: Fibonacci Series

```java
public class Fibonacci {
    
    public static void printFibonacci(int n) {
        int[] fib = new int[n + 1];
        fib[0] = 0;
        fib[1] = 1;
        
        System.out.print(fib[0] + " " + fib[1] + " ");
        
        for (int i = 2; i <= n; i++) {
            fib[i] = fib[i - 1] + fib[i - 2];
            System.out.print(fib[i] + " ");
        }
    }
    
    public static void main(String[] args) {
        printFibonacci(10);
        // 0 1 1 2 3 5 8 13 21 34 55
    }
}
```

---

### ✅ Q7: Factorial

```java
public class Factorial {
    
    public static long factorial(int n) {
        if (n < 0) return -1;
        if (n == 0 || n == 1) return 1;
        
        long result = 1;
        for (int i = 2; i <= n; i++) {
            result *= i;
        }
        return result;
    }
    
    public static void main(String[] args) {
        System.out.println(factorial(5));  // 120
        System.out.println(factorial(10)); // 3628800
    }
}
```

---

## 📊 Array Questions

### ✅ Q1: Find Largest/Smallest Element

```java
public class FindMinMax {
    
    public static int findLargest(int[] arr) {
        if (arr.length == 0) return Integer.MIN_VALUE;
        
        int max = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }
        return max;
    }
    
    public static int findSmallest(int[] arr) {
        if (arr.length == 0) return Integer.MAX_VALUE;
        
        int min = arr[0];
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] < min) {
                min = arr[i];
            }
        }
        return min;
    }
    
    public static void main(String[] args) {
        int[] arr = {5, 2, 8, 1, 9};
        System.out.println("Largest: " + findLargest(arr));   // 9
        System.out.println("Smallest: " + findSmallest(arr)); // 1
    }
}
```

---

### ✅ Q2: Reverse an Array

```java
import java.util.Arrays;

public class ReverseArray {
    
    public static void reverseArray(int[] arr) {
        int left = 0, right = arr.length - 1;
        
        while (left < right) {
            // Swap
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;
            left++;
            right--;
        }
    }
    
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5};
        reverseArray(arr);
        System.out.println(Arrays.toString(arr)); // [5, 4, 3, 2, 1]
    }
}
```

---

### ✅ Q3: Find Second Largest

```java
public class SecondLargest {
    
    public static int secondLargest(int[] arr) {
        if (arr.length < 2) return Integer.MIN_VALUE;
        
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
        
        return second;
    }
    
    public static void main(String[] args) {
        int[] arr = {5, 2, 8, 1, 9};
        System.out.println(secondLargest(arr)); // 8
    }
}
```

---

### ✅ Q4: Check if Array is Sorted

```java
public class IsSorted {
    
    public static boolean isSorted(int[] arr) {
        for (int i = 1; i < arr.length; i++) {
            if (arr[i] < arr[i - 1]) {
                return false;
            }
        }
        return true;
    }
    
    public static void main(String[] args) {
        System.out.println(isSorted(new int[]{1, 2, 3, 4})); // true
        System.out.println(isSorted(new int[]{1, 3, 2, 4})); // false
    }
}
```

---

### ✅ Q5: Remove Duplicates from Sorted Array

```java
import java.util.Arrays;

public class RemoveDuplicatesArray {
    
    public static int removeDuplicates(int[] arr) {
        if (arr.length == 0) return 0;
        
        int i = 0;
        for (int j = 1; j < arr.length; j++) {
            if (arr[j] != arr[i]) {
                i++;
                arr[i] = arr[j];
            }
        }
        
        return i + 1; // New length
    }
    
    public static void main(String[] args) {
        int[] arr = {1, 1, 2, 2, 3, 4, 4};
        int newLen = removeDuplicates(arr);
        System.out.println("New length: " + newLen); // 4
        System.out.println(Arrays.toString(Arrays.copyOf(arr, newLen))); // [1, 2, 3, 4]
    }
}
```

---

### ✅ Q6: Linear Search

```java
public class LinearSearch {
    
    public static int linearSearch(int[] arr, int target) {
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] == target) {
                return i;
            }
        }
        return -1; // Not found
    }
    
    public static void main(String[] args) {
        int[] arr = {5, 2, 8, 1, 9};
        System.out.println(linearSearch(arr, 8)); // 2
        System.out.println(linearSearch(arr, 7)); // -1
    }
}
```

---

### ✅ Q7: Count Even and Odd Numbers

```java
public class CountEvenOdd {
    
    public static void countEvenOdd(int[] arr) {
        int even = 0, odd = 0;
        
        for (int num : arr) {
            if (num % 2 == 0) {
                even++;
            } else {
                odd++;
            }
        }
        
        System.out.println("Even: " + even + ", Odd: " + odd);
    }
    
    public static void main(String[] args) {
        int[] arr = {1, 2, 3, 4, 5, 6};
        countEvenOdd(arr); // Even: 3, Odd: 3
    }
}
```

---

## 🎯 Tips & Tricks

### 🗣️ When Coding in Interview

```
1. "Let me first explain my approach..."    ← Say this BEFORE coding
2. "I'll handle edge cases like..."          ← Show awareness
3. "The time complexity is O(n) because..." ← If asked
```

### 🆘 When Stuck

**Magic Phrase**:
> "Let me break this problem step by step..."

This buys you time AND shows structured thinking.

### ⏱️ 15-Minute Strategy

| Time | Action |
|------|--------|
| 0-2 min | Understand problem, ask clarifying questions |
| 2-4 min | Explain approach verbally |
| 4-12 min | Write code |
| 12-15 min | Test with example, handle edge cases |

---

## ❌ Common Mistakes to Avoid

| Mistake | Why It Hurts |
|---------|-------------|
| Staying silent when stuck | Shows panic, not thinking |
| Jumping into code immediately | Misses edge cases |
| Over-explaining theory | Wastes time |
| Saying "I don't remember" | Better to try and fail |
| Ignoring negative numbers | Shows lack of thoroughness |
| Not testing with examples | Misses obvious bugs |

---

## 📝 Quick Java Cheat Sheet

### Essential Operations

```java
// Last digit
int lastDigit = num % 10;

// Remove last digit  
num = num / 10;

// Character to ASCII
int code = (int) ch;

// ASCII to Character
char ch = (char) code;

// Lowercase a-z range: 97-122
// Uppercase A-Z range: 65-90

// Char to index (0-25)
int index = ch - 'a';

// Wrap-around formula
int newPos = (currentPos + shift) % 26;

// String to char array
char[] arr = str.toCharArray();

// StringBuilder for string manipulation
StringBuilder sb = new StringBuilder();
sb.append("text");
sb.toString();
```

### Time Complexity Quick Reference

| Operation | Complexity |
|-----------|-----------|
| Single loop | O(n) |
| Nested loops | O(n²) |
| Sorting (Arrays.sort) | O(n log n) |
| HashMap lookup | O(1) |

---

## ✅ Final Checklist Before Interview

- [ ] Can solve Anagram check in < 15 min
- [ ] Can reverse number (with negatives) in < 15 min  
- [ ] Can do character shifting in < 15 min
- [ ] Have 30-second self introduction ready
- [ ] Can explain one project clearly
- [ ] Know time complexity basics

---

> [!TIP]
> **Remember**: They're looking for clear thinking, not brilliance. Explain as you code, handle edge cases, and stay calm. You've got this! 🚀
