# Mixed Set VI — after Chapter 33

> 30 problems, unlabeled, drawn from Ch 1–33

Same rules as before. This set leans on DP, but **not every problem in it is DP**: deciding that a problem is greedy, sliding-window or plain counting is part of the test. For any DP you choose, the first thing you write is **the state in English** (Ch 27 step 1), then the transition, before any code. If the transition loops over many earlier states, look up its shape in Ch 33 §6. Perform mode: Medium 25 minutes, Hard 45 minutes. The target is ≥ 70% solved and ≥ 70% chosen correctly.

**After the set:** log every miss with its failure tag. IDEA misses on DP almost always mean the state was missing information (Ch 27 §1): write down what the state forgot.

---

## The set

1. [Unique Binary Search Trees](https://leetcode.com/problems/unique-binary-search-trees/)
2. [Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/)
3. [Longest Arithmetic Subsequence](https://leetcode.com/problems/longest-arithmetic-subsequence/)
4. [Knight Dialer](https://leetcode.com/problems/knight-dialer/)
5. [Minimum Falling Path Sum](https://leetcode.com/problems/minimum-falling-path-sum/)
6. [Best Team With No Conflicts](https://leetcode.com/problems/best-team-with-no-conflicts/)
7. [Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)
8. [Champagne Tower](https://leetcode.com/problems/champagne-tower/)
9. [Number of Ways to Paint N × 3 Grid](https://leetcode.com/problems/number-of-ways-to-paint-n-3-grid/)
10. [Out of Boundary Paths](https://leetcode.com/problems/out-of-boundary-paths/)
11. [Minimum Cost Tree From Leaf Values](https://leetcode.com/problems/minimum-cost-tree-from-leaf-values/)
12. [Maximum Alternating Subsequence Sum](https://leetcode.com/problems/maximum-alternating-subsequence-sum/)
13. [Count Vowels Permutation](https://leetcode.com/problems/count-vowels-permutation/)
14. [Jump Game V](https://leetcode.com/problems/jump-game-v/)
15. [Last Day Where You Can Still Cross](https://leetcode.com/problems/last-day-where-you-can-still-cross/)
16. [Maximum Earnings From Taxi](https://leetcode.com/problems/maximum-earnings-from-taxi/)
17. [Count All Valid Pickup and Delivery Options](https://leetcode.com/problems/count-all-valid-pickup-and-delivery-options/)
18. [Stone Game II](https://leetcode.com/problems/stone-game-ii/)
19. [Frog Jump](https://leetcode.com/problems/frog-jump/)
20. [Painting the Walls](https://leetcode.com/problems/painting-the-walls/)
21. [Count Palindromic Subsequences](https://leetcode.com/problems/count-palindromic-subsequences/)
22. [Arithmetic Slices II – Subsequence](https://leetcode.com/problems/arithmetic-slices-ii-subsequence/)
23. [Tallest Billboard](https://leetcode.com/problems/tallest-billboard/)
24. [Allocate Mailboxes](https://leetcode.com/problems/allocate-mailboxes/)
25. [Paint House III](https://leetcode.com/problems/paint-house-iii/)
26. [Number of Ways to Stay in the Same Place After Some Steps](https://leetcode.com/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/)
27. [Freedom Trail](https://leetcode.com/problems/freedom-trail/)
28. [Maximum Value of K Coins From Piles](https://leetcode.com/problems/maximum-value-of-k-coins-from-piles/)
29. [Minimum Total Distance Traveled](https://leetcode.com/problems/minimum-total-distance-traveled/)
30. [Minimum Number of Operations to Make Array Continuous](https://leetcode.com/problems/minimum-number-of-operations-to-make-array-continuous/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Split DP (Catalan numbers) | 20, 28 | Choose the root: `count[n] = Σ count[left size] · count[right size]` |
| 2 | Complement fixed window | 11 | Taking k from the ends leaves a window of n − k in the middle; minimise its sum |
| 3 | `len[i][diff]` | 29 | The longest arithmetic run ending at i with difference diff extends the one ending at some j < i; offset diff into an array |
| 4 | DP over keys × moves | 28 | `ways[step][key]` from the keys a knight can jump from; mod 10⁹ + 7 |
| 5 | Grid DP | 28 | Each cell adds the min of the three cells above it |
| 6 | Sort + LIS-style DP | 9, 29 | Sort by (age, score); then the best sum of a non-decreasing score subsequence |
| 7 | Longest common substring | 29 | `run[i][j] = run[i−1][j−1] + 1` when the elements match, else 0 |
| 8 | Row-by-row simulation DP | 28 | A glass with x > 1 passes (x − 1) / 2 to each glass below; cap the answer at 1 |
| 9 | Pattern-state counting | 28 | Rows are ABA-type or ABC-type; ABA → 3 ABA + 2 ABC, ABC → 2 ABA + 2 ABC |
| 10 | DP over moves | 28 | `ways[move][r][c]`; a step that leaves the grid adds to the answer |
| 11 | Interval DP (or monotonic-stack greedy) | 30, 12 | Split [i, j] at k: cost + max(left) · max(right); the stack version removes each local minimum with its smaller neighbour |
| 12 | Two-state DP | 30 | Best sum whose last taken element was added vs subtracted |
| 13 | Automaton counting | 28 | Five states, one per last vowel; each rule is an edge |
| 14 | DP in sorted order (a DAG) | 22, 31 | Jumps only go to lower bars: process bars by height, or memoised DFS |
| 15 | Binary search + BFS, or reverse-time DSU | 10, 21, 24 | Crossability is monotone in the day; or add land backwards until top joins bottom |
| 16 | Weighted interval DP | 33 | Ch 33 F1 with profit end − start + tip; or a DP over positions 1..n grouped by end |
| 17 | Counting recurrence | 18 | Insert the n-th pair into a valid order of n − 1 pairs: `ans[n] = ans[n−1] · n · (2n − 1)` |
| 18 | Game DP with suffix sums | 30 | `best[i][M]` = the most the mover gets from piles i..; it's the suffix sum minus the opponent's best |
| 19 | Memo on (stone, last jump) | 27, 7 | Map each stone position to its index; try jumps of last − 1, last, last + 1 |
| 20 | 0/1 knapsack on "walls covered" | 28 | A paid wall i covers 1 + time[i] walls (the free painter works meanwhile); min cost to cover ≥ n |
| 21 | Fix the middle + prefix/suffix pair counts | 8, 29 | For each middle, count pairs (a, b) before and (b, a) after: 100 digit pairs per side (Hard) |
| 22 | `count[i][diff]` as a map per i | 29 | Count subsequences of length ≥ 2 ending at i; adding one more element makes them length ≥ 3, which is when they count |
| 23 | DP on height difference | 28 | `tallest[diff]` = the largest taller side when the sides differ by diff; each rod is skipped, added to the taller, or added to the shorter |
| 24 | Partition DP + median cost | 9, 29 | Sort the houses; one mailbox at the median of each group; `best[k][i]` over the last group |
| 25 | `cost[i][colour][groups]` | 28, 30 | Track the last colour and the neighbourhoods so far; painted houses have a fixed colour |
| 26 | DP over (step, position) with a cap | 28 | You can never usefully go further than steps / 2 from the start, so cap the positions |
| 27 | DP over (key index, ring position) | 29 | For each key character, try every ring position holding it; the rotation cost is the circular distance |
| 28 | Group knapsack | 28 | Each pile is a group: take 0..t coins from its top, with the prefix sum as the value |
| 29 | Sort both + DP over (robot, factory) | 9, 29 | After sorting, each factory repairs a contiguous block of robots (exchange argument) |
| 30 | Sort + dedupe + sliding window | 9, 11 | **Not DP.** Keep the most values that fit in some range [v, v + n − 1]; the answer is n − that count |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Unique Binary Search Trees</summary>

**Idea.** State: `count[k]` = the number of BST shapes on k keys (which keys they are doesn't matter, only how many). Pick the root: if it leaves `left` keys on its left, the right side gets `k − 1 − left`, and the two sides are chosen independently, so multiply. Sum over every root.

```go
func numTrees(n int) int {
	count := make([]int, n+1) // count[k] = number of BST shapes on k keys
	count[0] = 1              // the empty tree: one shape
	for k := 1; k <= n; k++ {
		for left := range k { // the root leaves `left` keys on its left
			count[k] += count[left] * count[k-1-left]
		}
	}
	return count[n]
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** `count[0]` must be 1, not 0: an empty subtree is one shape. With 0, every tree with an empty side counts as zero.

</details>

<details><summary>Solution 2 · Maximum Points You Can Obtain from Cards</summary>

**Idea.** Taking k cards from the two ends always leaves one block of `n − k` cards in the middle. So instead of trying every split of k, slide a window of size `n − k` and find the smallest sum it can have. The answer is the total minus that.

```go
func maxScore(cardPoints []int, k int) int {
	w := len(cardPoints) - k // the cards left behind form one window of n - k
	total, window := 0, 0
	for i, p := range cardPoints {
		total += p
		if i < w {
			window += p
		}
	}
	minWindow := window
	for i := w; i < len(cardPoints); i++ {
		window += cardPoints[i] - cardPoints[i-w] // slide the window one step right
		minWindow = min(minWindow, window)
	}
	return total - minWindow // take everything outside the cheapest window
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** `k == n` makes the window empty: the answer is the whole sum. The loop handles it because the window stays 0. Test `[9,7,7,9,7,7,9], k = 7` → 55.

</details>

<details><summary>Solution 3 · Longest Arithmetic Subsequence</summary>

**Idea.** State: `steps[i][d]` = the longest arithmetic run that ends at index i with difference d, counted in steps. For every earlier j, the pair (j, i) extends the run that ended at j with the same difference. Values are 0..500, so d is −500..500; adding 500 turns it into an array index.

```go
func longestArithSeqLength(nums []int) int {
	bestSteps := 0
	steps := make([][1001]int, len(nums)) // steps[i][diff + 500] = longest run ending at i, counted in steps
	for i := range nums {
		for j := range i {
			d := nums[i] - nums[j] + 500                  // shift -500..500 into 0..1000
			steps[i][d] = max(steps[i][d], steps[j][d]+1) // extend the run ending at j
			bestSteps = max(bestSteps, steps[i][d])
		}
	}
	return bestSteps + 1 // a run of s steps has s + 1 elements
}
```

**Complexity:** O(n²) time, O(n · 1001) space.

**Trap:** Negative differences can't be array indices, so shift by 500. Counting in steps (not elements) lets an untouched 0 mean "only nums[j] so far", and the final `+ 1` turns steps into length. Test a decreasing pair like `[500, 0]` → 2.

</details>

<details><summary>Solution 4 · Knight Dialer</summary>

**Idea.** State: `ways[key]` = how many numbers of the current length end on that key. A number of length L ending on `key` is a number of length L − 1 ending on any key a knight can jump from. Knight moves go both ways, so "jump from" and "jump to" are the same list.

```go
func knightDialer(n int) int {
	const mod = 1_000_000_007
	jumps := [10][]int{{4, 6}, {6, 8}, {7, 9}, {4, 8}, {0, 3, 9}, {}, {0, 1, 7}, {2, 6}, {1, 3}, {2, 4}} // knight moves from each key
	ways := [10]int{1, 1, 1, 1, 1, 1, 1, 1, 1, 1}                                                        // ways[key] = numbers of the current length ending on key
	for range n - 1 {
		next := [10]int{}
		for key, froms := range jumps { // moves are symmetric
			for _, prev := range froms {
				next[key] += ways[prev]
			}
			next[key] %= mod
		}
		ways = next
	}
	total := 0
	for _, w := range ways {
		total += w
	}
	return total % mod
}
```

**Complexity:** O(n) time (10 keys × at most 3 moves per step), O(1) space.

**Trap:** For n = 1 the answer is 10, including key 5, even though 5 has no moves. Take `% mod` on every addition, not just at the end.

</details>

<details><summary>Solution 5 · Minimum Falling Path Sum</summary>

**Idea.** State: the cheapest falling path that ends at each cell of the current row. A cell can be reached only from the three cells above it, so it adds its own value to the smallest of those three. The answer is the minimum of the last row.

```go
func minFallingPathSum(matrix [][]int) int {
	n := len(matrix)
	above := matrix[0] // best path sums ending at each cell of the row above
	for _, row := range matrix[1:] {
		cur := make([]int, n)
		for c, x := range row {
			best := above[c] // straight down
			if c > 0 {       // from the upper left
				best = min(best, above[c-1])
			}
			if c < n-1 { // from the upper right
				best = min(best, above[c+1])
			}
			cur[c] = x + best
		}
		above = cur
	}
	return slices.Min(above)
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** The edge columns have only two parents: check `c > 0` and `c < n − 1`. Values can be negative, so a running minimum must not start at 0 (`slices.Min` avoids the question). Test `[[-19,57],[-40,-5]]` → −59.

</details>

<details><summary>Solution 6 · Best Team With No Conflicts</summary>

**Idea.** Sort the players by age, and by score when ages tie. Now a team has no conflict exactly when its scores never go down in this order. So the answer is the largest sum of a non-decreasing subsequence of scores: `best[i]` = the best team that ends with player i.

```go
func bestTeamScore(scores []int, ages []int) int {
	type player struct{ age, score int }
	players := make([]player, len(scores))
	for i, s := range scores {
		players[i] = player{ages[i], s}
	}
	slices.SortFunc(players, func(a, b player) int {
		return cmp.Or(cmp.Compare(a.age, b.age), cmp.Compare(a.score, b.score))
	})
	best := make([]int, len(players)) // best[i] = top team score whose last player in sorted order is players[i]
	for i, p := range players {
		best[i] = p.score // a team of one
		for j := range i {
			if players[j].score <= p.score { // no conflict
				best[i] = max(best[i], best[j]+p.score)
			}
		}
	}
	return slices.Max(best)
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** Break age ties by score. Players of the same age never conflict, but if they are sorted with the higher score first, the DP would refuse to put them together. Test `scores = [4,5,6,5], ages = [2,1,2,1]` → 16.

</details>

<details><summary>Solution 7 · Maximum Length of Repeated Subarray</summary>

**Idea.** State: `run[i][j]` = the length of the common block that ends exactly at `nums1[i−1]` and `nums2[j−1]`. If those two elements match, the block one step back grows by 1. If not, no block ends here, so it is 0. The answer is the largest value anywhere in the table.

```go
func findLength(nums1 []int, nums2 []int) int {
	best := 0
	run := make([][]int, len(nums1)+1) // run[i][j] = common run ending at nums1[i-1] and nums2[j-1]
	for i := range run {
		run[i] = make([]int, len(nums2)+1)
	}
	for i, x := range nums1 {
		for j, y := range nums2 {
			if x == y {
				run[i+1][j+1] = run[i][j] + 1 // extend the run that ended one step earlier
				best = max(best, run[i+1][j+1])
			} // else the run breaks: stays 0
		}
	}
	return best
}
```

**Complexity:** O(m·n) time and space.

**Trap:** This is a sub**array** (contiguous), so a mismatch resets to 0. Don't take the max of the left and upper cells as the subsequence version (LCS) does.

</details>

<details><summary>Solution 8 · Champagne Tower</summary>

**Idea.** Track how much champagne flows **into** each glass, row by row. A glass that receives x > 1 keeps 1 and passes `(x − 1) / 2` to each of the two glasses below. After reaching the query row, the glass holds `min(1, what flowed in)`.

```go
func champagneTower(poured int, query_row int, query_glass int) float64 {
	row := []float64{float64(poured)} // how much flows INTO each glass of the current row
	for r := range query_row {
		next := make([]float64, r+2)
		for g, inflow := range row {
			if extra := (inflow - 1) / 2; extra > 0 { // a full glass keeps 1 and splits the rest
				next[g] += extra
				next[g+1] += extra
			}
		}
		row = next
	}
	return min(1, row[query_glass]) // a glass holds at most 1
}
```

**Complexity:** O(query_row²) time, O(query_row) space.

**Trap:** Store what flows in, not what the glass holds, or the overflow is lost. Then cap the answer at 1: with a huge `poured`, the inflow is far above 1. Test `(2, 1, 1)` → 0.5 and `(100000009, 33, 17)` → 1.0.

</details>

<details><summary>Solution 9 · Number of Ways to Paint N × 3 Grid</summary>

**Idea.** Every valid row is one of two types: ABA (two colours, 6 rows) or ABC (three colours, 6 rows). What can go below a row depends only on its type: below ABA fit 3 ABA rows and 2 ABC rows; below ABC fit 2 of each. So two counters are enough.

```go
func numOfWays(n int) int {
	const mod = 1_000_000_007
	aba, abc := 6, 6 // row 1: 6 two-colour rows (ABA) and 6 three-colour rows (ABC)
	for range n - 1 {
		aba, abc = (3*aba+2*abc)%mod, // ABA fits below 3 ABA rows and 2 ABC rows
			(2*aba+2*abc)%mod // ABC fits below 2 of each
	}
	return (aba + abc) % mod
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The coefficients 3, 2, 2, 2 are easy to misremember: check n = 2 by hand (6·5 + 6·4 = 54).

</details>

<details><summary>Solution 10 · Out of Boundary Paths</summary>

**Idea.** State: `ways[r][c]` = how many paths stand on (r, c) after the moves so far. On each move, every path tries the four directions. A step inside the grid moves it to `next`, and a step off the grid adds it to the answer.

```go
func findPaths(m int, n int, maxMove int, startRow int, startColumn int) int {
	const mod = 1_000_000_007
	grid := func() [][]int {
		g := make([][]int, m)
		for r := range g {
			g[r] = make([]int, n)
		}
		return g
	}
	ways := grid() // ways[r][c] = paths standing on (r, c) after the moves so far
	ways[startRow][startColumn] = 1
	out := 0
	for range maxMove {
		next := grid()
		for r := range m {
			for c, w := range ways[r] {
				if w == 0 {
					continue
				}
				for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
					nr, nc := r+d[0], c+d[1]
					if nr < 0 || nr >= m || nc < 0 || nc >= n { // left the grid
						out = (out + w) % mod
					} else {
						next[nr][nc] = (next[nr][nc] + w) % mod
					}
				}
			}
		}
		ways = next
	}
	return out
}
```

**Complexity:** O(maxMove · m · n) time, O(m · n) space.

**Trap:** Count a path at the moment it steps off, not at the end: it stops there and must not be counted again. `maxMove = 0` gives 0. Apply `% mod` to both the answer and the grid counts.

</details>

<details><summary>Solution 11 · Minimum Cost Tree From Leaf Values</summary>

**Idea.** State: `cost[i][j]` = the cheapest tree whose leaves are `arr[i..j]`. Its root splits the leaves into `i..k` and `k+1..j`. The root's value is (largest leaf on the left) × (largest leaf on the right), plus the cost of each side. Try every split point k. Fill the table by interval length, shortest first.

```go
func mctFromLeafValues(arr []int) int {
	n := len(arr)
	largest, cost := make([][]int, n), make([][]int, n)
	for i := range n { // largest[i][j] = largest leaf in arr[i..j]; cost[i][j] = cheapest tree on them (0 for one leaf)
		largest[i], cost[i] = make([]int, n), make([]int, n)
		largest[i][i] = arr[i]
		for j := i + 1; j < n; j++ {
			largest[i][j] = max(largest[i][j-1], arr[j])
		}
	}
	for length := 2; length <= n; length++ {
		for i := 0; i+length-1 < n; i++ {
			j := i + length - 1
			cost[i][j] = math.MaxInt
			for k := i; k < j; k++ { // left subtree i..k, right subtree k+1..j
				cost[i][j] = min(cost[i][j], cost[i][k]+cost[k+1][j]+largest[i][k]*largest[k+1][j])
			}
		}
	}
	return cost[0][n-1]
}
```

**Complexity:** O(n³) time, O(n²) space.

**Trap:** Precompute `maxOf[i][j]` so the inner loop doesn't rescan the leaves. A single leaf costs 0 (it has no non-leaf node). There is also an O(n) monotonic-stack greedy; it was used here as the checker.

</details>

<details><summary>Solution 12 · Maximum Alternating Subsequence Sum</summary>

**Idea.** Two states as you scan: `added` = the best sum whose last taken element was added, and `subtracted` = the best sum whose last taken element was subtracted. Each new x is either skipped, or taken with the sign that state needs next.

```go
func maxAlternatingSum(nums []int) int64 {
	added := 0      // best sum whose last taken element was added (0 = nothing taken yet)
	subtracted := 0 // best sum whose last taken element was subtracted
	for _, x := range nums {
		added, subtracted = max(added, subtracted+x), // skip x, or take x with a + sign
			max(subtracted, added-x) // skip x, or take x with a - sign
	}
	return int64(added) // ending on a subtraction never helps
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Compute both new values from the **old** ones (hence the single parallel assignment). With 10⁵ elements up to 10⁵, the sum reaches about 5·10⁹, which is why the signature returns an `int64`.

</details>

<details><summary>Solution 13 · Count Vowels Permutation</summary>

**Idea.** Five states, one per last vowel. Each rule "x may be followed by y" is an edge x → y. To get strings ending in y, add up the counts of every x that may come before y. The rules are written forwards ("a is followed only by e"), so turn them around carefully.

```go
func countVowelPermutation(n int) int {
	const mod = 1_000_000_007
	a, e, i, o, u := 1, 1, 1, 1, 1 // strings of the current length ending in each vowel
	for range n - 1 {
		a, e, i, o, u = (e+i+u)%mod, // 'a' may come after e, i, u
			(a+i)%mod, // 'e' may come after a, i
			(e+o)%mod, // 'i' may come after e, o
			i, // 'o' may come after i
			(i+o)%mod // 'u' may come after i, o
	}
	return (a + e + i + o + u) % mod
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Reversing the rules is where the bugs are. Check n = 2 → 10 and n = 5 → 68. Update all five from the old values at once.

</details>

<details><summary>Solution 14 · Jump Game V</summary>

**Idea.** A jump always goes to a lower bar, so there are no cycles: the jumps form a DAG. `memo[i]` = the most bars you can visit starting at i = 1 + the best over the bars i can jump to. Walk left and right up to d steps, and stop at the first bar that is not lower than i.

```go
func maxJumps(arr []int, d int) int {
	memo := make([]int, len(arr)) // memo[i] = most bars visited starting at i (0 = not known yet)
	var visit func(i int) int
	visit = func(i int) int {
		if memo[i] != 0 {
			return memo[i]
		}
		most := 1                          // just bar i
		for _, dir := range []int{-1, 1} { // look left, then right
			for step := 1; step <= d; step++ {
				j := i + dir*step
				if j < 0 || j >= len(arr) || arr[j] >= arr[i] { // a bar this tall blocks everything behind it
					break
				}
				most = max(most, 1+visit(j)) // j is lower: an edge of the DAG
			}
		}
		memo[i] = most
		return most
	}
	best := 0
	for i := range arr {
		best = max(best, visit(i))
	}
	return best
}
```

**Complexity:** O(n · d) time, O(n) space.

**Trap:** Stop at the first bar with `arr[j] >= arr[i]`. Equal bars also block, and the bars behind a blocker are unreachable even if they are lower. Test `[3,3,3,3,3]` → 1.

</details>

<details><summary>Solution 15 · Last Day Where You Can Still Cross</summary>

**Idea.** More water never opens a path, so "can I cross on day d" is true up to some day and false after it. Binary search for the last true day. To check a day, flood the first d cells and run a BFS from every land cell of the top row.

```go
func latestDayToCross(row int, col int, cells [][]int) int {
	// crossable on day d => crossable on every earlier day, so find the first day it fails
	firstBad := sort.Search(len(cells), func(i int) bool { return !canCross(row, col, cells[:i+1]) }) // i+1 = the day
	return firstBad                                                                                   // the day before day firstBad + 1
}

// Can we walk from the top row to the bottom row when these cells are flooded?
func canCross(row, col int, flooded [][]int) bool {
	blocked := make([][]bool, row) // water, or already visited
	for r := range blocked {
		blocked[r] = make([]bool, col)
	}
	for _, cell := range flooded { // input is 1-based
		blocked[cell[0]-1][cell[1]-1] = true
	}
	queue := [][2]int{}
	for c := range col {
		if !blocked[0][c] { // every land cell of the top row is a start
			blocked[0][c] = true
			queue = append(queue, [2]int{0, c})
		}
	}
	for len(queue) > 0 {
		cur := queue[0]
		queue = queue[1:]
		if cur[0] == row-1 { // reached the bottom row
			return true
		}
		for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
			r, c := cur[0]+d[0], cur[1]+d[1]
			if r >= 0 && r < row && c >= 0 && c < col && !blocked[r][c] {
				blocked[r][c] = true
				queue = append(queue, [2]int{r, c})
			}
		}
	}
	return false
}
```

**Complexity:** O(row · col · log(row · col)) time, O(row · col) space.

**Trap:** The cells are **1-based**: subtract 1 from both coordinates. Start the BFS from the whole top row, not just one cell.

</details>

<details><summary>Solution 16 · Maximum Earnings From Taxi</summary>

**Idea.** State: `best[p]` = the most money you can have earned by the time the taxi reaches point p. Either no ride ends at p (`best[p − 1]`), or some ride ends exactly at p, and before it you had `best[start]`. Group the rides by their end point so each one is looked at once.

```go
func maxTaxiEarnings(n int, rides [][]int) int64 {
	endingAt := make([][][]int, n+1) // endingAt[p] = rides that drop off at p
	for _, ride := range rides {
		endingAt[ride[1]] = append(endingAt[ride[1]], ride)
	}
	best := make([]int, n+1) // best[p] = most money earned by point p
	for p := 1; p <= n; p++ {
		best[p] = best[p-1]                // no ride ends here
		for _, ride := range endingAt[p] { // or the last ride ends exactly at p
			earn := ride[1] - ride[0] + ride[2]
			best[p] = max(best[p], best[ride[0]]+earn)
		}
	}
	return int64(best[n])
}
```

**Complexity:** O(n + number of rides) time, O(n + rides) space.

**Trap:** A ride's earning is `end − start + tip`, and it can reach 2·10⁵ per ride over up to 3·10⁴ rides: past 32 bits, which is why the signature returns an `int64`. A ride may start exactly where the last one ended: that's why it reads `best[start]`.

</details>

<details><summary>Solution 17 · Count All Valid Pickup and Delivery Options</summary>

**Idea.** Build the orders one pair at a time. A valid order of k − 1 pairs has 2k − 2 items, so 2k − 1 gaps. Pair k needs P before D: choose two of the 2k slots, `2k(2k − 1)/2 = k(2k − 1)` ways. So `ans[k] = ans[k − 1] · k · (2k − 1)`.

```go
func countOrders(n int) int {
	const mod = 1_000_000_007
	ans := 1 // one pair: only "P1 D1"
	for k := 2; k <= n; k++ {
		ans = ans * (k * (2*k - 1) % mod) % mod // ways to slot pair k into an order of 2k - 2 items
	}
	return ans
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Take `% mod` after each multiplication. `k * (2k − 1)` is up to 5·10⁵ and the running answer up to 10⁹, so one product is far below the 64-bit limit. Check n = 2 → 6 and n = 3 → 90.

</details>

<details><summary>Solution 18 · Stone Game II</summary>

**Idea.** State: `best[i][m]` = the most stones the player to move can get from piles `i..` when M = m. If they take x piles, the opponent then gets `best[i + x][max(m, x)]` from what's left, and the mover gets everything else: `suffix[i] − best[i + x][…]`. Maximise over x. If `i + 2m ≥ n`, take everything.

```go
func stoneGameII(piles []int) int {
	n := len(piles)
	suffix := make([]int, n+1) // suffix[i] = stones in piles i..n-1
	best := make([][]int, n+1) // best[i][m] = most the player to move gets from piles i.. with M = m
	best[n] = make([]int, n+1)
	for i := n - 1; i >= 0; i-- {
		suffix[i] = suffix[i+1] + piles[i]
		best[i] = make([]int, n+1)
		for m := 1; m <= n; m++ {
			if i+2*m >= n { // can take everything that is left
				best[i][m] = suffix[i]
				continue
			}
			for x := 1; x <= 2*m; x++ { // take x piles; the opponent then plays from i + x
				best[i][m] = max(best[i][m], suffix[i]-best[i+x][max(m, x)])
			}
		}
	}
	return best[0][1]
}
```

**Complexity:** O(n³) time, O(n²) space.

**Trap:** The "take everything" case must come first. Otherwise `i + x` can run past the end. M only grows, and it never needs to go above n, so the table is `(n + 1) × (n + 1)`.

</details>

<details><summary>Solution 19 · Frog Jump</summary>

**Idea.** State: (which stone, size of the last jump). From there, try jumps of last − 1, last and last + 1. A hash map from position to stone index makes "is there a stone there?" O(1). Memoise each state so it is solved once.

```go
func canCross(stones []int) bool {
	indexOf := map[int]int{} // stone position -> its index
	for i, p := range stones {
		indexOf[p] = i
	}
	type state struct{ i, last int }
	memo := map[state]bool{} // can the frog finish from stone i after a jump of last?

	var jump func(s state) bool
	jump = func(s state) bool {
		if s.i == len(stones)-1 {
			return true
		}
		if ok, known := memo[s]; known {
			return ok
		}
		ok := false
		for k := max(1, s.last-1); k <= s.last+1 && !ok; k++ { // the frog only moves forward
			if next, found := indexOf[stones[s.i]+k]; found { // is there a stone k units ahead?
				ok = jump(state{next, k})
			}
		}
		memo[s] = ok
		return ok
	}
	return jump(state{0, 0})
}
```

**Complexity:** O(n²) states, each O(1), so O(n²) time and space.

**Trap:** The first jump must be exactly 1: starting from `last = 0` gives that, because the loop starts at `max(1, last-1)`. Memoise the failures too: `memo[s]` returns `false` both for "failed" and for "never tried", so use the two-value form. Test `[0, 2]` → false.

</details>

<details><summary>Solution 20 · Painting the Walls</summary>

**Idea.** While the paid painter spends `time[i]` on wall i, the free painter paints `time[i]` other walls. So paying for wall i "covers" `1 + time[i]` walls. Pick a set of paid walls whose cover adds up to at least n, at the least total cost: a 0/1 knapsack where `best[w]` = the cheapest way to cover at least w walls.

```go
func paintWalls(cost []int, time []int) int {
	n := len(cost)
	best := make([]int, n+1) // best[w] = least money to get at least w walls covered
	for w := 1; w <= n; w++ {
		best[w] = math.MaxInt / 2
	}
	for i, c := range cost {
		for w := n; w >= 1; w-- { // downwards: each wall is paid for at most once (0/1)
			before := max(0, w-1-time[i]) // paid wall i covers itself + time[i] free walls
			best[w] = min(best[w], best[before]+c)
		}
	}
	return best[n]
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** Clamp the index with `max(0, w − 1 − time[i])`: covering more than needed is allowed. Loop w **downwards** so each wall is paid for at most once.

</details>

<details><summary>Solution 21 · Count Palindromic Subsequences</summary>

**Idea.** A length-5 palindrome is `a b x b a`. Fix the middle index. Then count the pairs `(a, b)` at two earlier positions and the pairs `(b, a)` at two later positions, and multiply. Keep 10 × 10 pair counts on each side. When the middle moves one step right, take one digit out of the right side and add one to the left side.

```go
func countPalindromes(s string) int {
	const mod = 1_000_000_007
	var leftCount, rightCount [10]int
	var leftPairs [10][10]int          // leftPairs[a][b]  = pairs i < j before the middle with s[i]=a, s[j]=b
	var rightPairs [10][10]int         // rightPairs[b][a] = pairs k < l after the middle with s[k]=b, s[l]=a
	for p := len(s) - 1; p >= 0; p-- { // start with every pair in the string on the right side
		d := s[p] - '0'
		for y := range 10 {
			rightPairs[d][y] += rightCount[y]
		}
		rightCount[d]++
	}
	total := 0
	for mid := range s {
		d := s[mid] - '0'
		rightCount[d]-- // the middle leaves the right side
		for y := range 10 {
			rightPairs[d][y] -= rightCount[y]
		}
		for a := range 10 {
			for b := range 10 {
				total = (total + leftPairs[a][b]*rightPairs[b][a]) % mod // a b [mid] b a
			}
		}
		for x := range 10 { // the middle joins the left side
			leftPairs[x][d] += leftCount[x]
		}
		leftCount[d]++
	}
	return total
}
```

**Complexity:** O(n · 100) time, O(100) space.

**Trap:** The right pairs are `(b, a)`, the mirror of the left `(a, b)`. When a digit d leaves the right side, it was the **first** element of the pairs `(d, y)`, so subtract `rightCount[y]` after decrementing d's own count. One product is at most about 5·10⁷ × 5·10⁷, which fits in Go's 64-bit `int`.

</details>

<details><summary>Solution 22 · Arithmetic Slices II - Subsequence</summary>

**Idea.** State: `count[i][d]` = the number of subsequences of length ≥ 2 ending at i with difference d. For each j < i, every such subsequence ending at j, extended by nums[i], has length ≥ 3, so it is counted in the answer. Then (j, i) itself starts a new length-2 one.

```go
func numberOfArithmeticSlices(nums []int) int {
	total := 0
	count := make([]map[int]int, len(nums)) // count[i][d] = subsequences of length >= 2 ending at i with difference d
	for i, x := range nums {
		count[i] = map[int]int{}
		for j, y := range nums[:i] {
			d := x - y
			endingAtJ := count[j][d]
			total += endingAtJ           // each one + nums[i] now has length >= 3
			count[i][d] += endingAtJ + 1 // + 1 for the new pair (j, i)
		}
	}
	return total
}
```

**Complexity:** O(n²) time and space (hash maps).

**Trap:** Values go up to ±2³¹, so `nums[i] − nums[j]` needs a 64-bit type (Go's `int` is one). Only add the subsequences that **already** ended at j to the total, never the new pair. Test `[7,7,7,7,7]` → 16.

</details>

<details><summary>Solution 23 · Tallest Billboard</summary>

**Idea.** State: `tallest[diff]` = the tallest the taller side can be when the two sides differ by diff. Each rod is skipped, added to the taller side (diff grows), or added to the shorter side (diff shrinks, or the sides swap). The answer is `tallest[0]`.

```go
func tallestBillboard(rods []int) int {
	sum := 0
	for _, r := range rods {
		sum += r
	}
	tallest := make([]int, sum+1) // tallest[diff] = biggest taller side when the sides differ by diff
	for diff := 1; diff <= sum; diff++ {
		tallest[diff] = -1 // impossible
	} // tallest[0] = 0: no rods used, both sides 0
	for _, r := range rods {
		next := slices.Clone(tallest) // choice 1: skip the rod
		for diff, taller := range tallest {
			if taller < 0 {
				continue
			}
			if diff+r <= sum { // choice 2: add it to the taller side
				next[diff+r] = max(next[diff+r], taller+r)
			}
			grown := taller - diff + r // choice 3: add it to the shorter side
			newDiff := max(grown-taller, taller-grown)
			next[newDiff] = max(next[newDiff], grown, taller)
		}
		tallest = next
	}
	return tallest[0] // equal sides
}
```

**Complexity:** O(n · sum) time, O(sum) space (sum ≤ 5000).

**Trap:** Read from the old array and write to a copy, or one rod gets used twice. Adding to the shorter side can flip which side is taller: take `abs` and keep the larger side. Test `[1, 2]` → 0.

</details>

<details><summary>Solution 24 · Allocate Mailboxes</summary>

**Idea.** After sorting, each mailbox serves a contiguous group of houses, and the best spot for one mailbox is the group's median. Precompute `groupCost[i][j]`. Then `best[g][i]` = the cheapest way to serve the first i houses with g mailboxes: try every start of the last group.

```go
func minDistance(houses []int, k int) int {
	n := len(houses)
	slices.Sort(houses)
	groupCost := make([][]int, n) // groupCost[i][j] = one mailbox at the median of houses i..j
	for i := range groupCost {
		groupCost[i] = make([]int, n)
		for j := i; j < n; j++ {
			median := houses[(i+j)/2]
			for _, h := range houses[i : j+1] {
				groupCost[i][j] += max(h-median, median-h)
			}
		}
	}
	const inf = math.MaxInt / 2
	best := make([][]int, k+1) // best[g][i] = least cost for the first i houses with g mailboxes
	for g := range best {
		best[g] = make([]int, n+1)
		for i := range best[g] {
			best[g][i] = inf
		}
	}
	best[0][0] = 0
	for g := 1; g <= k; g++ {
		for i := 1; i <= n; i++ {
			for start := g - 1; start < i; start++ { // the last group is houses start..i-1
				best[g][i] = min(best[g][i], best[g-1][start]+groupCost[start][i-1])
			}
		}
	}
	return best[k][n]
}
```

**Complexity:** O(n³ + k · n²) time, O(n²) space.

**Trap:** Sort first: the houses come unsorted, and "contiguous group" means nothing otherwise. The median, not the mean, minimises the total distance. With an even group, either middle house works.

</details>

<details><summary>Solution 25 · Paint House III</summary>

**Idea.** State: (house, last colour, neighbourhoods so far). For house i with colour c, the earlier houses had some colour prev. If prev = c, the group count stays the same; otherwise it is one more. Painted houses only allow their own colour, at cost 0.

```go
func minCost(houses []int, cost [][]int, m int, n int, target int) int {
	const inf = math.MaxInt / 2
	table := func() [][]int { // [c][g] = least cost so far, last house colour c, g neighbourhoods
		t := make([][]int, n+1)
		for c := range t {
			t[c] = make([]int, target+1)
			for g := range t[c] {
				t[c][g] = inf
			}
		}
		return t
	}
	paint := func(i, c int) int { // the cost of house i ending up in colour c
		if houses[i] == 0 {
			return cost[i][c-1]
		}
		if houses[i] == c { // a painted house keeps its colour
			return 0
		}
		return inf
	}
	best := table()
	for c := 1; c <= n; c++ { // the first house
		best[c][1] = paint(0, c)
	}
	for i := 1; i < m; i++ {
		next := table()
		for c := 1; c <= n; c++ {
			price := paint(i, c)
			if price == inf {
				continue
			}
			for g := 1; g <= target; g++ {
				for prev := 1; prev <= n; prev++ {
					prevGroups := g
					if prev != c { // a colour change starts a new neighbourhood
						prevGroups = g - 1
					}
					if before := best[prev][prevGroups]; before < inf {
						next[c][g] = min(next[c][g], before+price)
					}
				}
			}
		}
		best = next
	}
	answer := inf
	for c := 1; c <= n; c++ {
		answer = min(answer, best[c][target])
	}
	if answer == inf {
		return -1
	}
	return answer
}
```

**Complexity:** O(m · n² · target) time, O(n · target) space.

**Trap:** The colours are 1-based but `cost[i]` is 0-based: use `cost[i][c − 1]`. Already painted houses cost nothing and can't change. Return −1 when nothing reaches exactly `target` groups.

</details>

<details><summary>Solution 26 · Number of Ways to Stay in the Same Place After Some Steps</summary>

**Idea.** State: `ways[p]` = ways to be at position p after the steps so far. Each step comes from staying, from p − 1, or from p + 1. A position further than `steps / 2` can't get back to 0 in time, so cap the array there. Without the cap it would be 10⁶ wide.

```go
func numWays(steps int, arrLen int) int {
	const mod = 1_000_000_007
	maxPos := min(arrLen-1, steps/2) // past steps / 2 you can't walk back to 0 in time
	ways := make([]int, maxPos+1)    // ways[p] = ways to stand at p after the steps so far
	ways[0] = 1
	for range steps {
		next := make([]int, maxPos+1)
		for p, w := range ways { // w: stayed
			if p > 0 { // stepped right from p - 1
				w += ways[p-1]
			}
			if p < maxPos { // stepped left from p + 1
				w += ways[p+1]
			}
			next[p] = w % mod
		}
		ways = next
	}
	return ways[0]
}
```

**Complexity:** O(steps · min(steps, arrLen)) time, O(min(steps, arrLen)) space.

**Trap:** The cap is `min(arrLen − 1, steps / 2)`. Forgetting `arrLen − 1` lets the pointer leave a short array, and forgetting `steps / 2` makes 500 × 10⁶ work.

</details>

<details><summary>Solution 27 · Freedom Trail</summary>

**Idea.** State: `best[p]` = the fewest rotations so far, with ring position p at 12:00 after spelling the key's prefix. For the next key character, try every ring position holding it and every previous position, paying the circular distance `min(|p − q|, n − |p − q|)`. Add one press per character at the end.

```go
func findRotateSteps(ring string, key string) int {
	n := len(ring)
	const inf = math.MaxInt / 2
	best := make([]int, n) // best[p] = fewest rotations so far, with ring position p at 12:00
	for p := 1; p < n; p++ {
		best[p] = inf // we start at position 0
	}
	for _, ch := range []byte(key) {
		next := make([]int, n)
		for p := range next {
			next[p] = inf
			if ring[p] != ch { // only positions holding ch can be pressed
				continue
			}
			for q, before := range best {
				dist := max(p-q, q-p)
				next[p] = min(next[p], before+min(dist, n-dist)) // turn the shorter way round
			}
		}
		best = next
	}
	return slices.Min(best) + len(key) // plus one button press per character
}
```

**Complexity:** O(key · ring²) time, O(ring) space.

**Trap:** A greedy "nearest copy" choice fails: a farther copy can make the next letters cheaper, which is why every copy is a state. Rotation is circular, so take the shorter way round. Don't forget the `+ len(key)` presses.

</details>

<details><summary>Solution 28 · Maximum Value of K Coins From Piles</summary>

**Idea.** Each pile is a group: you take its top t coins for some t, worth the prefix sum of the pile. `best[c]` = the most value with c coins from the piles seen so far. For each pile, try every t and combine it with `best[c − t]` from before this pile.

```go
func maxValueOfCoins(piles [][]int, k int) int {
	best := make([]int, k+1) // best[c] = most value with c coins from the piles seen so far
	for _, pile := range piles {
		next := slices.Clone(best) // take 0 coins from this pile
		top := 0                   // value of the top t coins of this pile (prefix sum)
		for t := 1; t <= min(k, len(pile)); t++ {
			top += pile[t-1]
			for c := t; c <= k; c++ {
				next[c] = max(next[c], best[c-t]+top) // take exactly t from this pile
			}
		}
		best = next
	}
	return best[k]
}
```

**Complexity:** O(total coins · k) time, O(k) space.

**Trap:** Read from `best` (before this pile) and write to `next`. Updating in place would take coins from the same pile twice. From a pile you can only take its **top** coins, so the value is a prefix sum, not the best t coins.

</details>

<details><summary>Solution 29 · Minimum Total Distance Traveled</summary>

**Idea.** Sort the robots and the factories by position. Then some optimal plan has each factory repairing a contiguous block of robots, because crossing assignments can be swapped without getting longer. `best[j][i]` = the least distance to repair the first i robots with the first j factories: factory j repairs the last t robots, for t up to its limit.

```go
func minimumTotalDistance(robot []int, factory [][]int) int64 {
	slices.Sort(robot)
	slices.SortFunc(factory, func(a, b []int) int { return cmp.Compare(a[0], b[0]) })
	const inf = math.MaxInt / 4
	best := make([]int, len(robot)+1) // best[i] = least distance to repair the first i robots with the factories so far
	for i := 1; i <= len(robot); i++ {
		best[i] = inf
	}
	for _, f := range factory {
		pos, limit := f[0], f[1]
		next := slices.Clone(best) // this factory repairs nobody
		for i := 1; i <= len(robot); i++ {
			walk := 0
			for t := 1; t <= min(limit, i); t++ { // this factory repairs the last t robots
				walk += max(robot[i-t]-pos, pos-robot[i-t])
				next[i] = min(next[i], best[i-t]+walk)
			}
		}
		best = next
	}
	return int64(best[len(robot)])
}
```

**Complexity:** O(factories · robots · limit) time, O(factories · robots) space.

**Trap:** Distances reach 2·10⁹ per robot, which is why the signature returns an `int64`. Sort **both** lists. Make the "unreachable" value `math.MaxInt / 4`, not `math.MaxInt`, so that adding a walk to it never overflows.

</details>

<details><summary>Solution 30 · Minimum Number of Operations to Make Array Continuous</summary>

**Idea.** This one is not DP. The final array is `v, v + 1, …, v + n − 1` for some v. Keep as many existing values as possible and change the rest. Sort, remove duplicates, and for each left end `vals[left]` slide a pointer to count the distinct values inside `[vals[left], vals[left] + n − 1]`.

```go
func minOperations(nums []int) int {
	n := len(nums)
	vals := slices.Clone(nums)
	slices.Sort(vals)
	vals = slices.Compact(vals) // sorted, no duplicates
	keep, right := 0, 0
	for left, low := range vals { // the final range starts at vals[left]
		for right < len(vals) && vals[right] <= low+n-1 {
			right++
		}
		keep = max(keep, right-left) // values already inside [low, low + n - 1]
	}
	return n - keep // change everything else
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** The range width uses the **original** n, not the count after removing duplicates. Duplicates always need changing, so removing them before counting is right. Test `[5, 5, 5]` → 2.

</details>
