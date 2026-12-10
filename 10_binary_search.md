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

```java
long lo = /* a value where ok is false (or a virtual one just outside the range) */;
long hi = /* a value where ok is true  (or a virtual one just outside the range) */;
while (hi - lo > 1) {
    long mid = lo + (hi - lo) / 2;       // lo < mid < hi, always
    if (ok(mid)) hi = mid; else lo = mid;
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

```java
public int shipWithinDays(int[] weights, int days) {
    int lo = 0, hi = 0;
    for (int w : weights) {
        lo = Math.max(lo, w);
        hi += w;                                   // at most 5·10^4 · 500 = 2.5·10^7: fits in int
    }
    lo -= 1;                     // max(w) - 1 can't carry the heaviest package: certainly false
    // Invariant: canShip(lo) is false, canShip(hi) is true (capacity = total ships it all in one day).
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (canShip(weights, days, mid)) hi = mid; else lo = mid;
    }
    return hi;
}

// Greedy: fill each day as far as possible. Only called with capacity >= max(w).
private boolean canShip(int[] weights, int days, int capacity) {
    int daysUsed = 1, load = 0;
    for (int w : weights) {
        if (load + w > capacity) {                 // w doesn't fit today: start a new day
            daysUsed++;
            load = 0;
        }
        load += w;
    }
    return daysUsed <= days;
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

```java
public int[] searchRange(int[] nums, int target) {
    int first = firstIndexWhere(nums, target, true);      // first i with nums[i] >= target
    if (first == nums.length || nums[first] != target) return new int[] {-1, -1};
    int afterLast = firstIndexWhere(nums, target, false); // first i with nums[i] > target
    return new int[] {first, afterLast - 1};
}

// First index i with nums[i] >= target (orEqual) or nums[i] > target (!orEqual); nums.length if none.
private int firstIndexWhere(int[] nums, int target, boolean orEqual) {
    int lo = -1, hi = nums.length;                        // virtual sentinels: false at -1, true at n
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        boolean ok = orEqual ? nums[mid] >= target : nums[mid] > target;
        if (ok) hi = mid; else lo = mid;
    }
    return hi;
}
```

> **Don't use `Arrays.binarySearch` for boundaries.** With duplicates it returns *some* matching index, not the first; when the value is absent it returns `−(insertion point) − 1`. It's fine for "is it present?" on distinct values, and nothing else. `TreeMap.ceilingKey` / `floorKey` (Ch 4 §6) answer lower/upper-bound questions on a dynamic set.

---

## 5. Predicates that aren't "value ≥ x"

The template needs **some predicate on the index** that is false at `lo` and true at `hi`. It doesn't have to compare against a target value. The skill is **inventing that predicate**.

### Worked P2a · [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)

> A sorted array of distinct values was rotated (`[0,1,2,4,5,6,7]` → `[4,5,6,7,0,1,2]`). Find the minimum in O(log n).

**Invent the predicate.** A rotated array is two increasing runs, and every value in the left run is larger than every value in the right run. The last element, `nums[n − 1]`, belongs to the right run and is its largest value. So

> `ok(i)`: `nums[i] ≤ nums[n − 1]`, which is true exactly on the right run: **F F F T T T**.

The first T is where the right run starts, and that's the minimum. (If the array wasn't rotated at all, every index is T and the first is 0. That's still correct.)

```java
public int findMin(int[] nums) {
    int n = nums.length, lo = -1, hi = n - 1;      // ok(n - 1) is trivially true
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] <= nums[n - 1]) hi = mid; else lo = mid;
    }
    return nums[hi];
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

```java
public int findPeakElement(int[] nums) {
    int lo = -1, hi = nums.length - 1;    // false at lo: up into lo + 1; true at hi: down after hi
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;      // mid < hi <= n - 1, so nums[mid + 1] exists
        if (nums[mid] > nums[mid + 1]) hi = mid; else lo = mid;
    }
    return hi;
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

```java
public int findDuplicate(int[] nums) {
    int lo = 0, hi = nums.length - 1;      // values are in [1, n] with n = nums.length - 1; ok(n) is true
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        int atMost = 0;
        for (int x : nums) if (x <= mid) atMost++;
        if (atMost > mid) hi = mid; else lo = mid;
    }
    return hi;
}
```

That's O(n log n) time and O(1) space. (Ch 13 gives an O(n) solution by viewing the array as a linked structure with a cycle.)

### Worked P4b · [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)

> In an n × n matrix whose rows and columns are each sorted ascending, find the k-th smallest element.

> `ok(v)`: "at least k cells are ≤ v". It's monotone in `v` (raising `v` only adds cells), and the first true is the answer.

**Why the answer is always an actual matrix value:** if the first true `v` weren't in the matrix, then exactly the same cells would be ≤ `v − 1`, so `ok(v − 1)` would be true too, contradicting "first".

**Counting the cells ≤ v in O(n), without binary-searching every row.** Start at the bottom-left corner. If that cell is ≤ v, then (because columns are sorted) the whole column above it is ≤ v as well: count them all and move right. Otherwise, that row is too big from this column onwards: move up. Each step moves right or up, so there are at most 2n steps.

```java
public int kthSmallest(int[][] matrix, int k) {
    int n = matrix.length;
    // values are in [-1e9, 1e9], so hi - lo <= 2e9 + 1 still fits in int
    int lo = matrix[0][0] - 1, hi = matrix[n - 1][n - 1];      // ok(lo) false, ok(hi) true
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (countAtMost(matrix, mid) >= k) hi = mid; else lo = mid;
    }
    return hi;
}

// Cells <= v, counted by walking a staircase from the bottom-left corner.
private int countAtMost(int[][] matrix, int v) {
    int n = matrix.length, count = 0, r = n - 1, c = 0;
    while (r >= 0 && c < n) {
        if (matrix[r][c] <= v) {
            count += r + 1;            // all of column c, rows 0..r, are <= v
            c++;
        } else {
            r--;                       // row r is > v from column c onwards
        }
    }
    return count;
}
```

**O(n log(range)).** The same shape solves Kth Smallest Number in Multiplication Table and Find K-th Smallest Pair Distance (practice and stretch): **search over the value; count how many are ≤ it.**

---

## 8. Searching over real numbers

### Worked P5 *(custom)* · Cube Root

> Return the real cube root of `x` (`|x| ≤ 10⁹`) to within 10⁻⁹.

`ok(m)`: "m³ ≥ x" is monotone in `m`. On reals there is no "adjacent" pair, so instead of looping until `hi − lo` is tiny, **run a fixed number of iterations**:

```java
static double cubeRoot(double x) {
    double lo = Math.min(-1.0, x), hi = Math.max(1.0, x);    // the root lies between them
    for (int iter = 0; iter < 100; iter++) {                  // each step halves the interval
        double mid = (lo + hi) / 2;
        if (mid * mid * mid >= x) hi = mid; else lo = mid;
    }
    return hi;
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
| Overflow inside the check | Sums of up to n × 10⁹ | `long` in the check |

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
| `(lo + hi) / 2` overflowing | `lo + (hi − lo) / 2` when both are ≥ 0. When the range spans negatives and positives, `hi − lo` itself can overflow `int` (and so can the loop test `hi − lo > 1`): use `long lo, hi`, as in the §3 template |
| Evaluating `ok` at a sentinel | Impossible with the template; `mid` is always strictly inside |
| A sentinel that isn't actually feasible / infeasible | Prove it, or make it virtual and handle "none" |
| `Arrays.binarySearch` for first/last occurrence | Write the bound search |
| `while (hi − lo > eps)` on doubles | A fixed number of iterations |
| `int` overflow in the check (`sum of hours`) | `long` |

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
5. Koko: "can she finish at speed s?" Hours per pile is `ceil(p / s)`. Sum the hours in `long`.
6. Bouquets: "can we make m bouquets by day d?" Scan for runs of bloomed flowers. If m · k > n it's impossible: return −1 before searching.
7. Rotated II: when `nums[mid] == nums[hi]`, you can't decide, so shrink `hi` by one. Explain why the worst case is O(n).
8. Train speed: the time is a sum of `ceil` values plus the exact last leg. Compare against `hour` exactly, e.g. scale by 100. What upper bound on the speed is safe?
9. Split Array: Ship Packages in disguise. The parts must be contiguous and there must be exactly k of them; why is "at most k" equivalent?
10. Multiplication Table: count the entries ≤ v row by row: `min(v / i, n)` in row i.
11. Stretch, Pair Distance: sort, then count the pairs with distance ≤ d using a pointer that only moves forward (Ch 2 §3).
12. Stretch, Running Time: "can all n computers run for T minutes?" Each battery contributes `min(battery, T)`. Feasible iff the sum ≥ n · T. Use `long`.
13. Stretch, Median: binary-search on how many elements `i` to take from the shorter array, so that the left halves of both arrays together hold half the elements, and every left element is ≤ every right element.
</details>

<details><summary>Key</summary>

Insert Position → P1 · 2D Matrix → P1 on a flattened index · Single Element → P2 (pair-parity predicate) · Rotated → P2 then P1 · Koko → P3 · Bouquets → P3 · Rotated II → where P2 breaks (§9) · Train Speed → P3 with exact arithmetic (§8) · Split Array → P3 + greedy check · Multiplication Table → P4 · Pair Distance → P4 + a forward-only pointer count · Running Time → P3 with a clever check · Median → P2 on a partition index
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Search Insert Position</summary>

**Idea.** The insert position is the lower bound from §4: the first index with `nums[i] >= target`. If the target is present, that's its index; if not, it's where it would go. Use the virtual sentinels `lo = −1` (false) and `hi = n` (true).

```java
public int searchInsert(int[] nums, int target) {
    int lo = -1, hi = nums.length;               // virtual sentinels: false at -1, true at n
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] >= target) hi = mid; else lo = mid;
    }
    return hi;                                   // first index with nums[i] >= target
}
```

**Complexity:** O(log n) time, O(1) space.

**Trap:** A target bigger than everything must return `n`, and the virtual `hi = n` gives that for free. Test a target smaller than all (0), bigger than all (`n`) and a one-element array.

</details>

<details><summary>Solution 2 · Search a 2D Matrix</summary>

**Idea.** Each row starts above the end of the row before it, so the rows laid end to end form one sorted array of `rows · cols` cells. Run P1's lower bound on that imaginary array: index `i` is the cell `(i / cols, i % cols)`. Then check whether the cell found holds the target.

```java
public boolean searchMatrix(int[][] matrix, int target) {
    int rows = matrix.length, cols = matrix[0].length;
    int lo = -1, hi = rows * cols;               // one sorted array of rows * cols cells
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (matrix[mid / cols][mid % cols] >= target) hi = mid; else lo = mid;   // index -> (row, col)
    }
    return hi < rows * cols && matrix[hi / cols][hi % cols] == target;
}
```

**Complexity:** O(log(m·n)) time, O(1) space.

**Trap:** Divide and take the remainder by `cols` (the row length), not by `rows`: it only shows up on non-square matrices, so test a 1×n and an n×1 matrix. Check `hi < rows * cols` before reading the cell, for a target bigger than everything.

</details>

<details><summary>Solution 3 · Single Element in a Sorted Array</summary>

**Idea.** Look at the array as pairs: pair `p` is the cells `(2p, 2p + 1)`. Before the single element, every pair holds two equal values. The single element sits at an even index and shifts everything after it by one, so from its pair onwards the two cells of a pair always differ: **F F F T T T**. The first T pair starts with the single element. The last pair is just the last cell; treat it as a virtual true.

```java
public int singleNonDuplicate(int[] nums) {
    // Pair p = cells (2p, 2p + 1). Before the single element they match; from its pair on, they differ.
    int lo = -1, hi = nums.length / 2;           // pair n / 2 is only the last cell: a virtual true
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;            // mid < hi, so cell 2 * mid + 1 exists
        if (nums[2 * mid] != nums[2 * mid + 1]) hi = mid; else lo = mid;
    }
    return nums[2 * hi];
}
```

**Complexity:** O(log n) time, O(1) space.

**Trap:** Search over pair numbers (or only even indices), not over all indices: on odd indices the predicate means something else and isn't monotone. Test `[1]`, and the single element at the very start and at the very end.

</details>

<details><summary>Solution 4 · Search in Rotated Sorted Array</summary>

**Idea.** Two searches with the same template. First find where the minimum is (P2a): it splits the array into two sorted runs, `[0, start)` and `[start, n)`. Every value in the right run is `<= nums[n − 1]`, and every value in the left run is bigger. So a target `<= nums[n − 1]` can only be in the right run, and any other target only in the left run. Then run P1's lower bound on that one run.

```java
public int search(int[] nums, int target) {
    int n = nums.length;
    // 1. Where the minimum is (P2a): the first i with nums[i] <= nums[n - 1].
    int lo = -1, hi = n - 1;
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] <= nums[n - 1]) hi = mid; else lo = mid;
    }
    int start = hi;
    // 2. The target can only be in the right run [start, n) if it's <= nums[n - 1], else in the left run [0, start).
    boolean right = target <= nums[n - 1];
    int from = right ? start : 0, to = right ? n : start;
    int i = lowerBound(nums, from, to, target);
    return (i < to && nums[i] == target) ? i : -1;
}

