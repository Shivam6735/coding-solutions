# Power of Two

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given an integer `n`, return *`true` if it is a power of two. Otherwise, return `false`*.

An integer `n` is a power of two, if there exists an integer `x` such that `n == 2x`.

 

Original
C++
 **Example 1:** 

```
Input: n = 1
Output: true
Explanation: 20 = 1

```

 **Example 2:** 

```
Input: n = 16
Output: true
Explanation: 24 = 16

```

 **Example 3:** 

```
Input: n = 3
Output: false

```

 

 **Constraints:** 

- `-231 <= n <= 231 - 1`

 

 **Follow up:** Could you solve it without loops/recursion?

## Solution

**Language:** C++  
**Runtime:** 1 ms (beats 31.92%)  
**Memory:** 7.8 MB (beats 37.10%)  
**Submitted:** 2027-01-01T12:18:32.711Z  

```cpp
ool isPowerOfTwo(int n) {
//         if(n <= 0) return false;
//         while(n % 2 == 0){
//             n /= 2;
//         }
//         return n == 1;
//     }
// };








// class Solution {
// public:
//     bool isPowerOfTwo(int n) {
//         if (n <= 0) return false;
//         if (n == 1) return true;
//         return (n % 2 == 0) && isPowerOfTwo(n / 2);
//     }
// };







class Solution {
public:
    bool isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
};
```

---

[View on LeetCode](https://leetcode.com/problems/power-of-two/)