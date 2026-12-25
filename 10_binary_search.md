# Chapter 10 — Binary Search: The Boundary Invariant

> **Part II** · Prerequisites: Ch 9
> **Problems:** 7 worked (1 ★) · 10 practice · 3 stretch

Most people learn binary search as three or four loop variants (`<` or `<=`? `mid` or `mid + 1`? return `lo` or `hi`?) and then fight off-by-one bugs forever. This chapter replaces all of them with **one template and one invariant**. Every variant then becomes a question about the *problem*, not the loop: *what is the predicate, and where are its boundaries?*

The second half is the part interviews actually test: **binary search on the answer.** You turn "find the minimum capacity / speed / largest sum" into "is this value good enough?".

---

## 1. Attempt first ★

> **[Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) (25 minutes).** Packages with `weights` (in this fixed order) must be shipped within `days` days. Each day, the ship loads packages in order until the next one would exceed its capacity. Return the **minimum capacity** that ships everything within `days`. (`n ≤ 5·10⁴`, `1 ≤ weights[i] ≤ 500`.)
>
> `weights = [1,2,3,4,5,6,7,8,9,10], days = 5` → 15.

---

## 2. From the brute force to the predicate

**Steps 1–4 of the protocol.** The answer is a capacity `c`. It's at least `max(w)`, because the heaviest package must fit, and at most `sum(w)`, which ships everything in one day. The brute force tries every `c` from the smallest upwards and simulates: O(n · sum), up to 5·10⁴ × 2.5·10⁷, hopeless.

**Step 5, the bottleneck:** the simulations for consecutive capacities are nearly identical, and we run hundreds of thousands of them. **Step 6, question 4:** *is something monotone?* Define

> `canShip(c)`: can everything be shipped within `days` days with capacity `c`?

* **Monotone:** if capacity `c` works, any `c′ > c` works too, because the same daily loads still fit. So over `c = max(w) … sum(w)` the answers look like **F F … F T T … T**, and we want the **first T**.
* **Checkable in O(n):** load greedily, putting each package on the current day until it doesn't fit, then starting a new day. This uses the fewest days possible: by a *stays-ahead* argument (Appendix D §6), after each day the greedy loader has shipped at least as many packages as any other valid schedule. So `canShip(c)` ⟺ greedy uses ≤ `days` days.

So the problem is now *find the boundary of a monotone predicate*. With a halving search, that takes about log₂(2.5·10⁷) ≈ 25 checks of O(n) each.

---

## 3. The template

> **Invariant:** `ok(lo)` is **false** and `ok(hi)` is **true**. The boundary, the first true, lies in `(lo, hi]`.
>
> While `hi − lo > 1`, test `mid` strictly between them and move whichever end has the same answer as `mid`. When `hi − lo = 1`, **`hi` is the first true and `lo` is the last false.**

```go
lo := /* a value where ok is false (or a virtual one just outside the range) */
hi := /* a value where ok is true  (or a virtual one just outside the range) */
for hi-lo > 1 {
	mid := lo + (hi-lo)/2 // lo < mid < hi, always
	if ok(mid) {
		hi = mid
	} else {
		lo = mid
	}
}
// hi = first value with ok true, lo = last value with ok false
```

**Why this is always right:**
* **The invariant holds at the start** by your choice of `lo` and `hi`, and is **maintained** because each branch moves the end that matches `mid`'s answer.
* **It terminates.** While `hi − lo ≥ 2`, `mid` lies strictly between them, so whichever end moves, the gap shrinks. No `mid + 1`, no special cases, no infinite loops.
* **`ok` is never evaluated at `lo` or `hi`**, only at values strictly between them. So `lo` and `hi` can be **virtual sentinels** that don't exist in the array (`−1` and `n`), and you never index out of bounds.
* **At the end** `hi = lo + 1`, with false at `lo` and true at `hi`: that's the boundary.

Choosing the sentinels is the only real decision, and it's a question about the *problem*: "what value is certainly bad?", "what value is certainly good?".

**The mirror orientation.** For "the *largest* value that works" (T T … T F F …), keep `ok(lo)` true and `ok(hi)` false, and return `lo`. It's the same template with the roles swapped. Both are "binary search for the boundary between two answers".

### Worked P3 · [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)

```go
func shipWithinDays(weights []int, days int) int {
	lo, hi := 0, 0
	for _, w := range weights {
		lo = max(lo, w)
		hi += w
	}
	lo-- // max(w) - 1 can't carry the heaviest package: certainly false
	// Invariant: canShip(lo) is false, canShip(hi) is true (capacity = total ships it all in one day).
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if canShip(weights, days, mid) {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

// Greedy: fill each day as far as possible. Only called with capacity >= max(w).
func canShip(weights []int, days, capacity int) bool {
	daysUsed, load := 1, 0
	for _, w := range weights {
		if load+w > capacity { // w doesn't fit today: start a new day
			daysUsed++
			load = 0
		}
		load += w
	}
	return daysUsed <= days
}
```

**O(n log(sum))**. Notice that `canShip` is only ever called with `mid > lo = max(w) − 1`, so every package fits on an empty ship and the greedy loop never gets stuck. **The sentinel choice guarantees the check's precondition.**

---

## 4. The classics, derived from the template

Every "standard" binary search is the template with a particular predicate on a sorted array. Use `lo = −1` (virtual false) and `hi = n` (virtual true):

