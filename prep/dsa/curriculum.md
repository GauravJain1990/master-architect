# DSA Curriculum — 18 Patterns
> Pattern-first learning. Master the template, then apply it.
> Source: NeetCode-150 + Blind-75 + FAANG Recent Questions

---

## The Golden Rule
> Every coding problem is an instance of a small set of patterns.
> Your job is not to memorize solutions — it's to recognize patterns instantly.

---

## Pattern Dependency Order

```
Week 1: A1 → A2 → A3       (Arrays, Two Pointers, Sliding Window)
Week 2: A4 → A5 → A6       (Stack, Binary Search, Linked List)
Week 3: A7 → A8 → A9       (Trees, Tries, Heap)
Week 4: A10                 (Backtracking)
Week 5: A11 → A12           (Graphs, Advanced Graphs)
Week 6-7: A13 → A14 → A15 → A16 → A17 → A18
```

---

## A1 — Arrays & Hashing
**Core Idea:** Use hash maps/sets to trade memory for O(1) lookup time.

**Templates:**
```python
# Frequency count
count = {}
for x in arr:
    count[x] = count.get(x, 0) + 1

# Prefix sum
prefix = [0] * (n+1)
for i in range(n):
    prefix[i+1] = prefix[i] + arr[i]
# Range sum [l, r] = prefix[r+1] - prefix[l]
```

**Problems (9):**
| # | Problem | Pattern | Difficulty |
|---|---------|---------|------------|
| 1 | Contains Duplicate | HashSet | Easy |
| 2 | Valid Anagram | Frequency Map | Easy |
| 3 | Two Sum | HashMap index | Easy |
| 4 | Group Anagrams | Sorted key map | Medium |
| 5 | Top K Frequent | Bucket sort / Heap | Medium |
| 6 | Product of Array Except Self | Prefix/Suffix product | Medium |
| 7 | Valid Sudoku | HashSet per row/col/box | Medium |
| 8 | Encode and Decode Strings | Length-prefix encoding | Medium |
| 9 | Longest Consecutive Sequence | HashSet O(n) | Hard |

**Key Insight:** Before writing any loop, ask "can a hash map reduce this from O(n²) to O(n)?"

---

## A2 — Two Pointers
**Core Idea:** Use two indices moving toward each other (or same direction) to avoid nested loops.

**Templates:**
```python
# Opposite ends
l, r = 0, len(arr) - 1
while l < r:
    if condition:
        l += 1
    else:
        r -= 1

# Fast-slow (Floyd's cycle detection)
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
```

**Problems (5):**
| # | Problem | Pattern | Difficulty |
|---|---------|---------|------------|
| 10 | Valid Palindrome | L-R shrink | Easy |
| 11 | Two Sum II (sorted) | L-R shrink | Medium |
| 12 | 3Sum | Sort + L-R | Medium |
| 13 | Container With Most Water | L-R, maximize | Medium |
| 14 | Trapping Rain Water | L-R min-max | Hard |

**Key Insight:** If array is sorted or you need pairs/triplets, think Two Pointers.

---

## A3 — Sliding Window
**Core Idea:** Maintain a window [l, r] over a sequence, expand right, shrink left when violated.

**Templates:**
```python
# Variable window
l = 0
window = {}
for r in range(len(s)):
    window[s[r]] = window.get(s[r], 0) + 1
    while window_is_invalid():
        window[s[l]] -= 1
        l += 1
    result = max(result, r - l + 1)

# Fixed window of size k
for r in range(len(arr)):
    # add arr[r] to window
    if r >= k:
        # remove arr[r-k] from window
    if r >= k - 1:
        # record answer
```

**Problems (6):**
| # | Problem | Pattern | Difficulty |
|---|---------|---------|------------|
| 15 | Best Time to Buy/Sell Stock | Single pass min | Easy |
| 16 | Longest Substring No Repeat | Variable, char set | Medium |
| 17 | Longest Repeating Char Replace | Variable, max_freq trick | Medium |
| 18 | Permutation in String | Fixed, char freq | Medium |
| 19 | Minimum Window Substring | Variable, need≥have | Hard |
| 20 | Sliding Window Maximum | Fixed, monotonic deque | Hard |

**Key Insight:** Subarray/substring optimization with a constraint → Sliding Window.

---

## A4 — Stack
**Core Idea:** LIFO structure for "next greater/smaller" problems. Monotonic stack = stack where elements are always ordered.