// First index in [from, to) with nums[i] >= target; `to` if there is none.
private int lowerBound(int[] nums, int from, int to, int target) {
    int lo = from - 1, hi = to;
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] >= target) hi = mid; else lo = mid;
    }
    return hi;
}
```

**Complexity:** O(log n) time, O(1) space.

**Trap:** An array that wasn't rotated at all gives `start = 0` and an empty left run; the code still works because `lowerBound` on an empty range returns `to`. Check `i < to` before reading `nums[i]`. Test `[1]` with a missing target, and the target at index 0 and at `n − 1`.

</details>

<details><summary>Solution 5 · Koko Eating Bananas</summary>

**Idea.** P3's method. Predicate: "can she finish within `h` hours at speed `s`?" A pile of `p` takes `ceil(p / s)` hours, and a faster speed never takes more hours, so the answers look like F…F T…T and we want the first T. Speed 0 is certainly too slow (`lo`), and speed `max(piles)` certainly works (`hi`): one hour per pile, and `h ≥ n`.

```java
public int minEatingSpeed(int[] piles, int h) {
    int lo = 0, hi = 0;                          // speed 0: certainly too slow
    for (int p : piles) hi = Math.max(hi, p);    // speed max(p): one hour per pile, and h >= n
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (canFinish(piles, h, mid)) hi = mid; else lo = mid;
    }
    return hi;
}

