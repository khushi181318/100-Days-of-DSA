# Day 20 - Rotate Array

**LeetCode:** 189. Rotate Array  


## Problem

I am given an integer array and a number `k`. I have to rotate the array to the right by `k` steps without creating another array.

## Example

**Input:** `nums = [1,2,3,4,5,6,7], k = 3`

**Output:** `[5,6,7,1,2,3,4]`

## Approach

I used the three-reversal approach.

First, I reverse the entire array. Then I reverse the first `k` elements and finally reverse the remaining elements.

I also use `k % n` to handle cases where `k` is greater than the array length.

This approach rotates the array in-place without using extra space.

## Complexity

- **Time:** `O(n)`
- **Space:** `O(1)`

## What I learned

I learned how reversing parts of an array can help rotate it efficiently without using extra memory.