**Templates:**
```python
# Monotonic stack (next greater element)
stack = []  # indices
result = [-1] * n
for i in range(n):
    while stack and arr[stack[-1]] < arr[i]:
        result[stack.pop()] = arr[i]
    stack.append(i)

# Valid parentheses
stack = []
pairs = {')': '(', ']': '[', '}': '{'}
for c in s:
    if c in pairs:
        if not stack or stack[-1] != pairs[c]:
            return False
        stack.pop()
    else:
        stack.append(c)
```

**Problems (7):**
| # | Problem | Pattern | Difficulty |
|---|---------|---------|------------|
| 21 | Valid Parentheses | Stack match | Easy |
| 22 | Min Stack | Stack + min tracking | Medium |
| 23 | Evaluate Reverse Polish | Stack eval | Medium |
| 24 | Generate Parentheses | Backtrack stack | Medium |
| 25 | Daily Temperatures | Monotonic stack | Medium |
| 26 | Car Fleet | Stack, sort | Medium |
| 27 | Largest Rectangle in Histogram | Monotonic stack (hard!) | Hard |

---

## A5 — Binary Search
**Core Idea:** When the search space is monotonic (sorted, or has a monotonic condition), use BS to cut it in half each step.

**Templates:**
```python
# Standard
l, r = 0, len(arr) - 1
while l <= r:
    m = (l + r) // 2
    if arr[m] == target:
        return m
    elif arr[m] < target:
        l = m + 1
    else:
        r = m - 1

# Search on answer (binary search on the result space)
def feasible(x): ...   # True if x is achievable
l, r = min_possible, max_possible
while l < r:
    m = (l + r) // 2
    if feasible(m):
        r = m
    else:
        l = m + 1
```

**Problems (7):**
| # | Problem | Pattern | Difficulty |
|---|---------|---------|------------|
| 28 | Binary Search | Standard | Easy |
| 29 | Search a 2D Matrix | Flatten index | Medium |
| 30 | Koko Eating Bananas | BS on answer | Medium |
| 31 | Find Min in Rotated Sorted | Modified BS | Medium |
| 32 | Search in Rotated Sorted | Modified BS | Medium |
| 33 | Time Based Key-Value Store | BS on timestamps | Medium |
| 34 | Median of Two Sorted Arrays | Hard BS | Hard |

---

## A6 — Linked List
**Core Idea:** Pointer manipulation. Most problems: dummy head, two-pointer, or reversal.

**Templates:**
```python
# Reverse a linked list
prev, curr = None, head
while curr:
    nxt = curr.next
    curr.next = prev
    prev = curr
    curr = nxt
return prev

# Find middle (fast-slow)
slow = fast = head
while fast and fast.next:
    slow = slow.next
    fast = fast.next.next
# slow is now at middle
```

**Problems (11):**
| # | Problem | Pattern | Difficulty |
|---|---------|---------|------------|
| 35 | Reverse Linked List | Iterative reversal | Easy |
| 36 | Merge Two Sorted Lists | Merge with dummy | Easy |
| 37 | Reorder List | Middle + reverse + merge | Medium |
| 38 | Remove Nth From End | Two-pointer offset | Medium |
| 39 | Copy List with Random Pointer | HashMap or interweave | Medium |
| 40 | Add Two Numbers | Carry propagation | Medium |
| 41 | Linked List Cycle | Floyd fast-slow | Medium |
| 42 | Find Duplicate Number | Floyd cycle on array | Medium |
| 43 | LRU Cache | Doubly-linked + HashMap | Medium |
| 44 | Merge K Sorted Lists | Min-heap | Hard |
| 45 | Reverse Nodes in K-Group | Group reversal | Hard |

---

## A7 — Trees
**Core Idea:** DFS (recursion) vs BFS (queue). Know when to use each.

**Templates:**
```python
# DFS recursive
def dfs(node):
    if not node:
        return base_case
    left = dfs(node.left)
    right = dfs(node.right)
    return combine(left, right, node.val)

# BFS iterative
from collections import deque
q = deque([root])
while q:
    node = q.popleft()
    # process node
    if node.left: q.append(node.left)
    if node.right: q.append(node.right)
```

**Problems (15):** Invert tree, max depth, diameter, balanced, same tree, subtree, LCA, level order, right side view, good nodes, validate BST, kth smallest, construct from traversals, max path sum, serialize/deserialize.

---

## A8 — Tries
**Core Idea:** Tree for prefix matching. Each node = one character.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def insert(self, word):
        node = self.root
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
        node.is_end = True
```

---

## A9 — Heap / Priority Queue
**Core Idea:** Always O(log n) access to min/max. Use for K-element problems and merge operations.

```python
import heapq
# Min heap
heap = []
heapq.heappush(heap, val)
val = heapq.heappop(heap)

# Max heap: negate values
heapq.heappush(heap, -val)
val = -heapq.heappop(heap)