private boolean canFinish(int[] piles, int h, int speed) {
    long hours = 0;                              // up to 10^4 piles × 10^9 hours: long
    for (int p : piles) hours += (p - 1) / speed + 1;   // ceil(p / speed), for p >= 1
    return hours <= h;
}
```

**Complexity:** O(n log(max pile)) time, O(1) space.

**Trap:** The total hours can reach 10⁴ piles × 10⁹ hours, so add them up in `long`. Write `ceil(p / s)` as `(p − 1) / s + 1`: the usual `(p + s − 1) / s` gets close to `int` overflow when both are near 10⁹. Test one pile `[10⁹]` with `h = 2` → 5·10⁸.

</details>

<details><summary>Solution 6 · Minimum Number of Days to Make m Bouquets</summary>

**Idea.** Predicate: "by day `d`, can we make `m` bouquets?" Waiting longer only opens more flowers, so it's monotone, and we want the first T. The check is a greedy scan: count runs of open flowers and cut a bouquet as soon as a run reaches `k`. Cutting early never hurts, because the flowers left over can only help later bouquets. Day 0 is certainly false (nothing has bloomed), and the last bloom day is certainly true **if** `m · k ≤ n`. So test that first.

```java
public int minDays(int[] bloomDay, int m, int k) {
    if ((long) m * k > bloomDay.length) return -1;   // not enough flowers, whatever the day
    int lo = 0, hi = 0;                          // day 0: nothing has bloomed (bloomDay >= 1)
    for (int d : bloomDay) hi = Math.max(hi, d); // by the last bloom, every flower is open
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (canMake(bloomDay, m, k, mid)) hi = mid; else lo = mid;
    }
    return hi;
}

