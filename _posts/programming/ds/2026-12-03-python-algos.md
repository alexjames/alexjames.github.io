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
