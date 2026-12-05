# Day 19 - Binary Tree Level Order Traversal II

**LeetCode:** 107. Binary Tree Level Order Traversal II  


## Problem

I am given the root of a binary tree. I have to return the values of its nodes level by level, starting from the bottom level and moving up to the root.

## Example

**Input:** `root = [3,9,20,null,null,15,7]`

**Output:** `[[15,7],[9,20],[3]]`

## Approach

I used Breadth-First Search (BFS) with a queue.

I first traverse the tree level by level and store the values of each level in a vector. After completing the traversal, I reverse the result to get the bottom-up level order.

If the tree is empty, I return an empty vector.

## Complexity

- **Time:** `O(n)`
- **Space:** `O(n)`

## What I learned

I learned how to use BFS and a queue to traverse a binary tree level by level and how to reverse the result to get bottom-up traversal.