// Greedy: cut a bouquet as soon as k adjacent flowers are open.
private boolean canMake(int[] bloomDay, int m, int k, int day) {
    int bouquets = 0, run = 0;
    for (int d : bloomDay) {
        if (d <= day) {
            run++;
            if (run == k) { bouquets++; run = 0; }
        } else {
            run = 0;                             // a closed flower breaks the run
        }
    }
    return bouquets >= m;
}
```

**Complexity:** O(n log(max day)) time, O(1) space.

**Trap:** `m · k` can reach 10⁶ × 10⁶ = 10¹², so compute it in `long` before comparing with `n`. If it's more than `n`, return −1 before searching; otherwise `hi` would not really be true and the search would return a wrong day.

</details>

<details><summary>Solution 7 · Search in Rotated Sorted Array II</summary>

**Idea.** With duplicates, P2a's predicate `nums[i] <= nums[n − 1]` can lie: a value equal to `nums[n − 1]` may also sit at the start of the left run, as in `[1, 1, 1, 0, 1, 1]`. The ambiguity comes only from tail values equal to `nums[0]`, so drop them one at a time (this is "shrink by one when you can't decide", §9). Afterwards every left-run value is bigger than the new last value, the predicate is monotone again, and Problem 4's two searches work on `nums[0, n)`.

```java
public boolean search(int[] nums, int target) {
    int n = nums.length;
    // 1. Drop tail values equal to nums[0]: they make "which run is mid in?" undecidable. O(n) worst case.
    while (n > 1 && nums[n - 1] == nums[0]) n--;
    // 2. Now every left-run value is > nums[n - 1], so Problem 4 works on nums[0, n).
    int last = nums[n - 1];
    int lo = -1, hi = n - 1;
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] <= last) hi = mid; else lo = mid;
    }
    int start = hi;                              // where the right run (the minimum) begins
    boolean right = target <= last;
    int from = right ? start : 0, to = right ? n : start;
    int i = lowerBound(nums, from, to, target);
    return i < to && nums[i] == target;
}

