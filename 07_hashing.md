# Chapter 7 — Hashing: Remembering the Past

> **Part II** · Prerequisites: Ch 1–6
> **Problems:** 6 worked (1 ★) · 7 practice · 2 stretch

The most common bottleneck of all is **re-scanning**. For each element, you scan everything before it looking for a match. A hash table removes that scan. It remembers what you've seen and answers "have I seen *this*?", "how many times?" or "where?" in constant expected time. That one ability turns a large share of O(n²) brute forces into O(n) solutions.

This chapter first builds a hash table from scratch, so you know exactly what "O(1) expected" means and when it fails. Then it covers the five ways problems use one.

---

## 0. From zero: how a hash table works

### 0.1 The problem it solves

**The interface first.** A **map** (also called a dictionary) stores **key → value** pairs with unique keys and supports three operations: `put(key, value)` (insert, or overwrite an existing key), `get(key)` (the value, or "absent"), and `remove(key)`. A **set** is a map with no values: `add`, `contains`, `remove`. Neither promises any order. That's a *contract*. A hash table is one way to implement it; a balanced search tree (`TreeMap`, Ch 4 §6 and Ch 15) is another, with different costs and an ordering guarantee.

Suppose the keys are small integers, say 0 to 10⁶. Then an array does everything: `seen[x] = true`, `count[x]++`. Each operation is O(1), because the key *is* the index. This is **direct addressing**, and you've already used it as `[26]int` letter counts (Ch 3 §6). Whenever the key range allows, it's the fastest option.

But keys are often too spread out (any number up to 10⁹), or aren't numbers at all (strings, pairs). An array indexed by key would be far too large.

### 0.2 The idea: squeeze keys into a small array

Keep an array of `m` **buckets**, and use a **hash function** to turn any key into a bucket number between 0 and m − 1:

> bucket(key) = hash(key) mod m

Two different keys can land in the same bucket, a **collision**. That's unavoidable: with more possible keys than buckets, some must share (the pigeonhole principle). So each bucket holds a **small list** of the entries that hashed there. To find a key, compute its bucket and scan only that short list. This is called *chaining*.

**A trace.** Take m = 5 buckets and `hash(x) = x` for integers, so `bucket(x) = x mod 5`. Insert the keys 12, 7, 20, 17, 3:

```text
put 12 → 12 mod 5 = 2        put 7 → 7 mod 5 = 2 (collision: appended to bucket 2's chain)
put 20 → 20 mod 5 = 0        put 17 → 17 mod 5 = 2        put 3 → 3 mod 5 = 3

bucket 0 │ 20
bucket 1 │ (empty)
bucket 2 │ 12 → 7 → 17          get(17): go straight to bucket 2, then compare 12, 7, 17: found
bucket 3 │ 3                    get(8):  8 mod 5 = 3, compare 3: not equal, so absent
bucket 4 │ (empty)
```

`get` never looks at buckets 0, 1, 3 or 4 when the key belongs in bucket 2. The work is the length of **one** chain, not the number of keys. Bucket 2 is unusually long here because this "hash" is poor for these keys, which is exactly the failure described below.

**Why it's fast.** If the hash function spreads keys evenly, then n keys in m buckets give an average of n/m keys per bucket. That ratio is the **load factor** α. Keep α below a constant (Java uses 0.75, and Go 0.875), and every operation scans a constant-length list on average: **O(1) expected**.

**Keeping α small as the table fills:** when the size passes 0.75 m, allocate a larger bucket array and **re-insert everything** (a *rehash*), because every key's bucket changes when m changes. This is the dynamic-array growth trick from Ch 5 §0.2 again. The table roughly doubles each time, so the total rehashing work is O(n), and each insertion is amortised O(1). Growing the table above from 5 to 10 buckets moves keys to new places:

```text
m = 5:   bucket 2 │ 12 → 7 → 17          m = 10:  bucket 2 │ 12
                                                  bucket 7 │ 7 → 17
         bucket 0 │ 20                            bucket 0 │ 20
         bucket 3 │ 3                             bucket 3 │ 3
```

**When it isn't fast.** If many keys hash to the same bucket, that bucket's list gets long, and operations degrade towards O(n). That happens with a poor hash function, or with inputs deliberately built to collide. Go's `map` guards against the second one: every map hashes with its own random seed, so nobody can prepare colliding inputs in advance. (Java's `HashMap` takes another route and turns long buckets into balanced trees.) In interviews, say **"O(1) expected"** for hash operations.

### 0.3 What Go needs from your keys

