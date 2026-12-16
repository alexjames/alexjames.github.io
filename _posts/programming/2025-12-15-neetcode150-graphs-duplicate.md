---
title:  "Neetcode 150: Graphs: Islands and Treasure"
mathjax: true
layout: post
categories: programming
---

## Question
```
You are given a 
m
×
n
m×n 2D grid initialized with these three possible values:

-1 - A water cell that can not be traversed.
0 - A treasure chest.
INF - A land cell that can be traversed. We use the integer 2^31 - 1 = 2147483647 to represent INF.
Fill each land cell with the distance to its nearest treasure chest. If a land cell cannot reach a treasure chest then the value should remain INF.

Assume the grid can only be traversed up, down, left, or right.

Modify the grid in-place.
```

## Solutions
### Reachability from source outwards
Start at the treasure chests, bfs outwards updating each cell value. If a new traversal is cheaper than a previous one, over-write the cell's value.
Time complexity is O(m * n * k) where k is number of treasure chests. This is generally inefficient and multi-source BFS does the same thing more smart.

### Multi-source BFS
Traverse BFS simultaneously from multiple sources. This works because it guarantees that every unseen reachable cell has the cheapest value in each round.

```
from collections import deque

class Solution:
    def islandsAndTreasure(self, grid: List[List[int]]) -> None:
        ROWS, COLS = len(grid), len(grid[0])
        q = deque()
        seen = {}
        directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

        for r in range(0, ROWS):
            for c in range(0, COLS):
                if grid[r][c] == 0:
                    q.append((r, c))
                    seen[(r, c)] = True
        
        dist = 0
        while len(q) > 0:
            for _ in range(len(q)):
                r, c = q.popleft()
                grid[r][c] = dist

                for dr, dc in directions:
                    nr, nc = r + dr, c + dc
                    if nr < 0 or nr >= ROWS or nc < 0 or nc >= COLS:
                        continue
                    if (nr, nc) in seen or grid[nr][nc] == -1:
                        continue
                    q.append((nr, nc))
                    seen[(nr, nc)] = True
            dist += 1
```