// First index in [from, to) with nums[i] >= target; `to` if there is none.
private int lowerBound(int[] nums, int from, int to, int target) {
    int lo = from - 1, hi = to;
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] >= target) hi = mid; else lo = mid;
    }
    return hi;
}
```

**Complexity:** O(log n) on typical input, but **O(n) in the worst case** (`[1, 1, 1, …, 1, 0, 1]`): when almost all values are equal, no probe can tell the two runs apart, so some step has to look at elements one by one.

**Trap:** The dropped tail values are equal to `nums[0]`, so a target equal to them is still found at index 0. Test an array of all equal values, `[1, 0, 1, 1, 1]` with target 0, and a target that's missing.

</details>

<details><summary>Solution 8 · Minimum Speed to Arrive on Time</summary>

**Idea.** Predicate: "at speed `s`, do we arrive within `hour`?" A faster train never arrives later, so it's monotone; we want the first T. Every train except the last takes `ceil(d / s)` whole hours (you wait for the next departure), and the last takes exactly `d / s`. To avoid `double` trouble (§8), `hour` has at most two decimals, so work in hundredths: multiply both sides of `whole + last / s ≤ hour` by `100 · s` and everything is an integer. The problem promises the answer is at most 10⁷, so if speed 10⁷ fails there is no answer.

```java
public int minSpeedOnTime(int[] dist, double hour) {
    long hundredths = Math.round(hour * 100);            // exact: hour has at most two decimals
    int lo = 0, hi = 10_000_000;                         // speed 0: never arrives; 10^7: the promised bound
    if (!canArrive(dist, hundredths, hi)) return -1;     // even the fastest allowed speed is too slow
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (canArrive(dist, hundredths, mid)) hi = mid; else lo = mid;
    }
    return hi;
}

