# 🚀 Day 02 – Java LeetCode Challenge

**Challenge:** 100 Days of Java  
**Day:** 02  
**Date:** December 15, 2026  
**Problems Solved:** 2 / 2  
**Language:** Java  
**Platform:** LeetCode

---

## Problem 1: Richest Customer Wealth

- **LeetCode Number:** #1672
- **Difficulty:** Easy
- **Problem Link:** https://leetcode.com/problems/richest-customer-wealth/
- **Submission Status:** Accepted
- **Test Cases:** 36 / 36 passed

### Approach

I used a **nested loop approach** to calculate the total wealth of each customer.

The outer enhanced `for` loop traverses each customer's bank accounts. The inner enhanced `for` loop calculates the total money in that customer's accounts.

I compared each customer's total wealth with the maximum wealth stored in `n`. If the current customer's wealth was greater, I updated `n`.

Finally, I returned the maximum wealth.

### Java Solution

```java
class Solution {
    public int maximumWealth(int[][] accounts) {
        int n = 0;

        for (int[] i : accounts) {
            int account = 0;

            for (int j : i) {
                account += j;
            }

            if (account > n) {
                n = account;
            }
        }

        return n;
    }
}
```

### Methods and Techniques Used

- 2D Array Traversal
- Nested Loops
- Enhanced For Loop (For-each Loop)
- Conditional Statement (`if`)
- Accumulator Variable
- Maximum Value Comparison

### Step-by-Step Explanation

1. Initialize `n = 0` to store the maximum wealth.
2. Use an enhanced `for` loop to traverse each customer's account array.
3. Initialize `account = 0` for each customer.
4. Use another enhanced `for` loop to traverse the current customer's bank balances.
5. Add each balance to `account`.
6. Compare the customer's total wealth with `n`.
7. If `account` is greater than `n`, update `n`.
8. Return `n` as the maximum wealth.

### Example

**Input:**

```text
accounts = [[1,2,3],[3,2,1]]
```

**Output:**

```text
6
```

**Explanation:**

- Customer 1: 1 + 2 + 3 = 6
- Customer 2: 3 + 2 + 1 = 6

The maximum wealth is **6**.

### Complexity Analysis

Let:
- `m` = Number of customers.
- `n` = Number of banks per customer.

- **Time Complexity:** O(m × n) – We visit every account balance once.
- **Space Complexity:** O(1) – Only a few variables are used; no additional data structure is created.

---

## Problem 2: Number of Good Pairs

- **LeetCode Number:** #1512
- **Difficulty:** Easy
- **Problem Link:** https://leetcode.com/problems/number-of-good-pairs/
- **Submission Status:** Accepted
- **Test Cases:** 49 / 49 passed

### Approach

I used a **frequency counting technique with an array** to count the number of good pairs.

I created an integer array `count` of size 101 to store how many times each number has appeared.

While traversing the input array:

1. I added `count[num]` to `goodPairs` because every previous occurrence of the current number forms one new good pair.
2. I incremented `count[num]` to record the current occurrence.

Finally, I returned the total number of good pairs.

### Java Solution

```java
class Solution {
    public int numIdenticalPairs(int[] nums) {
        int[] count = new int[];
        int goodPairs = 0;

        for (int num : nums) {
            goodPairs += count[num];
            count[num]++;
        }

        return goodPairs;
    }
}
```

### Methods and Techniques Used

- Array Traversal
- Frequency Counting
- Counting Array
- Enhanced For Loop (For-each Loop)
- Array Indexing
- Increment Operator (`++`)

### Step-by-Step Explanation

1. Create an integer array `count` of size 101.
2. Initialize `goodPairs = 0`.
3. Traverse every number in the input array using an enhanced `for` loop.
4. Add the current frequency `count[num]` to `goodPairs`.
5. Increment `count[num]` to record the current number.
6. Repeat until all elements are processed.
7. Return the total number of good pairs.

### Example

**Input:**

```text
nums = [1, 2, 3, 1, 1, 3]
```

**Output:**

```text
4
```

**Explanation:**

The good pairs are:

- (0, 3) → Both values are 1.
- (0, 4) → Both values are 1.
- (3, 4) → Both values are 1.
- (2, 5) → Both values are 3.

**Total Good Pairs = 4**

### Complexity Analysis

Let `n` be the number of elements in the input array.

- **Time Complexity:** O(n) – We traverse the array once. Each frequency lookup and update takes O(1) time.
- **Space Complexity:** O(1) – The frequency array has a fixed size of 101.

---

## 📚 What I Learned Today

- Practiced traversing 2D arrays in Java.
- Learned to use nested enhanced `for` loops.
- Understood how to calculate the maximum value using comparison.
- Practiced frequency counting using an array.
- Understood how previous occurrences help calculate good pairs.
- Improved my problem-solving skills and complexity analysis.

## 📊 Daily Progress

- [x] Problem 1 – Richest Customer Wealth
- [x] Problem 2 – Number of Good Pairs
- [x] Java solutions documented
- [x] All test cases passed
- [x] README prepared for GitHub

**Total Completed:** 4 / 200 Problems

**Challenge Progress:** 2 / 100 Days

**LeetCode Achievement:** 85 / 85 test cases passed across both Day 02 submissions.

---

## 🎯 Next Goal: Day 03

Continue learning Java DSA, improve array problem-solving techniques, and solve two more LeetCode problems.

**Consistency is the key to success!**

⭐ One day. Two problems. Continuous improvement.

#100DaysOfCode #Java #DSA #LeetCode #LearningJourney