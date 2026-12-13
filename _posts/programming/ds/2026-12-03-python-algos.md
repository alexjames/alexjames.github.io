---
title: "Useful Code Snippets in Python"
mathjax: true
layout: post
categories: programming
---

Here are implementation of common data structures in Python.

#### Initialize an array
```
indices = [0] * 10
```

#### Traversing neighbors in a matrix
```
directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

for dr, dc in directions:
  dfs_helper(r + dr, c + dc)
return
```

#### File Handling
```
### Reading a file line by line
with open("logs.txt", "r") as file:
  for line in file:
    print(line)

### Reading a file line by line (alt)
for line in open("logs.txt", "r"):  # memory efficient as the whole file is not loaded in memory and only read in blocks
  print(line)
```
