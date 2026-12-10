# Day 23 - Insert Interval

**LeetCode:** 57. Insert Interval  


## Problem

I am given a sorted array of non-overlapping intervals and a new interval. I have to insert the new interval into the array and merge the overlapping intervals if necessary.

## Example

**Input:** `intervals = [[1,3],[6,9]], newInterval = [2,5]`

**Output:** `[[1,5],[6,9]]`

## Approach

I used a three-step approach.

First, I add all intervals that come before the new interval and do not overlap with it.

Then, I merge all the intervals that overlap with the new interval by updating its start and end values.

Finally, I add the remaining intervals to the result.

## Complexity

- **Time:** `O(n)`
- **Space:** `O(n)`

## What I learned

I learned how to insert an interval into a sorted list and merge overlapping intervals while maintaining the correct order.
