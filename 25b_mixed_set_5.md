# Mixed Set V — after Chapter 25

> 25 problems, unlabeled, drawn from Ch 1–25

Same rules as before. For graph-flavoured problems, the first line you write must be **the model**: what the vertices are, what the edges are, and whether edges are weighted or directed. Then choose the algorithm (Ch 23 §9 for paths). Perform mode: Medium 25 minutes, Hard 45 minutes. The target is ≥ 70% solved and ≥ 70% chosen correctly.

**Checkpoint:** this set at ≥ 70%, and 3 of 4 solved in most contests.

---

## The set

1. [Number of Closed Islands](https://leetcode.com/problems/number-of-closed-islands/)
2. [Reorder Routes to Make All Paths Lead to the City Zero](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/)
3. [Minimize Hamming Distance After Swap Operations](https://leetcode.com/problems/minimize-hamming-distance-after-swap-operations/)
4. [Time Needed to Inform All Employees](https://leetcode.com/problems/time-needed-to-inform-all-employees/)
5. [Count Sub Islands](https://leetcode.com/problems/count-sub-islands/)
6. [Shortest Path with Alternating Colors](https://leetcode.com/problems/shortest-path-with-alternating-colors/)
7. [Maximal Network Rank](https://leetcode.com/problems/maximal-network-rank/)
8. [Find the Safest Path in a Grid](https://leetcode.com/problems/find-the-safest-path-in-a-grid/)
9. [Count Unreachable Pairs of Nodes in an Undirected Graph](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/)
10. [Path With Maximum Gold](https://leetcode.com/problems/path-with-maximum-gold/)
11. [Minimum Score of a Path Between Two Cities](https://leetcode.com/problems/minimum-score-of-a-path-between-two-cities/)
12. [Regions Cut By Slashes](https://leetcode.com/problems/regions-cut-by-slashes/)
13. [Number of Restricted Paths From First to Last Node](https://leetcode.com/problems/number-of-restricted-paths-from-first-to-last-node/)
14. [Coloring A Border](https://leetcode.com/problems/coloring-a-border/)
15. [Maximum Total Importance of Roads](https://leetcode.com/problems/maximum-total-importance-of-roads/)
16. [Count the Number of Complete Components](https://leetcode.com/problems/count-the-number-of-complete-components/)
17. [Escape the Spreading Fire](https://leetcode.com/problems/escape-the-spreading-fire/)
18. [Trapping Rain Water II](https://leetcode.com/problems/trapping-rain-water-ii/)
19. [Process Restricted Friend Requests](https://leetcode.com/problems/process-restricted-friend-requests/)
20. [Minimum Moves to Move a Box to Their Target Location](https://leetcode.com/problems/minimum-moves-to-move-a-box-to-their-target-location/)
21. [Divide Nodes Into the Maximum Number of Groups](https://leetcode.com/problems/divide-nodes-into-the-maximum-number-of-groups/)
22. [Cut Off Trees for Golf Event](https://leetcode.com/problems/cut-off-trees-for-golf-event/)
23. [Minimum Cost Walk in Weighted Graph](https://leetcode.com/problems/minimum-cost-walk-in-weighted-graph/)
24. [Maximum Number of Points From Grid Queries](https://leetcode.com/problems/maximum-number-of-points-from-grid-queries/)
25. [Minimum Rounds to Complete All Tasks](https://leetcode.com/problems/minimum-rounds-to-complete-all-tasks/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Flood fill from the border, then count | 21 | Sink every land component touching the border first; count what's left |
| 2 | DFS with edge-direction flags | 21 | Traverse as undirected from 0; count the edges that point away from 0 |
| 3 | DSU + multiset compare per group | 24, 7 | Positions in one swap-group can be arranged freely; match the value counts per group |
| 4 | Tree DFS, maximum path cost | 19, 21 | Time to reach a node = the parent's time + the parent's inform time; take the max |
| 5 | Flood fill with a containment check | 21 | A grid-2 island counts if none of its cells is water in grid 1 |
| 6 | BFS on (node, last colour) | 21 | Augmented state: the colour of the last edge used |
| 7 | Degrees + an adjacency check | 21 | deg[a] + deg[b] − (1 if a–b is an edge); try all pairs |
| 8 | Multi-source BFS + binary search (or max-min Dijkstra) | 21, 10, 23 | Distance from every cell to the nearest thief, then maximise the minimum along a path |
| 9 | Components + counting | 21, 24 | Σ size · (n − size) / 2 |
| 10 | Backtracking | 6 | DFS from every gold cell, undoing as you return |
| 11 | Component minimum edge | 21, 24 | You can reuse roads, so the answer is the smallest edge in 1's component |
| 12 | Upscale to 3×3, or DSU on triangles | 21, 24 | Draw the slashes on a 3× grid and count regions |
| 13 | Dijkstra + DAG DP by distance | 23, 22 | Restricted edges go strictly down in distance-to-n: count paths in that order |
| 14 | Flood fill + border rule | 21 | A component cell is on the border if a neighbour is outside or differs |
| 15 | Greedy: sort by degree | 2, 9 | The highest degree gets the highest value (exchange argument) |
| 16 | Components + edge count check | 21, 24 | A component of size k is complete iff it has k(k − 1)/2 edges |
| 17 | Binary search on the wait + BFS (or two BFS) | 10, 21 | Fire arrival times by multi-source BFS; can you stay ahead of them after waiting w? |
| 18 | Heap BFS from the boundary | 15, 23 | Process the lowest boundary cell first; water level = the max seen so far |
| 19 | DSU with tentative unions | 24 | Accept a request only if it wouldn't merge any restricted pair |
| 20 | BFS on (box, player) with an inner reachability BFS | 21 | The state is the box position + the player's side; a push costs 1 |
| 21 | Bipartite check + BFS depth per component | 21 | Not bipartite → −1; otherwise the sum over components of the max BFS depth |
| 22 | Sort trees + repeated BFS | 9, 21 | Visit the trees in height order; sum the BFS distances between them |
| 23 | DSU with component AND | 24, 17 | Within a component you can walk every edge, so the answer is the AND of all its edges |
| 24 | Offline sorted queries + heap expansion | 15, 24 | Expand from (0, 0) by increasing cell value; answer queries in sorted order |
| 25 | Counting + ⌈f / 3⌉ | 7, 18 | Impossible if some count is 1; otherwise ⌈f / 3⌉ rounds per task |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. Every problem here is on LeetCode: each solution is the function only (where one says `uses DSU` or `uses Heap`, paste that type with it). Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Number of Closed Islands</summary>

**Idea.** An island is closed unless some of its land touches the grid's edge. So first flood-fill every land cell on the border, turning its whole island into water. Every island that's left can't reach the edge. Count those with one more flood fill each.

```go
func closedIsland(grid [][]int) int {
	m, n := len(grid), len(grid[0])
	var sink func(r, c int)
	sink = func(r, c int) { // flood fill: turn a whole island (0s) into water (1s)
		if r < 0 || c < 0 || r >= m || c >= n || grid[r][c] != 0 {
			return
		}
		grid[r][c] = 1 // mark as visited by making it water
		sink(r+1, c)
		sink(r-1, c)
		sink(r, c+1)
		sink(r, c-1)
	}
	for r := range m { // land touching the border can never be closed
		sink(r, 0)
		sink(r, n-1)
	}
	for c := range n {
		sink(0, c)
		sink(m-1, c)
	}
	count := 0
	for r := range m {
		for c := range n {
			if grid[r][c] == 0 { // every island left is surrounded by water
				count++
				sink(r, c)
			}
		}
	}
	return count
}
```

**Complexity:** O(m·n) time, O(m·n) recursion stack in the worst case (a 100×100 grid, which fits).

**Trap:** Here **0 is land** and 1 is water, the opposite of Number of Islands. Sink the border islands **before** counting, not during. Test a grid that is all land → 0.

</details>

<details><summary>Solution 2 · Reorder Routes to Make All Paths Lead to the City Zero</summary>

**Idea.** The model: cities are vertices, roads are directed edges, and ignoring direction they form a tree. Store each road in both directions with a flag: 1 if walking that way follows the road as given. Traverse from city 0. Every edge you cross while walking outward must point back toward 0, so each flagged (outward-pointing) road you cross needs one flip.

```go
func minReorder(n int, connections [][]int) int {
	type edge struct{ to, away int } // away = 1 if the road points away from us
	adj := make([][]edge, n)
	for _, c := range connections {
		adj[c[0]] = append(adj[c[0]], edge{c[1], 1}) // walking a → b follows the road: away from 0
		adj[c[1]] = append(adj[c[1]], edge{c[0], 0}) // walking b → a goes against it: already toward 0
	}
	visited := make([]bool, n)
	visited[0] = true
	stack := []int{0}
	flips := 0
	for len(stack) > 0 {
		city := stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		for _, e := range adj[city] {
			if visited[e.to] { // the parent: that road was handled already
				continue
			}
			visited[e.to] = true
			flips += e.away // the road points away from 0: flip it
			stack = append(stack, e.to)
		}
	}
	return flips
}
```

**Complexity:** O(n) time and space.

**Trap:** Without the reverse entries, the traversal from 0 can't reach cities whose road points toward 0. n goes up to 5·10⁴ and the tree can be a chain, so use an explicit stack rather than recursion. Test `[[1,0],[2,0]]` → 0.

</details>

<details><summary>Solution 3 · Minimize Hamming Distance After Swap Operations</summary>

**Idea.** Swaps can be repeated and chained, so within one connected group of positions (union the swap pairs) the values can be arranged in any order. Count the source values in each group. For each position, if its target value is still available in its group, use one up; otherwise that position stays different.

```go
// uses DSU (Ch 24 §0)
func minimumHammingDistance(source []int, target []int, allowedSwaps [][]int) int {
	dsu := NewDSU(len(source))
	for _, s := range allowedSwaps { // swaps chain: a whole group can be rearranged freely
		dsu.union(s[0], s[1])
	}
	type key struct{ root, value int }
	unused := map[key]int{} // copies of each value in source, per group
	for i, x := range source {
		unused[key{dsu.find(i), x}]++
	}
	distance := 0
	for i, x := range target {
		k := key{dsu.find(i), x}
		if unused[k] > 0 { // a matching value in the same group: use it up
			unused[k]--
		} else { // nothing in the group can match this position
			distance++
		}
	}
	return distance
}
```

**Complexity:** O(n + s · α(n)) time, where s is the number of swaps; O(n) space.

**Trap:** A group is any connected set of positions, not just the pairs given directly: [0,4],[4,2] lets 0 and 2 swap. Compare the values as counts per group, not by position. Test no swaps at all → plain Hamming distance.

</details>

<details><summary>Solution 4 · Time Needed to Inform All Employees</summary>

**Idea.** The managers form a tree rooted at the head. An employee hears the news when their manager does, plus the manager's `informTime`. Walk down from the head, filling in each person's time from their manager's. The answer is the largest time, the last person to hear.

```go
func numOfMinutes(n int, headID int, manager []int, informTime []int) int {
	reports := make([][]int, n) // the tree: manager → direct reports
	for i, m := range manager {
		if m != -1 {
			reports[m] = append(reports[m], i)
		}
	}
	heardAt := make([]int, n) // minute at which employee i hears the news
	stack := []int{headID}
	answer := 0
	for len(stack) > 0 {
		boss := stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		answer = max(answer, heardAt[boss]) // everyone is informed when the last one hears
		for _, e := range reports[boss] {
			heardAt[e] = heardAt[boss] + informTime[boss] // the boss's time to pass it on
			stack = append(stack, e)
		}
	}
	return answer
}
```

**Complexity:** O(n) time and space.

**Trap:** Add the **manager's** inform time, not the employee's own. The company can be a chain of 10⁵ people; the explicit stack handles that in any language. Test a single employee → 0.

</details>

<details><summary>Solution 5 · Count Sub Islands</summary>

**Idea.** Flood-fill each island in grid 2. It's a sub-island only if every one of its cells is land in grid 1. Track that with a flag while the fill visits each cell, and count the island if the flag is still true at the end.

```go
func countSubIslands(grid1 [][]int, grid2 [][]int) int {
	m, n, count := len(grid2), len(grid2[0]), 0
	for r := range m {
		for c := range n {
			if grid2[r][c] != 1 {
				continue
			}
			inside := true  // is every cell of this island land in grid1?
			grid2[r][c] = 0 // visited
			queue := [][2]int{{r, c}}
			for len(queue) > 0 {
				cell := queue[0]
				queue = queue[1:]
				if grid1[cell[0]][cell[1]] == 0 { // keep going: the whole island must be sunk
					inside = false
				}
				for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
					nr, nc := cell[0]+d[0], cell[1]+d[1]
					if nr < 0 || nc < 0 || nr >= m || nc >= n || grid2[nr][nc] != 1 {
						continue
					}
					grid2[nr][nc] = 0
					queue = append(queue, [2]int{nr, nc})
				}
			}
			if inside {
				count++
			}
		}
	}
	return count
}
```

**Complexity:** O(m·n) time and space.

**Trap:** Don't stop the fill at the first cell that is water in grid 1. The rest of the island would stay unvisited and later be counted as a separate island. With a recursive fill, `ok = ok && fill(...)` short-circuits and has the same bug. The grid can be 500×500, so a single island has up to 2.5·10⁵ cells; BFS with a queue avoids recursion that deep.

</details>

<details><summary>Solution 6 · Shortest Path with Alternating Colors</summary>

**Idea.** The model: vertices are nodes and edges are directed and coloured. The rule depends on the colour of the last edge, so make that part of the state: BFS over (node, colour of the last edge). From state (u, c), you may only take edges of the other colour. Start from both (0, red) and (0, blue) at distance 0, and each node's answer is the better of its two states.

```go
func shortestAlternatingPaths(n int, redEdges [][]int, blueEdges [][]int) []int {
	type state struct{ node, colour int } // colour of the last edge: 0 = red, 1 = blue
	adj := make([][]state, n)
	for _, e := range redEdges {
		adj[e[0]] = append(adj[e[0]], state{e[1], 0})
	}
	for _, e := range blueEdges {
		adj[e[0]] = append(adj[e[0]], state{e[1], 1})
	}
	dist := map[state]int{{0, 0}: 0, {0, 1}: 0} // at the start, either colour may come next
	queue := []state{{0, 0}, {0, 1}}
	for len(queue) > 0 {
		s := queue[0]
		queue = queue[1:]
		for _, e := range adj[s.node] {
			if _, seen := dist[e]; seen || e.colour == s.colour { // must switch colour; skip seen states
				continue
			}
			dist[e] = dist[s] + 1
			queue = append(queue, e)
		}
	}
	answer := make([]int, n)
	for i := range answer {
		answer[i] = -1
		for colour := range 2 {
			if d, ok := dist[state{i, colour}]; ok && (answer[i] == -1 || d < answer[i]) {
				answer[i] = d
			}
		}
	}
	return answer
}
```

**Complexity:** O(n + e) time, where e is the number of edges; O(n + e) space.

**Trap:** Marking only nodes as visited is wrong: reaching a node by a red edge doesn't make the blue-edge arrival useless. Self-loops and parallel edges are allowed, and a self-loop can be the only way to switch colour. Test red `[[0,1],[1,2]]`, blue `[[1,1]]` → `[0,1,3]`.

</details>

<details><summary>Solution 7 · Maximal Network Rank</summary>

**Idea.** The rank of a pair is the roads touching either city: `degree[a] + degree[b]`, minus 1 if a road joins a and b directly, because that road was counted twice. With n ≤ 100, try every pair, using an adjacency matrix for the "directly joined" check.

```go
func maximalNetworkRank(n int, roads [][]int) int {
	degree := make([]int, n)
	shared := make([][]int, n) // shared[a][b] = 1 if a road joins a and b
	for i := range shared {
		shared[i] = make([]int, n)
	}
	for _, r := range roads {
		degree[r[0]]++
		degree[r[1]]++
		shared[r[0]][r[1]], shared[r[1]][r[0]] = 1, 1
	}
	best := 0
	for a := range n {
		for b := range a {
			best = max(best, degree[a]+degree[b]-shared[a][b]) // a shared road counts once
		}
	}
	return best
}
```

**Complexity:** O(n² + e) time, O(n²) space.

**Trap:** Subtract the shared road only when a and b are directly connected. Taking just the two largest degrees isn't safe either, because of that minus 1 and because of ties. Test no roads → 0.

</details>

<details><summary>Solution 8 · Find the Safest Path in a Grid</summary>

**Idea.** First, the distance from every cell to its nearest thief: one multi-source BFS that starts from all thieves at once. Then binary search the answer s: can you walk from corner to corner using only cells with distance ≥ s? That is a plain BFS, and it's monotonic: if s works, every smaller s works too.

```go
var dirs = [4][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}}

func maximumSafenessFactor(grid [][]int) int {
	n := len(grid)
	dist := make([][]int, n) // Manhattan distance to the nearest thief
	queue := [][2]int{}
	for r := range n {
		dist[r] = make([]int, n)
		for c := range n {
			dist[r][c] = -1
			if grid[r][c] == 1 { // multi-source BFS: every thief starts at distance 0
				dist[r][c] = 0
				queue = append(queue, [2]int{r, c})
			}
		}
	}
	for len(queue) > 0 {
		r, c := queue[0][0], queue[0][1]
		queue = queue[1:]
		for _, d := range dirs {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nc < 0 || nr >= n || nc >= n || dist[nr][nc] != -1 {
				continue
			}
			dist[nr][nc] = dist[r][c] + 1
			queue = append(queue, [2]int{nr, nc})
		}
	}
	lo, hi := 0, min(dist[0][0], dist[n-1][n-1]) // the path contains both corners
	for lo < hi {                                // the largest safeness that still lets us through
		mid := (lo + hi + 1) / 2
		if canCross(dist, mid) {
			lo = mid
		} else {
			hi = mid - 1
		}
	}
	return lo
}

// Can we walk from (0, 0) to (n-1, n-1) using only cells at distance ≥ safe from every thief?
func canCross(dist [][]int, safe int) bool {
	n := len(dist)
	seen := make([]bool, n*n) // cell id = r * n + c
	seen[0] = true
	queue := [][2]int{{0, 0}}
	for len(queue) > 0 {
		r, c := queue[0][0], queue[0][1]
		queue = queue[1:]
		if r == n-1 && c == n-1 {
			return true
		}
		for _, d := range dirs {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nc < 0 || nr >= n || nc >= n || seen[nr*n+nc] || dist[nr][nc] < safe {
				continue
			}
			seen[nr*n+nc] = true
			queue = append(queue, [2]int{nr, nc})
		}
	}
	return false
}
```

**Complexity:** O(n² log n) time, O(n²) space.

**Trap:** Running a separate BFS from each thief is O(n⁴); start all the thieves in one queue. The path includes both corners, so the answer can't be more than `min(dist[0][0], dist[n−1][n−1])`. Use that as the upper bound. Test a thief in a corner → 0.

</details>

<details><summary>Solution 9 · Count Unreachable Pairs of Nodes in an Undirected Graph</summary>

**Idea.** Two nodes are unreachable exactly when they're in different components. Find the components with a DSU. A component of size s has s · (n − s) pairs with nodes outside it. Adding that over all components counts each pair twice (once from each side), so halve the total.

```go
// uses DSU (Ch 24 §0)
func countPairs(n int, edges [][]int) int64 {
	dsu := NewDSU(n)
	for _, e := range edges {
		dsu.union(e[0], e[1])
	}
	pairs := 0
	for i := range n { // each node × every node outside its component
		pairs += n - dsu.sizeOf(i)
	}
	return int64(pairs / 2) // every pair was counted from both of its sides
}
```

**Complexity:** O(n + e · α(n)) time, O(n) space.

**Trap:** The answer can reach about n²/2 = 5·10⁹ for n = 10⁵ with no edges. That's past 32 bits, which is why the signature returns an `int64`. Test no edges with n = 10⁵ → 4999950000.

</details>

<details><summary>Solution 10 · Path With Maximum Gold</summary>

**Idea.** Try every gold cell as a start and backtrack: take the cell's gold, mark it as used by setting it to 0, explore the four neighbours, then put the gold back. At most 25 cells hold gold, and each cell has at most 3 new directions after the first step, so the search is small.

```go
func getMaximumGold(grid [][]int) int {
	// The most gold on a path that starts at (r, c) and never revisits a cell.
	var collect func(r, c int) int
	collect = func(r, c int) int {
		if r < 0 || c < 0 || r >= len(grid) || c >= len(grid[0]) || grid[r][c] == 0 {
			return 0
		}
		gold := grid[r][c]
		grid[r][c] = 0 // choose: mark as used on this path
		bestNext := max(collect(r+1, c), collect(r-1, c), collect(r, c+1), collect(r, c-1))
		grid[r][c] = gold // undo: other paths may use this cell
		return gold + bestNext
	}
	best := 0
	for r := range grid {
		for c := range grid[r] { // try every starting cell
			best = max(best, collect(r, c))
		}
	}
	return best
}
```

**Complexity:** O(g · 3^g) time in the worst case, where g ≤ 25 is the number of gold cells; O(g) stack.

**Trap:** Restore the cell after exploring (the undo). Otherwise other paths can't use it and the answer comes out too small. The test checks that the grid is unchanged afterwards. Test a grid with no gold → 0.

</details>

<details><summary>Solution 11 · Minimum Score of a Path Between Two Cities</summary>

**Idea.** The model: cities are vertices and roads are undirected weighted edges. A path may repeat roads and cities, so from 1 you can detour along **any** road in 1's component and then continue to n. The score is therefore the smallest road anywhere in the component containing 1 (and n). Union all the roads, then take the minimum over the roads in 1's component.

```go
// uses DSU (Ch 24 §0)
func minScore(n int, roads [][]int) int {
	dsu := NewDSU(n + 1) // cities are 1..n
	for _, r := range roads {
		dsu.union(r[0], r[1])
	}
	best := math.MaxInt
	for _, r := range roads {
		if dsu.connected(r[0], 1) { // any road in 1's component can be walked on the way
			best = min(best, r[2])
		}
	}
	return best
}
```

**Complexity:** O(n + e · α(n)) time, O(n) space.

**Trap:** This is not a shortest-path problem: Dijkstra answers a different question. Only look at roads whose ends are in 1's component; a smaller road in another component doesn't count. The cities are 1-indexed, so make the DSU of size n + 1.

</details>

<details><summary>Solution 12 · Regions Cut By Slashes</summary>

**Idea.** Draw the grid at 3× size: each cell becomes a 3×3 block of pixels, and a slash blocks the 3 pixels on its diagonal. Now the regions are just the connected groups of open pixels, so count them with flood fill.

```go
func regionsBySlashes(grid []string) int {
	n := len(grid)
	size := 3 * n
	wall := make([][]bool, size) // each cell becomes a 3×3 block of pixels
	for i := range wall {
		wall[i] = make([]bool, size)
	}
	for r := range n {
		for c := range n {
			for i := range 3 {
				if grid[r][c] == '/' { // the anti-diagonal of the block
					wall[3*r+i][3*c+2-i] = true
				} else if grid[r][c] == '\\' { // the main diagonal of the block
					wall[3*r+i][3*c+i] = true
				}
			}
		}
	}
	var fill func(r, c int)
	fill = func(r, c int) { // flood fill; visited pixels become walls
		if r < 0 || c < 0 || r >= size || c >= size || wall[r][c] {
			return
		}
		wall[r][c] = true
		fill(r+1, c)
		fill(r-1, c)
		fill(r, c+1)
		fill(r, c-1)
	}
	regions := 0
	for r := range size {
		for c := range size {
			if !wall[r][c] { // an unvisited open pixel starts a new region
				regions++
				fill(r, c)
			}
		}
	}
	return regions
}
```

**Complexity:** O(n²) time and space (9n² pixels).

**Trap:** A 2×2 block per cell is not enough. The diagonal walls then touch only at corners, and the regions leak through them. In Go source, the backslash character is written `'\\'`. Test `["/\\","\\/"]` → 5.

</details>

<details><summary>Solution 13 · Number of Restricted Paths From First to Last Node</summary>

**Idea.** Step 1: Dijkstra from node n, which gives `distanceToLastNode` for every node. Step 2: a restricted path only moves to a node with a strictly smaller distance, so the allowed moves form a DAG. Process the nodes in increasing distance: `ways[u]` = the sum of `ways[v]` over neighbours v that are closer to n, with `ways[n] = 1`. Each `ways[v]` is already final when it's used.

```go
// uses Heap (Ch 4 §4)
type edge struct{ to, w int }
type item struct{ dist, node int }

func countRestrictedPaths(n int, edges [][]int) int {
	const mod = 1_000_000_007
	adj := make([][]edge, n+1) // cities are 1..n
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], edge{e[1], e[2]})
		adj[e[1]] = append(adj[e[1]], edge{e[0], e[2]})
	}
	// 1. Dijkstra from n: dist[x] = distanceToLastNode(x).
	dist := make([]int, n+1)
	for i := range dist {
		dist[i] = math.MaxInt
	}
	dist[n] = 0
	order := []int{} // the nodes in increasing dist order: the order in which they become final
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, n})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		u := top.node
		if top.dist > dist[u] { // a stale entry
			continue
		}
		order = append(order, u)
		for _, e := range adj[u] {
			if nd := top.dist + e.w; nd < dist[e.to] {
				dist[e.to] = nd
				heap.Push(pq, item{nd, e.to})
			}
		}
	}
	// 2. A restricted path only steps to a strictly smaller dist: a DAG. Count paths in increasing dist order.
	ways := make([]int, n+1) // ways[u] = restricted paths from u to n
	ways[n] = 1
	for _, u := range order {
		for _, e := range adj[u] {
			if dist[e.to] < dist[u] { // e.to is already final
				ways[u] = (ways[u] + ways[e.to]) % mod
			}
		}
	}
	return ways[1]
}
```

**Complexity:** O(e log n) for Dijkstra plus O(n log n + e) for the counting.

**Trap:** Take the count modulo 10⁹ + 7 at every addition. The comparison is strict (`<`): nodes at equal distance can't follow each other. Test n = 1 → 1.

</details>

<details><summary>Solution 14 · Coloring A Border</summary>

**Idea.** Flood-fill the component of `(row, col)`. A cell of the component is on the border if any of its four neighbours is outside the grid or has a different colour. Collect those cells during the fill, and recolour them only after the fill has finished.

```go
func colorBorder(grid [][]int, row int, col int, color int) [][]int {
	m, n, original := len(grid), len(grid[0]), grid[row][col]
	start := [2]int{row, col}
	seen := map[[2]int]bool{start: true}
	border := [][2]int{}
	queue := [][2]int{start}
	for len(queue) > 0 { // flood fill the component
		cell := queue[0]
		queue = queue[1:]
		onBorder := false
		for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
			next := [2]int{cell[0] + d[0], cell[1] + d[1]}
			if next[0] < 0 || next[1] < 0 || next[0] >= m || next[1] >= n || grid[next[0]][next[1]] != original {
				onBorder = true // edge of the grid, or a different colour next door
			} else if !seen[next] {
				seen[next] = true
				queue = append(queue, next)
			}
		}
		if onBorder {
			border = append(border, cell)
		}
	}
	for _, cell := range border { // recolour only after the fill is done
		grid[cell[0]][cell[1]] = color
	}
	return grid
}
```

**Complexity:** O(m·n) time and space.

**Trap:** Recolouring during the fill changes the colours that later border checks read, and the fill may then leave the component. Collect first, then paint. A cell inside the component, surrounded by component cells, keeps its colour. Test a 3×3 grid of one colour: only the centre stays.

</details>

<details><summary>Solution 15 · Maximum Total Importance of Roads</summary>

**Idea.** Each city's value is added once for every road touching it, so the total is Σ value × degree. To make that largest, give the biggest values to the cities with the biggest degrees. Exchange argument: if a higher-degree city had a smaller value, swapping the two values can't lower the total. Sort the degrees and give value i + 1 to the i-th smallest.

```go
func maximumImportance(n int, roads [][]int) int64 {
	degree := make([]int, n)
	for _, r := range roads {
		degree[r[0]]++
		degree[r[1]]++
	}
	slices.Sort(degree) // ascending: the busiest city ends up last
	total := 0
	for i, d := range degree { // city with the i-th smallest degree gets value i + 1
		total += d * (i + 1)
	}
	return int64(total)
}
```

**Complexity:** O(n log n + e) time, O(n) space.

**Trap:** The total reaches about 5·10⁴ × 5·10⁴ = 2.5·10⁹, which is why the signature returns an `int64`. Cities with no roads still take up values, the smallest ones.

</details>

<details><summary>Solution 16 · Count the Number of Complete Components</summary>

**Idea.** Find the components with a DSU, and count each component's edges at its root. A component with k nodes is complete exactly when it has all k(k − 1)/2 possible edges, since there are no repeated edges.

```go
// uses DSU (Ch 24 §0)
func countCompleteComponents(n int, edges [][]int) int {
	dsu := NewDSU(n)
	for _, e := range edges {
		dsu.union(e[0], e[1])
	}
	edgeCount := make([]int, n) // edges per component, stored at its root
	for _, e := range edges {
		edgeCount[dsu.find(e[0])]++
	}
	complete := 0
	for i := range n {
		if dsu.find(i) != i { // look at each component once, at its root
			continue
		}
		if k := dsu.sizeOf(i); edgeCount[i] == k*(k-1)/2 { // every pair is joined (no repeated edges)
			complete++
		}
	}
	return complete
}
```

**Complexity:** O(n + e · α(n)) time, O(n) space.

**Trap:** Count each edge once, at the root of either endpoint; both endpoints have the same root. A single node with no edges is complete (k = 1 needs 0 edges). Test n = 1 → 1.

</details>

<details><summary>Solution 17 · Escape the Spreading Fire</summary>

**Idea.** First, the minute fire reaches each cell: a multi-source BFS from every fire cell. If you wait w minutes and can still escape, any shorter wait also works, so binary search w. To check a wait, BFS the person starting at minute w. You may enter a cell only strictly before the fire gets there, except the safehouse, where arriving at the same minute as the fire is allowed. If waiting m·n minutes still works, the fire has already spread as far as it ever will, so return 10⁹.

```go
const never = math.MaxInt

var dirs = [4][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}}

func maximumMinutes(grid [][]int) int {
	m, n := len(grid), len(grid[0])
	fire := make([][]int, m) // minute at which fire reaches each cell
	queue := [][2]int{}
	for r := range m {
		fire[r] = make([]int, n)
		for c := range n {
			fire[r][c] = never
			if grid[r][c] == 1 { // multi-source BFS
				fire[r][c] = 0
				queue = append(queue, [2]int{r, c})
			}
		}
	}
	for len(queue) > 0 {
		r, c := queue[0][0], queue[0][1]
		queue = queue[1:]
		for _, d := range dirs {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nc < 0 || nr >= m || nc >= n || grid[nr][nc] == 2 || fire[nr][nc] != never {
				continue
			}
			fire[nr][nc] = fire[r][c] + 1
			queue = append(queue, [2]int{nr, nc})
		}
	}
	if !canEscape(grid, fire, 0) {
		return -1
	}
	if canEscape(grid, fire, m*n) { // by then the fire has spread as far as it ever will
		return 1_000_000_000
	}
	lo, hi := 0, m*n // can(lo) is true, can(hi) is false
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if canEscape(grid, fire, mid) {
			lo = mid
		} else {
			hi = mid
		}
	}
	return lo
}

// BFS for the person, who leaves (0, 0) at minute `wait`.
func canEscape(grid, fire [][]int, wait int) bool {
	m, n := len(grid), len(grid[0])
	if wait >= fire[0][0] { // burned while waiting
		return false
	}
	seen := map[[2]int]bool{{0, 0}: true}
	queue := [][2]int{{0, 0}}
	for t := wait + 1; len(queue) > 0; t++ { // t = arrival time at the next layer
		next := [][2]int{}
		for _, cell := range queue {
			for _, d := range dirs {
				to := [2]int{cell[0] + d[0], cell[1] + d[1]}
				if to[0] < 0 || to[1] < 0 || to[0] >= m || to[1] >= n || grid[to[0]][to[1]] != 0 || seen[to] {
					continue
				}
				burns := fire[to[0]][to[1]]
				if to == [2]int{m - 1, n - 1} {
					if t <= burns { // the safehouse: arriving together with the fire is fine
						return true
					}
					continue
				}
				if t >= burns { // any other cell: we must get there strictly first
					continue
				}
				seen[to] = true
				next = append(next, to)
			}
		}
		queue = next
	}
	return false
}
```

**Complexity:** O(m·n · log(m·n)) time, O(m·n) space.

**Trap:** Follow the statement exactly: the safehouse allows `t ≤ fire`, every other cell needs `t < fire`, because you burn if the fire reaches your cell the minute you arrive. You also burn if the fire reaches (0, 0) while you're waiting. Return −1 if even waiting 0 fails. Test the third sample, where the fire is walled off → 1000000000.

</details>

<details><summary>Solution 18 · Trapping Rain Water II</summary>

**Idea.** Water can only leave through the boundary, so start with all boundary cells in a min-heap; they form the wall. Always take the **lowest** wall cell. Any unvisited neighbour is surrounded by walls at least that high, so its water level is the larger of that height and its own. It holds `level − height` water and becomes part of the wall at that level.

```go
// uses Heap (Ch 4 §4)
type item struct{ level, r, c int }

func trapRainWater(heightMap [][]int) int {
	m, n := len(heightMap), len(heightMap[0])
	visited := make([][]bool, m)
	wall := &Heap[item]{less: func(a, b item) bool { return a.level < b.level }}
	for r := range m {
		visited[r] = make([]bool, n)
		for c := range n {
			if r == 0 || c == 0 || r == m-1 || c == n-1 { // the boundary holds no water: it's the wall
				visited[r][c] = true
				heap.Push(wall, item{heightMap[r][c], r, c})
			}
		}
	}
	water := 0
	for wall.Len() > 0 {
		low := heap.Pop(wall).(item) // the lowest point of the current wall
		for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
			nr, nc := low.r+d[0], low.c+d[1]
			if nr < 0 || nc < 0 || nr >= m || nc >= n || visited[nr][nc] {
				continue
			}
			visited[nr][nc] = true
			level := max(low.level, heightMap[nr][nc]) // filled up to the wall's lowest point
			water += level - heightMap[nr][nc]
			heap.Push(wall, item{level, nr, nc}) // its water level joins the wall
		}
	}
	return water
}
```

**Complexity:** O(m·n log(m·n)) time, O(m·n) space.

**Trap:** Taking the minimum of the row and column maxima (as in 1D) is wrong in 2D, because water flows around corners. The neighbour joins the heap at `max(level, its height)`, not at its own height. Grids with fewer than 3 rows or columns hold nothing; test a single row → 0.

</details>

<details><summary>Solution 19 · Process Restricted Friend Requests</summary>

**Idea.** Keep the friend groups in a DSU. For a request (u, v), find the two roots. Accepting it would merge those two groups, so check every restriction (x, y): if x's root and y's root are exactly u's and v's (in either order), the merge would put a forbidden pair together. Reject it. Otherwise union and accept.

```go
// uses DSU (Ch 24 §0)
func friendRequests(n int, restrictions [][]int, requests [][]int) []bool {
	dsu := NewDSU(n)
	result := make([]bool, len(requests))
	for i, q := range requests {
		ru, rv := dsu.find(q[0]), dsu.find(q[1])
		allowed := true
		for _, r := range restrictions { // would this merge put a forbidden pair together?
			rx, ry := dsu.find(r[0]), dsu.find(r[1])
			if rx == ru && ry == rv || rx == rv && ry == ru {
				allowed = false
				break
			}
		}
		if allowed { // only accepted requests change the groups
			dsu.union(ru, rv)
		}
		result[i] = allowed
	}
	return result
}
```

**Complexity:** O(q · r · α(n)) time for q requests and r restrictions (each ≤ 1000), O(n) space.

**Trap:** Check the restriction pairs by their **current roots**, not their raw labels, because earlier merges count. A pair already in the same group is accepted, since nothing changes. Only an accepted request is unioned. Test the third sample, where request [3,1] fails because 1 and 3 are restricted.

</details>

<details><summary>Solution 20 · Minimum Moves to Move a Box to Their Target Location</summary>

**Idea.** Only pushes count, and walking is free. So the state is (box cell, which side the player is on), and a push costs 1, which means a plain BFS over these states counts pushes. From a state, an inner BFS finds every cell the player can walk to without going through the box. A push in direction d needs the player standing behind the box and an open cell in front of it. After the push, the player stands where the box was.

```go
type cell struct{ r, c int }

var dirs = [4]cell{{1, 0}, {-1, 0}, {0, 1}, {0, -1}}

func minPushBox(grid [][]byte) int {
	var box, player, target cell
	for r, row := range grid {
		for c, ch := range row {
			switch ch {
			case 'B':
				box = cell{r, c}
			case 'S':
				player = cell{r, c}
			case 'T':
				target = cell{r, c}
			}
		}
	}
	type push struct { // the box's new cell + the direction of the push
		box cell
		dir int
	}
	type state struct {
		box, player cell
		pushes      int
	}
	seen := map[push]bool{}
	queue := []state{{box, player, 0}}
	for len(queue) > 0 { // BFS by pushes: each push costs 1, walking is free
		s := queue[0]
		queue = queue[1:]
		if s.box == target {
			return s.pushes
		}
		reach := reachable(grid, s.player, s.box)
		for i, d := range dirs {
			stand := cell{s.box.r - d.r, s.box.c - d.c} // the player stands behind the box
			to := cell{s.box.r + d.r, s.box.c + d.c}    // and the box moves forward
			if !reach[stand] || !open(grid, to) || seen[push{to, i}] {
				continue
			}
			seen[push{to, i}] = true
			queue = append(queue, state{to, s.box, s.pushes + 1}) // the player ends where the box was
		}
	}
	return -1
}

func open(grid [][]byte, p cell) bool {
	return p.r >= 0 && p.c >= 0 && p.r < len(grid) && p.c < len(grid[0]) && grid[p.r][p.c] != '#'
}

// Inner BFS: every cell the player can walk to without moving the box.
func reachable(grid [][]byte, player, box cell) map[cell]bool {
	reach := map[cell]bool{player: true}
	queue := []cell{player}
	for len(queue) > 0 {
		p := queue[0]
		queue = queue[1:]
		for _, d := range dirs {
			next := cell{p.r + d.r, p.c + d.c}
			if !open(grid, next) || reach[next] || next == box { // the box blocks
				continue
			}
			reach[next] = true
			queue = append(queue, next)
		}
	}
	return reach
}
```

**Complexity:** O((m·n)²) time: up to 4·m·n states, each with an O(m·n) inner BFS.

**Trap:** The box blocks the player's walk; forgetting that lets the player pass through it. Marking only the box cell as seen is wrong: the same box cell with the player on a different side is a different state. Test `"BTS"` → −1 (the player can't get behind the box) and `"TBS"` → 1.

</details>

<details><summary>Solution 21 · Divide Nodes Into the Maximum Number of Groups</summary>

**Idea.** Neighbouring nodes must be in groups that differ by exactly 1, which is like BFS layers. If a component has an odd cycle, no grouping exists: return −1. Otherwise, BFS from each node of a component gives a valid grouping with as many groups as BFS layers, and the best start gives the component's maximum. Components are independent, so add their maximums.

```go
func magnificentSets(n int, edges [][]int) int {
	adj := make([][]int, n+1) // nodes are 1..n
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	best := map[int]int{} // smallest node of a component -> the most groups it can make
	for s := 1; s <= n; s++ {
		groups, smallest := layers(adj, s) // BFS layers starting from s
		if groups == -1 {                  // odd cycle: no valid grouping at all
			return -1
		}
		best[smallest] = max(best[smallest], groups)
	}
	total := 0
	for _, groups := range best { // components are independent: add them up
		total += groups
	}
	return total
}

// The number of BFS layers from start (-1 if an edge joins two nodes in the same layer: an odd cycle),
// and the smallest node reached, which identifies the component.
func layers(adj [][]int, start int) (count, smallest int) {
	depth := make([]int, len(adj)) // 1-based layer, 0 = not reached
	depth[start] = 1
	smallest = start
	queue := []int{start}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		count = depth[u] // BFS order: the last one out is the deepest
		smallest = min(smallest, u)
		for _, v := range adj[u] {
			if depth[v] == 0 {
				depth[v] = depth[u] + 1
				queue = append(queue, v)
			} else if depth[v] == depth[u] { // same layer: not bipartite
				return -1, 0
			}
		}
	}
	return count, smallest
}
```

**Complexity:** O(n · (n + e)) time: one BFS from every node. O(n + e) space.

**Trap:** Don't add up the best of every **node**: take the best per **component**, then add the components. In BFS, an edge between two nodes of the same layer means an odd cycle. Isolated nodes are components of 1 group each: n = 3 with no edges → 3.

</details>

<details><summary>Solution 22 · Cut Off Trees for Golf Event</summary>

**Idea.** The cutting order is forced: by height, shortest first. So the answer is the sum of shortest walks from (0, 0) to the first tree, then to the second, and so on. Each walk is a BFS on the grid, where cells with value 0 are blocked. If any tree can't be reached, return −1.

```go
func cutOffTree(forest [][]int) int {
	trees := [][2]int{}
	for r, row := range forest {
		for c, height := range row {
			if height > 1 {
				trees = append(trees, [2]int{r, c})
			}
		}
	}
	slices.SortFunc(trees, func(a, b [2]int) int { // the cutting order is forced: shortest first
		return cmp.Compare(forest[a[0]][a[1]], forest[b[0]][b[1]])
	})
	total := 0
	at := [2]int{0, 0}
	for _, t := range trees {
		steps := distance(forest, at, t) // shortest walk to the next tree
		if steps == -1 {
			return -1
		}
		total += steps
		at = t
	}
	return total
}

func distance(grid [][]int, from, to [2]int) int { // plain BFS on the grid
	m, n := len(grid), len(grid[0])
	seen := make([]bool, m*n) // cell id = r * n + c
	seen[from[0]*n+from[1]] = true
	queue := [][2]int{from}
	for steps := 0; len(queue) > 0; steps++ {
		next := [][2]int{}
		for _, cell := range queue {
			if cell == to {
				return steps
			}
			for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
				nr, nc := cell[0]+d[0], cell[1]+d[1]
				if nr < 0 || nc < 0 || nr >= m || nc >= n || grid[nr][nc] == 0 || seen[nr*n+nc] {
					continue
				}
				seen[nr*n+nc] = true
				next = append(next, [2]int{nr, nc})
			}
		}
		queue = next
	}
	return -1 // walled off
}
```

**Complexity:** O(T · m·n) time for T trees (at most 2500 × 2500 here), O(m·n) space.

**Trap:** Trees are walkable before they're cut; only 0 blocks. The first tree may be at (0, 0) itself, giving a distance of 0. A grid with no trees → 0.

</details>

<details><summary>Solution 23 · Minimum Cost Walk in Weighted Graph</summary>

**Idea.** A walk may repeat edges, and AND can only clear bits. So inside a connected component you can walk over every edge, and the lowest possible cost is the AND of all that component's edge weights. Union the edges, then AND each weight into its component's root. A query in two different components gets −1.

```go
// uses DSU (Ch 24 §0)
func minimumCost(n int, edges [][]int, query [][]int) []int {
	dsu := NewDSU(n)
	for _, e := range edges {
		dsu.union(e[0], e[1])
	}
	and := make([]int, n) // and[root] = AND of every edge weight in that component
	for i := range and {
		and[i] = -1 // -1 is all bits set: the identity for AND
	}
	for _, e := range edges {
		and[dsu.find(e[0])] &= e[2]
	}
	answer := make([]int, len(query))
	for i, q := range query {
		answer[i] = -1
		if dsu.connected(q[0], q[1]) { // walk every edge once: AND only shrinks
			answer[i] = and[dsu.find(q[0])]
		}
	}
	return answer
}
```

**Complexity:** O(n + (e + q) · α(n)) time, O(n) space.

**Trap:** Start each AND at −1 (all bits set), not 0, because 0 AND anything is 0. Compute the ANDs **after** all the unions, so every edge reaches its final root. Test two nodes with no edges → −1.

</details>

<details><summary>Solution 24 · Maximum Number of Points From Grid Queries</summary>

**Idea.** Sort the queries. A larger query can reach every cell a smaller one can, and more, so one expansion from (0, 0) serves all of them. Keep the frontier in a min-heap by value. For each query in increasing order, keep taking the lowest frontier cell while its value is below the query, scoring it and adding its neighbours. The points so far are that query's answer.

```go
// uses Heap (Ch 4 §4)
type item struct{ value, r, c int }

func maxPoints(grid [][]int, queries []int) []int {
	m, n := len(grid), len(grid[0])
	order := make([]int, len(queries)) // answer the queries from smallest to largest
	for i := range order {
		order[i] = i
	}
	slices.SortFunc(order, func(a, b int) int { return cmp.Compare(queries[a], queries[b]) })
	seen := make([]bool, m*n) // cell id = r * n + c
	seen[0] = true
	frontier := &Heap[item]{less: func(a, b item) bool { return a.value < b.value }}
	heap.Push(frontier, item{grid[0][0], 0, 0})
	points := 0 // cells scored so far; only ever grows
	answer := make([]int, len(queries))
	for _, qi := range order {
		for frontier.Len() > 0 && frontier.items[0].value < queries[qi] { // the cheapest frontier cell is enterable
			cell := heap.Pop(frontier).(item)
			points++
			for _, d := range [][2]int{{1, 0}, {-1, 0}, {0, 1}, {0, -1}} {
				nr, nc := cell.r+d[0], cell.c+d[1]
				if nr < 0 || nc < 0 || nr >= m || nc >= n || seen[nr*n+nc] {
					continue
				}
				seen[nr*n+nc] = true
				heap.Push(frontier, item{grid[nr][nc], nr, nc})
			}
		}
		answer[qi] = points // store at the query's original index
	}
	return answer
}
```

**Complexity:** O(m·n log(m·n) + k log k) time, O(m·n + k) space.

**Trap:** Store each answer at the query's **original** index. The condition is strictly less (`<`). If `grid[0][0]` is not below the query, the answer is 0. Equal queries simply get the same count: `[[1]]` with `[2,2,1]` → `[1,1,0]`.

</details>

<details><summary>Solution 25 · Minimum Rounds to Complete All Tasks</summary>

**Idea.** Each difficulty level is handled separately: count the tasks per difficulty. A count of 1 can't be done, so return −1. Any other count f takes ⌈f / 3⌉ rounds: use rounds of 3, and fix a remainder of 1 or 2 with one or two rounds of 2 (for example 4 = 2 + 2, 7 = 3 + 2 + 2).

```go
func minimumRounds(tasks []int) int {
	count := map[int]int{}
	for _, t := range tasks {
		count[t]++
	}
	rounds := 0
	for _, f := range count {
		if f == 1 { // a single task can't be done in a round of 2 or 3
			return -1
		}
		rounds += (f + 2) / 3 // ⌈f / 3⌉: threes, with one or two twos to fix the remainder
	}
	return rounds
}
```

**Complexity:** O(n) time and space.

**Trap:** `f == 1` is the only impossible count; 2, 4 and 5 all work. `(f + 2) / 3` is ⌈f / 3⌉ in integer arithmetic. Test `[1,1,1,1]` → 2.

</details>
