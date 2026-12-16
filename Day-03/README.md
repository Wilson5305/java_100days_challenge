# 🚀 Day 03 – Java LeetCode Challenge

**Challenge:** 100 Days of Java
**Day:** 03
**Date:** December 16, 2026
**Problems Solved:** 2 / 2
**Language:** Java
**Platform:** LeetCode

---

## Problem 1: Two Sum

- **LeetCode Number:** #1
- **Difficulty:** Easy
- **Problem Link:** [https://leetcode.com/u/wilson-jeba/problems/two-sum/](https://leetcode.com/u/wilson-jeba/problems/two-sum/)
- **Submission Status:** Accepted
- **Test Cases:** 66 / 66 passed

### Approach

I used the **Brute Force approach with nested for loops** to find two numbers whose sum equals the given target.

The outer loop selects the first element, and the inner loop starts from the next element to select the second element.

I checked whether the sum of both elements equals the target. If the condition is true, I returned their indices using an integer array.

### Java Solution

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        int n = nums.length;

        for (int i = 0; i < n - 1; i++) {
            for (int j = i + 1; j < n; j++) {
                if (nums[i] + nums[j] == target) {
                    return new int[]{i, j};
                }
            }
        }

        return new int[]{};
    }
}
```

### Methods and Techniques Used

- Brute Force Algorithm
- Array Traversal
- Nested `for` Loops
- Conditional Statement (`if`)
- Array Indexing
- Array Length (`nums.length`)
- Return Statement
- Integer Array Creation (`new int[]{i, j}`)

### Step-by-Step Explanation

1. Find the length of the input array using `nums.length`.
2. Initialize the outer loop with `i = 0`.
3. Initialize the inner loop with `j = i + 1`.
4. Add the values at `nums[i]` and `nums[j]`.
5. Check whether their sum equals the target.
6. If the condition is true, return the two indices.
7. Continue checking pairs until a matching pair is found.
8. If no pair is found, return an empty integer array.

### Example

**Input:**

```text
nums = [2, 7, 11, 15]
target = 9
```

**Output:**

```text
[0, 1]
```

**Explanation:**

- `nums[0] = 2`
- `nums[1] = 7`
- `2 + 7 = 9`

The target is 9, so the answer is `[0, 1]`.

### Complexity Analysis

Let `n` be the number of elements in the array.

- **Time Complexity:** O(n²) – Nested loops check possible pairs of elements.
- **Space Complexity:** O(1) – Only a few variables are used. The returned array contains a fixed number of elements.

---

## Problem 2: Contains Duplicate

- **LeetCode Number:** #217
- **Difficulty:** Easy
- **Problem Link:** [https://leetcode.com/u/wilson-jeba/problems/contains-duplicate/](https://leetcode.com/u/wilson-jeba/problems/contains-duplicate/)
- **Submission Status:** Accepted
- **Test Cases:** 80 / 80 passed

### Approach

I used the **Java Stream API with the distinct() method** to identify duplicate elements in the array.

First, I converted the integer array into a stream using `Arrays.stream(nums)`.

Then, I used `distinct()` to remove duplicate values and `count()` to calculate the number of unique elements.

Finally, I compared the unique element count with the original array length.

- If both counts are different, the array contains duplicates, so return `true`.
- If both counts are equal, there are no duplicates, so return `false`.

### Java Solution

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        return Arrays.stream(nums).distinct().count() != nums.length;
    }
}
```

### Methods and Techniques Used

- Java Stream API
- Array Processing
- `Arrays.stream()`
- `distinct()`
- `count()`
- Comparison Operator (`!=`)
- Boolean Return Statement

### Step-by-Step Explanation

1. Convert the integer array into a stream using `Arrays.stream(nums)`.
2. Apply `distinct()` to remove duplicate values.
3. Use `count()` to count the unique elements.
4. Compare the unique element count with `nums.length`.
5. If the counts are different, return `true`.
6. Otherwise, return `false`.

### Example

**Input:**

```text
nums = [1, 2, 3, 1]
```

**Output:**

```text
true
```

**Explanation:**

Original array:

`[1, 2, 3, 1]`

After applying `distinct()`:

`[1, 2, 3]`

- Original array length = 4
- Unique element count = 3

Since 4 is not equal to 3, the array contains duplicates.

Therefore, the output is `true`.

### Complexity Analysis

Let `n` be the number of elements in the array.

- **Time Complexity:** O(n) – The stream processes the array elements to identify distinct values.
- **Space Complexity:** O(n) – The distinct operation may use additional storage to track unique elements.

---

## 📚 What I Learned Today

- Understood the Brute Force approach.
- Practiced nested `for` loops to find pairs in an array.
- Learned how to return multiple indices using an integer array.
- Understood the Java Stream API.
- Practiced `Arrays.stream()`, `distinct()`, and `count()`.
- Learned how to identify duplicate elements.
- Improved my understanding of Time and Space Complexity.
- Compared different approaches to solving array problems.

## 📊 Daily Progress

- [x] Problem 1 – Two Sum
- [x] Problem 2 – Contains Duplicate
- [x] Java solutions documented
- [x] All test cases passed
- [x] README prepared for GitHub

**Total Completed:** 6 / 200 Problems

**Challenge Progress:** 3 / 100 Days

**LeetCode Achievement:** 146 / 146 test cases passed across all Day 03 submissions.

---

## 🎯 Next Goal: Day 04

Continue learning Java DSA, explore new problem-solving techniques, and solve two more LeetCode problems.

**Consistency is the key to success!**

⭐ One day. Two problems. Continuous improvement.

#100DaysOfCode #Java #DSA #LeetCode #LearningJourney
