# Day 25 - Edit Distance

**LeetCode:** 72. Edit Distance 

## Problem

I am given two strings. I have to find the minimum number of operations required to convert the first string into the second string.

The allowed operations are insertion, deletion, and replacement of a character.

## Example

**Input:** `word1 = "horse", word2 = "ros"`

**Output:** `3`

## Approach

I used Dynamic Programming.

I created a 2D DP table where each cell stores the minimum number of operations needed to convert a prefix of the first string into a prefix of the second string.

If both characters are equal, I use the previous diagonal value without adding an operation.

If they are different, I take the minimum of insertion, deletion, and replacement, and add 1.

Finally, I return the value from the last cell of the DP table.

## Complexity

- **Time:** `O(m × n)`
- **Space:** `O(m × n)`

Here, `m` and `n` are the lengths of the two strings.

## What I learned

I learned how to use a 2D DP table to find the minimum number of operations required to convert one string into another.
