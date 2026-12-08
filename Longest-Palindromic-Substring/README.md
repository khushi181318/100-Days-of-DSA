# Day 22 - Longest Palindromic Substring

**LeetCode:** 5. Longest Palindromic Substring  


## Problem

I am given a string. I have to find and return the longest substring that reads the same forward and backward.

## Example

**Input:** `s = "babad"`

**Output:** `"bab"`

`"aba"` is also a valid answer.

## Approach

I used the Expand Around Center approach.

I consider each character as the center of a palindrome. I also check the space between two characters for even-length palindromes.

I expand in both directions while the characters match. I keep track of the starting index and length of the longest palindrome found so far.

Finally, I return the longest palindromic substring.

## Complexity

- **Time:** `O(n²)`
- **Space:** `O(1)`

## What I learned

I learned how to find palindromic substrings by expanding around different centers and handling both odd and even lengths.
