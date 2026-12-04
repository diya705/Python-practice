
"# DSA in Python — Last-Minute Cheat Sheet
_For coding interviews / TestGorilla / HackerRank / Codility style assessments_

---

## 1. Python Essentials for DSA

### Data Types

| Type      | Mutable | Ordered   | Example        |
| --------- | ------- | --------- | -------------- |
| `list`  | ✅      | ✅        | `[1, 2, 3]`  |
| `tuple` | ❌      | ✅        | `(1, 2, 3)`  |
| `dict`  | ✅      | ✅ (3.7+) | `{\"a\": 1}` |
| `set`   | ✅      | ❌        | `{1, 2, 3}`  |
| `str`   | ❌      | ✅        | `\"abc\"`    |

### Handy built-ins

```python
len(x)              # size
sum(nums)           # sum of iterable
min(nums), max(nums)
sorted(nums)        # returns new list
sorted(nums, reverse=True)
sorted(pairs, key=lambda x: x[1])
abs(x)
round(x, 2)
divmod(a, b)        # (a//b, a%b)
enumerate(lst)      # [(0, 'a'), (1, 'b')]
zip(a, b)           # pair up
range(start, stop, step)
map(fn, iterable) / filter(fn, iterable)
any([...]) / all([...])
```

### String tricks

```python
s.lower(), s.upper(), s.strip()
s.split(\",\"), \",\".join(list_of_strs)
s.replace(\"a\", \"b\")
s.find(\"x\")         # -1 if not found
s.startswith(\"x\") / s.endswith(\"y\")
s.isdigit() / s.isalpha() / s.isalnum()
s[::-1]             # reverse
s[a:b]              # slice
```

### List tricks

```python
lst.append(x)       # O(1)
lst.pop()           # O(1) end / O(n) index
lst.insert(i, x)    # O(n)
lst.remove(x)       # O(n) first occurrence
lst.extend([...])   # O(k)
lst.sort()          # in-place, O(n log n)
lst.reverse()       # in-place
lst[::-1]           # new reversed
[x*2 for x in lst if x > 0]     # list comprehension
```

### Dict tricks

```python
d.get(k, default)
d.setdefault(k, [])
d.items(), d.keys(), d.values()
{k: v for k, v in pairs}         # dict comp
```

### Set tricks

```python
s1 & s2    # intersection
s1 | s2    # union
s1 - s2    # difference
s1 ^ s2    # symmetric diff
```

### Collections module (KEY for interviews)

```python
from collections import Counter, defaultdict, deque, OrderedDict

Counter(\"aabbc\")         # {'a': 2, 'b': 2, 'c': 1}
Counter([1,1,2]).most_common(1)  # [(1, 2)]

d = defaultdict(list)    # d[k] auto-creates []
d[k].append(x)

dq = deque()             # O(1) append/pop both ends
dq.append(x); dq.appendleft(x); dq.pop(); dq.popleft()
```

### Heap (priority queue)

```python
import heapq
h = []
heapq.heappush(h, 5)     # min-heap
heapq.heappop(h)         # smallest
heapq.nsmallest(k, arr), heapq.nlargest(k, arr)
# For max-heap: push negatives
heapq.heappush(h, -x); -heapq.heappop(h)
```

### Math

```python
import math
math.sqrt(x), math.gcd(a, b), math.inf, -math.inf
math.floor(x), math.ceil(x)
2**10, pow(2, 10, mod)   # (a^b) % mod
```

---

## 2. Big-O — Memorize These

| Structure/Op                    | Time                         |
| ------------------------------- | ---------------------------- |
| List index / append             | O(1)                         |
| List`in` / search             | O(n)                         |
| List`insert(0)` / `pop(0)`  | O(n)                         |
| Dict/Set get/set/in             | O(1) avg                     |
| Sort                            | O(n log n)                   |
| Heap push/pop                   | O(log n)                     |
| Deque append/pop both ends      | O(1)                         |
| String concat with`+` in loop | O(n²) — use`\"\".join()` |

---

## 3. Core Patterns (know cold)

### Two Pointers

```python
def is_palindrome(s):
    l, r = 0, len(s) - 1
    while l < r:
        if s[l] != s[r]: return False
        l += 1; r -= 1
    return True
```

### Sliding Window (fixed size)