Go needs two things from a key type: a way to hash it, to choose the bucket, and `==`, to find the match inside it. That only works if **equal keys always produce equal hashes**. Go generates both for every *comparable* type: numbers, strings, structs and fixed-size arrays. That's why Ch 3 §15 said:
* a pointer key is compared by its *address*, so two nodes with equal contents are two different keys;
* slices (`[]int`, `[]byte`) can't be keys at all: the code doesn't compile. Use a string, a struct or a fixed-size array;
* a `float64` key is risky: rounding makes "equal" values differ, and a NaN key can never be found again.

### 0.4 Common misconceptions

| Belief | Reality |
| :--- | :--- |
| "Hash operations are O(1), period" | O(1) **expected**, given a good hash and a bounded load factor; many collisions degrade them |
| "A map keeps insertion order" | No order at all, and Go deliberately shuffles the iteration order on every run. For sorted order, collect and sort the keys, or use a `TreeMap` (Ch 4 §6) |
| "Iterating over a map is O(size)" | O(size + number of buckets); fine in practice, but a map that held many keys and then shrank still pays for its buckets |
| "A `[26]int` count array is a different technique" | It's a hash table whose hash is `c − 'a'`, with no collisions: direct addressing |
| "Two pointers to equal structs are the same key" | Pointers compare by identity. Use the struct itself as the key, not a pointer to it |

### Worked P0 · [Design HashMap](https://leetcode.com/problems/design-hashmap/)

> Implement `put(key, value)`, `get(key)` (return −1 if absent) and `remove(key)` for integer keys, **without** using any built-in hash table.

A plain slice of 1 000 001 ints would pass, since LeetCode keeps keys within 10⁶. But the point is to build the real thing: buckets, chains, a load factor and resizing. Each bucket is a slice of `{key, value}` pairs. (Go's own `map` doesn't chain: it stores entries in groups of eight slots and moves on to another group when one is full. The idea of hash, then search a small area, is the same.)

```go
type entry struct{ key, value int }

type MyHashMap struct {
	buckets [][]entry
	size    int
}

func Constructor() MyHashMap {
	return MyHashMap{buckets: make([][]entry, 17)}
}

// The index of the bucket a key belongs to. A string key would be turned into a number first.
func (m *MyHashMap) bucketFor(key int) int {
	b := len(m.buckets)
	return (key%b + b) % b // never negative, even for a negative key
}

func (m *MyHashMap) Put(key int, value int) {
	b := m.bucketFor(key)
	for i := range m.buckets[b] {
		if m.buckets[b][i].key == key { // existing key: overwrite
			m.buckets[b][i].value = value
			return
		}
	}
	m.buckets[b] = append(m.buckets[b], entry{key, value})
	m.size++
	if m.size > len(m.buckets)*3/4 { // keep the load factor ≤ 0.75
		m.resize()
	}
}

func (m *MyHashMap) Get(key int) int {
	for _, e := range m.buckets[m.bucketFor(key)] {
		if e.key == key {
			return e.value
		}
	}
	return -1
}

func (m *MyHashMap) Remove(key int) {
	b := m.bucketFor(key)
	bucket := m.buckets[b]
	for i := range bucket {
		if bucket[i].key == key {
			bucket[i] = bucket[len(bucket)-1]     // move the last entry into the gap,
			m.buckets[b] = bucket[:len(bucket)-1] // then drop the last slot: O(1)
			m.size--
			return
		}
	}
}

func (m *MyHashMap) resize() {
	old := m.buckets
	m.buckets = make([][]entry, len(old)*2+1) // odd sizes spread patterned keys (16, 32, 48, …)
	for _, bucket := range old {
		for _, e := range bucket { // every key gets a new bucket
			b := m.bucketFor(e.key)
			m.buckets[b] = append(m.buckets[b], e)
		}
	}
}
```