# K largest
heapq.nlargest(k, arr)  # O(n log k)
```

---

## A10 — Backtracking
**Core Idea:** Build solution incrementally. At each step, try all options. Undo (backtrack) if a choice leads to dead end.

```python
def backtrack(start, path, result):
    if is_complete(path):
        result.append(list(path))
        return
    for choice in get_choices(start):
        if is_valid(choice):
            path.append(choice)
            backtrack(next_start(choice), path, result)
            path.pop()  # undo
```

**Key Problems:** Subsets, Permutations, Combinations, N-Queens, Word Search, Palindrome Partition, Letter Combinations.

---

## A11 — Graphs
**Core Idea:** BFS for shortest path (unweighted), DFS for connectivity/cycles. Union-Find for connected components.

```python
# DFS on adjacency list
def dfs(node, visited):
    visited.add(node)
    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs(neighbor, visited)

# BFS shortest path
from collections import deque
q = deque([(start, 0)])
visited = {start}
while q:
    node, dist = q.popleft()
    for nb in graph[node]:
        if nb not in visited:
            visited.add(nb)
            q.append((nb, dist + 1))

# Union-Find
parent = list(range(n))
def find(x):
    if parent[x] != x:
        parent[x] = find(parent[x])  # path compression
    return parent[x]
def union(x, y):
    parent[find(x)] = find(y)
```

---

## A12 — Advanced Graphs
**Algorithms:**
- **Dijkstra:** Shortest path, non-negative weights → min-heap
- **Bellman-Ford:** Shortest path, negative weights, O(VE)
- **Floyd-Warshall:** All-pairs shortest path, O(V³)
- **Kruskal/Prim:** Minimum spanning tree
- **Topological Sort:** DAGs, course scheduling

```python
# Dijkstra
import heapq
dist = {node: float('inf') for node in graph}
dist[start] = 0
heap = [(0, start)]
while heap:
    d, u = heapq.heappop(heap)
    if d > dist[u]: continue
    for v, w in graph[u]:
        if dist[u] + w < dist[v]:
            dist[v] = dist[u] + w
            heapq.heappush(heap, (dist[v], v))
```

---

## A13 — 1D Dynamic Programming
**Core Idea:** Store solutions to subproblems. Identify: state, recurrence, base case.

```python
# Bottom-up template
dp = [0] * (n + 1)
dp[0] = base_case
for i in range(1, n + 1):
    dp[i] = recurrence(dp[i-1], dp[i-2], ...)
```

**Key Patterns:** Fibonacci, House Robber, Coin Change, Climbing Stairs, LIS, Word Break, Palindromes.

---

## A14 — 2D Dynamic Programming
**Key Patterns:** Grid paths (Unique Paths), Edit Distance, Longest Common Subsequence, Regular Expression, Interleaving String.

```python
# Edit distance
dp = [[0]*(m+1) for _ in range(n+1)]
for i in range(n+1): dp[i][0] = i
for j in range(m+1): dp[0][j] = j
for i in range(1, n+1):
    for j in range(1, m+1):
        if s1[i-1] == s2[j-1]:
            dp[i][j] = dp[i-1][j-1]
        else:
            dp[i][j] = 1 + min(dp[i-1][j], dp[i][j-1], dp[i-1][j-1])
```

---

## A15 — Greedy
**Core Idea:** Make locally optimal choice at each step. Works when local optimum = global optimum.

**Key Problems:** Jump Game I/II, Gas Station, Hand of Straights, Merge Triplets, Partition Labels, Valid Parenthesis String.

---

## A16 — Intervals
**Core Idea:** Sort by start time. Merge overlapping, count non-overlapping, find min rooms.

```python
# Merge intervals
intervals.sort()
merged = [intervals[0]]
for start, end in intervals[1:]:
    if start <= merged[-1][1]:
        merged[-1][1] = max(merged[-1][1], end)
    else:
        merged.append([start, end])
```

---

## A17 — Math & Geometry
**Key Topics:** Rotate matrix (transpose + reverse), spiral order, set matrix zeroes, Happy Number, Plus One, Pow(x,n), Multiply Strings, Detect Squares.

---

## A18 — Bit Manipulation
**Key Tricks:**
```python
x & (x-1)     # clear lowest set bit
x & (-x)      # isolate lowest set bit
x ^ x == 0    # XOR with itself = 0
x ^ 0 == x    # XOR with 0 = identity
n & 1         # check if odd
n >> 1        # divide by 2
```
**Key Problems:** Single Number (XOR), Number of 1 Bits, Counting Bits, Reverse Bits, Missing Number, Sum of Two Integers, Reverse Integer.
