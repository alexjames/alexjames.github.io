---
title: "Useful Code Snippets in Python"
mathjax: true
layout: post
categories: programming
---

Here are implementation of common algorithms in Python.

#### BFS
Things to keep in mind:
 * `seen` tracks a node as soon as it is added to the queue to avoid duplicate traversals
 * a `deque` queue
```
    def bfs(self, n : Node):
        q = deque([n])
        seen = {n: True}
        while len(q) > 0:
            c = q.popleft()
            for node in c.neighbors:
                if node not in seen:
                    q.append(node)
                    seen[node] = True
```

#### DFS
DFS is exactly the same code a BFS, just switching the `queue` for a `stack`.
```
    def dfs(r : int, c: int):
        s = [(r, c)]
        seen = {(r, c) : True}
        while len(s) > 0:
            i, j = s.pop()
            for dr, dc in directions:
                nr, nc = i + dr, j + dc 
                if nr < 0 or nr >= ROWS or nc < 0 or nc >= COLS:
                    continue
                if (nr, nc) not in seen:
                    s.append((nr, nc))
                    seen[(nr, nc)] = True
```

#### Sorting
```
sorted([1,6,3,5,8,4])  ---> [1, 3, 4, 5, 6, 8]

sorted([1,6,3,5,8,4], reverse=True) ---> [8, 6, 5, 4, 3, 1]

sorted([(1, 1),(1,6),(2, 3)], key=lambda k: k[1]) ---> [(1, 1), (2, 3), (1, 6)]
```