| You want | Predicate `ok(i)` | Answer |
| :--- | :--- | :--- |
| First index with `a[i] ≥ x` (*lower bound*) | `a[i] >= x` | `hi` (`n` if none) |
| First index with `a[i] > x` (*upper bound*) | `a[i] > x` | `hi` |
| Last index with `a[i] ≤ x` | `a[i] > x` | `lo` (`−1` if none) |
| Number of elements equal to `x` | — | upper bound − lower bound |
| Is `x` present? | lower bound | `hi < n && a[hi] == x` |
| Insert position for `x` | lower bound | `hi` |

### Worked P1 · [Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/)

> Return `[first, last]`, the positions of `target` in a sorted array, or `[−1, −1]`, in O(log n).

```go
func searchRange(nums []int, target int) []int {
	first := firstIndexWhere(nums, func(x int) bool { return x >= target })
	if first == len(nums) || nums[first] != target {
		return []int{-1, -1}
	}
	afterLast := firstIndexWhere(nums, func(x int) bool { return x > target })
	return []int{first, afterLast - 1}
}

// First index i with ok(nums[i]); len(nums) if none.
func firstIndexWhere(nums []int, ok func(x int) bool) int {
	lo, hi := -1, len(nums) // virtual sentinels: false at -1, true at n
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if ok(nums[mid]) {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}
```

> **The library versions.** `i, found := slices.BinarySearch(a, x)` returns the lower bound: the *first* index with `a[i] >= x`, plus whether `x` is really there. Check `found` before you trust `a[i]`. `sort.Search(n, ok)` is this chapter's template as a function: the first `i` in `[0, n)` with `ok(i)` true, or `n` if there is none. Use them once you can write the loop yourself. The `TreeMap`'s `Ceiling` / `Floor` (Ch 4 §6) answer lower/upper-bound questions on a dynamic set.

---

## 5. Predicates that aren't "value ≥ x"

The template needs **some predicate on the index** that is false at `lo` and true at `hi`. It doesn't have to compare against a target value. The skill is **inventing that predicate**.

### Worked P2a · [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

> A sorted array of distinct values was rotated (`[0,1,2,4,5,6,7]` → `[4,5,6,7,0,1,2]`). Find the minimum in O(log n).

**Invent the predicate.** A rotated array is two increasing runs, and every value in the left run is larger than every value in the right run. The last element, `nums[n − 1]`, belongs to the right run and is its largest value. So

> `ok(i)`: `nums[i] ≤ nums[n − 1]`, which is true exactly on the right run: **F F F T T T**.

The first T is where the right run starts, and that's the minimum. (If the array wasn't rotated at all, every index is T and the first is 0. That's still correct.)

```go
func findMin(nums []int) int {
	n := len(nums)
	lo, hi := -1, n-1 // ok(n - 1) is trivially true
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if nums[mid] <= nums[n-1] {
			hi = mid
		} else {
			lo = mid
		}
	}
	return nums[hi]
}
```

*Search in Rotated Sorted Array* (practice) follows directly: find the minimum's index, which splits the array into two sorted runs, then run a lower-bound search on whichever run could contain the target.

### Worked P2b · [Find Peak Element: when the predicate isn't monotone](https://leetcode.com/problems/find-peak-element/)

> `nums[i] ≠ nums[i + 1]` for all `i`; imagine `nums[−1] = nums[n] = −∞`. Return the index of any **peak** (an element greater than both neighbours) in O(log n).

Try the predicate `ok(i)`: "`nums[i] > nums[i + 1]`", i.e. "the array goes down after `i`". It **isn't monotone**: on `[1, 3, 2, 4, 1]` it reads F T F T T.

