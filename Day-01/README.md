# 🚀 Day 01 – Java LeetCode Challenge

**Challenge:** 100 Days of Java  
**Day:** 01  
**Date:** December 14, 2026  
**Problems Solved:** 2 / 2  
**Language:** Java  
**Platform:** LeetCode

---

## Problem 1: Running Sum of 1D Array

- **LeetCode Number:** #1480
- **Difficulty:** Easy
- **Problem Link:** https://leetcode.com/problems/running-sum-of-1d-array/
- **Submission Status:** Accepted

### Approach

I used an **in-place prefix sum approach** to calculate the running sum of the array.

Starting from the second element, I added the previous element's cumulative sum to the current element.

This updates the original array without creating another array.

### Java Solution

```java
class Solution {
    public int[] runningSum(int[] nums) {
        for (int i = 1; i < nums.length; i++) {
            nums[i] += nums[i - 1];
        }
        return nums;
    }
}
```

### Methods and Techniques Used

- Array Traversal
- Prefix Sum Technique
- In-place Array Modification
- Java `for` loop
- Array Indexing

### Step-by-Step Explanation

1. Start iterating from index `1`.
2. Add the previous element to the current element.
3. Continue until the last element.
4. Return the updated array.

### Example

**Input:**

```text
nums = [1, 2, 3, 4]
```

**Output:**

```text
[1, 3, 6, 10]
```

**Explanation:**

- First element: `1`
- Second element: `1 + 2 = 3`
- Third element: `3 + 3 = 6`
- Fourth element: `6 + 4 = 10`

### Complexity Analysis

- **Time Complexity:** O(n) – We traverse the array once.
- **Space Complexity:** O(1) – We modify the existing array without using extra space.

---

## Problem 2: Find Numbers with Even Number of Digits

- **LeetCode Number:** #1295
- **Difficulty:** Easy
- **Problem Link:** https://leetcode.com/problems/find-numbers-with-even-number-of-digits/
- **Submission Status:** Accepted

### Approach

I used a loop to traverse the array and converted each number into a String using `String.valueOf()`.

Then, I checked whether the number of digits was even using the modulo operator `%`.

If the digit count was divisible by 2, I incremented the counter.

### Java Solution

```java
class Solution {
    public int findNumbers(int[] nums) {
        int n = 0;

        for (int i = 0; i < nums.length; i++) {
            if (String.valueOf(nums[i]).length() % 2 == 0) {
                n += 1;
            }
        }

        return n;
    }
}
```

### Methods and Techniques Used

- Array Traversal
- String Conversion
- Conditional Statements
- Modulo Operator (`%`)
- Java `for` loop
- `String.valueOf()`
- `length()`

### Step-by-Step Explanation

1. Initialize a counter variable `n = 0`.
2. Traverse every element in the array.
3. Convert each number into a String using `String.valueOf()`.
4. Find the number of digits using `length()`.
5. Check whether the digit count is even using `% 2 == 0`.
6. If true, increment the counter.
7. Return the final count.

### Example

**Input:**

```text
nums = [12, 345, 2, 6, 7896]
```

**Output:**

```text
2
```

**Explanation:**

- 12 → 2 digits (Even) ✅
- 345 → 3 digits (Odd) ❌
- 2 → 1 digit (Odd) ❌
- 6 → 1 digit (Odd) ❌
- 7896 → 4 digits (Even) ✅

**Total = 2**

### Complexity Analysis

- **Time Complexity:** O(n × d), where `n` is the number of elements and `d` is the maximum number of digits in a number.
- **Space Complexity:** O(d) – Temporary String conversion requires space proportional to the number of digits.

---

## 📚 What I Learned Today

- Understood the Prefix Sum technique in Java.
- Practiced array traversal and in-place modification.
- Learned to count digits using String conversion.
- Improved my understanding of conditional statements and the modulo operator.
- Practiced analyzing Time and Space Complexity.
- Successfully solved two LeetCode problems independently.

## 📊 Daily Progress

- [x] Problem 1 – Running Sum of 1D Array
- [x] Problem 2 – Find Numbers with Even Number of Digits
- [x] Java solutions documented
- [x] All test cases passed
- [x] README prepared for GitHub

**Total Completed:** 2 / 200 Problems

**LeetCode Achievement:** 160 / 160 test cases passed across both submissions.

---

## 🎯 Next Goal: Day 02

Continue learning Java DSA, strengthen problem-solving skills, and solve two more LeetCode problems.

**Consistency is the key to success!**

⭐ One day. Two problems. Continuous improvement.

**LinkedIn Profile:** [wilson jebaseelan] (https://www.linkedin.com/in/wilson-jebaseelan-605344282/)

**LeetCode Profile:** [wilson-jeba](https://leetcode.com/u/wilson-jeba/m/)

**GitHub Profile:** [Wilson5305](https://github.com/Wilson5305)

#100DaysOfCode #Java #LeetCode #DSA #CodingChallenge #ProblemSolving