```python
def max_sum_k(nums, k):
    window = sum(nums[:k])
    best = window
    for i in range(k, len(nums)):
        window += nums[i] - nums[i-k]
        best = max(best, window)
    return best
```

### Sliding Window (variable size)

```python
# Longest substring without repeating chars
def length_of_longest(s):
    seen = {}
    l = res = 0
    for r, c in enumerate(s):
        if c in seen and seen[c] >= l:
            l = seen[c] + 1
        seen[c] = r
        res = max(res, r - l + 1)
    return res
```

### Hashmap for O(n) lookup

```python
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen:
            return [seen[target - n], i]
        seen[n] = i
```

### Prefix Sum

```python
prefix = [0]
for n in nums: prefix.append(prefix[-1] + n)
# sum of nums[i..j] = prefix[j+1] - prefix[i]
```

### Binary Search

```python
def bsearch(arr, target):
    l, r = 0, len(arr) - 1
    while l <= r:
        m = (l + r) // 2
        if arr[m] == target: return m
        elif arr[m] < target: l = m + 1
        else: r = m - 1
    return -1
```

### BFS (queue)

```python
from collections import deque
def bfs(graph, start):
    visited = {start}
    q = deque([start])
    while q:
        node = q.popleft()
        for nb in graph[node]:
            if nb not in visited:
                visited.add(nb)
                q.append(nb)
```

### DFS (recursive)

```python
def dfs(graph, node, visited=None):
    if visited is None: visited = set()
    visited.add(node)
    for nb in graph[node]:
        if nb not in visited:
            dfs(graph, nb, visited)
```

### DFS (iterative with stack)

```python
def dfs_iter(graph, start):
    visited, stack = set(), [start]
    while stack:
        node = stack.pop()
        if node in visited: continue
        visited.add(node)
        stack.extend(graph[node])
```

### Recursion / Backtracking Skeleton

```python
def backtrack(path, choices):
    if goal_reached(path):
        result.append(path[:])
        return
    for c in choices:
        path.append(c)
        backtrack(path, next_choices)
        path.pop()          # undo
```

### Dynamic Programming (bottom-up)

```python
# Fibonacci
def fib(n):
    if n < 2: return n
    dp = [0, 1]
    for i in range(2, n+1):
        dp.append(dp[i-1] + dp[i-2])
    return dp[n]

# Space-optimized
def fib(n):
    a, b = 0, 1
    for _ in range(n): a, b = b, a + b
    return a
```

---

## 4. Data Structures — Quick Implementations

### Linked List Node

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

# Reverse
def reverse(head):
    prev = None
    while head:
        nxt = head.next
        head.next = prev
        prev = head
        head = nxt
    return prev
```

### Binary Tree Node

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right

# Inorder traversal (L, Root, R) → sorted for BST
def inorder(root, res=[]):
    if not root: return
    inorder(root.left, res); res.append(root.val); inorder(root.right, res)
```

### Stack / Queue

- Stack → `list` (`append` / `pop`)
- Queue → `deque` (`append` / `popleft`)

### Trie (prefix tree) — for word-lookup problems

```python
class Trie:
    def __init__(self): self.root = {}
    def insert(self, word):
        node = self.root
        for c in word: node = node.setdefault(c, {})
        node[\"$\"] = True
    def search(self, word):
        node = self.root
        for c in word:
            if c not in node: return False
            node = node[c]
        return \"$\" in node
```

### Union-Find (Disjoint Set) — connectivity problems

```python
parent = list(range(n))
def find(x):
    while parent[x] != x:
        parent[x] = parent[parent[x]]  # path compression
        x = parent[x]
    return x
def union(a, b):
    parent[find(a)] = find(b)
```

---

## 5. Top 20 Must-Know Problems (with Pattern)