// Is wholeHours + last / speed <= hundredths / 100? Multiply both sides by 100 · speed: all integers.
private boolean canArrive(int[] dist, long hundredths, int speed) {
    long wholeHours = 0;
    for (int i = 0; i < dist.length - 1; i++) wholeHours += (dist[i] - 1) / speed + 1;   // ceil: wait for the next hour
    long lhs = 100 * (wholeHours * speed + dist[dist.length - 1]);
    return lhs <= hundredths * speed;                    // up to ~10^18: long
}
```

**Complexity:** O(n log(10⁷)) time, O(1) space.

**Trap:** `hour * 100` is not exact in `double` (2.7 × 100 = 270.00000000000003), so round it with `Math.round` before using it. The products reach about 10¹⁸ (`hundredths · speed`), so use `long`. Test `hour = 1.9` with 3 trains (−1: the first two trains alone take 2 hours) and `[1, 1, 100000]` with `hour = 2.01` (answer 10⁷).

</details>

<details><summary>Solution 9 · Split Array Largest Sum</summary>

**Idea.** This is Ship Packages (P3) in disguise: the parts are the days and the largest part sum is the capacity. Predicate: "can we split into **at most** k parts with every part sum ≤ `limit`?", checked by the same greedy fill. "At most k" is the same as "exactly k", because any part with two or more elements can be split again without making any sum bigger (and k ≤ n). `max − 1` is certainly too small, and the total is certainly enough.

```java
public int splitArray(int[] nums, int k) {
    int lo = 0, hi = 0;
    for (int x : nums) { lo = Math.max(lo, x); hi += x; }   // sum <= 1000 · 10^6: fits in int
    lo -= 1;                                     // below the largest element: certainly false
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (partsNeeded(nums, mid) <= k) hi = mid; else lo = mid;
    }
    return hi;
}

// Greedy: the fewest contiguous parts with every part sum <= limit (limit >= the largest element).
private int partsNeeded(int[] nums, int limit) {
    int parts = 1, sum = 0;
    for (int x : nums) {
        if (sum + x > limit) {                   // x doesn't fit: start a new part
            parts++;
            sum = 0;
        }
        sum += x;
    }
    return parts;
}
```

**Complexity:** O(n log(sum)) time, O(1) space.

**Trap:** The values can be 0, so `lo = max − 1` can be −1. That's fine: `mid` is always strictly inside, and an all-zero array returns 0 without entering the loop. Test `k = n` (answer = the largest element) and `k = 1` (answer = the total).

</details>

<details><summary>Solution 10 · Kth Smallest Number in Multiplication Table</summary>

**Idea.** P4b's shape: search over the **value** `v` with the predicate "at least k entries are ≤ v". Raising `v` only adds entries, so it's monotone, and the first T is the answer (it's always a real table entry, for the same reason as in P4b). Counting is easy row by row: row `i` holds `i, 2i, …, n·i`, so `min(v / i, n)` of its entries are ≤ v.

```java
public int findKthNumber(int m, int n, int k) {
    int lo = 0, hi = m * n;                      // count(0) = 0 < k; count(m·n) = m·n >= k
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (countAtMost(m, n, mid) >= k) hi = mid; else lo = mid;
    }
    return hi;
}

// Entries <= v: row i holds i, 2i, ..., n·i, so min(v / i, n) of them.
private int countAtMost(int m, int n, int v) {
    int count = 0;
    for (int i = 1; i <= m; i++) count += Math.min(v / i, n);
    return count;
}
```

**Complexity:** O(m log(m·n)) time, O(1) space.

**Trap:** Cap each row's count at `n` with `min(v / i, n)`: without the cap, the small rows count entries that aren't in the table. `m · n` ≤ 9·10⁸ fits in `int`, and so does the count. Test `k = 1` (answer 1) and `k = m · n` (answer `m · n`).

</details>

<details><summary>Solution Stretch 1 · Find K-th Smallest Pair Distance</summary>

**Idea.** Search over the distance `d` with the predicate "at least k pairs have distance ≤ d" (P4b again). After sorting, count those pairs with a pointer that only moves forward: for each right end `j`, the partners within `d` are `a[l..j−1]`, and as `j` grows, `l` never has to move back (Ch 2 §3). So each check is O(n).

```java
public int smallestDistancePair(int[] nums, int k) {
    int[] a = nums.clone();
    Arrays.sort(a);
    int lo = -1, hi = a[a.length - 1] - a[0];    // no pair is <= -1 apart; every pair is <= max - min apart
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (pairsAtMost(a, mid) >= k) hi = mid; else lo = mid;
    }
    return hi;
}

