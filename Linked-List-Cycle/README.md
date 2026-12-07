# Day 21 - Linked List Cycle

**LeetCode:** 141. Linked List Cycle  


## Problem

I am given the head of a linked list. I have to check whether the linked list contains a cycle. If a cycle exists, I return `true`; otherwise, I return `false`.

## Example

**Input:** `head = [3,2,0,-4], pos = 1`

**Output:** `true`

## Approach

I used the slow and fast pointer approach, also known as Floyd's Cycle Detection Algorithm.

I initialize both pointers at the head of the linked list. The slow pointer moves one step, while the fast pointer moves two steps at a time.

If both pointers meet, it means a cycle exists. If the fast pointer reaches `NULL`, there is no cycle.

## Complexity

- **Time:** `O(n)`
- **Space:** `O(1)`

## What I learned

I learned how to detect a cycle in a linked list using two pointers without using extra memory.
