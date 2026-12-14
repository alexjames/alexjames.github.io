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
        q = deque()
        q.append(n)
        seen = set()
        while len(q) > 0:
            c = q.popleft()
            for node in c.neighbors:
                if node not in seen:
                    q.append(node)
                    seen.add(node)
```
