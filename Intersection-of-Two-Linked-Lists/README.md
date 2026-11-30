# Day 17 - Intersection of Two Linked Lists

**LeetCode:** 160. Intersection of Two Linked Lists  


## Problem

I have two singly linked lists and I need to find the node where both lists intersect. If they do not intersect, I return `NULL`.

The intersection means both lists point to the same node in memory, not just a node with the same value.

## Example

**List A:** `4 → 1 → 8 → 4 → 5`

**List B:** `5 → 6 → 1 → 8 → 4 → 5`

**Output:** Intersected at node `8`

## Approach

I used the two-pointer approach.

I start one pointer from the head of List A and another from the head of List B. When a pointer reaches the end of its list, I move it to the head of the other list.

This way, both pointers travel the same total distance. If the lists intersect, they meet at the intersection node. If they do not intersect, both pointers eventually become `NULL`.

## Complexity

- **Time:** `O(m + n)`
- **Space:** `O(1)`

## What I learned

I learned how two pointers can find the intersection of linked lists without calculating their lengths or using extra memory.
