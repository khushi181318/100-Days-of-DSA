# Day 26 - Unique Binary Search Trees

**LeetCode:** 96. Unique Binary Search Trees  


## Problem

I am given an integer `n`. I have to find the number of structurally unique Binary Search Trees that can be created using values from 1 to n.

## Example

**Input:** `n = 3`

**Output:** `5`

## Approach

I used Dynamic Programming.

I created a DP array where `dp[i]` stores the number of unique BSTs that can be formed using `i` nodes.

I initialized `dp[0]` and `dp[1]` with 1.

Then I considered every number as the root of the tree. The numbers smaller than the root form the left subtree, and the numbers greater than the root form the right subtree.

I multiplied the number of possible left and right subtrees and added the result to the DP array.

Finally, I returned `dp[n]`.

## Complexity

- **Time:** `O(n²)`
- **Space:** `O(n)`

## What I learned

I learned how Dynamic Programming can be used to count different BST structures by considering every possible root node.
