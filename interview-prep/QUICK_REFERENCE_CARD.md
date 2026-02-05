# 🚨 Interview Day Quick Reference Card (Java)

> Print this or keep it open before your interview!

---

## 🎤 Self Introduction (30 seconds)

```
"I'm [Name], [Year] [Degree] student at [College].
I enjoy [1-2 interests]. I built [1 project].
Excited about [role/company] because [reason]."
```

---

## 📋 Project Explanation Template

**Problem** → **Solution** → **Result**

```
"The problem was [X].
I built [solution] using [tech].
Result: [measurable outcome]."
```

---

## 💬 Magic Phrases

| Situation | Say This |
|-----------|----------|
| Before coding | "Let me explain my approach first..." |
| When stuck | "Let me break this step by step..." |
| After coding | "Let me trace through an example..." |
| Edge cases | "I should also handle [case]..." |

---

## 🔢 Java Key Formulas

```java
// Last digit
int digit = num % 10;

// Remove last digit
num = num / 10;

// Char to ASCII code
int code = (int) ch;

// ASCII code to Char
char ch = (char) code;

// a-z: 97-122 | A-Z: 65-90

// Char to index (0-25)
int idx = ch - 'a';

// Index to lowercase char
char ch = (char) (idx + 'a');

// Wrap-around
(pos + shift) % 26

// String to char array
char[] arr = str.toCharArray();

// StringBuilder
StringBuilder sb = new StringBuilder();
sb.append("text");
String result = sb.toString();
```

---

## 📦 Common Java Imports

```java
import java.util.HashMap;
import java.util.Arrays;
import java.util.ArrayList;
```

---

## 🔧 Common Patterns

```java
// HashMap frequency count
HashMap<Character, Integer> freq = new HashMap<>();
freq.put(c, freq.getOrDefault(c, 0) + 1);

// Array frequency count (for a-z only)
int[] freq = new int[26];
freq[ch - 'a']++;

// Two pointer swap
int temp = arr[left];
arr[left] = arr[right];
arr[right] = temp;
```

---

## ⚠️ DON'T FORGET

- [ ] Handle **negative numbers**: `Math.abs(num)`
- [ ] Handle **empty input**: `if (arr.length == 0)`
- [ ] Handle **null**: `if (str == null)`
- [ ] Handle **different cases**: `str.toLowerCase()`
- [ ] Test with **example input**
- [ ] State **time complexity** if asked: O(n)

---

## 🧘 Stay Calm

> "This round is elimination, not selection.
> Clear thinking beats perfect code.
> Explaining beats silence."

**You've prepared. You've got this! 🚀**
