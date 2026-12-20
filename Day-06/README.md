# 🚀 Day 06 – Java LeetCode Challenge

**Challenge:** 100 Days of Java  
**Day:** 06  
**Date:** December 21, 2026  
**Problems Solved:** 2 / 2  
**Language:** Java  
**Platform:** LeetCode  

---

## 📌 Problem 1: Daily Temperatures

- **LeetCode Number:** 739
- **Difficulty:** Medium
- **Topic:** Array, Stack, Monotonic Stack
- **Problem Link:** [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)

### 📝 Problem Statement

Given an array of daily temperatures, return an array where each element represents the number of days to wait for a warmer temperature.

If there is no future warmer day, return 0 for that day.

### 💡 Example

**Input:**
```text
temperatures = [73,74,75,71,69,72,76,73]
```

**Output:**
```text
[1,1,4,2,1,1,0,0]
```

### 🧠 Approach Used

**Technique: Monotonic Stack**

1. Create a result array initialized with zeros.
2. Create a stack to store the indices of temperatures.
3. Traverse the temperatures array.
4. Compare the current temperature with the temperature at the top of the stack.
5. If the current temperature is warmer, calculate the difference between their indices.
6. Store the difference in the result array.
7. Push the current index into the stack.
8. Return the result array.

### 💻 Java Code

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int[] results = new int[temperatures.length];
        Stack<Integer> stack = new Stack<>();

        for (int i = 0; i < temperatures.length; i++) {
            while (!stack.isEmpty() &&
                   temperatures[stack.peek()] < temperatures[i]) {
                results[stack.peek()] = i - stack.pop();
            }
            stack.push(i);
        }
        return results;
    }
}
```

### 📊 Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

Each index is pushed and popped at most once.

### 🔧 Methods and Techniques Used

- Monotonic Stack
- Stack Data Structure
- `stack.push()`
- `stack.pop()`
- `stack.peek()`
- `stack.isEmpty()`
- Array Traversal
- While Loop

### 🎯 Learning Outcome

- Understanding stack operations.
- Implementing the monotonic stack technique.
- Solving next greater element problems efficiently.

---

## 📌 Problem 2: Number of Common Factors

- **LeetCode Number:** 2427
- **Difficulty:** Easy
- **Topic:** Math, Factors, Enumeration
- **Problem Link:** [Number of Common Factors](https://leetcode.com/problems/number-of-common-factors/)

### 📝 Problem Statement

Given two positive integers `a` and `b`, return the number of common factors between them.

A common factor is a number that divides both integers without leaving a remainder.

### 💡 Example

**Input:**
```text
a = 12, b = 6
```

**Output:**
```text
4
```

**Explanation:**

The common factors of 12 and 6 are:

```text
1, 2, 3, 6
```

### 🧠 Approach Used

**Technique: Brute Force**

1. Initialize a counter to zero.
2. Find the minimum value between `a` and `b`.
3. Iterate from 1 to the minimum value.
4. Check whether both numbers are divisible by the current number.
5. If both remainders are zero, increment the counter.
6. Return the count of common factors.

### 💻 Java Code

```java
class Solution {
    public int commonFactors(int a, int b) {
        int count = 0;
        int limit = Math.min(a, b);

        for (int i = 1; i <= limit; i++) {
            if (a % i == 0 && b % i == 0) {
                count++;
            }
        }
        return count;
    }
}
```

### 📊 Complexity Analysis

- **Time Complexity:** O(min(a, b))
- **Space Complexity:** O(1)

### 🔧 Methods and Techniques Used

- Brute Force
- Mathematical Approach
- `Math.min()`
- Modulo Operator (`%`)
- For Loop
- Conditional Statement
- Counter Variable

### 🎯 Learning Outcome

- Understanding common factors.
- Using the modulo operator.
- Applying mathematical logic in Java.
- Understanding time and space complexity.

---

## 📈 Day 06 Progress

| Problem | Difficulty | Technique | Status |
|---------|------------|-----------|--------|
| Daily Temperatures | Medium | Monotonic Stack | ✅ Solved |
| Number of Common Factors | Easy | Brute Force | ✅ Solved |

---

## 🛠️ Skills Practiced

- Java Programming
- Data Structures and Algorithms
- Stack Operations
- Mathematical Logic
- Array Traversal
- Big O Complexity Analysis
- Problem-Solving

---

## 🏆 Challenge Goal

- [x] Day 06 – 2/2 Problems Solved
- [ ] Day 07
- [ ] Complete 100 Days of Java Challenge

---

**Consistency is the key to mastering Data Structures and Algorithms.**

#Java #LeetCode #100DaysOfCode #DSA #ProblemSolving