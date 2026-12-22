# 🚀 Day 05 – Java LeetCode Challenge

**Challenge:** 100 Days of Java  
**Day:** 05  
**Date:** December 19, 2026  
**Problems Solved:** 2 / 2  
**Language:** Java  
**Platform:** LeetCode

---

## Problem 1: Number Complement

- **LeetCode Number:** #476
- **Difficulty:** Easy
- **Problem Link:** https://leetcode.com/problems/number-complement/
- **Submission Status:** Accepted
- **Test Cases:** 154 / 154 passed
- **Runtime:** 0 ms

### Approach

I used the **Bit Manipulation Technique with XOR** to find the complement of a number.

First, I checked whether the input number was zero. If it was zero, I directly returned 1.

Then, I converted the number into a binary String using `Integer.toBinaryString()` and calculated the binary length using `length()`.

Next, I created a bit mask using the left shift operator (`<<`) and subtraction.

Finally, I used the XOR operator (`^`) between the original number and the mask to calculate the number complement.

### Java Solution

```java
class Solution {
    public int findComplement(int num) {
        if (num == 0) return 1;

        int bitLength = Integer.toBinaryString(num).length();
        int mask = (1 << bitLength) - 1;

        return num ^ mask;
    }
}
```

### Methods and Techniques Used

- Bit Manipulation
- XOR Operator (`^`)
- Left Shift Operator (`<<`)
- Binary Number Conversion
- `Integer.toBinaryString()`
- `length()`
- Conditional Statement (`if`)
- Bit Masking

### Step-by-Step Explanation

1. Accept an integer `num`.
2. Check whether the number is zero.
3. If `num == 0`, return 1.
4. Convert the number into a binary String using `Integer.toBinaryString(num)`.
5. Calculate the binary length using `length()`.
6. Create a mask using `(1 << bitLength) - 1`.
7. Perform XOR between the original number and the mask.
8. Return the complement value.

### Example

**Input:**

```text
num = 5
```

**Binary Representation:**

```text
5 = 101
```

**Bit Mask:**

```text
111
```

**XOR Operation:**

```text
  101
^ 111
-----
  010
```

**Output:**

```text
2
```

### Complexity Analysis

Let `n` represent the input number.

- **Time Complexity:** O(log n) – Converting the number to binary takes time proportional to its number of bits. The remaining bit operations take constant time.
- **Space Complexity:** O(log n) – The binary String requires space proportional to the number of bits.

---

## Problem 2: Three Divisors

- **LeetCode Number:** #1952
- **Difficulty:** Easy
- **Problem Link:** https://leetcode.com/problems/three-divisors/
- **Submission Status:** Accepted
- **Test Cases:** 229 / 229 passed
- **Runtime:** 1 ms

### Approach

I used the **Brute Force Technique** to count the number of divisors of a given integer.

First, I initialized a counter variable `res = 0`.

Then, I used a `for` loop starting from 1 up to `n`.

Inside the loop, I checked whether the number was divisible by `i` using the modulo operator (`%`).

If `n % i == 0`, I incremented the counter.

Finally, I checked whether the total number of divisors was exactly 3.

If the count was 3, the method returned `true`; otherwise, it returned `false`.

### Java Solution

```java
class Solution {
    public boolean isThree(int n) {
        int res = 0;

        for(int i = 1; i <= n; i++) {
            if(n % i == 0) {
                res++;
            }
        }

        return res == 3;
    }
}
```

### Methods and Techniques Used

- Brute Force Technique
- Divisibility Checking
- Counting Technique
- Java `for` Loop
- Conditional Statement (`if`)
- Modulo Operator (`%`)
- Increment Operator (`++`)
- Boolean Return
- Comparison Operator (`==`)

### Step-by-Step Explanation

1. Accept an integer `n`.
2. Initialize a counter variable `res = 0`.
3. Start a `for` loop from `i = 1` to `i <= n`.
4. Check whether `n % i == 0`.
5. If the condition is true, increment `res`.
6. Continue checking all numbers up to `n`.
7. After the loop, check whether `res == 3`.
8. Return `true` if the number has exactly three divisors; otherwise, return `false`.

### Example 1

**Input:**

```text
n = 4
```

**Divisors:**

```text
1, 2, 4
```

Total divisors = 3

**Output:**

```text
true
```

### Example 2

**Input:**

```text
n = 2
```

**Divisors:**

```text
1, 2
```

Total divisors = 2

**Output:**

```text
false
```

### Complexity Analysis

- **Time Complexity:** O(n) – The loop checks every integer from 1 to n.
- **Space Complexity:** O(1) – Only a counter variable and loop variable are used.

---

## 📚 What I Learned Today

- Understood the Bit Manipulation technique.
- Learned how to convert integers into binary Strings.
- Practiced the XOR operator (`^`).
- Understood how left shift (`<<`) works.
- Learned to create a bit mask.
- Practiced the Brute Force technique.
- Improved my understanding of divisibility checking using `%`.
- Learned to count divisors using a loop.
- Practiced Boolean conditions and return values.
- Improved my understanding of Time and Space Complexity.

## 📊 Daily Progress

- [x] Problem 1 – Number Complement
- [x] Problem 2 – Three Divisors
- [x] Java solutions documented
- [x] All test cases passed
- [x] README prepared for GitHub

**Total Completed:** 10 / 200 Problems

**Challenge Progress:** 5 / 100 Days

**LeetCode Achievement:** 383 / 383 test cases passed across both Day 05 submissions.

---

## 🎯 Next Goal: Day 06

Continue learning Java DSA, strengthen problem-solving skills, and practice two more LeetCode problems.

**Consistency is the key to success!**

⭐ One day. Two problems. Continuous improvement.

#100DaysOfCode #Java #DSA #LeetCode #BitManipulation #LearningJourney