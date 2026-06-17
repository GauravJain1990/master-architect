# Session S01 — Arrays & Hashing
> Pattern A1 | Estimated time: 2 hours
> Tell Claude: "Start S01" to begin the interactive session

---

## Pre-Session Checklist
- [ ] Open `prep/progress/tracker.md` — note A1 is now LEARNING
- [ ] Clear your head — no Googling during practice
- [ ] Have a Python scratch pad ready (terminal or any editor)

---

## PART 1 — Recall Sprint (10 min)
*Skip on first run. On repeat runs: answer these before reading below.*

1. What data structure gives O(1) average lookup? Why?
2. Write the prefix sum formula for range sum query [l, r].
3. When would you use a frequency map vs a sorted array?
4. What's the time complexity of finding all duplicates in an array?

---

## PART 2 — Core Pattern (20 min)

### The Hash Map Pattern

**Why it works:**  
A hash map trades O(n) memory for O(1) lookup. The pattern shows up when you need to:
- Check if something exists (already seen?)
- Count occurrences
- Map value → index (Two Sum)
- Group items by a key (Group Anagrams)

**Mental model:** Instead of "search the array for X", ask "have I seen X before?" and answer in O(1).

**Template 1 — Lookup & Index:**
```python
# Two Sum: find indices where arr[i] + arr[j] == target
def twoSum(nums, target):
    seen = {}  # value → index
    for i, n in enumerate(nums):
        complement = target - n
        if complement in seen:
            return [seen[complement], i]
        seen[n] = i
```

**Template 2 — Frequency Count:**
```python
# Valid Anagram: same characters, same counts?
def isAnagram(s, t):
    if len(s) != len(t): return False
    count = {}
    for c in s:
        count[c] = count.get(c, 0) + 1
    for c in t:
        count[c] = count.get(c, 0) - 1
        if count[c] < 0: return False
    return True
```

**Template 3 — Prefix Sum:**
```python
# Product of Array Except Self (no division)
def productExceptSelf(nums):
    n = len(nums)
    result = [1] * n
    
    # Left pass: result[i] = product of all to the LEFT of i
    prefix = 1
    for i in range(n):
        result[i] = prefix
        prefix *= nums[i]
    
    # Right pass: multiply by product of all to the RIGHT
    suffix = 1
    for i in range(n-1, -1, -1):
        result[i] *= suffix
        suffix *= nums[i]
    
    return result
```

**Template 4 — Grouping by canonical key:**
```python
# Group Anagrams: group words that are anagrams of each other
def groupAnagrams(strs):
    groups = {}
    for s in strs:
        key = tuple(sorted(s))  # canonical form
        groups.setdefault(key, []).append(s)
    return list(groups.values())
```

---

## PART 3 — Worked Examples (15 min)

### Example 1: Top K Frequent Elements
**Problem:** Given array of integers, return k most frequent elements.

**Think first — which template?**  
→ Frequency count first, then k largest.

```python
def topKFrequent(nums, k):
    count = {}
    for n in nums:
        count[n] = count.get(n, 0) + 1
    
    # Bucket sort: buckets[freq] = [nums with that freq]
    # Faster than heap for this problem
    buckets = [[] for _ in range(len(nums) + 1)]
    for num, freq in count.items():
        buckets[freq].append(num)
    
    result = []
    for i in range(len(buckets) - 1, 0, -1):
        result.extend(buckets[i])
        if len(result) >= k:
            return result[:k]
```

**Why bucket sort here?** Frequencies are bounded by len(nums), so bucket sort is O(n) vs heap's O(n log k).

### Example 2: Longest Consecutive Sequence
**Problem:** Given unsorted array, find length of longest consecutive sequence. Must be O(n).

**Key insight:** Convert to HashSet. For each number n, only START counting if n-1 is NOT in the set (i.e., n is the start of a sequence).

```python
def longestConsecutive(nums):
    num_set = set(nums)
    longest = 0
    
    for n in num_set:
        if n - 1 not in num_set:  # n is a sequence start
            length = 1
            while n + length in num_set:
                length += 1
            longest = max(longest, length)
    
    return longest
```

**Why O(n)?** Each number is visited at most twice (once as sequence start, once as extension).

---

## PART 4 — Your Turn (35 min total, ~18 min each)

### Problem 1: Contains Duplicate (Easy warmup — 5 min)
Given array of integers, return true if any value appears at least twice.

**Your solution here:** *(write in scratch pad, then check)*

```python
# Your code:


```

<details>
<summary>Click to reveal solution</summary>

```python
def containsDuplicate(nums):
    seen = set()
    for n in nums:
        if n in seen:
            return True
        seen.add(n)
    return False
# O(n) time, O(n) space
# Alternatively: return len(nums) != len(set(nums))
```
</details>

---

### Problem 2: Valid Sudoku (Medium — 18 min)
Determine if a 9×9 Sudoku board is valid. Each row, column, and 3×3 sub-box must contain digits 1-9 with no repeats.

**Hint if stuck:** You need 27 sets: 9 for rows, 9 for columns, 9 for boxes. Box index = (row//3, col//3).

**Your solution here:**
```python
# Your code:


```

<details>
<summary>Click to reveal solution</summary>

```python
def isValidSudoku(board):
    rows = [set() for _ in range(9)]
    cols = [set() for _ in range(9)]
    boxes = [set() for _ in range(9)]
    
    for r in range(9):
        for c in range(9):
            val = board[r][c]
            if val == '.':
                continue
            
            box_idx = (r // 3) * 3 + (c // 3)
            
            if val in rows[r] or val in cols[c] or val in boxes[box_idx]:
                return False
            
            rows[r].add(val)
            cols[c].add(val)
            boxes[box_idx].add(val)
    
    return True
# O(1) time and space (board is always 9×9)
```
</details>

---

## PART 5 — Debrief (10 min)

After finishing, answer these honestly:

1. Did you recognize the pattern immediately for both problems? Y/N
2. Did you need the hint for Valid Sudoku? Y/N
3. Could you explain your solution out loud without looking? Y/N
4. Time taken: _____ min

**Self-rate (update tracker.md):**
- Got both cold, explained clearly → **STRONG** (strength: 4)
- Got both with some thinking → **PRACTICING** (strength: 3)
- Needed hints or couldn't explain → **LEARNING** (strength: 2)

---

## PART 6 — Key Takeaways (must memorize)

1. **Two Sum:** store `complement → index` as you iterate. One pass.
2. **Anagram:** sort to canonical form, or frequency map difference.
3. **Prefix Sum:** `result[l..r] = prefix[r+1] - prefix[l]`
4. **Group by key:** `defaultdict(list)` with a canonical key.
5. **Consecutive sequence:** only start counting from sequence beginnings.
6. **Top K:** bucket sort when frequency is bounded; heap otherwise.

---

## PART 7 — Preview of S02 (Two Pointers)

Next session, we'll learn how to solve 3Sum in O(n²) instead of O(n³) using the left-right pointer technique. The key insight: if array is sorted and `arr[l] + arr[r] > target`, move right pointer left.

---

## Post-Session: Update tracker.md
```
A1 | Arrays & Hashing | [your status] | [your strength] | 2026-06-17 | 2026-06-20
```
And add a note in session_log.md.