Three design points, each a reason the operations stay O(1):
* **`(key%b + b) % b`**, not just `key % b`, because a negative key's `%` is negative (Ch 3 §10), which isn't a valid index.
* **Odd bucket counts.** With m = 16, the keys 16, 32, 48, … all have remainder 0 and share one bucket. An odd m spreads them out. (Real libraries, Go's included, use powers of two and mix the bits of the hash instead; the goal is the same.)
* **Swap-with-last removal.** Order inside a bucket doesn't matter, so deletion needs no shifting. You'll use the same trick in Ch 16 for a set with random access.

Verify it like `IntList`: 100 000 random operations against a built-in `map[int]int`, compared after every step.

---

## 1. Remember the past: complement lookup

### Worked P1 · [Two Sum](https://leetcode.com/problems/two-sum/)

> Given `nums` and `target`, return indices `i ≠ j` with `nums[i] + nums[j] = target`. Exactly one answer exists. (`n ≤ 10⁴`, values and target in `[−10⁹, 10⁹]`.)

**Brute force:** every pair, O(n²). **Bottleneck:** for each `j`, we re-scan the earlier elements looking for **one specific value**, `target − nums[j]`. Ask: *what must I remember about the past?* Just the values seen so far, each with an index, in a structure that answers "is this value present?" instantly.

```go
func twoSum(nums []int, target int) []int {
	indexOf := map[int]int{} // value -> an index where it appears, in nums[:i]
	for i, x := range nums {
		if j, ok := indexOf[target-x]; ok { // the complement, if we've seen it
			return []int{j, i}
		}
		indexOf[x] = i // only now does nums[i] join the past
	}
	return nil // unreachable: an answer is guaranteed
}
```

* **Query before insert.** If you insert first, `nums[i]` can pair with itself (target 6, value 3).
* **Duplicates work:** for `[3, 3]`, target 6, the first 3 is stored, and the second finds it.
* **Use the two-value read, `j, ok := …`.** A plain `indexOf[…]` returns 0 for a missing key, and 0 is also a real index.

**O(n) expected time, O(n) space.** An alternative is to sort and walk two pointers inwards (Ch 11): O(n log n) time and O(1) extra space, but you lose the original indices unless you sort (value, index) pairs.

---

## 2. Group equivalent things: canonical keys

### Worked P2 · [Group Anagrams](https://leetcode.com/problems/group-anagrams/)

> Group strings that are anagrams of each other (the same letters, rearranged). `["eat","tea","tan","ate","nat","bat"]` → `[["eat","tea","ate"], ["tan","nat"], ["bat"]]`.

Comparing every pair is O(n² · k) for n strings of length k. Better: compute a **canonical key** for each string, a value that is *the same for all anagrams and different for non-anagrams*, then group by key in a map.

**Key 1: the sorted string.** All anagrams sort to the same letters: `"eat" → "aet"`. O(k log k) per string.

```go
func groupAnagrams(strs []string) [][]string {
	groups := map[string][]string{}
	for _, s := range strs {
		chars := []byte(s)
		slices.Sort(chars)
		key := string(chars)
		groups[key] = append(groups[key], s)
	}
	result := [][]string{}
	for _, group := range groups {
		result = append(result, group)
	}
	return result
}
```

**Key 2: the letter counts.** O(k) per string, faster when strings are long:

```go
func signature(s string) [26]int { // use map[[26]int][]string: an array is a valid key
	var count [26]int
	for i := 0; i < len(s); i++ {
		count[s[i]-'a']++
	}
	return count
}
```

**A key must work in both directions.** Equivalent objects must get *equal* keys, and non-equivalent objects must get *different* keys. Drop the `'#'` separator and the second direction fails. "1 a, 11 b's" produces `"111000…"`, and so does "11 a's, 1 b". Two strings that aren't anagrams now share a key. **Every time you invent a key, check both directions.**

Other canonical keys you'll meet:

| Equivalence | Canonical key |
| :--- | :--- |
| Anagrams | Sorted string, or letter counts with separators |
| Strings with the same pattern (`"egg"` ~ `"add"`) | Each character replaced by the index where it first appeared: `[0, 1, 1]` |
| Points on the same line through a fixed point | The direction `(dy, dx)` reduced by its gcd, with a fixed sign |
| Rows/columns equal after shifting by a constant | The differences between consecutive elements |
| A pair `(a, b)` where order doesn't matter | `(min, max)` |

---

## 3. Fast membership: start-of-run detection

### Worked P3 · [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) ★

> **Attempt first (25 minutes).** Given an unsorted array, return the length of the longest run of consecutive integers that all appear in it, **in O(n) time**. `[100, 4, 200, 1, 3, 2]` → 4 (the run 1, 2, 3, 4).

**Sorting** solves it in O(n log n): sort, then scan for runs. The O(n) requirement rules that out, so ask two questions. *Is the order of the input important?* No. *What do we need to know?* Only **which values are present**, so put them in a set.

Now, from each value `x`, walk upwards (`x + 1`, `x + 2`, …) while values are present. Done naively, that's O(n²): for the run 1…n, you'd walk from 1, then again from 2, then from 3, ….

**The fix is to walk only from the *start* of a run.** A value `x` starts a run exactly when `x − 1` is absent. Each run then gets walked once, from its start, so the total walking over all runs is at most n steps.

```go
func longestConsecutive(nums []int) int {
	present := map[int]bool{}
	for _, x := range nums {
		present[x] = true
	}
	best := 0
	for x := range present { // iterate the SET, so duplicates are already gone
		if present[x-1] { // x is not the start of a run
			continue
		}
		length := 1
		for present[x+length] {
			length++
		}
		best = max(best, length)
	}
	return best
}
```

**Why O(n):** each value is the starting point for at most one walk, and each value is stepped over by at most one walk (the one for its own run). That's the amortisation argument from Ch 2 §3.

> **Trap: iterating over `nums` instead of `present`.** With input `[1, 1, 1, …, 1, 2, 3, …, k]`, every one of the duplicate 1s is "the start of a run" and walks the whole run again, which is O(n²). Iterating over the set removes the duplicates first.

The values are within ±10⁹ here, so `x − 1` and `x + length` can't overflow. Reading a missing key returns `false` and never inserts it, so it's safe to do inside the `range` loop.

---

## 4. When the values are the indices: the array as its own hash table

### Worked P4 · [First Missing Positive](https://leetcode.com/problems/first-missing-positive/)

> Return the smallest positive integer missing from an unsorted array, in **O(n) time and O(1) extra space**. `[3, 4, −1, 1]` → 2; `[7, 8, 9]` → 1.

A hash set gives O(n) time but uses O(n) space. To get O(1) space, find the structure first.

**Observation:** with n elements, the answer is always in `[1, n + 1]`. At best the array holds exactly 1…n, making the answer n + 1; any gap makes it smaller. So only the values 1…n matter, and **there are exactly n slots to record them in: the array itself**. Put value `v` in its "home" slot, index `v − 1`. Afterwards, the first slot `i` that doesn't hold `i + 1` gives the answer.

```go
func firstMissingPositive(nums []int) int {
	n := len(nums)
	for i := range nums {
		// While nums[i] is a value in [1, n] whose home slot doesn't hold it yet, swap it home.
		// The "home doesn't hold it" check also stops the loop on duplicates.
		for nums[i] >= 1 && nums[i] <= n && nums[nums[i]-1] != nums[i] {
			v := nums[i]
			nums[i], nums[v-1] = nums[v-1], v
		}
	}
	for i, x := range nums {
		if x != i+1 {
			return i + 1
		}
	}
	return n + 1
}
```

**Why the nested `while` is still O(n):** every swap puts at least one value into its home slot, where it stays forever. There are only n slots, so there are at most n swaps over the *whole* run.

**The second way to use the array as storage: sign marks.** If every value is in `[1, n]` and you're allowed to modify the array, mark "value `v` has been seen" by making `nums[v − 1]` negative, and read the original value back as its absolute value. Find All Duplicates, in the practice set, uses this.

---

## 5. Count by a derived key

### Worked P5 · [Brick Wall](https://leetcode.com/problems/brick-wall/)

> A wall is a list of rows; each row lists its bricks' widths, and every row has the same total width. Draw one vertical line from top to bottom that crosses the **fewest** bricks. A line along a brick edge doesn't cross that brick, and you can't draw along the two outer edges. Return the number of bricks crossed.

Trying every horizontal position is hopeless: widths can sum to 2·10⁹. **Reframe it:** a line at position x crosses every row *except* the rows with a brick edge at x. So minimising crossings means **finding the position where the most rows have an edge**. Each row's edges are its running sums, excluding the last (that's the wall's outer edge). Count them in a map:

```go
func leastBricks(wall [][]int) int {
	edgesAt := map[int]int{} // position -> number of rows with an edge there
	mostEdges := 0
	for _, row := range wall {
		position := 0
		for _, brick := range row[:len(row)-1] { // skip the last brick: its edge is the border
			position += brick
			edgesAt[position]++
			mostEdges = max(mostEdges, edgesAt[position])
		}
	}
	return len(wall) - mostEdges
}
```

O(total number of bricks). **The pattern: invent the key that the question is really about** (here, an edge position), and count by it. Count Number of Bad Pairs in the practice set uses the key `nums[i] − i`.

---

## 6. Where hashing breaks

| Situation | Why a hash table fails | Use instead |
| :--- | :--- | :--- |
| You need **order**: nearest key, k-th smallest, everything in a range | Hashing scatters keys deliberately, so it knows nothing about order | Sorting + binary search (Ch 9–10), `TreeMap` (Ch 4 §6, Ch 15) |
| Keys are small integers | A map works, but costs 10–50× more than an array | Direct addressing: `[]int`, `[]bool` |
| Memory is tight with 10⁷ keys | ~20–40 bytes per entry (Ch 2 §7) | Arrays, or sort the data and scan it |
| Keys are `double` | 0.1 + 0.2 ≠ 0.3, so "equal" keys hash differently | Canonical integer forms (reduced fractions, scaled integers) |
| Adversarial input | Crafted keys can share buckets | Go's `map` already uses a random seed; randomise any hash you write yourself (Ch 35) |

---

## 7. Variations *(previews; each is solved in the chapter shown)*

| Change | Adaptation |
| :--- | :--- |
| Two Sum, but count *all* pairs | Store counts instead of indices, adding `count[target − x]` before inserting x |
| Two Sum on a sorted array, O(1) space | Two pointers from both ends (Ch 11) |
| Subarray with sum k | Hash the *prefix sums* (Ch 8) |
| Longest Consecutive with a stream of insertions | Union-find over neighbouring values (Ch 24), or a `TreeMap` of intervals (Ch 14) |
| Group strings by a more complex equivalence | Design the canonical key; check both directions |

---

## 8. Recognition

**Signals:**
* "Have I seen…?", "does a pair / complement exist?", "find the duplicate".
* "Group the items that are equivalent under…".
* Counting by some property ("how many rows have an edge at x", "how many pairs share `nums[i] − i`").
* An O(n) requirement on a problem that would be easy after sorting.
* Values limited to `[1, n]` with an O(1)-space requirement: the array is its own table.

**False friends:**
* "The closest value", "the k-th smallest", "how many are less than x": hashing has no order. Use sorting or ordered sets.
* "Subarray sum equals k" *is* hashing, but of prefix sums, which is a different key from the elements themselves (Ch 8).

---

## 9. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Inserting before querying, so an element pairs with itself | Query, then insert (Two Sum) |
| A canonical key that merges different groups | Separators between counts; check both directions |
| Iterating over the input instead of the set (Longest Consecutive) | Iterate over the set |
| A missing key silently reads as 0, which may also be a real value | `v, ok := m[k]` |
| Writing to a `nil` map | Create it first: `map[K]V{}` (Ch 4 §5) |
| Relying on the order of a `range` over a map | Collect the keys and sort them |
| A `map[byte]int` for lowercase letters | `[26]int` |

---

## 10. Practice

1. **[Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/)** *(Easy)*
2. **[Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)** *(Easy)*
3. **[Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/)** *(Medium; O(1) extra space)*
4. **[Determine if Two Strings Are Close](https://leetcode.com/problems/determine-if-two-strings-are-close/)** *(Medium)*
5. **[Count Number of Bad Pairs](https://leetcode.com/problems/count-number-of-bad-pairs/)** *(Medium)*
6. **[4Sum II](https://leetcode.com/problems/4sum-ii/)** *(Medium)*
7. **[Longest Palindrome by Concatenating Two Letter Words](https://leetcode.com/problems/longest-palindrome-by-concatenating-two-letter-words/)** *(Medium)*

**Stretch:** **[Max Points on a Line](https://leetcode.com/problems/max-points-on-a-line/)** *(Hard)* · **[Minimum Area Rectangle](https://leetcode.com/problems/minimum-area-rectangle/)** *(Medium)*

<details><summary>Nudges</summary>

1. Contains Duplicate II: remember the *last* index where each value appeared.
2. Isomorphic: the mapping must be one-to-one in **both** directions. Use two maps, or the "index of first appearance" key from §2.
3. All Duplicates: values are in `[1, n]`. Mark "seen v" by negating `nums[v − 1]`. A value whose slot is already negative is a duplicate.
4. Close Strings: which properties survive both operations (swapping two characters, and relabelling every copy of one letter as another)? The set of letters used, and the *multiset* of counts.
5. Bad Pairs: count the *good* pairs (`j − i = nums[j] − nums[i]` ⟺ `nums[i] − i = nums[j] − j`) and subtract them from all pairs.
6. 4Sum II: n ≤ 200, so n⁴ is far too slow. Count every sum `a + b` in a map, then look up `−(c + d)`: n² + n².
7. Two-Letter Words: pair each word with its reverse. Words like `"gg"` pair with themselves, and at most one leftover one can sit in the middle.
8. Stretch, Max Points: fix one point and hash the *direction* to every other point, reduced by `gcd` with a fixed sign. `gcd(a, b) = gcd(b, a % b)`, with `gcd(a, 0) = |a|`.
9. Stretch, Min Area Rectangle: put every point in a set. For every pair of points that could be opposite corners (different x *and* different y), check whether the other two corners exist.
</details>

<details><summary>Key</summary>

Contains Dup II → P1 with the last index · Isomorphic → P2 (bijection both ways) · All Duplicates → P4 (sign marks) · Close Strings → P2 (set of letters + sorted count multiset) · Bad Pairs → P5 (key `nums[i] − i`, count the complement) · 4Sum II → P1 on pair sums · Two-Letter Words → P1 + reverse-pair counting · Max Points → P2 (reduced slope) · Min Area Rectangle → P3 (look up the opposite corners)
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Contains Duplicate II</summary>

**Idea.** Worked P1, remembering the past. Keep the **latest** index of each value in a map. For `nums[i]`, the nearest earlier copy is the latest one, so one lookup decides whether some copy is within `k`. Then overwrite the index, since every future copy will be nearer to `i` than to the older ones.

```go
func containsNearbyDuplicate(nums []int, k int) bool {
	lastIndex := map[int]int{} // value -> the latest index where it appeared
	for i, x := range nums {
		if j, ok := lastIndex[x]; ok && i-j <= k { // the nearest earlier copy is the latest one
			return true
		}
		lastIndex[x] = i // overwrite: a later copy is always nearer
	}
	return false
}
```

**Complexity:** O(n) expected time, O(n) space.

**Trap:** Store the latest index, not the first: with `[1, 0, 1, 1], k = 1`, the first index of 1 is too far from index 3, but the latest (index 2) is in range. `k = 0` can never be true, because the two indices must differ.

</details>

<details><summary>Solution 2 · Isomorphic Strings</summary>

**Idea.** The canonical key from §2: replace each character by the index where it first appeared, so `"egg"` and `"add"` both become `[0, 1, 1]`. Two strings are isomorphic exactly when their keys are equal. Compare the keys position by position as you build them. Storing `index + 1` lets 0 mean "not seen yet".

```go
func isIsomorphic(s string, t string) bool {
	// Canonical key (§2): replace each character by where it first appeared. Isomorphic strings
	// have the same key. first[c] = 1 + index of c's first appearance; 0 = not seen yet.
	var firstS, firstT [128]int // both strings are ASCII
	for i := 0; i < len(s); i++ {
		a, b := s[i], t[i]
		if firstS[a] == 0 {
			firstS[a] = i + 1
		}
		if firstT[b] == 0 {
			firstT[b] = i + 1
		}
		if firstS[a] != firstT[b] { // the two keys differ at position i
			return false
		}
	}
	return true
}
```

**Complexity:** O(n) time, O(1) space (two arrays of 128).

**Trap:** The mapping must be one-to-one in **both** directions. A single map `s → t` accepts `"badc"` / `"baba"`, because it never notices that `a` and `c` both go to `a`. The key comparison checks both directions at once.

</details>

<details><summary>Solution 3 · Find All Duplicates in an Array</summary>

**Idea.** The values are in `[1, n]`, so the array can be its own "seen" table (§4). Value `v` has home slot `v − 1`; mark "v seen" by making that slot negative. When you meet `v` and its home slot is already negative, `v` is a duplicate. The absolute value recovers the original value of a slot that was already marked.

```go
func findDuplicates(nums []int) []int {
	result := []int{}
	for _, x := range nums {
		v := max(x, -x) // the original value, even if this slot was already marked
		if nums[v-1] < 0 {
			result = append(result, v) // v's home slot is marked: v was seen before
		} else {
			nums[v-1] = -nums[v-1] // mark "v seen" by making its home slot negative
		}
	}
	return result
}
```

**Complexity:** O(n) time, O(1) extra space (the output list doesn't count).

**Trap:** Take the absolute value of `x` first: the current slot may already have been negated by an earlier value, and a negative index panics. (Go has no built-in `abs` for integers; `max(x, -x)` does it.) Each value appears at most twice, so each duplicate is reported exactly once. This changes the input; say so in an interview.

</details>

<details><summary>Solution 4 · Determine if Two Strings Are Close</summary>

**Idea.** Find what the two operations can't change. Swapping two characters changes no counts. Relabelling every `a` as `b` and every `b` as `a` swaps two counts but doesn't change the **set** of letters or the **multiset** of counts. So both must match, and that is also enough. The sorted count array is a canonical key for the multiset (§2).

```go
func closeStrings(word1 string, word2 string) bool {
	if len(word1) != len(word2) {
		return false
	}
	var count1, count2 [26]int
	for i := range len(word1) {
		count1[word1[i]-'a']++
		count2[word2[i]-'a']++
	}
	for i := range count1 {
		if (count1[i] == 0) != (count2[i] == 0) { // the SET of letters must match
			return false
		}
	}
	slices.Sort(count1[:]) // the multiset of counts must match:
	slices.Sort(count2[:]) // sorting makes it a canonical key
	return count1 == count2
}
```

**Complexity:** O(n) time, O(1) space (sorting 26 numbers).

**Trap:** Checking only the sorted counts isn't enough: `"uau"` and `"ssx"` have counts `{1, 2}` each, but no operation can create a letter that isn't there. Check the set of letters too, and the lengths first.

</details>

<details><summary>Solution 5 · Count Number of Bad Pairs</summary>

**Idea.** Count by a derived key (§5). A pair is good when `j − i == nums[j] − nums[i]`, which rearranges to `nums[i] − i == nums[j] − j`. So good pairs share the key `nums[i] − i`. Count them with a map, the way Two Sum counts complements, then subtract from all `n(n − 1)/2` pairs.

```go
func countBadPairs(nums []int) int64 {
	// Good pair: j - i == nums[j] - nums[i], i.e. nums[i] - i == nums[j] - j. Count by that key.
	countOfKey := map[int]int{} // nums[i] - i -> how many earlier i have it
	good := 0
	for j, x := range nums {
		good += countOfKey[x-j] // every earlier index with this key pairs well with j
		countOfKey[x-j]++
	}
	n := len(nums)
	return int64(n*(n-1)/2 - good) // all pairs minus the good ones
}
```

**Complexity:** O(n) expected time, O(n) space.

**Trap:** With n = 10⁵ there are about 5·10⁹ pairs, more than 32 bits can hold. Go's `int` is fine, and LeetCode's signature asks for an `int64`, so convert once at the end. Test `[1, 2, 3, 4, 5]` → 0 (all good).

</details>

<details><summary>Solution 6 · 4Sum II</summary>

**Idea.** Two Sum on pair sums. Count every `a + b` from the first two arrays in a map: n² entries. Then for every `c + d` from the last two arrays, look up how many first-half pairs equal `−(c + d)`. That's 2 · n² work instead of n⁴.

```go
func fourSumCount(nums1 []int, nums2 []int, nums3 []int, nums4 []int) int {
	countOfSum := map[int]int{} // a + b -> how many (i, j) pairs give it
	for _, a := range nums1 {
		for _, b := range nums2 {
			countOfSum[a+b]++
		}
	}
	count := 0
	for _, c := range nums3 {
		for _, d := range nums4 {
			count += countOfSum[-(c + d)] // pairs that cancel c + d; 0 if there are none
		}
	}
	return count
}
```

**Complexity:** O(n²) expected time, O(n²) space.

**Trap:** Add the **count** from the map, not 1: many `(a, b)` pairs can share a sum. With all zeros and n = 200 the answer is 200⁴ = 1.6·10⁹.

</details>

<details><summary>Solution 7 · Longest Palindrome by Concatenating Two Letter Words</summary>

**Idea.** Pair each word with its reverse, Two Sum style: if the reverse is waiting unpaired, the two go on opposite ends of the palindrome (+4 letters); otherwise this word waits. At the end, one leftover word with equal letters, like `"gg"`, can sit in the middle (+2). A 26 × 26 array replaces the map.

```go
func longestPalindrome(words []string) int {
	var waiting [26][26]int // waiting[a][b] = unpaired copies of the word "ab"
	length := 0
	for _, w := range words {
		a, b := w[0]-'a', w[1]-'a'
		if waiting[b][a] > 0 { // its reverse is waiting: pair them, one at each end
			waiting[b][a]--
			length += 4
		} else {
			waiting[a][b]++ // wait for a partner
		}
	}
	for c := range waiting {
		if waiting[c][c] > 0 { // a leftover word like "gg" can sit alone in the middle
			length += 2
			break // there is only one middle
		}
	}
	return length
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** `"gg"` is its own reverse, so two copies pair up and a third can be the middle: `["gg", "gg", "gg"]` → 6. Only **one** middle word is allowed, hence the `break`. Test `["ab"]` → 0.

</details>

<details><summary>Solution Stretch 1 · Max Points on a Line</summary>

**Idea.** Fix a point `i`. Every other point lies on a line through `i`, decided by the direction `(dy, dx)`. Reduce the direction by its gcd and give it a fixed sign, so all points on the same line get the same key (§2). The largest count for one key, plus `i` itself, is the best line through `i`. Only points after `i` are needed: the best line is found from its first point.

```go
func maxPoints(points [][]int) int {
	type Direction struct{ dy, dx int } // compared by value: a safe map key
	best := 1                           // a single point is on a line
	for i, p := range points {
		countOf := map[Direction]int{} // direction from point i -> points that way
		for _, q := range points[i+1:] {
			dy, dx := q[1]-p[1], q[0]-p[0]
			g := gcd(dy, dx) // never 0: the points are distinct
			d := Direction{dy / g, dx / g}
			if d.dx < 0 || (d.dx == 0 && d.dy < 0) { // fixed sign: (-1, -2) and (1, 2) are one line
				d = Direction{-d.dy, -d.dx}
			}
			countOf[d]++
			best = max(best, countOf[d]+1) // + 1 for point i itself
		}
	}
	return best
}

func gcd(a, b int) int {
	if b == 0 {
		return max(a, -a)
	}
	return gcd(b, a%b)
}
```

**Complexity:** O(n² log C) time (gcd on coordinates up to C), O(n) space per fixed point.

**Trap:** Never use a `double` slope: rounding can make two equal slopes differ, and vertical lines divide by zero. Without the sign fix, `(1, 2)` and `(−1, −2)` count as different lines. Test vertical and horizontal lines, and a single point (answer 1).

</details>

<details><summary>Solution Stretch 2 · Minimum Area Rectangle</summary>

**Idea.** Put every point in a set for O(1) membership (like Worked P3). Treat every pair of points as the two **opposite** corners of a rectangle with sides parallel to the axes. That needs different x and different y; then the other two corners are `(x1, y2)` and `(x2, y1)`. If both are present, it's a rectangle.

```go
func minAreaRect(points [][]int) int {
	type Point struct{ x, y int } // compared by value: a safe map key
	present := map[Point]bool{}
	for _, p := range points {
		present[Point{p[0], p[1]}] = true
	}
	best := math.MaxInt
	for i, p := range points {
		for _, q := range points[i+1:] {
			x1, y1, x2, y2 := p[0], p[1], q[0], q[1]
			if x1 == x2 || y1 == y2 { // can't be opposite corners
				continue
			}
			if present[Point{x1, y2}] && present[Point{x2, y1}] { // the other two corners
				width, height := max(x1-x2, x2-x1), max(y1-y2, y2-y1)
				best = min(best, width*height)
			}
		}
	}
	if best == math.MaxInt { // no rectangle at all
		return 0
	}
	return best
}
```

**Complexity:** O(n²) expected time, O(n) space.

**Trap:** The points arrive as slices, which can't be map keys, so copy each one into a struct. Skip pairs on the same row or column, or every pair would look like a rectangle of area 0. Return 0, not `math.MaxInt`, when no rectangle exists.

</details>

---

## 11. Self-test

<details><summary>1. What is the load factor, and why does a table resize at a limit like 0.75?</summary>

The load factor is entries ÷ buckets, which is the average chain length. Keeping it below a constant keeps every operation O(1) expected. 0.75 balances memory against chain length; resizing roughly doubles the table, so the rehashing cost is amortised O(1) per insert.
</details>

<details><summary>2. Why is a hash map O(1) "expected" and not O(1) worst case?</summary>

The bound depends on keys spreading evenly over the buckets. Keys that collide (by bad luck, a poor hash function or adversarial input) can make one bucket long. Go's random seed makes a prepared attack impractical, but it doesn't change the theoretical worst case.
</details>

<details><summary>3. Give a canonical key for "two strings follow the same pattern" ("egg" and "add" yes, "foo" and "bar" no).</summary>

Replace each character by the index of its first appearance: "egg" → [0, 1, 1] and "add" → [0, 1, 1], while "foo" → [0, 1, 1] but "bar" → [0, 1, 2].
</details>

<details><summary>4. In First Missing Positive, why is the answer always in [1, n + 1]?</summary>

The n elements can occupy at most n of the values 1…n + 1, so at least one of those n + 1 values is missing.
</details>

<details><summary>5. You need, for each element, the number of earlier elements smaller than it. Hash map?</summary>

No. "Smaller than" needs order, which hashing destroys. That's a job for a sorted structure: merge sort (Ch 9) or a Fenwick tree (Ch 34).
</details>

---

## 12. Exit gate

Move on when you can:

* write `MyHashMap` (buckets, load factor, resize) from a blank file and match a built-in map on 100 000 random operations;
* explain why its operations are O(1) expected, and name two ways that guarantee breaks;
* write Two Sum, Group Anagrams (both keys), Longest Consecutive Sequence and First Missing Positive from blank files, each in under 10 minutes;
* for any canonical key you design, argue both directions;
* solve 6 of the 7 practice problems.
