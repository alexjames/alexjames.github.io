---
title: "Case Study: Log Parsing"
mathjax: true
layout: post
categories: programming
---


#### Top N by a Numeric Field (Min-Heap)
Interesting points:
 * tuples can be compared --> comparison done left to right
```
    heap: list[tuple[int, str]] = []
    for latency_ms, message in logs:
        entry = (latency_ms, message)
        if len(heap) < n:
            heapq.heappush(heap, entry)
        elif entry > heap[0]:
            heapq.heapreplace(heap, entry)

```
