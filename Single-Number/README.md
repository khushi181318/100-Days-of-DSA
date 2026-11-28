# Day 16 - Single Number

**LeetCode:** 136. Single Number  


## Problem

The array contains integers where every number appears twice except one number. I have to find the number that appears only once.

## Example

**Input:** `nums = [4,1,2,1,2]`

**Output:** `4`

## Approach

I used the XOR operator (`^`) to solve this problem.

I initialize `ans` with 0 and XOR it with every element in the array. Since XOR of the same number is 0, the duplicate numbers cancel each other out. The number that appears only once remains in `ans`, which I return.

## Complexity

- **Time:** `O(n)`
- **Space:** `O(1)`

## What I learned

I learned how the XOR operator can be used to find a unique number without using extra space or sorting the array.
