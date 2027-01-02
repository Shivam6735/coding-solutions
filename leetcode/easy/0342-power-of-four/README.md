# Power of Four

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given an integer `n`, return *`true` if it is a power of four. Otherwise, return `false`*.

An integer `n` is a power of four, if there exists an integer `x` such that `n == 4x`.

 

Original
C++
 **Example 1:** 

```
Input: n = 16
Output: true

```

 **Example 2:** 

```
Input: n = 5
Output: false

```

 **Example 3:** 

```
Input: n = 1
Output: true

```

 

 **Constraints:** 

- `-231 <= n <= 231 - 1`

 

 **Follow up:** Could you solve it without loops/recursion?

## Solution

**Language:** C++  
**Runtime:** 0 ms (beats 100.00%)  
**Memory:** 7.8 MB (beats 37.77%)  
**Submitted:** 2027-01-02T05:27:21.169Z  

```cpp
ur(int n) {
//         if(n<=0) return false;
//         if(n==1) return true;
//         return (n%4 == 0) && isPowerOfFour(n/4);
//     }
// };












// class Solution {
// public:
//     bool isPowerOfFour(int n) {
//        return n>0 && (1073741824 % n == 0);
//     }
// };


// yha pr 15 test cases fail honge jo ki 2 se divisible hai but 4 se nahi













class Solution {
public:
    bool isPowerOfFour(int n) {
        return n > 0 && (n & (n - 1)) == 0 && (n % 3 == 1);
    }
};
```

---

[View on LeetCode](https://leetcode.com/problems/power-of-four/)