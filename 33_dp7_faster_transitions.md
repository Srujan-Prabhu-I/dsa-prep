# Chapter 33 — DP VII: Faster Transitions

> **Part VI** · **S-tier** · Prerequisites: Ch 8 (prefix sums), Ch 10 (boundary binary search), Ch 12 (monotonic deque), Ch 18 (modular arithmetic), Ch 27–29
> **Problems:** 5 worked (1 ★) · 5 practice · 2 stretch

Ch 27 step 6 says a DP costs **(number of states) × (cost of one transition)**. Every DP so far had cheap transitions: two or three options, or a short loop. This chapter is about the DPs whose state count is fine but whose transition is **a loop over many earlier states**, giving O(n²) or O(n·k) when only O(n log n) passes.

The method doesn't change. You still write the state and the transition first, and you write the **slow** version first. Then you look at *which* earlier states the transition reads, and notice they form a **shape**:

| The transition reads… | …and takes their | Make it fast with | Section |
| :--- | :--- | :--- | :--- |
| a **prefix** of the states, in some sorted order | max (and the max only grows) | sort + binary search for the boundary | §2 |
| a **sliding window** of the last k states | max or min | a monotonic deque (Ch 12 §5) | §3 |
| a **window** of states | count or sum | prefix sums over the states (Ch 8) | §4–5 |

Each speed-up replaces "loop over the range" with "ask a structure about the range". **Keep the slow version:** it's the brute force for your stress test (Ch 5 §6).

---

## 1. Attempt first ★

> **[Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) (40 minutes).** n ≤ 5·10⁴ jobs, each with `startTime`, `endTime` and `profit`. Choose jobs that don't overlap (a job may start exactly when the previous one ends) to maximise the total profit. Write the O(n²) DP first, then make it fast.

---

## 2. Predecessors that form a sorted prefix

### Worked F1 · [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) ★

**Why greedy fails.** Ch 14's "earliest end first" maximises the *number* of jobs, not their total profit. One long, very profitable job beats three short cheap ones (Ch 26 §6, museum entry 3), so we need a DP.

**The slow DP.** Sort the jobs by end time. Consider the jobs in that order and ask Ch 27's question, *what is the last decision?* For the i-th job: either it isn't taken, or it is, and then the jobs before it must all end by its start.

> `best[i]` = the maximum profit using only the first i jobs (in end order).
> `best[i] = max(best[i − 1], profit of job i−1 + best[j])`, where the first j jobs are exactly those ending at or before job i−1's start.

**Why "the first j jobs" is a prefix.** The jobs are sorted by end time, so the jobs ending at or before a given time are an initial segment of the order. The slow version finds j by scanning: O(n) per job, O(n²) in total, 2.5·10⁹ steps.

