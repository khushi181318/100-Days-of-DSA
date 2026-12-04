# Day 18 - Excel Sheet Column Title

**LeetCode:** 168. Excel Sheet Column Title  


## Problem

I am given an integer representing an Excel column number. I have to convert it into its corresponding column title using letters from A to Z.

## Example

**Input:** `columnNumber = 28`

**Output:** `"AB"`

## Approach

I used a mathematical approach based on 26 letters.

I subtract 1 from the column number to handle the fact that Excel columns start from 1 instead of 0. Then I find the remainder using `% 26` and convert it into a character from A to Z.

I add each character at the beginning of the result and divide the number by 26. I repeat this process until the number becomes 0.

## Complexity

- **Time:** `O(log n)`
- **Space:** `O(log n)`

## What I learned

I learned how to convert a number into an Excel column title using the modulo and division operations.
