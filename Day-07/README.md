# 🚀 Day 07 – Java LeetCode Challenge

**Challenge:** 100 Days of Java  
**Day:** 07  
**Date:** December 22, 2026  
**Problems Solved:** 2 / 2  
**Language:** Java  
**Platform:** LeetCode  

---

## 📌 Problem 1: Prime Number of Set Bits in Binary Representation

- **LeetCode Number:** 762
- **Difficulty:** Easy
- **Topic:** Bit Manipulation, Math, Prime Numbers
- **Problem Link:** [Prime Number of Set Bits](https://leetcode.com/problems/prime-number-of-set-bits-in-binary-representation/)

### 📝 Problem Statement

Given two integers `left` and `right`, count how many numbers in the given range have a prime number of set bits in their binary representation.

A set bit is a bit whose value is 1.

### 💡 Example

**Input:**
```text
left = 6, right = 10
```

**Output:**
```text
4
```

### 🔍 Explanation

| Number | Binary | Set Bits | Prime Count? |
|--------|--------|----------|--------------|
| 6 | 110 | 2 | Yes |
| 7 | 111 | 3 | Yes |
| 8 | 1000 | 1 | No |
| 9 | 1001 | 2 | Yes |
| 10 | 1010 | 2 | Yes |

Therefore, the answer is 4.

### 🧠 Approach Used

**Technique: Bit Manipulation + Brute Force**

1. Initialize a counter to zero.
2. Store prime numbers in an array.
3. Traverse every number from `left` to `right`.
4. Use `Integer.bitCount()` to count the set bits.
5. Compare the set bit count with the prime numbers.
6. Increment the counter if a match is found.
7. Return the counter.

### 💻 Java Code

```java
class Solution {
    public int countPrimeSetBits(int left, int right) {
        int count = 0;
        int[] prime = {2, 3, 5, 7, 11, 13, 17, 19};

        for (int i = left; i <= right; i++) {
            int bits = Integer.bitCount(i);

            for (int p : prime) {
                if (bits == p) {
                    count++;
                    break;
                }
            }
        }
        return count;
    }
}
```

### 📊 Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

Where n = right - left + 1.

The prime array has a fixed size.

### 🔧 Methods and Techniques Used

- Bit Manipulation
- Brute Force
- `Integer.bitCount()`
- Enhanced For Loop
- Prime Number Checking
- Break Statement

### 🎯 Learning Outcome

- Understanding binary representation.
- Counting set bits.
- Using Java built-in methods.
- Checking prime numbers.
- Applying bit manipulation techniques.

---

## 📌 Problem 2: Remove K Digits

- **LeetCode Number:** 402
- **Difficulty:** Medium
- **Topic:** String, Stack, Greedy, Monotonic Stack
- **Problem Link:** [Remove K Digits](https://leetcode.com/problems/remove-k-digits/)

### 📝 Problem Statement

Given a string `num` representing a non-negative integer and an integer `k`, remove exactly `k` digits to make the smallest possible number.

### 💡 Example

**Input:**
```text
num = "1432219", k = 3
```

**Output:**
```text
"1219"
```

### 🔍 Explanation

Remove three digits: 4, 3 and 2.

```text
1432219
132219
12219
1219
```

The smallest possible number is 1219.

### 🧠 Approach Used

**Technique: Greedy + Monotonic Stack**

1. Create a StringBuilder to act as a stack.
2. Traverse every digit in the string.
3. Compare the current digit with the last digit in the stack.
4. Remove the last digit if it is greater than the current digit and k is greater than zero.
5. Decrease k after every removal.
6. Append the current digit to the stack.
7. Remove remaining digits from the end if k is still greater than zero.
8. Remove leading zeros.
9. Return the smallest possible number.

### 💻 Java Code

```java
class Solution {
    public String removeKdigits(String num, int k) {
        StringBuilder stack = new StringBuilder();

        for (char digit : num.toCharArray()) {
            while (k > 0 && stack.length() > 0
                    && stack.charAt(stack.length() - 1) > digit) {

                stack.deleteCharAt(stack.length() - 1);
                k--;
            }
            stack.append(digit);
        }

        stack.setLength(stack.length() - k);

        int i = 0;
        while (i < stack.length() && stack.charAt(i) == '0') {
            i++;
        }

        return i == stack.length() ? "0" : stack.substring(i);
    }
}
```

### 📊 Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

Each digit is added and removed at most once.

### 🔧 Methods and Techniques Used

- Greedy Algorithm
- Monotonic Stack
- StringBuilder
- `toCharArray()`
- `charAt()`
- `deleteCharAt()`
- `append()`
- `setLength()`
- `substring()`

### 🎯 Learning Outcome

- Understanding the Greedy Algorithm.
- Implementing a stack using StringBuilder.
- Removing digits efficiently.
- Handling leading zeros.
- Solving medium-level DSA problems.

---

## 📈 Day 07 Progress

| Problem | Difficulty | Technique | Status |
|---------|------------|-----------|--------|
| Prime Number of Set Bits | Easy | Bit Manipulation | ✅ Solved |
| Remove K Digits | Medium | Greedy + Stack | ✅ Solved |

---

## 🛠️ Skills Practiced

- Java Programming
- Bit Manipulation
- Greedy Algorithm
- Monotonic Stack
- StringBuilder
- Mathematical Logic
- Big O Complexity Analysis
- Problem Solving

---

## 🏆 Challenge Goal

- [x] Day 07 – 2/2 Problems Solved
- [ ] Day 08
- [ ] Complete 100 Days of Java Challenge

---

**One day, two problems, consistent progress. 🚀**

#Java #LeetCode #100DaysOfCode #DSA #ProblemSolving