**Two facts make it fast:**
1. `best` is **non-decreasing** (more jobs available can't lower the best profit). So the best compatible predecessor is simply the **largest** j that is compatible, with no need to compare candidates.
2. "Largest j with `end[j − 1] ≤ start`" is a **boundary** in a sorted array: the first index whose end exceeds `start`, which is Ch 10's binary search.

```go
func jobScheduling(startTime []int, endTime []int, profit []int) int {
	n := len(startTime)
	order := make([]int, n)
	for i := range order {
		order[i] = i
	}
	slices.SortFunc(order, func(a, b int) int { return cmp.Compare(endTime[a], endTime[b]) })
	ends := make([]int, n)
	for i, job := range order {
		ends[i] = endTime[job]
	}

	best := make([]int, n+1) // best[i]: the first i jobs in end order
	for i, job := range order {
		j := firstGreater(ends, startTime[job]) // jobs 0..j-1 end at or before this start
		best[i+1] = max(best[i], profit[job]+best[j])
	}
	return best[n]
}

// The first index whose value is > x (n if none): Ch 10's boundary search.
func firstGreater(a []int, x int) int {
	return sort.Search(len(a), func(i int) bool { return a[i] > x })
}
```

**O(n log n).** Job `i − 1` itself never counts as its own predecessor: its end is greater than its start, so `j ≤ i − 1`.

**Alternative, in prose.** Sort by *start* and fill from the right: `best[i] = max(best[i + 1], profit[i] + best[first job starting ≥ end[i]])`. Or keep a `TreeMap` from end time to best profit and use `Floor` (Ch 4 §6). All three are the same idea: the predecessors form a sorted prefix, and a monotone `best` makes the boundary the answer.

**"Strict or not?"** This problem allows a job to start at the exact moment the previous one ends, so the boundary is `end ≤ start` (first *greater*). In Two Best Non-Overlapping Events and Events II (practice) the end time is **inclusive**, so the boundary becomes `end < start` (first *greater or equal*). One character, and the most common bug in this family.

---

## 3. Predecessors in a sliding window: max or min

### Worked F2a · [Jump Game VI](https://leetcode.com/problems/jump-game-vi/)

> From index i you can jump to any of i + 1 … i + k. Your score is the sum of `nums` over the indices you land on, including the first and the last. Return the maximum score to reach index n − 1. n, k ≤ 10⁵.

**The slow DP.** `score[i] = nums[i] + max(score[i − k .. i − 1])`. That's O(n·k) = 10¹⁰.

**The shape:** the range is the **last k states**, a window that slides right by one each step. "Max of every sliding window" is exactly Ch 12 §5's monotonic deque. The only difference from Sliding Window Maximum is that the values entering the window are the DP's own results, computed one step earlier.

**Why the deque is still correct (dominance, Ch 12 §5).** If j < j′ and `score[j] ≤ score[j′]`, then j can never be the window max again: j′ is at least as good *and* leaves the window later. So the deque holds indices with **strictly decreasing** scores, and the front is the max.

```go
func maxResult(nums []int, k int) int {
	n := len(nums)
	score := make([]int, n)
	score[0] = nums[0]
	window := []int{0} // indices; scores strictly decreasing front to back
	for i := 1; i < n; i++ {
		if window[0] < i-k { // left the window [i-k, i-1]
			window = window[1:]
		}
		score[i] = nums[i] + score[window[0]]
		for len(window) > 0 && score[window[len(window)-1]] <= score[i] { // dominated
			window = window[:len(window)-1]
		}
		window = append(window, i)
	}
	return score[n-1]
}
```

**O(n):** each index enters and leaves the deque once. **Order inside the loop matters:** expire the front, *then* read the max, *then* push i. Pushing before reading would let i be its own predecessor. Expiring one index per step is enough here because exactly one index leaves the window each step.

### Worked F2b · [Constrained Subsequence Sum](https://leetcode.com/problems/constrained-subsequence-sum/)

> Choose a non-empty subsequence of `nums` such that any two consecutive chosen indices are at most k apart. Maximise its sum. Values may be negative.

**The state.** `best[i]` = the maximum sum of a valid subsequence that **ends by choosing i**. Its previous chosen index is within `i − k .. i − 1`, or there is none (i starts the subsequence):

> `best[i] = nums[i] + max(0, max best[i − k .. i − 1])`

The answer is `max(best[i])` over all i, because the subsequence can end anywhere. This is Jump Game VI with two changes: the `max(0, …)` lets a subsequence start fresh (Kadane's idea, Ch 27), and the answer is a max over all ends.

```go
func constrainedSubsetSum(nums []int, k int) int {
	answer := math.MinInt
	best := make([]int, len(nums))
	window := []int{}
	for i, x := range nums {
		if len(window) > 0 && window[0] < i-k {
			window = window[1:]
		}
		best[i] = x
		if len(window) > 0 {
			best[i] += max(0, best[window[0]])
		}
		answer = max(answer, best[i])
		for len(window) > 0 && best[window[len(window)-1]] <= best[i] {
			window = window[:len(window)-1]
		}
		window = append(window, i)
	}
	return answer
}
```

**Sums** are at most 10⁵ · 10⁴ = 10⁹, which even fits in 32 bits.

**Min instead of max** (minimum cost to reach i using a jump of at most k) is the same deque with the comparison flipped. Delivering Boxes (stretch) applies it to a cost with an extra prefix-sum term.

---

## 4. Predecessors in a window: count or sum

### Worked F3 · [Jump Game VII](https://leetcode.com/problems/jump-game-vii/)

> A binary string s with `s[0] == '0'`. From index i you may jump to any j with `i + minJump ≤ j ≤ i + maxJump` and `s[j] == '0'`. Can you reach the last index? n ≤ 10⁵.

**The slow DP.** `reach[j]` = true if `s[j] == '0'` and some `reach[i]` is true for i in `[j − maxJump, j − minJump]`. Scanning the window costs O(maxJump − minJump) per index, 10¹⁰ in the worst case.

**The shape:** we don't need the max, just **whether any** state in a window is true. "Any" is "count > 0", and the count of trues in a window is a difference of **prefix counts** over the `reach` array itself, built as we go. The window ends at `j − minJump < j`, so its prefix count is already known when we reach j.

```go
func canReach(s string, minJump int, maxJump int) bool {
	n := len(s)
	reach := make([]bool, n)
	reachedBefore := make([]int, n+1) // reachedBefore[x] = how many of 0..x-1 are reachable
	reach[0] = true
	reachedBefore[1] = 1
	for j := 1; j < n; j++ {
		lo, hi := j-maxJump, j-minJump // i must lie in [lo, hi]
		if s[j] == '0' && hi >= 0 {
			reach[j] = reachedBefore[hi+1]-reachedBefore[max(lo, 0)] > 0
		}
		reachedBefore[j+1] = reachedBefore[j]
		if reach[j] {
			reachedBefore[j+1]++
		}
	}
	return reach[n-1]
}
```

**O(n).** **Alternatives, in prose:** keep a running count of reachable indices in the window, adding the one that enters and subtracting the one that leaves (the sliding version of the same idea). Or BFS (Ch 21) that remembers the farthest index already scanned, so no index is examined twice.

---

## 5. Sums over the previous row

### Worked F4 · [K Inverse Pairs Array](https://leetcode.com/problems/k-inverse-pairs-array/)

> How many permutations of 1..n have exactly k inverse pairs (pairs i < j with a[i] > a[j])? n, k ≤ 1000, answer mod 10⁹ + 7.

**The state, by building the permutation up.** Take a permutation of 1..i−1 and **insert i**, the largest value. Wherever it goes, it forms an inverse pair with exactly the elements placed **after** it, and with nothing else. Putting it with p elements after it (p = 0 … i − 1) adds exactly p pairs. Every permutation of 1..i arises exactly once this way (remove i to recover the smaller permutation), so the options cover everything and don't overlap, as counting DP requires (Ch 27 §1).

> `ways[i][j]` = the number of permutations of 1..i with exactly j inverse pairs.
> `ways[i][j] = Σ ways[i − 1][j − p]` for p = 0 … min(j, i − 1).

**The slow version** is states (n·k = 10⁶) × transition (up to n) = 10⁹. **The shape:** the sum reads a **contiguous range of the previous row**, `ways[i − 1][j − i + 1 .. j]`. So build the previous row's prefix sums once, and each entry costs O(1):

```go
func kInversePairs(n int, k int) int {
	const mod = 1_000_000_007
	prev := make([]int, k+1) // row i = 1: only the identity, with 0 pairs
	prev[0] = 1
	for i := 2; i <= n; i++ {
		prefix := make([]int, k+2) // prefix[x] = prev[0] + … + prev[x-1]
		for x, ways := range prev {
			prefix[x+1] = (prefix[x] + ways) % mod
		}
		cur := make([]int, k+1)
		for j := range cur {
			from := max(0, j-(i-1)) // the range prev[from..j]
			cur[j] = (prefix[j+1] - prefix[from] + mod) % mod
		}
		prev = cur
	}
	return prev[k]
}
```

**O(n·k) = 10⁶.** **`+ mod` before `% mod`:** both prefix values are already reduced, so their difference can be negative (Ch 18 §4). **Alternative, in prose:** the sliding form `cur[j] = cur[j − 1] + prev[j] − prev[j − i]` (when j − i ≥ 0) is the same sum maintained incrementally, without a prefix array.

---

## 6. The general move, and what lies beyond

1. **Write the slow DP** and test it. The speed-up never changes the answer, only the cost, so the slow version is your oracle.
2. **Look at the transition's range** of earlier states, and what is taken over it.
3. **Match the shape:**

| Shape of the range | Taken over it | Tool | Where |
| :--- | :--- | :--- | :--- |
| a prefix in sorted order, `best` monotone | max | binary search for the boundary | §2 |
| a prefix in sorted order, `best` not monotone | max | a running prefix max, then binary search | Two Best Events (practice) |
| the last k indices | max / min | monotonic deque | §3 |
| every state of the previous row **except one index** (e.g. "any column but this one") | max / min | keep the previous row's best and second best, plus the index of the best; use the second when the excluded index is the best one | the top-two trick of Ch 31 §5 |
| any window | count / sum | prefix sums over the DP values | §4–5 |
| a set of states that enter and leave **out of order** (each state is valid only until its own deadline) | max / min | a heap with lazy deletion: pop the top while it has expired (Ch 15); or a `TreeMap` multiset | Jump Game VI also passes this way, in O(n log n) |
| the states whose **value** (not index) is < x | max / count | a Fenwick or segment tree indexed by value: **Ch 34 preview** | LIS-style DPs |
| states read through a linear function, `dp[j] + a[j]·x` | min / max | convex hull trick: **outside this handbook's scope** (Ch 37 guide) | rare in interviews |

**The last two rows are signposts, not material for this chapter.** Ch 34 teaches the trees. The convex hull trick and the "Knuth" and "divide and conquer" DP optimisations are competitive-programming tools; Ch 37 explains how to recognise them and why interviews almost never require them.

---

## 7. Where these break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| `best` isn't monotone over the sorted order | The latest compatible predecessor may not be the best | Store a running prefix max, then binary search |
| The window's ends don't both move forward | The deque's "leaves later" argument fails | A segment tree (Ch 34) or a `TreeMap` multiset (Ch 15) |
| The constraint is on a **value**, e.g. "previous element smaller" | The range isn't contiguous in index order | Sort by value, or index a Fenwick tree by value (Ch 34) |
| A max over a window *with deletions in the middle* | A deque only removes from the ends | A `TreeMap` multiset (Ch 15) |
| Sums mod p, then a difference | Negative intermediate | `(a − b + mod) % mod` |

---

## 8. Recognition

**Signals:**
* You've written a correct DP, and its cost is O(n²) or O(n·k) with n up to 10⁵ (or n·k·n with n, k up to 10³).
* The transition reads "every earlier state with **end ≤ my start**", or "the previous **k** states", or "states **between** i − a and i − b".
* Weighted intervals: start, end and a weight. Unweighted, it's greedy (Ch 14); weighted, it's F1.
* "At most k apart", "jump up to k", "within the last k days".
* A count over permutations or sequences with a range of contributions per new element (F4's "insert the largest" view).

**False friends:**
* **Unweighted** interval selection (Non-overlapping Intervals, Ch 14): greedy by end time, no DP.
* Window max where values only increase: a running max is enough.
* "Jump at most nums[i] steps" (Jump Game I/II): the jump range varies per index *forward*, and a greedy farthest-reach (Appendix D §6) beats any DP.

---

## 9. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Strict vs non-strict compatibility (`end ≤ start` vs `end < start`) | Decide from the statement; it picks first-greater vs first-greater-or-equal |
| Pushing i into the deque before reading the max | Expire, read, then push |
| Storing **values** in the deque | Store **indices**; you need them to expire the front |
| Off-by-one in prefix arrays | `prefix[x]` = the sum of the first x entries; the range `[lo, hi]` is `prefix[hi + 1] − prefix[lo]` |
| Clamping a window start below 0 | `max(lo, 0)`, and skip windows with `hi < 0` |
| Sorting `startTime`, `endTime` and `profit` separately | The jobs fall apart. Sort a slice of indices, or a slice of structs |

---

## 10. Practice

1. **[Two Best Non-Overlapping Events](https://leetcode.com/problems/two-best-non-overlapping-events/)** *(Medium)*
2. **[Maximum Number of Events That Can Be Attended II](https://leetcode.com/problems/maximum-number-of-events-that-can-be-attended-ii/)** *(Hard)*
3. **[Maximum Sum of 3 Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-3-non-overlapping-subarrays/)** *(Hard)*
4. **[Number of Ways to Form a Target String Given a Dictionary](https://leetcode.com/problems/number-of-ways-to-form-a-target-string-given-a-dictionary/)** *(Hard)*
5. **[Max Sum of Rectangle No Larger Than K](https://leetcode.com/problems/max-sum-of-rectangle-no-larger-than-k/)** *(Hard)*

**Stretch:** **[Delivering Boxes from Storage to Ports](https://leetcode.com/problems/delivering-boxes-from-storage-to-ports/)** *(Hard)* · **[Number of Music Playlists](https://leetcode.com/problems/number-of-music-playlists/)** *(Hard)*

<details><summary>Nudges</summary>

1. Two Best Events: at most two events, and the end time is inclusive. Sort by start time, build a **suffix max** of values, and for each event binary search for the first event starting after its end.
2. Events II: F1 with a count. `best[i][c]` = the most value using the first i events (by end) and at most c of them. n·k ≤ 10⁶, so the extra dimension is affordable. End times are inclusive.
3. 3 Subarrays: compute every window sum of length k (Ch 8). Then `bestLeft[i]` = the index of the best window starting at or before i, and `bestRight[i]` the same from the right. Try every middle window. Ties must pick the lexicographically smallest indices, so compare with `>` on the left and `>=` on the right.
4. Target String: all words have the same length, so only the **column** matters. Precount `cnt[col][letter]`. `ways[i][col]` = the ways to form the first i characters of target using columns before col. Mod 10⁹ + 7.
5. Rectangle ≤ K: fix the top and bottom rows, and compress the band into one array of column sums. Now find the largest subarray sum ≤ k: for each prefix sum P, you want the smallest earlier prefix ≥ P − k, which is `Ceiling` on a `TreeMap` (Ch 4 §6). Loop over the smaller dimension.
6. Stretch, Delivering Boxes: `trips[i]` = the minimum trips to deliver the first i boxes. The last trip carries boxes j..i−1, limited by count and weight (a window whose left edge only moves right). Its cost is 2 + (the number of port changes inside it), which is a prefix-sum difference. Minimise `trips[j] − changes[j]` over the window with a deque.
7. Stretch, Music Playlists: `ways[i][j]` = playlists of length i using exactly j distinct songs. The i-th song is either new (n − (j − 1) choices) or a replay of one of the j songs not played in the last k slots (max(j − k, 0) choices).
</details>

<details><summary>Key</summary>

Two Best Events → sort + suffix max + binary search · Events II → F1 with k · 3 Subarrays → best-left / best-right prefix arrays + reconstruction · Target String → precount letters per column, then DP · Rectangle ≤ K → fix the row pair + an ordered set of prefix sums · Delivering Boxes → F2 with prefix costs · Music Playlists → counting DP with a reuse constraint
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Two Best Non-Overlapping Events</summary>

**Idea.** Sort the events by start time and build a **suffix max** of the values: `suffixBest[i]` = the best single event among events i onward. For each event e, the events that may come after it are exactly those starting after e's end, which is a suffix of the sorted order. Binary search for where that suffix begins and add its best value.

```go
func maxTwoEvents(events [][]int) int {
	n := len(events)
	slices.SortFunc(events, func(a, b []int) int { return cmp.Compare(a[0], b[0]) }) // by start time
	suffixBest := make([]int, n+1)                                                   // suffixBest[i] = best value among events i..n-1
	for i := n - 1; i >= 0; i-- {
		suffixBest[i] = max(suffixBest[i+1], events[i][2])
	}
	answer := 0
	for _, e := range events {
		j := sort.Search(n, func(i int) bool { return events[i][0] > e[1] }) // first event starting AFTER e ends (end is inclusive)
		answer = max(answer, e[2]+suffixBest[j])                             // suffixBest[n] = 0: e alone
	}
	return answer
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** The end time is **inclusive**: an event ending at 3 and one starting at 3 overlap, so search for the first start **greater** than the end. `suffixBest[n] = 0` covers "attend only e".

</details>

<details><summary>Solution 2 · Maximum Number of Events That Can Be Attended II</summary>

**Idea.** Worked F1 with a count. Sort by end time. `best[i][c]` = the most value using the first i events with at most c of them. The i-th event is skipped, or taken together with the best from the events that end strictly before it starts. Those events form a prefix of the sorted order, so a binary search finds where it ends, once per event.

```go
func maxValue(events [][]int, k int) int {
	n := len(events)
	slices.SortFunc(events, func(a, b []int) int { return cmp.Compare(a[1], b[1]) }) // by end time
	best := make([][]int, n+1)                                                       // best[i][c]: the first i events, at most c of them
	best[0] = make([]int, k+1)
	for i, e := range events {
		best[i+1] = make([]int, k+1)
		j := sort.Search(n, func(x int) bool { return events[x][1] >= e[0] }) // events 0..j-1 end strictly before e starts
		for c := 1; c <= k; c++ {
			best[i+1][c] = max(best[i][c], e[2]+best[j][c-1]) // skip e, or take it
		}
	}
	return best[n][k]
}
```

**Complexity:** O(n log n + n · k) time, at most about 10⁶ cells. O(n · k) space.

**Trap:** End times are inclusive, so the boundary is `end < start`: search for the first end **at least** `start` (first-greater-or-equal), not first-greater. That one character is the bug F1 warns about.

</details>

<details><summary>Solution 3 · Maximum Sum of 3 Non-Overlapping Subarrays</summary>

**Idea.** Compute every window sum of length k. Then `bestLeft[i]` = the best window starting at or before i, and `bestRight[i]` = the best starting at or after i. Try every middle window `mid`: the left window must start by `mid − k` and the right one at `mid + k` or later, so both partners are a single lookup. Each window is a predecessor range of the form "a prefix" or "a suffix", built once.

```go
func maxSumOfThreeSubarrays(nums []int, k int) []int {
	w := len(nums) - k + 1 // w windows; window i is nums[i..i+k-1]
	sum := make([]int, w)
	run := 0
	for i, x := range nums { // sliding window sums (Ch 8)
		run += x
		if i >= k {
			run -= nums[i-k]
		}
		if i >= k-1 {
			sum[i-k+1] = run
		}
	}
	bestLeft := make([]int, w) // bestLeft[i] = best window starting at or before i
	for i := 1; i < w; i++ {
		bestLeft[i] = bestLeft[i-1]
		if sum[i] > sum[bestLeft[i]] { // '>': keep the earlier on ties
			bestLeft[i] = i
		}
	}
	bestRight := make([]int, w) // bestRight[i] = best window starting at or after i
	bestRight[w-1] = w - 1
	for i := w - 2; i >= 0; i-- {
		bestRight[i] = bestRight[i+1]
		if sum[i] >= sum[bestRight[i]] { // '>=': prefer the earlier
			bestRight[i] = i
		}
	}

	var answer []int
	bestTotal := -1
	for mid := k; mid+k < w; mid++ { // the middle window, with room on both sides
		left, right := bestLeft[mid-k], bestRight[mid+k]
		if total := sum[left] + sum[mid] + sum[right]; total > bestTotal { // '>': the first (smallest) middle wins ties
			bestTotal = total
			answer = []int{left, mid, right}
		}
	}
	return answer
}
```

**Complexity:** O(n) time and space.

**Trap:** Ties must give the lexicographically smallest indices. Use `>` when building `bestLeft` (keep the earlier window), `>=` when building `bestRight` from the right (move to the earlier window), and `>` when comparing middles.

</details>

<details><summary>Solution 4 · Number of Ways to Form a Target String Given a Dictionary</summary>

**Idea.** All words have the same length, so the only thing that matters about a choice is its **column**. Count `cnt[col][letter]` once. `ways[i][col]` = the ways to form the first i characters of target using only columns before col. Column col is either not used for character i − 1, or character i − 1 is taken from column col (in `cnt` ways) after the first i − 1 characters used columns before col. The slow version would sum over every earlier column; carrying `ways[i][col]` forward is that sum kept as a running prefix.

```go
func numWays(words []string, target string) int {
	const mod = 1_000_000_007
	n, m := len(words[0]), len(target)
	count := make([][26]int, n) // count[col][letter] over all words
	for _, w := range words {
		for col := range w {
			count[col][w[col]-'a']++
		}
	}
	ways := make([][]int, m+1) // ways[i][col]: first i target chars, using columns < col
	for i := range ways {
		ways[i] = make([]int, n+1)
	}
	for col := range ways[0] {
		ways[0][col] = 1 // the empty prefix: one way
	}
	for i := 1; i <= m; i++ {
		letter := target[i-1] - 'a'
		for col := range n {
			// column col unused for char i-1, or char i-1 taken from column col
			ways[i][col+1] = (ways[i][col] + ways[i-1][col]*count[col][letter]) % mod
		}
	}
	return ways[m][n]
}
```

**Complexity:** O(m · len) time and space (10⁶ cells), plus O(words · len) to count.

**Trap:** `ways[i-1][col] * count[col][letter]` can reach about 10⁹ · 1000, so reduce at every step. `ways[0][col] = 1` for every col, not only col 0: the empty prefix can be "finished" before any column.

</details>

<details><summary>Solution 5 · Max Sum of Rectangle No Larger Than K</summary>

**Idea.** Fix a top row and a bottom row and squash the band between them into one array of column sums. Now the question is the largest subarray sum ≤ k. For each prefix sum P, the best start is the **smallest** earlier prefix that is ≥ `P − k`, which `Ceiling` on a `TreeMap` finds. Loop the row pairs over the smaller dimension, so the log factor applies to the bigger one.

```go
// uses TreeMap (Ch 4 §6)
func maxSumSubmatrix(matrix [][]int, k int) int {
	rows, cols := len(matrix), len(matrix[0])
	if rows > cols { // loop over pairs of the SMALLER dimension: transpose first
		t := make([][]int, cols)
		for c := range t {
			t[c] = make([]int, rows)
			for r := range rows {
				t[c][r] = matrix[r][c]
			}
		}
		matrix, rows, cols = t, cols, rows
	}
	best := math.MinInt
	for top := range rows {
		band := make([]int, cols) // band[c] = sum of column c over rows top..bottom
		for bottom := top; bottom < rows; bottom++ {
			prefixes := NewTreeMap[int, bool](cmp.Compare[int]) // used as an ordered set
			prefixes.Put(0, true)                               // the empty prefix
			prefix := 0
			for c := range cols {
				band[c] += matrix[bottom][c]
				prefix += band[c]
				if e := prefixes.Ceiling(prefix - k); e != nil { // smallest earlier prefix >= prefix - k
					best = max(best, prefix-e.Key)
				}
				prefixes.Put(prefix, true)
			}
		}
	}
	return best
}
```

**Complexity:** O(min² · max · log max) time, where min and max are the two dimensions. O(max) space.

**Trap:** Put 0 in the set before the scan, so a subarray that starts at column 0 is counted. Kadane's algorithm doesn't work here: the best sum ≤ k is not the best sum overall.

</details>

<details><summary>Solution Stretch 1 · Delivering Boxes from Storage to Ports</summary>

**Idea.** `trips[i]` = the fewest trips to deliver the first i boxes. The last trip carries boxes j..i−1 and costs 2 (out and back) plus the number of port changes inside it, `changes[i − 1] − changes[j]`. So `trips[i] = changes[i − 1] + 2 + min over j of (trips[j] − changes[j])`. The allowed j's (by box count and by weight) form a window whose left edge only moves right, so a monotonic deque gives the min, as in Worked F2a.

```go
func boxDelivering(boxes [][]int, portsCount int, maxBoxes int, maxWeight int) int {
	n := len(boxes)
	changes := make([]int, n)  // changes[x] = port changes between consecutive boxes 0..x
	weight := make([]int, n+1) // weight[x] = total weight of boxes 0..x-1
	for x, box := range boxes {
		if x > 0 {
			changes[x] = changes[x-1]
			if box[0] != boxes[x-1][0] {
				changes[x]++
			}
		}
		weight[x+1] = weight[x] + box[1]
	}
	trips := make([]int, n+1) // trips[i] = fewest trips to deliver the first i boxes
	key := func(j int) int { return trips[j] - changes[j] }
	window := []int{} // candidate j's, with key(j) increasing
	for i := 1; i <= n; i++ {
		j := i - 1 // the last trip may start at box i-1: a new candidate
		for len(window) > 0 && key(window[len(window)-1]) >= key(j) {
			window = window[:len(window)-1]
		}
		window = append(window, j)
		for i-window[0] > maxBoxes || weight[i]-weight[window[0]] > maxWeight {
			window = window[1:] // the trip from window[0] is too big: it left the window for good
		}
		// last trip carries boxes window[0]..i-1: 2 trips (out and back) + the port changes inside it
		trips[i] = key(window[0]) + changes[i-1] + 2
	}
	return trips[n]
}
```

**Complexity:** O(n) time: each j enters and leaves the deque once. O(n) space.

**Trap:** Store **indices** in the deque, not keys, because expiring the front needs the index. The new candidate j = i − 1 is always a valid start (one box always fits), so the window is never empty when you read it.

</details>

<details><summary>Solution Stretch 2 · Number of Music Playlists</summary>

**Idea.** `ways[i][j]` = playlists of length i that use exactly j different songs. The i-th song is either new (any of the `n − (j − 1)` songs not yet used) or a replay. A replay must not be one of the last k songs played, and those k are all different, so `j − k` songs are allowed (or none if j ≤ k). The answer is `ways[goal][n]`.

```go
func numMusicPlaylists(n int, goal int, k int) int {
	const mod = 1_000_000_007
	ways := make([][]int, goal+1) // ways[i][j]: length i, exactly j different songs
	for i := range ways {
		ways[i] = make([]int, n+1)
	}
	ways[0][0] = 1
	for i := 1; i <= goal; i++ {
		for j := 1; j <= min(i, n); j++ {
			fresh := ways[i-1][j-1] * (n - (j - 1)) // a song never played before
			replay := ways[i-1][j] * max(j-k, 0)    // an old song not among the last k
			ways[i][j] = (fresh + replay) % mod
		}
	}
	return ways[goal][n]
}
```

**Complexity:** O(goal · n) time and space.

**Trap:** `max(j-k, 0)`: when j ≤ k there is nothing to replay, and a negative count would subtract. Each product is only up to about 10⁹ · 100, so reducing once per cell is enough.

</details>

---

## 11. Self-test

<details><summary>1. In Job Scheduling, why is the largest compatible predecessor j always the best one?</summary>

`best` is non-decreasing in the number of jobs available, and every j′ < j is also compatible, with `best[j′] ≤ best[j]`.
</details>

<details><summary>2. Why can an index that is dominated in the deque be thrown away for good?</summary>

A later index with a score at least as large stays in the window at least as long, so the dominated index can never be the window's max again.
</details>

<details><summary>3. In Jump Game VII, why is the prefix count for the window already available when you reach j?</summary>

The window ends at j − minJump, and minJump ≥ 1, so every index in it is less than j and already decided.
</details>

<details><summary>4. Why does inserting i into a permutation of 1..i−1 add exactly p inverse pairs, where p is the number of elements after it?</summary>

i is larger than everything, so it forms a pair with each element after it and with none before it. The other pairs are unchanged.
</details>

<details><summary>5. A DP's transition is "max over earlier states whose value is smaller than mine". Which tool, and why doesn't the deque work?</summary>

A Fenwick or segment tree indexed by value (Ch 34). The qualifying states aren't a window in index order, so there's no "leaves later" order for a deque to exploit.
</details>

---

## 12. Exit gate

Move on when you can:

* write Job Scheduling, Jump Game VI and K Inverse Pairs from blank files, starting from the slow DP each time;
* name the shape of a transition's range and the tool that matches it, using the §6 table;
* get the strict/non-strict boundary right for both kinds of interval statement;
* stress-test a fast DP against its slow version;
* solve 4 of the 5 practice problems.