| #  | Problem                         | Pattern                |
| -- | ------------------------------- | ---------------------- |
| 1  | Two Sum                         | Hashmap                |
| 2  | Reverse String                  | Two pointers           |
| 3  | Valid Palindrome                | Two pointers           |
| 4  | Best Time to Buy/Sell Stock     | One-pass min tracking  |
| 5  | Contains Duplicate              | Set                    |
| 6  | Valid Anagram                   | Counter                |
| 7  | Group Anagrams                  | Hashmap + sorted key   |
| 8  | Longest Substring w/o Repeating | Sliding window         |
| 9  | Maximum Subarray (Kadane's)     | DP                     |
| 10 | Merge Intervals                 | Sort + sweep           |
| 11 | Product of Array Except Self    | Prefix/suffix          |
| 12 | Move Zeroes                     | Two pointers           |
| 13 | Reverse Linked List             | Iterative pointer swap |
| 14 | Detect Cycle in Linked List     | Slow/fast pointers     |
| 15 | Merge Two Sorted Lists          | Two pointers           |
| 16 | Binary Tree Level Order         | BFS                    |
| 17 | Invert Binary Tree              | DFS/BFS                |
| 18 | Max Depth of Binary Tree        | Recursion              |
| 19 | Valid Parentheses               | Stack                  |
| 20 | Climbing Stairs                 | DP (Fibonacci variant) |

---

## 6. Ready-to-Copy Solutions (top 10)

### 1. Two Sum

```python
def two_sum(nums, target):
    seen = {}
    for i, n in enumerate(nums):
        if target - n in seen: return [seen[target - n], i]
        seen[n] = i
```

### 2. Reverse String

```python
def reverse_string(s):
    l, r = 0, len(s)-1
    s = list(s)
    while l < r:
        s[l], s[r] = s[r], s[l]; l+=1; r-=1
    return \"\".join(s)
```

### 3. Valid Palindrome (alphanumeric only)

```python
def is_palindrome(s):
    s = [c.lower() for c in s if c.isalnum()]
    return s == s[::-1]
```

### 4. Best Time to Buy/Sell Stock

```python
def max_profit(prices):
    lo, best = float('inf'), 0
    for p in prices:
        lo = min(lo, p)
        best = max(best, p - lo)
    return best
```

### 5. Valid Anagram

```python
from collections import Counter
def is_anagram(s, t): return Counter(s) == Counter(t)
```

### 6. Longest Substring w/o Repeating Chars

```python
def length_of_longest(s):
    seen, l, best = {}, 0, 0
    for r, c in enumerate(s):
        if c in seen and seen[c] >= l: l = seen[c] + 1
        seen[c] = r
        best = max(best, r - l + 1)
    return best
```

### 7. Max Subarray (Kadane's)

```python
def max_subarray(nums):
    cur = best = nums[0]
    for n in nums[1:]:
        cur = max(n, cur + n)
        best = max(best, cur)
    return best
```

### 8. Merge Intervals

```python
def merge(intervals):
    intervals.sort()
    out = [intervals[0]]
    for s, e in intervals[1:]:
        if s <= out[-1][1]: out[-1][1] = max(out[-1][1], e)
        else: out.append([s, e])
    return out
```

### 9. Valid Parentheses

```python
def is_valid(s):
    pairs = {')':'(', ']':'[', '}':'{'}
    stack = []
    for c in s:
        if c in \"([{\": stack.append(c)
        elif not stack or stack.pop() != pairs[c]: return False
    return not stack
```

### 10. Climbing Stairs (DP)

```python
def climb(n):
    a, b = 1, 1
    for _ in range(n): a, b = b, a + b
    return a
```

---

## 7. Sorting — When to use what

| Sort                              | Best for                          |
| --------------------------------- | --------------------------------- |
| `sorted(arr)` / `arr.sort()`  | 99% of cases (Timsort O(n log n)) |
| `sorted(arr, key=...)`          | Custom comparator                 |
| Counting/bucket                   | Small integer range               |
| Heap (`nsmallest`/`nlargest`) | Top-K problems                    |

---

## 8. Common Pitfalls

- `list.remove(x)` — removes only first match, O(n).
- Modifying list while iterating → use a copy (`for x in lst[:]:`).
- Default mutable arg: `def f(x=[])` — **shared across calls**. Use `None` sentinel.
- Integer division: `/` returns float, `//` returns floor int.
- `range(n)` is 0..n-1, exclusive.
- String concat in loop → use `\"\".join(list)`.
- Deep copy: `import copy; copy.deepcopy(x)`.

---

## 9. Input/Output Templates for Coding Tests

### Read from stdin (HackerRank/TestGorilla style)

```python
import sys
input = sys.stdin.readline

n = int(input())
nums = list(map(int, input().split()))
for _ in range(n):
    line = input().strip()
```

### Print list space-separated

```python
 print(*nums)
print(\" \".join(map(str, nums)))
```
