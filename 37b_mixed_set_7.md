# Mixed Set VII — after Chapter 37

> 22 problems, unlabeled, Hard-heavy, drawn from Ch 1–37

The last Mixed Set, and the closest to a hard OA or a FAANG final round. Same rules as before, with one addition: **before writing any code, write one line naming the bottleneck of the brute force** (Appendix C). Most of these problems are a known technique plus one twist, and the twist is almost always found by asking what the brute force does repeatedly.

Perform mode: Medium 25 minutes, Hard 45 minutes. **The target is ≥ 60% solved and ≥ 75% chosen correctly.** The bar for "chosen correctly" is higher than for "solved" on purpose: on unseen Hards, choosing the right approach is the skill that transfers to interviews, and it's graded even when the code runs out of time.

**Next:** Ch 39 and the mock OAs. The final exit is measured against the benchmarks in curriculum §1, on problems you have never seen; this set is the last full rehearsal before them.

---

## The set

1. [Smallest Range II](https://leetcode.com/problems/smallest-range-ii/)
2. [Making File Names Unique](https://leetcode.com/problems/making-file-names-unique/)
3. [Swap For Longest Repeated Character Substring](https://leetcode.com/problems/swap-for-longest-repeated-character-substring/)
4. [Sum of Distances](https://leetcode.com/problems/sum-of-distances/)
5. [Find the Kth Smallest Sum of a Matrix With Sorted Rows](https://leetcode.com/problems/find-the-kth-smallest-sum-of-a-matrix-with-sorted-rows/)
6. [Maximum Number of Robots Within Budget](https://leetcode.com/problems/maximum-number-of-robots-within-budget/)
7. [Design Graph With Shortest Path Calculator](https://leetcode.com/problems/design-graph-with-shortest-path-calculator/)
8. [Number of Atoms](https://leetcode.com/problems/number-of-atoms/)
9. [Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/)
10. [Number of Pairs Satisfying Inequality](https://leetcode.com/problems/number-of-pairs-satisfying-inequality/)
11. [Kth Smallest Product of Two Sorted Arrays](https://leetcode.com/problems/kth-smallest-product-of-two-sorted-arrays/)
12. [Number of Increasing Paths in a Grid](https://leetcode.com/problems/number-of-increasing-paths-in-a-grid/)
13. [Shortest Distance After Road Addition Queries II](https://leetcode.com/problems/shortest-distance-after-road-addition-queries-ii/)
14. [Brace Expansion II](https://leetcode.com/problems/brace-expansion-ii/)
15. [Split Array With Same Average](https://leetcode.com/problems/split-array-with-same-average/)
16. [Count Pairs Of Nodes](https://leetcode.com/problems/count-pairs-of-nodes/)
17. [Count Increasing Quadruplets](https://leetcode.com/problems/count-increasing-quadruplets/)
18. [Longest Substring of One Repeating Character](https://leetcode.com/problems/longest-substring-of-one-repeating-character/)
19. [Find Building Where Alice and Bob Can Meet](https://leetcode.com/problems/find-building-where-alice-and-bob-can-meet/)
20. [Minimum Number of Visited Cells in a Grid](https://leetcode.com/problems/minimum-number-of-visited-cells-in-a-grid/)
21. [Maximum Sum of Subsequence With Non-adjacent Elements](https://leetcode.com/problems/maximum-sum-of-subsequence-with-non-adjacent-elements/)
22. [Count the Number of Good Partitions](https://leetcode.com/problems/count-the-number-of-good-partitions/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Sort + split point (exchange proof) | 9, 2 | After sorting, some prefix gets +k and the rest −k; try every split, comparing only the four end values |
| 2 | Hash map with the next suffix to try | 7 | Remember, per base name, the smallest k not yet tried, so the suffix search never restarts from 1 |
| 3 | Run lengths + letter counts | 5, 11 | Extend a run by one if the letter occurs elsewhere; join two runs split by one character, capped by the letter's total count |
| 4 | Group by value + prefix sums of indices | 7, 8 | For index i in its group: (left count · i − left sum) + (right sum − right count · i) |
| 5 | Merge row by row, keeping the k smallest | 15 | Combining the k smallest sums so far with the next row keeps only k candidates (m ≤ 40, k ≤ 200); or binary search on the answer + a counting DFS |
| 6 | Sliding window + monotonic deque | 11, 12 | Cost = window max + size · window sum; the deque gives the max, so shrink from the left while over budget |
| 7 | Dijkstra per query (design) | 23, 16 | n ≤ 100 with few calls: rerun Dijkstra; or keep Floyd–Warshall and update it in O(n²) per new edge |
| 8 | Stack of count maps + parsing | 12, 5 | `(` pushes a new map, `)k` multiplies the top map by k and merges it down; sort the names for the output |
| 9 | Prefix sums + merge-sort counting or Fenwick | 8, 9, 34 | Count pairs i < j with lower ≤ P[j] − P[i] ≤ upper |
| 10 | Rewrite the inequality + Fenwick (or merge sort) | 34, 9 | With d = nums1 − nums2, it's d[i] ≤ d[j] + diff: count earlier values ≤ a threshold |
| 11 | Binary search on the answer + signed counting | 10 | Count the pairs with product ≤ x per element of one array; a negative factor reverses the order of the other array |
| 12 | DAG DP by value order | 22, 31 | Paths only go uphill, so it's a DAG: each cell's count is 1 + the sum over its smaller neighbours (memoised DFS), mod 10⁹ + 7 |
| 13 | Ordered set of surviving nodes | 15 | The roads never cross, so a road i → j deletes every node strictly between them; the answer is the set's size − 1 |
| 14 | Recursive-descent parsing with set algebra | 6, 12 | A comma means union; juxtaposition means the product of sets; braces recurse |
| 15 | Meet in the middle on (count, sum), or DP over count | 37, 28 | A subset of size k with sum k · total / n must exist; shift each value by the mean so the target sum is 0 |
| 16 | Sorted degrees + two pointers − shared-edge correction | 11, 7 | Count the pairs with deg[a] + deg[b] > q, then subtract the ones where removing their shared edges drops them to ≤ q |
| 17 | Prefix count tables, O(n²) | 8 | Fix (j, k) with nums[k] < nums[j]: (i < j with nums[i] < nums[k]) × (l > k with nums[l] > nums[j]) |
| 18 | Segment tree with prefix / suffix runs | 34 | Each node keeps its best run, its prefix run and its suffix run; merge by joining the middle runs when the boundary characters match |
| 19 | Offline + monotonic stack + binary search | 12, 10, 34 | If neither can reach the other directly, the answer is the leftmost index after max(a, b) taller than both; answer the queries sorted by position |
| 20 | BFS with "next unvisited" sets | 21, 15, 24 | Per-row and per-column ordered sets (or DSU skip pointers) of unvisited cells, so each cell enters the BFS once |
| 21 | Segment tree with 2 × 2 DP nodes | 34, 27 | House Robber per node, keyed by whether its first and last elements are taken; point updates re-merge one path |
| 22 | Interval merging → number of blocks, then a power of 2 | 14, 18 | Each value's first-to-last span must lie in one block; with m merged blocks the answer is 2^(m − 1) mod 10⁹ + 7 |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode; for the design problem the whole type is given. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Smallest Range II</summary>

**Idea.** Sort first. In some best answer, a prefix of the sorted array gets +k and the rest gets −k: if a smaller value went down while a larger one went up, swapping their choices never widens the range. For the split after index i, only four values can be the new max or min: `nums[i] + k`, `nums[n−1] − k`, `nums[0] + k`, `nums[i+1] − k`.

```go
func smallestRangeII(nums []int, k int) int {
	slices.Sort(nums)
	n := len(nums)
	best := nums[n-1] - nums[0] // everyone moves the same way
	for i := range n - 1 {      // nums[0..i] get +k, nums[i+1..] get -k
		high := max(nums[i]+k, nums[n-1]-k)
		low := min(nums[0]+k, nums[i+1]-k)
		best = min(best, high-low)
	}
	return best
}
```

**Complexity:** O(n log n) time, O(1) extra space.

**Trap:** Start `best` at the plain range (everyone moves the same way). That is the answer for one element and when k is large. Test `[1], 0` → 0 and `[0, 10], 2` → 6.

</details>

<details><summary>Solution 2 · Making File Names Unique</summary>

**Idea.** The brute force tries k = 1, 2, 3, … from scratch for every repeat of a name, which is O(n²) for n copies of one name. Instead, remember per name the smallest k not tried yet, and continue from there. The same map also records every name in use, including the generated ones.

```go
func getFolderNames(names []string) []string {
	nextK := map[string]int{} // name in use -> smallest suffix k still worth trying
	result := []string{}
	for _, name := range names {
		unique := name
		if k, used := nextK[name]; used {
			for used { // skip suffixes already taken
				unique = fmt.Sprintf("%s(%d)", name, k)
				_, used = nextK[unique]
				k++
			}
			nextK[name] = k // next time, carry on from here
		}
		nextK[unique] = 1 // the new name is in use too
		result = append(result, unique)
	}
	return result
}
```

**Complexity:** each suffix k is tried at most once per name, so about O(n · L) time and space (L = name length).

**Trap:** Add the generated name (like `gta(2)`) to the map too, or a later input `gta(2)` won't see the clash. Test `["a", "a", "a(1)"]` → `["a", "a(1)", "a(1)(1)"]`.

</details>

<details><summary>Solution 3 · Swap For Longest Repeated Character Substring</summary>

**Idea.** Split the text into runs of equal letters. A run can grow by one if a copy of its letter exists somewhere else (swap it in). Two runs of the same letter with exactly one other character between them can be joined by swapping that character out. Both results are capped by how many copies of the letter exist.

```go
func maxRepOpt1(text string) int {
	total := map[byte]int{} // how many of each letter exist anywhere
	type run struct {
		letter byte
		length int
	}
	runs := []run{} // runs of equal letters
	for i := range text {
		total[text[i]]++
		if i == 0 || text[i] != text[i-1] {
			runs = append(runs, run{text[i], 0})
		}
		runs[len(runs)-1].length++
	}
	best := 0
	for i, r := range runs {
		best = max(best, min(r.length+1, total[r.letter]))                            // swap one more copy in from elsewhere
		if i+2 < len(runs) && runs[i+1].length == 1 && runs[i+2].letter == r.letter { // "aaa b aa": fill the gap
			joined := r.length + runs[i+2].length
			best = max(best, min(joined+1, total[r.letter])) // capped by the copies that exist
		}
	}
	return best
}
```

**Complexity:** O(n) time, O(n) space for the runs.

**Trap:** The cap `total[letter]` matters. In `"aabaa"` the join gives 4 + 1 = 5, but only four 'a's exist, so the answer is 4. In `"aaabaaa"` there is no spare 'a', so the answer is 6, not 7.

</details>

<details><summary>Solution 4 · Sum of Distances</summary>

**Idea.** Only equal values interact, so group the indices by value. For index i at position t in its sorted group, the left side contributes `t · i − leftSum` and the right side contributes `rightSum − (m − 1 − t) · i`. Keep a running left sum, so each group is a single pass.

```go
func distance(nums []int) []int64 {
	groups := map[int][]int{} // value -> its indices, in increasing order
	for i, x := range nums {
		groups[x] = append(groups[x], i)
	}
	arr := make([]int64, len(nums))
	for _, idx := range groups {
		leftSum, rightSum := 0, 0 // sums of the group's indices before and after position t
		for _, i := range idx {
			rightSum += i
		}
		for t, i := range idx {
			rightSum -= i
			leftCount, rightCount := t, len(idx)-1-t
			arr[i] = int64((leftCount*i - leftSum) + (rightSum - rightCount*i))
			leftSum += i
		}
	}
	return arr
}
```

**Complexity:** O(n) time and space.

**Trap:** With 10⁵ equal values, the sums reach about 5·10⁹, which is why the signature returns `[]int64`. Compute in `int` and convert once, when storing.

</details>

<details><summary>Solution 5 · Find the Kth Smallest Sum of a Matrix With Sorted Rows</summary>

**Idea.** The brute force builds all nᵐ sums. But the k smallest sums of the full matrix only ever use the k smallest sums of the earlier rows. So go row by row: combine the current k smallest sums with every value of the next row (at most k · n candidates), sort, and keep the first k.

```go
func kthSmallest(mat [][]int, k int) int {
	best := []int{0} // the k smallest sums using the rows so far
	for _, row := range mat {
		sums := []int{}
		for _, s := range best {
			for _, x := range row { // at most k * n candidates
				sums = append(sums, s+x)
			}
		}
		slices.Sort(sums)
		best = sums[:min(k, len(sums))] // anything past k can never be needed
	}
	return best[k-1]
}
```

**Complexity:** O(m · k·n · log(k·n)) time, O(k · n) space (k ≤ 200, n ≤ 40).

**Trap:** Cut back to k after **every** row, or the list grows to nᵐ. When the first rows have fewer than k sums, keep them all (`min`).

</details>

<details><summary>Solution 6 · Maximum Number of Robots Within Budget</summary>

**Idea.** The robots must be consecutive, and a smaller window never costs more, so use a sliding window. The cost is `max(chargeTimes) + size · sum(runningCosts)`. The sum is a running total, and a monotonic deque gives the window max in O(1). Shrink from the left while the cost is over budget.

```go
func maximumRobots(chargeTimes []int, runningCosts []int, budget int64) int {
	maxQ := []int{} // window indices; chargeTimes decrease front to back
	windowSum := 0  // running costs inside the window
	left, best := 0, 0
	for right, charge := range chargeTimes {
		for len(maxQ) > 0 && chargeTimes[maxQ[len(maxQ)-1]] <= charge {
			maxQ = maxQ[:len(maxQ)-1]
		}
		maxQ = append(maxQ, right)
		windowSum += runningCosts[right]
		// shrink from the left while the window costs too much
		for left <= right && chargeTimes[maxQ[0]]+(right-left+1)*windowSum > int(budget) {
			windowSum -= runningCosts[left]
			if maxQ[0] == left { // the max is leaving the window
				maxQ = maxQ[1:]
			}
			left++
		}
		best = max(best, right-left+1)
	}
	return best
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** `budget` arrives as an `int64`: convert it once, or the comparison doesn't compile. When the left index leaves, pop it from the deque front only if it is the front.

</details>

<details><summary>Solution 7 · Design Graph With Shortest Path Calculator</summary>

**Idea.** n ≤ 100 and there are at most 100 calls to each method, so running Dijkstra on every `shortestPath` call is fast enough. `addEdge` just appends to the adjacency list. Stop as soon as `node2` is popped from the heap: its distance is final then.

```go
// uses Heap (Ch 4 §4)
type edge struct{ to, cost int }
type item struct{ dist, node int }

type Graph struct{ adj [][]edge } // adj[u] = edges leaving u

func Constructor(n int, edges [][]int) Graph {
	g := Graph{make([][]edge, n)}
	for _, e := range edges {
		g.AddEdge(e)
	}
	return g
}

func (g *Graph) AddEdge(e []int) { // directed edge
	g.adj[e[0]] = append(g.adj[e[0]], edge{e[1], e[2]})
}

func (g *Graph) ShortestPath(node1 int, node2 int) int { // plain Dijkstra, run fresh each time
	dist := make([]int, len(g.adj))
	for i := range dist {
		dist[i] = math.MaxInt
	}
	dist[node1] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, node1})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		if top.dist > dist[top.node] { // stale entry
			continue
		}
		if top.node == node2 { // first time node2 is popped, its distance is final
			return top.dist
		}
		for _, e := range g.adj[top.node] {
			if nd := top.dist + e.cost; nd < dist[e.to] {
				dist[e.to] = nd
				heap.Push(pq, item{nd, e.to})
			}
		}
	}
	return -1
}
```

**Complexity:** O(E log E) per `shortestPath`, O(1) per `addEdge`.

**Trap:** The edges are **directed**. Skip stale heap entries (`d > dist[u]`). Querying a node to itself returns 0.

</details>

<details><summary>Solution 8 · Number of Atoms</summary>

**Idea.** Keep a stack of count maps, one per open bracket. `(` pushes an empty map. An atom adds its count to the top map. `)k` pops the top map, multiplies it by k and merges it into the map below. At the end, sort the atom names and print them with their counts.

```go
func countOfAtoms(formula string) string {
	i := 0                     // read position in the formula
	readNumber := func() int { // the digits at i, or 1 if there are none
		n := 0
		for ; i < len(formula) && formula[i] >= '0' && formula[i] <= '9'; i++ {
			n = n*10 + int(formula[i]-'0')
		}
		return max(n, 1)
	}
	stack := []map[string]int{{}} // the outermost level
	for i < len(formula) {
		switch formula[i] {
		case '(': // a new group starts
			i++
			stack = append(stack, map[string]int{})
		case ')':
			i++
			times := readNumber()
			group := stack[len(stack)-1]
			stack = stack[:len(stack)-1]
			for atom, count := range group { // multiply the group and merge it one level down
				stack[len(stack)-1][atom] += count * times
			}
		default: // an uppercase letter, then lowercase ones
			start := i
			i++
			for i < len(formula) && formula[i] >= 'a' && formula[i] <= 'z' {
				i++
			}
			atom := formula[start:i]
			stack[len(stack)-1][atom] += readNumber()
		}
	}
	atoms := []string{}
	for atom := range stack[0] {
		atoms = append(atoms, atom)
	}
	slices.Sort(atoms)
	var out strings.Builder
	for _, atom := range atoms {
		out.WriteString(atom)
		if count := stack[0][atom]; count > 1 {
			out.WriteString(strconv.Itoa(count))
		}
	}
	return out.String()
}
```

**Complexity:** O(n · depth) time in the worst case (each `)` merges its map once), O(n) space.

**Trap:** A missing number means 1, both after an atom and after `)`. Atom names are one uppercase letter plus any number of lowercase letters (`Mg`). Print the count only when it is greater than 1.

</details>

<details><summary>Solution 9 · Count of Range Sum</summary>

**Idea.** A range sum is `P[j] − P[i]` for prefix sums with i < j. Count those pairs during merge sort. When the two halves are sorted, for each left `P[i]` the right values with `lower ≤ P[j] − P[i] ≤ upper` form a window. As `P[i]` grows, the window only moves right, so two pointers count each half in linear time.

```go
func countRangeSum(nums []int, lower int, upper int) int {
	prefix := make([]int, len(nums)+1) // prefix[i] = nums[0] + ... + nums[i-1]
	for i, x := range nums {
		prefix[i+1] = prefix[i] + x
	}
	return sortAndCount(prefix, lower, upper)
}

// Counts pairs i < j in p with lower <= p[j] - p[i] <= upper, then sorts p.
func sortAndCount(p []int, lower, upper int) int {
	if len(p) <= 1 {
		return 0
	}
	left, right := p[:len(p)/2], p[len(p)/2:]
	count := sortAndCount(left, lower, upper) + sortAndCount(right, lower, upper)
	lo, hi := 0, 0           // window [lo, hi) in the sorted right half
	for _, x := range left { // left half is sorted, so the window only moves right
		for lo < len(right) && right[lo]-x < lower {
			lo++
		}
		for hi < len(right) && right[hi]-x <= upper {
			hi++
		}
		count += hi - lo
	}
	merged := make([]int, 0, len(p)) // merge the two sorted halves
	a, b := 0, 0
	for a < len(left) || b < len(right) {
		if b == len(right) || a < len(left) && left[a] <= right[b] {
			merged = append(merged, left[a])
			a++
		} else {
			merged = append(merged, right[b])
			b++
		}
	}
	copy(p, merged)
	return count
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** The prefix sums pass 32 bits (two values of 2³¹ − 1 are enough), which is fine in Go's 64-bit `int`. Count **before** merging, while both halves are separate. Include the empty prefix `P[0] = 0`, or the ranges that start at index 0 are lost.

</details>

<details><summary>Solution 10 · Number of Pairs Satisfying Inequality</summary>

**Idea.** Move the i terms to one side: `nums1[i] − nums2[i] ≤ nums1[j] − nums2[j] + diff`. With `d = nums1 − nums2` this is `d[i] ≤ d[j] + diff`. Scan j left to right, ask a Fenwick tree how many earlier d values are ≤ `d[j] + diff`, then add `d[j]`.

```go
// uses Fenwick (Ch 34 §3)
func numberOfPairs(nums1 []int, nums2 []int, diff int) int64 {
	const offset = 30_001      // d and d + diff lie in [-30000, 30000]: shift them to 1..60001
	seen := NewFenwick(60_001) // how many earlier d values sit at each value
	pairs := 0
	for j := range nums1 {
		d := nums1[j] - nums2[j]
		pairs += seen.prefix(d + diff + offset) // earlier i with d[i] <= d[j] + diff
		seen.add(d+offset, 1)
	}
	return int64(pairs)
}
```

**Complexity:** O(n log V) time with V ≈ 6·10⁴, O(V) space.

**Trap:** d ranges over [−2·10⁴, 2·10⁴] and `d + diff` over [−3·10⁴, 3·10⁴]. Shift them so the smallest maps to Fenwick index 1, never 0. The answer can reach n²/2 ≈ 5·10⁹, which is why the signature returns an `int64`.

</details>

<details><summary>Solution 11 · Kth Smallest Product of Two Sorted Arrays</summary>

**Idea.** Binary search on the answer x: find the smallest x with at least k products ≤ x. To count, take each a in `nums1`. If a ≥ 0, the products a · b never decrease along `nums2`, so the good b form a prefix. If a < 0, the order flips, and the good b form a suffix. Either way, one binary search on `nums2` finds the boundary.

```go
func kthSmallestProduct(nums1 []int, nums2 []int, k int64) int64 {
	lo, hi := -10_000_000_000, 10_000_000_000 // every product lies in [-1e10, 1e10]
	for lo < hi {                             // smallest x with at least k products <= x
		mid := lo + (hi-lo)/2 // rounds down, also for negative numbers
		if countAtMost(nums1, nums2, mid) >= int(k) {
			hi = mid
		} else {
			lo = mid + 1
		}
	}
	return int64(lo)
}

// How many pairs (a, b) have a * b <= x?
func countAtMost(nums1, nums2 []int, x int) int {
	count, m := 0, len(nums2)
	for _, a := range nums1 {
		if a >= 0 { // a * b grows with b: a prefix of nums2 is good
			count += sort.Search(m, func(i int) bool { return a*nums2[i] > x })
		} else { // a * b shrinks as b grows: a suffix is good
			count += m - sort.Search(m, func(i int) bool { return a*nums2[i] <= x })
		}
	}
	return count
}
```

**Complexity:** O(n₁ · log n₂ · log(2·10¹⁰)) time, O(1) space.

**Trap:** Negative numbers: `/` rounds toward zero, so `b <= x/a` gives wrong counts when the quotient is negative. Compare the products themselves instead of dividing. For the same reason, write `mid` as `lo + (hi-lo)/2`, not `(lo+hi)/2`.

</details>

<details><summary>Solution 12 · Number of Increasing Paths in a Grid</summary>

**Idea.** Paths only go uphill, so the grid is a DAG. `ending[r][c]` = the number of increasing paths ending at (r, c) = 1 (the cell alone) + the sum over its smaller neighbours. Processing the cells in increasing value order means every smaller neighbour is already final.

```go
func countPaths(grid [][]int) int {
	const mod = 1_000_000_007
	m, n := len(grid), len(grid[0])
	cells := make([][2]int, 0, m*n)
	ending := make([][]int, m) // ending[r][c] = increasing paths that end at (r, c)
	for r := range m {
		ending[r] = make([]int, n)
		for c := range n {
			cells = append(cells, [2]int{r, c})
		}
	}
	slices.SortFunc(cells, func(a, b [2]int) int { // by value: a topological order
		return cmp.Compare(grid[a[0]][a[1]], grid[b[0]][b[1]])
	})
	total := 0
	for _, cell := range cells {
		r, c := cell[0], cell[1]
		count := 1 // the path made of this cell alone
		for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
			pr, pc := r+d[0], c+d[1]
			if pr >= 0 && pr < m && pc >= 0 && pc < n && grid[pr][pc] < grid[r][c] {
				count += ending[pr][pc] // a smaller neighbour is already final
			}
		}
		ending[r][c] = count % mod
		total = (total + ending[r][c]) % mod
	}
	return total
}
```

**Complexity:** O(mn log(mn)) time for the sort, O(mn) space.

**Trap:** A recursive memoised DFS is also correct, but a 1 × 10⁵ grid with increasing values recurses 10⁵ deep: fine in Go, a crash in Java or Python. The sorted order avoids recursion. Equal neighbours don't connect (the inequality is strict).

</details>

<details><summary>Solution 13 · Shortest Distance After Road Addition Queries II</summary>

**Idea.** The brute force reruns BFS after every query. But the roads never cross, so a road i → j simply makes every city strictly between i and j useless. Keep the cities still on the path in an ordered set (Ch 4 §6's `TreeMap`). A new road deletes the cities between its ends, and the distance is the set's size − 1.

```go
// uses TreeMap (Ch 4 §6)
func shortestDistanceAfterQueries(n int, queries [][]int) []int {
	alive := NewTreeMap[int, bool](cmp.Compare[int]) // the cities still on the shortest path
	for i := range n {
		alive.Put(i, true)
	}
	answer := make([]int, len(queries))
	for i, q := range queries {
		// the new road skips every city strictly between its ends
		for next := alive.Higher(q[0]); next.Key < q[1]; next = alive.Higher(q[0]) {
			alive.Delete(next.Key)
		}
		answer[i] = alive.Len() - 1 // roads used = cities on the path - 1
	}
	return answer
}
```

**Complexity:** O((n + q) log n) total: each city is deleted at most once.

**Trap:** Both ends stay: delete strictly between. A road nested inside an earlier, longer road finds nothing to delete, which is correct (its start city is already gone, and `Higher` returns a city past its end). `Higher` never returns `nil` here, because city n − 1 always stays. This only works because of the "no crossing roads" constraint.

</details>

<details><summary>Solution 14 · Brace Expansion II</summary>

**Idea.** Write the grammar, then one function per rule. A union is products separated by commas. A product is items written side by side (combine every pair). An item is a letter or a braced union, which recurses. Sets remove duplicates, and one sort at the end puts the words in order.

```go
func braceExpansionII(expression string) []string {
	pos := 0 // read position in the expression
	var parseUnion, parseProduct func() map[string]bool

	// union := product ("," product)*
	parseUnion = func() map[string]bool {
		result := parseProduct()
		for pos < len(expression) && expression[pos] == ',' {
			pos++                              // skip ','
			for word := range parseProduct() { // a comma means union
				result[word] = true
			}
		}
		return result
	}

	// product := item item ...   (stops at ',' or '}' or the end)
	parseProduct = func() map[string]bool {
		result := map[string]bool{"": true}
		for pos < len(expression) && expression[pos] != ',' && expression[pos] != '}' {
			item := map[string]bool{expression[pos : pos+1]: true} // one letter
			braces := expression[pos] == '{'
			pos++ // skip the letter or '{'
			if braces {
				item = parseUnion() // braces recurse
				pos++               // skip '}'
			}
			joined := map[string]bool{}
			for x := range result { // side by side means every pair concatenated
				for y := range item {
					joined[x+y] = true
				}
			}
			result = joined
		}
		return result
	}

	words := []string{}
	for word := range parseUnion() {
		words = append(words, word)
	}
	slices.Sort(words)
	return words
}
```

**Complexity:** Proportional to the size of the sets built: exponential in the worst case, but small under the limits (length ≤ 60).

**Trap:** A product must stop at `,` **and** at `}`, or a braced union never ends. Start the product from `{""}` (one empty word), not an empty set: a product with an empty set is empty.

</details>

<details><summary>Solution 15 · Split Array With Same Average</summary>

**Idea.** Both parts have the same average exactly when one part has the average of the whole. Replace each value by `nums[i] · n − total`. Now we need a non-empty proper subset with sum 0. Meet in the middle: list all subset sums of each half (2¹⁵ each) and look for a left sum and a right sum that add to 0.

```go
func splitArraySameAverage(nums []int) bool {
	n, total := len(nums), 0
	for _, x := range nums {
		total += x
	}
	shifted := make([]int, n) // shift by the mean: now we need a subset with sum 0
	for i, x := range nums {
		shifted[i] = x*n - total
	}
	left, right := subsetSums(shifted[:n/2]), subsetSums(shifted[n/2:])
	leftSums := map[int]bool{}
	for mask := 1; mask < len(left); mask++ { // non-empty subsets of the left half
		if left[mask] == 0 { // the right half stays as the other group
			return true
		}
		if mask != len(left)-1 { // never pair the WHOLE left half with the whole right half
			leftSums[left[mask]] = true
		}
	}
	for mask := 1; mask < len(right); mask++ { // non-empty subsets of the right half
		if right[mask] == 0 && n > 1 || leftSums[-right[mask]] {
			return true
		}
	}
	return false
}

// All 2^n subset sums of a, each built from a smaller mask (Ch 17).
func subsetSums(a []int) []int {
	sums := make([]int, 1<<len(a))
	for mask := 1; mask < len(sums); mask++ {
		sums[mask] = sums[mask&(mask-1)] + a[bits.TrailingZeros(uint(mask))]
	}
	return sums
}
```

**Complexity:** O(2^(n/2) · n) time, O(2^(n/2)) space.

**Trap:** The whole array always sums to 0 after the shift, so it must not count as an answer. That's why the full left half is left out of the set it is paired with. n = 1 can't be split. Test `[3, 1]` → false.

</details>

<details><summary>Solution 16 · Count Pairs Of Nodes</summary>

**Idea.** `incident(a, b) = deg[a] + deg[b] − shared(a, b)`. First count the pairs with `deg[a] + deg[b] > q` using sorted degrees and two pointers. That over-counts only pairs that share edges, and those are at most the number of edges. So check each connected pair: if its sum was above q but the true value is not, remove it.

```go
func countPairs(n int, edges [][]int, queries []int) []int {
	degree := make([]int, n+1)
	shared := map[[2]int]int{} // pair {a, b} with a < b -> edges between them
	for _, e := range edges {
		degree[e[0]]++
		degree[e[1]]++
		shared[[2]int{min(e[0], e[1]), max(e[0], e[1])}]++
	}
	sorted := slices.Clone(degree[1:])
	slices.Sort(sorted)
	answer := make([]int, len(queries))
	for i, limit := range queries {
		count := 0
		for lo, hi := 0, n-1; lo < hi; { // two pointers: pairs with degree[a] + degree[b] > limit
			if sorted[lo]+sorted[hi] > limit {
				count += hi - lo // sorted[hi] works with every lo..hi-1
				hi--
			} else {
				lo++
			}
		}
		for pair, both := range shared { // shared edges were counted twice in degree[a] + degree[b]
			sum := degree[pair[0]] + degree[pair[1]]
			if sum > limit && sum-both <= limit { // the true count is not above limit
				count--
			}
		}
		answer[i] = count
	}
	return answer
}
```

**Complexity:** O(n log n + Q · (n + E)) time, O(n + E) space.

**Trap:** There can be several edges between the same two nodes, so count them per pair with a map keyed on (min, max). Only pairs with a shared edge need the correction, so never loop over all n² pairs.

</details>

<details><summary>Solution 17 · Count Increasing Quadruplets</summary>

**Idea.** The pattern is `nums[i] < nums[k] < nums[j] < nums[l]`. Fix the middle two, j < k with `nums[k] < nums[j]`. The count is (i < j with `nums[i] < nums[k]`) × (l > k with `nums[l] > nums[j]`). For each j, build a prefix count over values of what's before j. Then, as k moves right, keep a count of the bigger values already passed.

```go
func countQuadruplets(nums []int) int64 {
	n, total := len(nums), 0
	smallerBefore := make([]int, n+2) // smallerBefore[v] = indices i < j with nums[i] < v
	seen := make([]bool, n+1)         // seen[v] = value v sits at some index < j
	for j := 1; j < n-2; j++ {        // j plays the "3" in the 1-3-2-4 pattern
		seen[nums[j-1]] = true
		for v := 1; v <= n+1; v++ {
			smallerBefore[v] = smallerBefore[v-1]
			if seen[v-1] {
				smallerBefore[v]++
			}
		}
		biggerBefore := j - smallerBefore[nums[j]]
		biggerAfterJ := (n - nums[j]) - biggerBefore // values above nums[j] that come after j
		biggerSoFar := 0                             // of those, how many sit in (j, k]
		for k := j + 1; k < n-1; k++ {
			if nums[k] > nums[j] {
				biggerSoFar++
			} else { // nums[k] < nums[j]: k plays the "2"
				left := smallerBefore[nums[k]]      // i < j with nums[i] < nums[k]
				right := biggerAfterJ - biggerSoFar // l > k with nums[l] > nums[j]
				total += left * right
			}
		}
	}
	return int64(total)
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** A full n × n count table is 4000² `int`s (128 MB): far more than needed. Rebuilding one prefix array per j keeps O(n) space at the same O(n²) time. The answer can exceed 2³¹, which is why the signature returns an `int64`.

</details>

<details><summary>Solution 18 · Longest Substring of One Repeating Character</summary>

**Idea.** The brute force rescans the whole string after each update. A segment tree keeps, per node, the run at its left end, the run at its right end and the best run inside. Merging two children: the best is the larger of theirs, or the left's suffix run + the right's prefix run when the two middle characters match. An update re-merges one root path.

```go
type runTree struct {
	s              []byte
	pre, suf, best []int // per node: run at its left end, run at its right end, best run inside
}

func longestRepeating(s string, queryCharacters string, queryIndices []int) []int {
	n := len(s)
	t := runTree{[]byte(s), make([]int, 4*n), make([]int, 4*n), make([]int, 4*n)}
	t.build(1, 0, n-1)
	answer := make([]int, len(queryIndices))
	for q, pos := range queryIndices {
		t.s[pos] = queryCharacters[q]
		t.update(1, 0, n-1, pos)
		answer[q] = t.best[1] // the root covers the whole string
	}
	return answer
}

func (t runTree) build(node, lo, hi int) {
	if lo == hi { // one character: a run of 1
		t.pre[node], t.suf[node], t.best[node] = 1, 1, 1
		return
	}
	mid := (lo + hi) / 2
	t.build(2*node, lo, mid)
	t.build(2*node+1, mid+1, hi)
	t.pull(node, lo, mid, hi)
}

func (t runTree) update(node, lo, hi, pos int) {
	if lo == hi { // a leaf is always a run of 1
		return
	}
	mid := (lo + hi) / 2
	if pos <= mid {
		t.update(2*node, lo, mid, pos)
	} else {
		t.update(2*node+1, mid+1, hi, pos)
	}
	t.pull(node, lo, mid, hi) // re-merge on the way back up
}

func (t runTree) pull(node, lo, mid, hi int) {
	l, r := 2*node, 2*node+1
	t.pre[node], t.suf[node] = t.pre[l], t.suf[r]
	t.best[node] = max(t.best[l], t.best[r])
	if t.s[mid] == t.s[mid+1] { // the two middle runs join
		if t.pre[l] == mid-lo+1 { // the left half is one single run
			t.pre[node] += t.pre[r]
		}
		if t.suf[r] == hi-mid { // the right half is one single run
			t.suf[node] += t.suf[l]
		}
		t.best[node] = max(t.best[node], t.suf[l]+t.pre[r])
	}
}
```

**Complexity:** O(n + q log n) time, O(n) space.

**Trap:** A node's prefix run reaches into the right child only when the **whole** left child is one run (`pre[l] == mid − lo + 1`). The same goes for the suffix. Forgetting this undercounts long runs.

</details>

<details><summary>Solution 19 · Find Building Where Alice and Bob Can Meet</summary>

**Idea.** Let a ≤ b. If a = b, or `heights[a] < heights[b]`, they meet at b. Otherwise the answer is the leftmost building after b that is taller than `heights[a]`. Answer those queries offline, sweeping from the right. A monotonic stack holds exactly the buildings that could be "first taller to the right", and a binary search on it finds the one for each query.

```go
func leftmostBuildingQueries(heights []int, queries [][]int) []int {
	type wait struct{ id, height int } // a query that needs a building taller than height
	n := len(heights)
	answer := make([]int, len(queries))
	waiting := make([][]wait, n) // waiting[b] = the queries that need a building after b
	for i, q := range queries {
		a, b := min(q[0], q[1]), max(q[0], q[1])
		if a == b || heights[a] < heights[b] { // they meet at b directly
			answer[i] = b
		} else { // heights[a] >= heights[b]: beat heights[a]
			waiting[b] = append(waiting[b], wait{i, heights[a]})
		}
	}
	// Sweep from the right. The stack holds the candidate buildings after i: going from the
	// bottom (index 0) to the top, positions get smaller and heights strictly decrease.
	stack := []int{}
	for i := n - 1; i >= 0; i-- {
		for _, w := range waiting[i] { // stack now holds the candidates after i
			// the entries taller than w.height are a prefix of the stack: take the one nearest the top
			taller := sort.Search(len(stack), func(p int) bool { return heights[stack[p]] <= w.height })
			answer[w.id] = -1
			if taller > 0 {
				answer[w.id] = stack[taller-1]
			}
		}
		for len(stack) > 0 && heights[stack[len(stack)-1]] <= heights[i] {
			stack = stack[:len(stack)-1] // hidden behind building i: never the leftmost answer
		}
		stack = append(stack, i)
	}
	return answer
}
```

**Complexity:** O((n + q) log n) time, O(n + q) space.

**Trap:** Normalise each query so a ≤ b first. Both may sit still, so a = b answers a, and `heights[a] < heights[b]` with a < b answers b. In the stack, the heights decrease from bottom to top, so the binary search looks for the **last** entry still taller.

</details>

<details><summary>Solution 20 · Minimum Number of Visited Cells in a Grid</summary>

**Idea.** A plain BFS scans up to `grid[r][c]` cells from every cell, which is O(mn(m + n)). The waste is re-scanning cells that were already visited. Keep, per row and per column, an ordered set (Ch 4 §6's `TreeMap`) of the cells not yet visited. `Ceiling` jumps straight to the next unvisited one, and each cell is removed once.

```go
// uses TreeMap (Ch 4 §6)
func minimumVisitedCells(grid [][]int) int {
	m, n := len(grid), len(grid[0])
	fullSet := func(size int) *TreeMap[int, bool] { // the ordered set {0, ..., size - 1}
		set := NewTreeMap[int, bool](cmp.Compare[int])
		for i := range size {
			set.Put(i, true)
		}
		return set
	}
	rowLeft := make([]*TreeMap[int, bool], m) // rowLeft[r] = unvisited columns in row r
	colLeft := make([]*TreeMap[int, bool], n) // colLeft[c] = unvisited rows in column c
	for r := range rowLeft {
		rowLeft[r] = fullSet(n)
	}
	for c := range colLeft {
		colLeft[c] = fullSet(m)
	}
	queue := [][3]int{} // {row, col, cells visited so far}
	visit := func(r, c, dist int) {
		rowLeft[r].Delete(c) // visited: remove it from both sets
		colLeft[c].Delete(r)
		queue = append(queue, [3]int{r, c, dist})
	}
	visit(0, 0, 1)
	for len(queue) > 0 {
		r, c, dist := queue[0][0], queue[0][1], queue[0][2]
		queue = queue[1:]
		if r == m-1 && c == n-1 {
			return dist
		}
		reach := grid[r][c]
		for e := rowLeft[r].Ceiling(c + 1); e != nil && e.Key <= c+reach; e = rowLeft[r].Ceiling(c + 1) {
			visit(r, e.Key, dist+1) // unvisited cells to the right, within reach
		}
		for e := colLeft[c].Ceiling(r + 1); e != nil && e.Key <= r+reach; e = colLeft[c].Ceiling(r + 1) {
			visit(e.Key, c, dist+1) // unvisited cells below, within reach
		}
	}
	return -1
}
```

**Complexity:** O(mn log(mn)) time, O(mn) space.

**Trap:** When a cell is visited, remove it from **both** its row set and its column set. Otherwise it is found again through the other direction. A 1 × 1 grid answers 1.

</details>

<details><summary>Solution 21 · Maximum Sum of Subsequence With Non-adjacent Elements</summary>

**Idea.** This is House Robber with point updates. Each segment-tree node stores 4 answers, one for each choice of whether its first and last elements may be taken. When two children merge, their middle elements are neighbours, so at least one must be skipped. An update rebuilds one leaf and re-merges its path to the root.

```go
// t[node][a][b] = the best sum in the segment, where a = 1 lets its first element be taken
// and b = 1 lets its last element be taken (a = 0 / b = 0 means that end is NOT taken).
type pickTree [][2][2]int

func maximumSumSubsequence(nums []int, queries [][]int) int {
	const mod = 1_000_000_007
	n := len(nums)
	t := make(pickTree, 4*n)
	t.build(1, 0, n-1, nums)
	total := 0
	for _, q := range queries {
		t.update(1, 0, n-1, q[0], q[1])
		total = (total + t[1][1][1]) % mod // root, both ends free
	}
	return total
}

func (t pickTree) pull(node int) {
	left, right := t[2*node], t[2*node+1]
	for a := range 2 {
		for b := range 2 {
			// the two middle elements are neighbours: at most one of them may be taken
			t[node][a][b] = max(left[a][0]+right[1][b], // left's last element skipped
				left[a][1]+right[0][b]) // right's first element skipped
		}
	}
}

func (t pickTree) build(node, lo, hi int, nums []int) {
	if lo == hi {
		t[node][1][1] = max(0, nums[lo]) // free: take it only if it helps; the other three stay 0
		return
	}
	mid := (lo + hi) / 2
	t.build(2*node, lo, mid, nums)
	t.build(2*node+1, mid+1, hi, nums)
	t.pull(node)
}

func (t pickTree) update(node, lo, hi, pos, value int) {
	if lo == hi {
		t[node][1][1] = max(0, value)
		return
	}
	mid := (lo + hi) / 2
	if pos <= mid {
		t.update(2*node, lo, mid, pos, value)
	} else {
		t.update(2*node+1, mid+1, hi, pos, value)
	}
	t.pull(node)
}
```

**Complexity:** O(n + q log n) time, O(n) space.

**Trap:** Only take the modulo when adding to the total. The empty subsequence is allowed, so a leaf is `max(0, value)`. Test `[0, −1]` with the update `[0, −5]` → 0.

</details>

<details><summary>Solution 22 · Count the Number of Good Partitions</summary>

**Idea.** All copies of a value must be in the same part, so the span from each value's first to last index cannot be cut. Merging the overlapping spans gives m blocks that can never be split. Each of the m − 1 boundaries between blocks is cut or not, so the answer is 2^(m − 1).

```go
func numberOfGoodPartitions(nums []int) int {
	const mod = 1_000_000_007
	last := map[int]int{} // value -> its last index
	for i, x := range nums {
		last[x] = i
	}
	ways := 1
	reach := 0 // the current block must stretch at least to here
	for i, x := range nums {
		if i > reach { // a new block starts: cut here or not
			ways = ways * 2 % mod
		}
		reach = max(reach, last[x])
	}
	return ways // 2^(blocks - 1)
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** The answer is 2^(m − 1), not 2^m: there are only m − 1 places to cut. Double modulo 10⁹ + 7 as you go. Test `[1, 2, 1, 3]` → 2.

</details>
