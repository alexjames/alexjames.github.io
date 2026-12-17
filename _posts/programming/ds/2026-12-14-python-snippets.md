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

#### String cases
```
"text".upper()
"text".lower()
```
#### Unit Tests
`assertEqual`, `assertNotEqual`, `assertTrue`, `assertFalse`.
```
import unittest

class TestMyFunc(unittest.TestCase):
    def test_ret3(self):
        self.assertEqual(retsomething(), ["3"])

unittest.main()

...
def retsomething():
    return ["3"]
```

#### Traversing neighbors in a matrix
```
directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

for dr, dc in directions:
  dfs_helper(r + dr, c + dc)
return
```

#### File Handling
Quick pointers:
 * \n (line feed) is a one byte on Linux and Mac.
 * \CR\LF is two bytes on WINDOWS - \CR (carriage return) and \LF (line feed) as was used originally in teletype machines.
 * File modes "r" (read-only) and "r+" (read and write without overwrite) suffice for most cases.
```
### Reading a file line by line
with open("logs.txt", "r") as file:
  for line in file:
    print(line)

### Reading a file line by line (alt)
for line in open("logs.txt", "r"):  # memory efficient as the whole file is not loaded in memory and only read in blocks
  print(line)

### Open file for reading and writing (without overwriting)
with open("logs.txt", "r+") as file:
  f.write("hello")  # writes over the first 5 bytes of the file

### Overwrite existing file
with open("logs.txt", "w") as f:
  f.write("alex\n")
  f.write("is awesome\n")

### Read a line from the current file pointer position:
with open("logs.txt", "r") as f:
  f.readline()

### Read whole file
with open("logs.txt", "r") as f:
  f.read()    # not recommended for large files or when file size is unknown

### Read all lines of a file into a list
with open("logs.txt", "r") as f:
  f.readlines()    # returns a list of all lines

### Seek to position relative to start of the file
with open("logs.txt", "r") as f:
  f.seek(0, os.SEEK_SET)

### Seek to position relative to end of the file (e.g. 5th last byte)
with open("logs.txt", "r") as f:
  f.seek(-5, os.SEEK_END)

### Seek relative to current position
with open("logs.txt", "r") as f:
  f.seek(-5, os.SEEK_CUR)
```

#### Time handling
```
from datetime import datetime, timedelta

ts1_str = "2026-12-14T09:45:01.102Z"
ts2_str = "2026-12-14T10:20:00.000Z"

ts1 = datetime.fromisoformat(ts1_str)
ts2 = datetime.fromisoformat(ts2_str)

# Use abs() if ts2 might be earlier than ts1
diff = abs(ts2 - ts1)

is_under_one_hour = diff < timedelta(hours=1)
print(is_under_one_hour)  # True
```

#### Reading from stdin
```
### read stdin line by line
for line in sys.stdin:
  print(line)
```

#### default dict (`defaultdict`)
```
from collections import defaultdict

d = defaultdict(int)  # all keys initialized to 0
d[5] += 1

d = defaultdict(list)
d[5].append(3)

d = defaultdict(dict)
d["src"]["dest"] = d["src"].get("dest", 0) + 1
```

### Request Library
```
import requests

response = requests.get(
    "https://api.github.com/search/repositories",
    params={"q": "language:python", "sort": "stars"},
    timeout=10,
)

# Raise an HTTPError for bad status codes (4xx or 5xx)
response.raise_for_status()

data = response.json()
print(data["items"][0]["name"])



import requests

payload = {"username": "alex", "role": "admin"}
headers = {"Authorization": "Bearer YOUR_TOKEN"}

# Use `json=` to automatically serialize a dict and set Content-Type to application/json
response = requests.post(
    "https://httpbin.org", json=payload, headers=headers, timeout=10
)

print(response.status_code)  # e.g., 200 or 201
print(response.json())
```

###