// Pairs i < j with a[j] - a[i] <= d. As j grows, l only moves right.
private int pairsAtMost(int[] a, int d) {
    int count = 0;
    for (int l = 0, j = 0; j < a.length; j++) {
        while (a[j] - a[l] > d) l++;
        count += j - l;                          // partners a[l..j-1] are all within d of a[j]
    }
    return count;
}
```

**Complexity:** O(n log n + n log(max − min)) time, O(n) for the sorted copy.

**Trap:** `lo = −1` is the certainly-false end: distance 0 can be a real answer (equal values), so `lo` can't be 0. The pair count is at most n(n − 1)/2 ≈ 5·10⁷ for n = 10⁴, so `int` is fine. Test `[1, 1, 1]` (answer 0).

</details>

<details><summary>Solution Stretch 2 · Maximum Running Time of N Computers</summary>

**Idea.** We want the **largest** `T` that works, so use the mirror orientation: `canRun(lo)` true, `canRun(hi)` false, return `lo`. Check: one battery can never give more than `T` minutes, because it can't power two computers at the same moment. So a battery is worth `min(battery, T)`, and `T` works exactly when those add up to at least `n · T` (swapping batteries is free, so the minutes can be shared out). `T = 0` always works, and `T = total / n + 1` never does.

```java
public long maxRunTime(int n, int[] batteries) {
    long total = 0;
    for (int b : batteries) total += b;          // up to 10^5 · 10^9: long
    long lo = 0, hi = total / n + 1;             // T = 0 always works; T > total / n never does
    // Mirror orientation: canRun(lo) is true, canRun(hi) is false. We want the LAST true.
    while (hi - lo > 1) {
        long mid = lo + (hi - lo) / 2;
        if (canRun(n, batteries, mid)) lo = mid; else hi = mid;
    }
    return lo;
}

// One battery can't power two computers at once, so it gives at most T minutes.
private boolean canRun(int n, int[] batteries, long T) {
    long usable = 0;
    for (int b : batteries) usable += Math.min(b, T);
    return usable >= n * T;
}
```

**Complexity:** O(m log(total / n)) time for m batteries, O(1) space.

**Trap:** The total can reach 10⁵ × 10⁹ = 10¹⁴, so `total`, `T`, `usable` and `n * T` are all `long`. Without the `min(battery, T)` cap, one huge battery looks like it could run every computer, as in `n = 2`, `[1000, 1]` → 1, not 500.

</details>

<details><summary>Solution Stretch 3 · Median of Two Sorted Arrays</summary>

**Idea.** The median splits all the values into a left half and a right half. Take `i` elements from the shorter array `a` and `half − i` from `b` for the left half. The split is right when every left element is ≤ every right element. Predicate on `i` (P2-style, on a partition index): `ok(i)` = "`a[i] >= b[half − i − 1]`", meaning we've taken enough from `a`. As `i` grows, `a[i]` grows and `b[half − i − 1]` shrinks, so it's F…F T…T. At the first T, `ok(i)` gives `b`'s left ≤ `a`'s right, and `ok(i − 1)` being false gives `a`'s left < `b`'s right: the split is valid.

```java
public double findMedianSortedArrays(int[] nums1, int[] nums2) {
    if (nums1.length > nums2.length) return findMedianSortedArrays(nums2, nums1);   // search the shorter one
    int[] a = nums1, b = nums2;
    int m = a.length, n = b.length, half = (m + n + 1) / 2;   // the left half gets the extra one when odd
    // Take i from a and half - i from b. ok(i): a[i] >= b[half - i - 1], "taken enough from a". F..F T..T
    int lo = -1, hi = m;                         // ok(m) is true: nothing left in a to take
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;            // mid < m and half - mid >= 1, so both cells exist
        if (a[mid] >= b[half - mid - 1]) hi = mid; else lo = mid;
    }
    int i = hi, j = half - i;
    int leftMax = Math.max(i > 0 ? a[i - 1] : Integer.MIN_VALUE, j > 0 ? b[j - 1] : Integer.MIN_VALUE);
    if ((m + n) % 2 == 1) return leftMax;
    int rightMin = Math.min(i < m ? a[i] : Integer.MAX_VALUE, j < n ? b[j] : Integer.MAX_VALUE);
    return (leftMax + rightMin) / 2.0;
}
```

**Complexity:** O(log(min(m, n))) time, O(1) space.

**Trap:** Search the **shorter** array, so that `j = half − i` is always between 0 and `n`. Empty sides of the split use `MIN_VALUE` / `MAX_VALUE` stand-ins. Divide by `2.0`, not `2`. Test one empty array (`[]`, `[1]` → 1.0) and arrays that don't overlap (`[1, 2]`, `[3, 4]` → 2.5).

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