But look at what the template's invariant actually gives you. At the end, `ok(lo)` is false and `ok(hi = lo + 1)` is true:
* `ok(lo)` false means `nums[lo] < nums[lo + 1] = nums[hi]`, so the array goes **up into** `hi`. (If `lo = −1`, that's the virtual −∞.)
* `ok(hi)` true means `nums[hi] > nums[hi + 1]`, so it goes **down after** `hi`. (If `hi = n − 1`, that's the other virtual −∞.)

**So `hi` is a peak.** The invariant holds at the start (`lo = −1` is virtually false, and `hi = n − 1` is virtually true), and each step keeps it.

```go
func findPeakElement(nums []int) int {
	lo, hi := -1, len(nums)-1 // false at lo: up into lo + 1; true at hi: down after hi
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2 // mid < hi <= n - 1, so nums[mid + 1] exists
		if nums[mid] > nums[mid+1] {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}
```

> **The deep fact about binary search.** It doesn't need monotonicity. **It finds *a* boundary between a false and a true whenever you can keep a false at one end and a true at the other**, much like the intermediate value theorem. Monotonicity only guarantees that the boundary is *unique*, which matters when you want "the first" or "the minimum". When any boundary will do (any peak), the invariant alone is enough.

---

## 6. Binary search on the answer: the method

Every "search on the answer" problem follows the same five steps. Write them down before coding:

1. **The answer space and sentinels.** What range can the answer possibly be in? Pick a value that's certainly bad and one that's certainly good.
2. **The predicate and its direction.** "Is `x` big enough?" (F…F T…T, return `hi`) or "is `x` small enough?" (T…T F…F, return `lo`).
3. **The monotonicity proof**, in one sentence: "if `x` works, `x + 1` works, because …". If you can't write it, the method doesn't apply.
4. **The check**, which is usually a greedy pass (with its own stays-ahead proof) or a counting pass.
5. **The cost:** log₂(range) × the cost of the check. The range can be 10¹⁸, which is only about 60 steps.

The practice set has five of these: Koko (speed), bouquets (days), Split Array (largest sum), the train speed problem, and the multiplication table. They differ only in steps 1, 2 and 4.

---

## 7. Searching values by counting

Sometimes the question is "find the k-th smallest" (or "find the duplicate") in a set that is too big, or too awkward, to sort. Search over **values** instead of positions, with a **counting** predicate.

### Worked P4a · [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)

> `nums` has n + 1 integers, each in `[1, n]`. One value appears more than once (possibly many times). Find it **without modifying the array, using O(1) extra space**.

The array can't be sorted (no modifying) and can't be hashed (no extra space). Search over the *value* instead:

> `ok(x)`: "more than `x` elements are ≤ `x`".

**Monotonicity proof.** Let `d` be the duplicate, appearing `k ≥ 2` times. There are n + 1 elements and n + 1 − (k − 1) = n − k + 2 distinct values, so exactly k − 2 values of `[1, n]` are missing.
* For `x < d`, every value ≤ x appears at most once, so at most x elements are ≤ x, and `ok(x)` is **false**.
* For `x ≥ d`, the values ≤ x that are present number at least x − (k − 2), and `d` contributes k − 1 *extra* copies, so the count is at least x − (k − 2) + (k − 1) = x + 1 > x, and `ok(x)` is **true**.

So the first true is exactly `d`.

```go
func findDuplicate(nums []int) int {
	lo, hi := 0, len(nums)-1 // values are in [1, n] with n = len(nums) - 1; ok(n) is true
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		atMost := 0
		for _, x := range nums {
			if x <= mid {
				atMost++
			}
		}
		if atMost > mid {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}
```

That's O(n log n) time and O(1) space. (Ch 13 gives an O(n) solution by viewing the array as a linked structure with a cycle.)

### Worked P4b · [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)

> In an n × n matrix whose rows and columns are each sorted ascending, find the k-th smallest element.

> `ok(v)`: "at least k cells are ≤ v". It's monotone in `v` (raising `v` only adds cells), and the first true is the answer.

**Why the answer is always an actual matrix value:** if the first true `v` weren't in the matrix, then exactly the same cells would be ≤ `v − 1`, so `ok(v − 1)` would be true too, contradicting "first".

**Counting the cells ≤ v in O(n), without binary-searching every row.** Start at the bottom-left corner. If that cell is ≤ v, then (because columns are sorted) the whole column above it is ≤ v as well: count them all and move right. Otherwise, that row is too big from this column onwards: move up. Each step moves right or up, so there are at most 2n steps.

```go
func kthSmallest(matrix [][]int, k int) int {
	n := len(matrix)
	lo, hi := matrix[0][0]-1, matrix[n-1][n-1] // ok(lo) false, ok(hi) true
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if countAtMost(matrix, mid) >= k {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

// Cells <= v, counted by walking a staircase from the bottom-left corner.
func countAtMost(matrix [][]int, v int) int {
	n := len(matrix)
	count, r, c := 0, n-1, 0
	for r >= 0 && c < n {
		if matrix[r][c] <= v {
			count += r + 1 // all of column c, rows 0..r, are <= v
			c++
		} else {
			r-- // row r is > v from column c onwards
		}
	}
	return count
}
```

**O(n log(range)).** The same shape solves Kth Smallest Number in Multiplication Table and Find K-th Smallest Pair Distance (practice and stretch): **search over the value; count how many are ≤ it.**

---

## 8. Searching over real numbers

### Worked P5 *(custom)* · Cube Root

> Return the real cube root of `x` (`|x| ≤ 10⁹`) to within 10⁻⁹.

`ok(m)`: "m³ ≥ x" is monotone in `m`. On reals there is no "adjacent" pair, so instead of looping until `hi − lo` is tiny, **run a fixed number of iterations**:

```go
func cubeRoot(x float64) float64 {
	lo, hi := min(-1.0, x), max(1.0, x) // the root lies between them
	for range 100 {                     // each step halves the interval
		mid := (lo + hi) / 2
		if mid*mid*mid >= x {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}
```

**Why a fixed count instead of `while (hi − lo > 1e-9)`?** For large magnitudes, two adjacent `double`s can be further apart than 10⁻⁹, so `hi − lo` might *never* get that small, and the loop never ends. 100 halvings shrink any starting interval by 2¹⁰⁰, which is far more precision than a `double` holds.

**Prefer integers when possible.** If the answer is really an integer, or the input has a fixed number of decimal places (Minimum Speed to Arrive on Time gives hours with two decimals), multiply everything by 100 and binary-search over integers. You avoid precision bugs entirely.

---

## 9. Where binary search breaks

| Situation | Why | What to do |
| :--- | :--- | :--- |
| You need *the first* boundary, but the predicate isn't monotone | There may be several F→T boundaries, and the template finds one of them | Prove monotonicity, or find a different predicate |
| **Duplicates in a rotated array** (Search in Rotated Sorted Array II) | When `nums[mid] == nums[n − 1]`, you can't tell which run `mid` is in. For `[1,1,1,0,1,1]` versus `[1,1,1,1,0,1]`, the probes look identical, so in the worst case every element must be inspected: **Ω(n)** | Shrink by one element when the comparison is ambiguous, and accept O(n) worst case |
| An "**exactly** k" predicate | "Exactly" isn't monotone | Search with "at least k", then check |
| The check is too slow | log(range) × check must fit the budget | A faster check (counting with a pointer instead of a scan) |
| A wrong sentinel | If `hi` isn't truly feasible, the answer comes back as `hi` silently | Prove both sentinels; return a "no answer" value when `hi` is virtual |
| Overflow inside the check | Products of two large values, past 9·10¹⁸ | Divide instead of multiplying, or cap the value early |

The rotated-with-duplicates row is a common interview follow-up. The expected answer is "it degrades to O(n) in the worst case, and here's the input that shows why."

---

## 10. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| Return the actual shipping schedule | Run the greedy once more at the final capacity |
| Many queries with different `days` | Each query is its own binary search, or precompute the answer for every `days` value |
| The median of two sorted arrays | Binary search on how many elements to take from the first array (stretch) |
| Find the boundary in an infinite or unknown-size array | Double `hi` until `ok(hi)` is true (*exponential search*), then search normally |
| "Binary search" on a tree, by powers of two | Binary lifting (Ch 36) |
| The minimum of a unimodal function | Binary search on the sign of `f(x + 1) − f(x)` |

---

## 11. Recognition

**Signals:**
* A **sorted** array, or a structure that is sorted piecewise (rotated, a sorted matrix).
* An explicit **O(log n)** requirement.
* "**Minimum** X such that …" or "**maximum** X such that …", where checking a single X is easy. That includes "minimise the maximum" and "maximise the minimum".
* The **k-th smallest** of a large implicit set (all pairs, a multiplication table) where counting "how many are ≤ v" is easy.
* An answer range that's huge (up to 10⁹–10¹⁸) while the check is O(n).

**False friends:**
* "Minimise the **sum** / total cost" is usually DP or greedy. Feasibility of "total ≤ X" is monotone, but checking it is as hard as the original problem.
* "**Exactly** k …": not monotone as stated (§9).
* "Find any index with property P": only works if you can maintain a false at one end and a true at the other (§5).

---

## 12. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Mixing loop styles (`lo <= hi`, `lo < hi`, `mid + 1`, …) | One template: `while (hi − lo > 1)`, and move the end that matches |
| `(lo + hi) / 2` overflowing | `lo + (hi − lo) / 2`. Go's 64-bit `int` only overflows here for limits near ±9·10¹⁸, but it's the habit interviewers look for, and in Java or C++ it's a real bug |
| Evaluating `ok` at a sentinel | Impossible with the template; `mid` is always strictly inside |
| A sentinel that isn't actually feasible / infeasible | Prove it, or make it virtual and handle "none" |
| Trusting the index from `slices.BinarySearch` without checking `found` | It's only where the value *would* go; check `found` first |
| `while (hi − lo > eps)` on doubles | A fixed number of iterations |
| 32-bit overflow in the check (sum of hours) | Go's `int` is 64-bit; in Java or C++ use a 64-bit type |

---

## 13. Practice

1. **[Search Insert Position](https://leetcode.com/problems/search-insert-position/)** *(Easy)*
2. **[Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/)** *(Medium)*
3. **[Single Element in a Sorted Array](https://leetcode.com/problems/single-element-in-a-sorted-array/)** *(Medium)*
4. **[Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)** *(Medium)*
5. **[Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/)** *(Medium)*
6. **[Minimum Number of Days to Make m Bouquets](https://leetcode.com/problems/minimum-number-of-days-to-make-m-bouquets/)** *(Medium)*
7. **[Search in Rotated Sorted Array II](https://leetcode.com/problems/search-in-rotated-sorted-array-ii/)** *(Medium)*
8. **[Minimum Speed to Arrive on Time](https://leetcode.com/problems/minimum-speed-to-arrive-on-time/)** *(Medium)*
9. **[Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/)** *(Hard)*
10. **[Kth Smallest Number in Multiplication Table](https://leetcode.com/problems/kth-smallest-number-in-multiplication-table/)** *(Hard)*

**Stretch:** **[Find K-th Smallest Pair Distance](https://leetcode.com/problems/find-k-th-smallest-pair-distance/)** *(Hard)* · **[Maximum Running Time of N Computers](https://leetcode.com/problems/maximum-running-time-of-n-computers/)** *(Hard)* · **[Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/)** *(Hard)*

<details><summary>Nudges</summary>

1. Insert Position: the lower bound (§4).
2. 2D Matrix: the rows laid end to end form one sorted array; index `i` is cell `(i / cols, i % cols)`.
3. Single Element: before the single element, pairs start at even indices; after it, at odd ones. Predicate on even `i`: `nums[i] != nums[i + 1]`.
4. Rotated: find the minimum's index (§5), then search the run that could contain the target.
5. Koko: "can she finish at speed s?" Hours per pile is `ceil(p / s)`. The sum of the hours can reach 10¹³.
6. Bouquets: "can we make m bouquets by day d?" Scan for runs of bloomed flowers. If m · k > n it's impossible: return −1 before searching.
7. Rotated II: when `nums[mid] == nums[hi]`, you can't decide, so shrink `hi` by one. Explain why the worst case is O(n).
8. Train speed: the time is a sum of `ceil` values plus the exact last leg. Compare against `hour` exactly, e.g. scale by 100. What upper bound on the speed is safe?
9. Split Array: Ship Packages in disguise. The parts must be contiguous and there must be exactly k of them; why is "at most k" equivalent?
10. Multiplication Table: count the entries ≤ v row by row: `min(v / i, n)` in row i.
11. Stretch, Pair Distance: sort, then count the pairs with distance ≤ d using a pointer that only moves forward (Ch 2 §3).
12. Stretch, Running Time: "can all n computers run for T minutes?" Each battery contributes `min(battery, T)`. Feasible iff the sum ≥ n · T.
13. Stretch, Median: binary-search on how many elements `i` to take from the shorter array, so that the left halves of both arrays together hold half the elements, and every left element is ≤ every right element.
</details>

<details><summary>Key</summary>

Insert Position → P1 · 2D Matrix → P1 on a flattened index · Single Element → P2 (pair-parity predicate) · Rotated → P2 then P1 · Koko → P3 · Bouquets → P3 · Rotated II → where P2 breaks (§9) · Train Speed → P3 with exact arithmetic (§8) · Split Array → P3 + greedy check · Multiplication Table → P4 · Pair Distance → P4 + a forward-only pointer count · Running Time → P3 with a clever check · Median → P2 on a partition index
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Search Insert Position</summary>

**Idea.** The insert position is the lower bound from §4: the first index with `nums[i] >= target`. If the target is present, that's its index; if not, it's where it would go. Use the virtual sentinels `lo = −1` (false) and `hi = n` (true).

```go
func searchInsert(nums []int, target int) int {
	lo, hi := -1, len(nums) // virtual sentinels: false at -1, true at n
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if nums[mid] >= target {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi // first index with nums[i] >= target
}
```

**Complexity:** O(log n) time, O(1) space.

**Trap:** A target bigger than everything must return `n`, and the virtual `hi = n` gives that for free. Test a target smaller than all (0), bigger than all (`n`) and a one-element array.

</details>

<details><summary>Solution 2 · Search a 2D Matrix</summary>

**Idea.** Each row starts above the end of the row before it, so the rows laid end to end form one sorted array of `rows · cols` cells. Run P1's lower bound on that imaginary array: index `i` is the cell `(i / cols, i % cols)`. Then check whether the cell found holds the target.

```go
func searchMatrix(matrix [][]int, target int) bool {
	rows, cols := len(matrix), len(matrix[0])
	lo, hi := -1, rows*cols // one sorted array of rows * cols cells
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if matrix[mid/cols][mid%cols] >= target { // index -> (row, col)
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi < rows*cols && matrix[hi/cols][hi%cols] == target
}
```

**Complexity:** O(log(m·n)) time, O(1) space.

**Trap:** Divide and take the remainder by `cols` (the row length), not by `rows`: it only shows up on non-square matrices, so test a 1×n and an n×1 matrix. Check `hi < rows * cols` before reading the cell, for a target bigger than everything.

</details>

<details><summary>Solution 3 · Single Element in a Sorted Array</summary>

**Idea.** Look at the array as pairs: pair `p` is the cells `(2p, 2p + 1)`. Before the single element, every pair holds two equal values. The single element sits at an even index and shifts everything after it by one, so from its pair onwards the two cells of a pair always differ: **F F F T T T**. The first T pair starts with the single element. The last pair is just the last cell; treat it as a virtual true.

```go
func singleNonDuplicate(nums []int) int {
	// Pair p = cells (2p, 2p + 1). Before the single element they match; from its pair on, they differ.
	lo, hi := -1, len(nums)/2 // pair n / 2 is only the last cell: a virtual true
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2 // mid < hi, so cell 2 * mid + 1 exists
		if nums[2*mid] != nums[2*mid+1] {
			hi = mid
		} else {
			lo = mid
		}
	}
	return nums[2*hi]
}
```

**Complexity:** O(log n) time, O(1) space.

**Trap:** Search over pair numbers (or only even indices), not over all indices: on odd indices the predicate means something else and isn't monotone. Test `[1]`, and the single element at the very start and at the very end.

</details>

<details><summary>Solution 4 · Search in Rotated Sorted Array</summary>

**Idea.** Two searches with the same template. First find where the minimum is (P2a): it splits the array into two sorted runs, `[0, start)` and `[start, n)`. Every value in the right run is `<= nums[n − 1]`, and every value in the left run is bigger. So a target `<= nums[n − 1]` can only be in the right run, and any other target only in the left run. Then run P1's lower bound on that one run.

```go
func search(nums []int, target int) int {
	n := len(nums)
	// 1. Where the minimum is (P2a): the first i with nums[i] <= nums[n - 1].
	lo, hi := -1, n-1
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if nums[mid] <= nums[n-1] {
			hi = mid
		} else {
			lo = mid
		}
	}
	start := hi
	// 2. The target can only be in the right run [start, n) if it's <= nums[n - 1], else in the left run [0, start).
	from, to := 0, start
	if target <= nums[n-1] {
		from, to = start, n
	}
	i := lowerBound(nums, from, to, target)
	if i < to && nums[i] == target {
		return i
	}
	return -1
}

// First index in [from, to) with nums[i] >= target; `to` if there is none.
func lowerBound(nums []int, from, to, target int) int {
	lo, hi := from-1, to
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if nums[mid] >= target {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}
```

**Complexity:** O(log n) time, O(1) space.

**Trap:** An array that wasn't rotated at all gives `start = 0` and an empty left run; the code still works because `lowerBound` on an empty range returns `to`. Check `i < to` before reading `nums[i]`. Test `[1]` with a missing target, and the target at index 0 and at `n − 1`.

</details>

<details><summary>Solution 5 · Koko Eating Bananas</summary>

**Idea.** P3's method. Predicate: "can she finish within `h` hours at speed `s`?" A pile of `p` takes `ceil(p / s)` hours, and a faster speed never takes more hours, so the answers look like F…F T…T and we want the first T. Speed 0 is certainly too slow (`lo`), and speed `max(piles)` certainly works (`hi`): one hour per pile, and `h ≥ n`.

```go
func minEatingSpeed(piles []int, h int) int {
	lo, hi := 0, slices.Max(piles) // speed 0: certainly too slow; speed max(p): one hour per pile, and h >= n
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if canFinish(piles, h, mid) {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

func canFinish(piles []int, h, speed int) bool {
	hours := 0 // up to 10^4 piles × 10^9 hours
	for _, p := range piles {
		hours += (p-1)/speed + 1 // ceil(p / speed), for p >= 1
	}
	return hours <= h
}
```

**Complexity:** O(n log(max pile)) time, O(1) space.

**Trap:** The total hours can reach 10⁴ piles × 10⁹ hours = 10¹³, past 32 bits (fine for Go's `int`). Round **up**: `p / s` alone gives a pile of 7 at speed 3 only 2 hours. Use `(p − 1) / s + 1` or `(p + s − 1) / s`. Test one pile `[10⁹]` with `h = 2` → 5·10⁸.

</details>

<details><summary>Solution 6 · Minimum Number of Days to Make m Bouquets</summary>

**Idea.** Predicate: "by day `d`, can we make `m` bouquets?" Waiting longer only opens more flowers, so it's monotone, and we want the first T. The check is a greedy scan: count runs of open flowers and cut a bouquet as soon as a run reaches `k`. Cutting early never hurts, because the flowers left over can only help later bouquets. Day 0 is certainly false (nothing has bloomed), and the last bloom day is certainly true **if** `m · k ≤ n`. So test that first.

```go
func minDays(bloomDay []int, m int, k int) int {
	if m*k > len(bloomDay) { // not enough flowers, whatever the day
		return -1
	}
	lo, hi := 0, slices.Max(bloomDay) // day 0: nothing has bloomed (bloomDay >= 1); last bloom: every flower is open
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if canMake(bloomDay, m, k, mid) {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

// Greedy: cut a bouquet as soon as k adjacent flowers are open.
func canMake(bloomDay []int, m, k, day int) bool {
	bouquets, run := 0, 0
	for _, d := range bloomDay {
		if d > day { // a closed flower breaks the run
			run = 0
			continue
		}
		run++
		if run == k {
			bouquets++
			run = 0
		}
	}
	return bouquets >= m
}
```

**Complexity:** O(n log(max day)) time, O(1) space.

**Trap:** `m · k` can reach 10⁶ × 10⁶ = 10¹², past 32 bits (fine for Go's `int`). If it's more than `n`, return −1 before searching; otherwise `hi` would not really be true and the search would return a wrong day.

</details>

<details><summary>Solution 7 · Search in Rotated Sorted Array II</summary>

**Idea.** With duplicates, P2a's predicate `nums[i] <= nums[n − 1]` can lie: a value equal to `nums[n − 1]` may also sit at the start of the left run, as in `[1, 1, 1, 0, 1, 1]`. The ambiguity comes only from tail values equal to `nums[0]`, so drop them one at a time (this is "shrink by one when you can't decide", §9). Afterwards every left-run value is bigger than the new last value, the predicate is monotone again, and Problem 4's two searches work on `nums[0, n)`.

```go
func search(nums []int, target int) bool {
	n := len(nums)
	// 1. Drop tail values equal to nums[0]: they make "which run is mid in?" undecidable. O(n) worst case.
	for n > 1 && nums[n-1] == nums[0] {
		n--
	}
	// 2. Now every left-run value is > nums[n - 1], so Problem 4 works on nums[:n].
	last := nums[n-1]
	lo, hi := -1, n-1
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if nums[mid] <= last {
			hi = mid
		} else {
			lo = mid
		}
	}
	start := hi // where the right run (the minimum) begins
	from, to := 0, start
	if target <= last {
		from, to = start, n
	}
	i := lowerBound(nums, from, to, target)
	return i < to && nums[i] == target
}

// First index in [from, to) with nums[i] >= target; `to` if there is none.
func lowerBound(nums []int, from, to, target int) int {
	lo, hi := from-1, to
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if nums[mid] >= target {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}
```

**Complexity:** O(log n) on typical input, but **O(n) in the worst case** (`[1, 1, 1, …, 1, 0, 1]`): when almost all values are equal, no probe can tell the two runs apart, so some step has to look at elements one by one.

**Trap:** The dropped tail values are equal to `nums[0]`, so a target equal to them is still found at index 0. Test an array of all equal values, `[1, 0, 1, 1, 1]` with target 0, and a target that's missing.

</details>

<details><summary>Solution 8 · Minimum Speed to Arrive on Time</summary>

**Idea.** Predicate: "at speed `s`, do we arrive within `hour`?" A faster train never arrives later, so it's monotone; we want the first T. Every train except the last takes `ceil(d / s)` whole hours (you wait for the next departure), and the last takes exactly `d / s`. To avoid `double` trouble (§8), `hour` has at most two decimals, so work in hundredths: multiply both sides of `whole + last / s ≤ hour` by `100 · s` and everything is an integer. The problem promises the answer is at most 10⁷, so if speed 10⁷ fails there is no answer.

```go
func minSpeedOnTime(dist []int, hour float64) int {
	hundredths := int(math.Round(hour * 100)) // exact: hour has at most two decimals
	lo, hi := 0, 10_000_000                   // speed 0: never arrives; 10^7: the promised bound
	if !canArrive(dist, hundredths, hi) {     // even the fastest allowed speed is too slow
		return -1
	}
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if canArrive(dist, hundredths, mid) {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

// Is wholeHours + last / speed <= hundredths / 100? Multiply both sides by 100 · speed: all integers.
func canArrive(dist []int, hundredths, speed int) bool {
	last := len(dist) - 1
	wholeHours := 0
	for _, d := range dist[:last] {
		wholeHours += (d-1)/speed + 1 // ceil: wait for the next hour
	}
	return 100*(wholeHours*speed+dist[last]) <= hundredths*speed // up to ~10^18: just fits
}
```

**Complexity:** O(n log(10⁷)) time, O(1) space.

**Trap:** `hour * 100` is not exact in `float64` (2.7 × 100 = 270.00000000000003), so round it with `math.Round` before using it. The products reach about 10¹⁸ (`hundredths · speed`), which just fits in a 64-bit `int`. Test `hour = 1.9` with 3 trains (−1: the first two trains alone take 2 hours) and `[1, 1, 100000]` with `hour = 2.01` (answer 10⁷).

</details>

<details><summary>Solution 9 · Split Array Largest Sum</summary>

**Idea.** This is Ship Packages (P3) in disguise: the parts are the days and the largest part sum is the capacity. Predicate: "can we split into **at most** k parts with every part sum ≤ `limit`?", checked by the same greedy fill. "At most k" is the same as "exactly k", because any part with two or more elements can be split again without making any sum bigger (and k ≤ n). `max − 1` is certainly too small, and the total is certainly enough.

```go
func splitArray(nums []int, k int) int {
	lo, hi := 0, 0
	for _, x := range nums {
		lo = max(lo, x)
		hi += x
	}
	lo-- // below the largest element: certainly false
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if partsNeeded(nums, mid) <= k {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

// Greedy: the fewest contiguous parts with every part sum <= limit (limit >= the largest element).
func partsNeeded(nums []int, limit int) int {
	parts, sum := 1, 0
	for _, x := range nums {
		if sum+x > limit { // x doesn't fit: start a new part
			parts++
			sum = 0
		}
		sum += x
	}
	return parts
}
```

**Complexity:** O(n log(sum)) time, O(1) space.

**Trap:** The values can be 0, so `lo = max − 1` can be −1. That's fine: `mid` is always strictly inside, and an all-zero array returns 0 without entering the loop. Test `k = n` (answer = the largest element) and `k = 1` (answer = the total).

</details>

<details><summary>Solution 10 · Kth Smallest Number in Multiplication Table</summary>

**Idea.** P4b's shape: search over the **value** `v` with the predicate "at least k entries are ≤ v". Raising `v` only adds entries, so it's monotone, and the first T is the answer (it's always a real table entry, for the same reason as in P4b). Counting is easy row by row: row `i` holds `i, 2i, …, n·i`, so `min(v / i, n)` of its entries are ≤ v.

```go
func findKthNumber(m int, n int, k int) int {
	lo, hi := 0, m*n // count(0) = 0 < k; count(m·n) = m·n >= k
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if countAtMost(m, n, mid) >= k {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

// Entries <= v: row i holds i, 2i, ..., n·i, so min(v / i, n) of them.
func countAtMost(m, n, v int) int {
	count := 0
	for i := 1; i <= m; i++ {
		count += min(v/i, n)
	}
	return count
}
```

**Complexity:** O(m log(m·n)) time, O(1) space.

**Trap:** Cap each row's count at `n` with `min(v / i, n)`: without the cap, the small rows count entries that aren't in the table. Test `k = 1` (answer 1) and `k = m · n` (answer `m · n`).

</details>

<details><summary>Solution Stretch 1 · Find K-th Smallest Pair Distance</summary>

**Idea.** Search over the distance `d` with the predicate "at least k pairs have distance ≤ d" (P4b again). After sorting, count those pairs with a pointer that only moves forward: for each right end `j`, the partners within `d` are `a[l..j−1]`, and as `j` grows, `l` never has to move back (Ch 2 §3). So each check is O(n).

```go
func smallestDistancePair(nums []int, k int) int {
	a := slices.Clone(nums)
	slices.Sort(a)
	lo, hi := -1, a[len(a)-1]-a[0] // no pair is <= -1 apart; every pair is <= max - min apart
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if pairsAtMost(a, mid) >= k {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi
}

// Pairs i < j with a[j] - a[i] <= d. As j grows, l only moves right.
func pairsAtMost(a []int, d int) int {
	count, l := 0, 0
	for j := range a {
		for a[j]-a[l] > d {
			l++
		}
		count += j - l // partners a[l..j-1] are all within d of a[j]
	}
	return count
}
```

**Complexity:** O(n log n + n log(max − min)) time, O(n) for the sorted copy.

**Trap:** `lo = −1` is the certainly-false end: distance 0 can be a real answer (equal values), so `lo` can't be 0. Test `[1, 1, 1]` (answer 0).

</details>

<details><summary>Solution Stretch 2 · Maximum Running Time of N Computers</summary>

**Idea.** We want the **largest** `T` that works, so use the mirror orientation: `canRun(lo)` true, `canRun(hi)` false, return `lo`. Check: one battery can never give more than `T` minutes, because it can't power two computers at the same moment. So a battery is worth `min(battery, T)`, and `T` works exactly when those add up to at least `n · T` (swapping batteries is free, so the minutes can be shared out). `T = 0` always works, and `T = total / n + 1` never does.

```go
func maxRunTime(n int, batteries []int) int64 {
	total := 0
	for _, b := range batteries { // up to 10^5 · 10^9
		total += b
	}
	lo, hi := 0, total/n+1 // T = 0 always works; T > total / n never does
	// Mirror orientation: canRun(lo) is true, canRun(hi) is false. We want the LAST true.
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if canRun(n, batteries, mid) {
			lo = mid
		} else {
			hi = mid
		}
	}
	return int64(lo)
}

// One battery can't power two computers at once, so it gives at most T minutes.
func canRun(n int, batteries []int, T int) bool {
	usable := 0
	for _, b := range batteries {
		usable += min(b, T)
	}
	return usable >= n*T
}
```

**Complexity:** O(m log(total / n)) time for m batteries, O(1) space.

**Trap:** The total can reach 10⁵ × 10⁹ = 10¹⁴, past 32 bits, which is why LeetCode asks for an `int64`. Without the `min(battery, T)` cap, one huge battery looks like it could run every computer, as in `n = 2`, `[1000, 1]` → 1, not 500.

</details>

<details><summary>Solution Stretch 3 · Median of Two Sorted Arrays</summary>

**Idea.** The median splits all the values into a left half and a right half. Take `i` elements from the shorter array `a` and `half − i` from `b` for the left half. The split is right when every left element is ≤ every right element. Predicate on `i` (P2-style, on a partition index): `ok(i)` = "`a[i] >= b[half − i − 1]`", meaning we've taken enough from `a`. As `i` grows, `a[i]` grows and `b[half − i − 1]` shrinks, so it's F…F T…T. At the first T, `ok(i)` gives `b`'s left ≤ `a`'s right, and `ok(i − 1)` being false gives `a`'s left < `b`'s right: the split is valid.

```go
func findMedianSortedArrays(nums1 []int, nums2 []int) float64 {
	a, b := nums1, nums2
	if len(a) > len(b) { // search the shorter one
		a, b = b, a
	}
	m, n := len(a), len(b)
	half := (m + n + 1) / 2 // the left half gets the extra one when odd
	// Take i from a and half - i from b. ok(i): a[i] >= b[half - i - 1], "taken enough from a". F..F T..T
	lo, hi := -1, m // ok(m) is true: nothing left in a to take
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2 // mid < m and half - mid >= 1, so both cells exist
		if a[mid] >= b[half-mid-1] {
			hi = mid
		} else {
			lo = mid
		}
	}
	i, j := hi, half-hi
	leftMax, rightMin := math.MinInt, math.MaxInt
	if i > 0 {
		leftMax = max(leftMax, a[i-1])
	}
	if j > 0 {
		leftMax = max(leftMax, b[j-1])
	}
	if (m+n)%2 == 1 {
		return float64(leftMax)
	}
	if i < m {
		rightMin = min(rightMin, a[i])
	}
	if j < n {
		rightMin = min(rightMin, b[j])
	}
	return float64(leftMax+rightMin) / 2
}
```

**Complexity:** O(log(min(m, n))) time, O(1) space.

**Trap:** Search the **shorter** array, so that `j = half − i` is always between 0 and `n`. Empty sides of the split use `math.MinInt` / `math.MaxInt` stand-ins. Convert to `float64` before dividing by 2, not after. Test one empty array (`[]`, `[1]` → 1.0) and arrays that don't overlap (`[1, 2]`, `[3, 4]` → 2.5).

</details>

---

## 14. Self-test

<details><summary>1. State the template's invariant, and explain why `ok` is never called at `lo` or `hi`.</summary>

`ok(lo)` is false and `ok(hi)` is true. While `hi − lo ≥ 2`, `mid = lo + (hi − lo)/2` lies strictly between them, and `ok` is only ever called on `mid`.
</details>

<details><summary>2. You want the last index with a[i] ≤ x. Which predicate, and which end do you return?</summary>

The predicate `a[i] > x` (F…F T…T) with sentinels −1 and n. Return `lo`, the last false, which is −1 if none.
</details>

<details><summary>3. Why does Find Peak Element work even though its predicate isn't monotone?</summary>

The template maintains "false at `lo`, true at `hi`", and any adjacent (false, true) pair is a peak. Monotonicity is only needed to make the boundary unique.
</details>

<details><summary>4. Why must "minimum capacity" check functions use long sums in some problems?</summary>

The check sums up to n values of up to 10⁹ (or counts of hours), which can exceed 2.1·10⁹.
</details>

<details><summary>5. Give an input showing that a rotated array with duplicates can't always be searched in O(log n).</summary>

`[1,1,1,1,0,1,1]`, searching for 0: every probe sees 1 except at the single 0, which could be anywhere, so an algorithm must inspect the positions one by one in the worst case.
</details>

---

## 15. Exit gate

Move on when you can:

* write the template from memory and prove its invariant, termination and sentinel safety;
* derive lower bound, upper bound, rotated minimum and peak finding from the template, without looking anything up;
* run the five-step method (§6) on a new "minimum X such that" problem, *including* the monotonicity sentence;
* solve 8 of the 10 practice problems, each with one template and no off-by-one fixes after the first run.
