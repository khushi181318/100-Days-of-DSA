# Day 24 - Simplify Path

**LeetCode:** 71. Simplify Path  


## Problem

I am given an absolute Unix-style file path. I have to simplify it by removing unnecessary slashes and handling current and parent directory references.

## Example

**Input:** `path = "/home/user/Documents/../Pictures"`

**Output:** `"/home/user/Pictures"`

## Approach

I used a stack to store the directory names.

I split the path using the slash character. If a directory is empty or is a single period, I ignore it. If it contains two periods, I remove the last directory from the stack if the stack is not empty.

For other directory names, I push them into the stack.

Finally, I build the simplified path from the stored directories. If the stack is empty, I return the root path `/`.

## Complexity

- **Time:** `O(n)`
- **Space:** `O(n)`

## What I learned

I learned how to use a stack to simplify a Unix-style path by handling directory names, current directories, and parent directories.
