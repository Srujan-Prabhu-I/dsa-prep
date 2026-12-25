# Chapter 22 — DAGs & Topological Order

> **Part V** · Prerequisites: Ch 21 (BFS, DFS, the three-state cycle check), Ch 9 (sorting)
> **Problems:** 6 worked (1 ★) · 6 practice · 2 stretch

Dependencies are everywhere: courses and prerequisites, build steps, tasks in a pipeline, package installs. They form a **directed graph**, and two questions come up again and again. **Is there a valid order to do everything?** And if there is, **what is it?** Both are answered by a *topological sort*. Once you have that order, a third, more powerful idea follows: **any quantity that depends only on predecessors can be computed in one pass along it**, which is your first taste of dynamic programming.

---

## 0. From zero: topological order

A **topological order** of a directed graph lists every vertex so that **every edge `u → v` goes forward**: u appears before v.

> **Theorem.** A topological order exists **if and only if** the graph has no directed cycle (it's a **DAG**, a directed acyclic graph).
>
> * *If there's a cycle,* no order works: the vertices of the cycle would each have to come before the next one, all the way round, which is impossible.
> * *If there's no cycle,* some vertex has **in-degree 0** (no incoming edges). Otherwise, start anywhere and keep stepping backwards along incoming edges. With finitely many vertices, you'd eventually revisit one, and that's a cycle. Put that vertex first, delete it, and the rest is still a DAG. Repeat.

That proof is an algorithm: **repeatedly take a vertex with no remaining prerequisites.**

```text
   0 ──▶ 1 ──▶ 3            in-degree:  0:0  1:1  2:1  3:2  4:1
   │           ▲
   └──▶ 2 ─────┘            take 0 (in-degree 0)    → 1 and 2 drop to 0        order: 0
        │                   take 1                  → 3 drops to 1             order: 0 1
        └──▶ 4              take 2                  → 3 drops to 0, 4 to 0     order: 0 1 2
                            take 3, then 4                                     order: 0 1 2 3 4
```

Every edge points left to right in the final order. `0 2 1 4 3` is also valid: a DAG usually has many topological orders. Add the edge `3 ──▶ 0` and the cycle 0 → 1 → 3 → 0 means 0, 1 and 3 never reach in-degree 0, so no order exists.

---

## 1. Attempt first ★

> **[Course Schedule](https://leetcode.com/problems/course-schedule/) (20 minutes).** There are `numCourses` courses and pairs `[a, b]` meaning "to take a, you must first take b". Can you finish all of them?

---

## 2. Kahn's algorithm

### Worked D1 · [Course Schedule I & II](https://leetcode.com/problems/course-schedule/)

Turn the proof into code. Keep each vertex's **in-degree**, the number of prerequisites it is still waiting for. Every vertex with in-degree 0 is **ready**. Take a ready vertex, output it, and decrement its successors' in-degrees. A successor whose in-degree reaches 0 becomes ready.

```go
func findOrder(numCourses int, prerequisites [][]int) []int {
	after := make([][]int, numCourses)  // after[u] = the courses that need u first
	indegree := make([]int, numCourses) // prerequisites still outstanding
	for _, p := range prerequisites {   // p = {course, prerequisite}: edge prerequisite -> course
		after[p[1]] = append(after[p[1]], p[0])
		indegree[p[0]]++
	}
	order := []int{} // also the queue: order[head:] are ready but not processed yet
	for c, d := range indegree {
		if d == 0 {
			order = append(order, c)
		}
	}
	for head := 0; head < len(order); head++ {
		for _, v := range after[order[head]] {
			indegree[v]--
			if indegree[v] == 0 { // v's last prerequisite is now done
				order = append(order, v)
			}
		}
	}
	if len(order) < numCourses { // anything left over is stuck behind a cycle
		return []int{}
	}
	return order
}

// Course Schedule I: return len(findOrder(numCourses, prerequisites)) == numCourses
```

**Why a shortfall proves a cycle.** If some vertices are never output, each of them still has an incoming edge from another leftover vertex (otherwise its in-degree would have reached 0). Walking backwards along those edges must eventually repeat a vertex: a cycle. So **Kahn's algorithm both sorts and detects cycles**, in **O(V + E)**.

**Getting the edge direction right** is the bug in half of all attempts. `[a, b]` means *b → a*, "b before a". Write the edge's meaning in a comment, as above.

### The DFS alternative: reverse finishing order

In Ch 21's three-state DFS, a vertex **finishes** only after everything reachable from it has finished. So if `u → v`, then v finishes before u. **Listing the vertices in reverse finishing order puts every u before its successors:**

```go
// The vertices of the graph in topological order, or nil if there's a cycle.
func topoDFS(adj [][]int) []int {
	const unvisited, onPath, finished = 0, 1, 2
	state := make([]int, len(adj))
	order := []int{}
	var visit func(u int) bool // returns false if a cycle is found
	visit = func(u int) bool {
		state[u] = onPath
		for _, v := range adj[u] {
			if state[v] == onPath { // an edge back into the current path: a cycle
				return false
			}
			if state[v] == unvisited && !visit(v) {
				return false
			}
		}
		state[u] = finished
		order = append(order, u) // everything reachable from u is already in the list
		return true
	}
	for u := range adj {
		if state[u] == unvisited && !visit(u) {
			return nil
		}
	}
	slices.Reverse(order) // the last to finish comes first
	return order
}
```

Both run in O(V + E). Prefer **Kahn's** when you need levels, the lexicographically smallest order (use a heap in place of the queue, Ch 15), or an iterative algorithm for deep graphs. Prefer **DFS** when you're already running a DFS for other reasons, such as the strongly connected components of Ch 25.

---

## 3. Finding the order from comparisons

### Worked D2 *(custom)* · Alien Alphabet

> Words from an alien language are given **sorted** in that language's alphabetical order. The alphabet is some ordering of the lowercase letters that appear. Return any letter order consistent with the list, or `""` if none exists. (This is LeetCode's premium "Alien Dictionary". Verify your solution with the Ch 5 harness: check that your order really sorts the list, and brute-force small alphabets to confirm the `""` cases.)
>
> `["wrt", "wrf", "er", "ett", "rftt"]` → `"wertf"` (one valid answer).

**What does a sorted list actually tell you?** Compare two **adjacent** words. Lexicographic order is decided by the **first position where they differ**: if `a[j] ≠ b[j]` there, then letter `a[j]` comes before `b[j]`. That's one edge. Everything after that position tells you nothing. And if one word is a **prefix** of the other, the shorter must come first. `"abc"` before `"ab"` is a contradiction, and no alphabet can fix it.

Comparing only adjacent pairs is enough, because sortedness is transitive: if every adjacent pair is in order, the whole list is. Then a topological sort of the letters gives the alphabet, and a cycle means the comparisons contradict each other.

```go
func alienOrder(words []string) string {
	var present [26]bool
	for _, w := range words {
		for _, c := range w {
			present[c-'a'] = true
		}
	}
	var after [26][26]bool // after[u][v] = u comes before v (a matrix: the same edge may be implied many times)
	var indegree [26]int
	for i := 0; i+1 < len(words); i++ {
		a, b := words[i], words[i+1]
		j := 0
		for j < len(a) && j < len(b) && a[j] == b[j] {
			j++
		}
		if j == min(len(a), len(b)) {
			if len(a) > len(b) { // "abc" before "ab": impossible
				return ""
			}
			continue // a is a prefix of b: no information
		}
		u, v := a[j]-'a', b[j]-'a' // the first difference: u comes before v
		if !after[u][v] {
			after[u][v] = true
			indegree[v]++
		}
	}
	order := []byte{} // letters 0..25; also the queue
	letters := 0
	for c := range 26 {
		if !present[c] {
			continue
		}
		letters++
		if indegree[c] == 0 {
			order = append(order, byte(c))
		}
	}
	for head := 0; head < len(order); head++ {
		for v, edge := range after[order[head]] {
			if edge {
				indegree[v]--
				if indegree[v] == 0 {
					order = append(order, byte(v))
				}
			}
		}
	}
	if len(order) < letters { // a cycle: contradictory comparisons
		return ""
	}
	for i := range order {
		order[i] += 'a'
	}
	return string(order)
}
```

Two details that trip people up: **store edges in a set**, so that a repeated edge doesn't increment an in-degree twice; and **include letters that never appear in any comparison**, since they still belong in the alphabet.

---

## 4. DP in topological order

**The principle:** in a topological order, **every predecessor of v comes before v**. So any value of v that depends only on its predecessors' values (a longest path, an earliest finish time, a number of paths) can be computed in **one pass**, with each value already final when it's needed. This is dynamic programming over a DAG. Ch 27 generalises it, and every DP you'll ever write evaluates its states in some topological order.

### Worked D3a · [Parallel Courses III](https://leetcode.com/problems/parallel-courses-iii/)

> Course i takes `time[i]` months. Relations `[a, b]` mean a must finish before b starts (1-indexed). Any number of courses can run in parallel. Return the minimum number of months to finish them all. The graph is a DAG.

A course can start once its **latest** prerequisite finishes:

> `finish[v] = time[v] + max(finish[u] over its prerequisites u)`, or just `time[v]` if it has none.

The answer is the maximum finish time. That's the **longest path** in the DAG, with weights on the vertices. Run the computation inside Kahn's loop:

```go
func minimumTime(n int, relations [][]int, time []int) int {
	after := make([][]int, n)
	indegree := make([]int, n)
	for _, r := range relations {
		u, v := r[0]-1, r[1]-1 // 1-indexed input: convert once
		after[u] = append(after[u], v)
		indegree[v]++
	}
	finish := make([]int, n) // earliest finish time of each course
	ready := []int{}
	for c := range n {
		if indegree[c] == 0 {
			finish[c] = time[c]
			ready = append(ready, c)
		}
	}
	answer := 0
	for len(ready) > 0 {
		u := ready[0] // every prerequisite of u is done: finish[u] is final
		ready = ready[1:]
		answer = max(answer, finish[u])
		for _, v := range after[u] {
			finish[v] = max(finish[v], finish[u]+time[v])
			indegree[v]--
			if indegree[v] == 0 {
				ready = append(ready, v)
			}
		}
	}
	return answer
}
```

O(V + E). **Longest paths are only easy on DAGs.** In a general graph, "longest simple path" is NP-hard, so getting the DAG structure first is what makes this possible.

### Worked D3b · [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)

> Return the length of the longest path through a grid in which each step moves to an adjacent cell with a **strictly larger** value.

**Spot the DAG:** draw an edge from each cell to every strictly larger neighbour. Values strictly increase along every edge, so **no cycle is possible**. It's a DAG, and the answer is its longest path. **A topological order for free:** sorting cells by value is one, because every edge goes from smaller to larger. Process the cells from the **largest value down**, so every larger neighbour's answer is already known:

```go
func longestIncreasingPath(matrix [][]int) int {
	rows, cols := len(matrix), len(matrix[0])
	cells := make([]int, rows*cols) // cell id = r * cols + c (Ch 5 §1)
	for i := range cells {
		cells[i] = i
	}
	slices.SortFunc(cells, func(a, b int) int {
		return cmp.Compare(matrix[b/cols][b%cols], matrix[a/cols][a%cols])
	})
	longest := make([]int, rows*cols) // the longest increasing path starting at each cell
	best := 0
	for _, id := range cells { // larger values first: their answers are final
		r, c := id/cols, id%cols
		longest[id] = 1
		for _, d := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nr >= rows || nc < 0 || nc >= cols || matrix[nr][nc] <= matrix[r][c] {
				continue
			}
			longest[id] = max(longest[id], 1+longest[nr*cols+nc])
		}
		best = max(best, longest[id])
	}
	return best
}
```

O(RC log(RC)) for the sort. The common alternative is a DFS that **remembers each cell's answer the first time it's computed** (Ch 6 §0.3), which is O(RC) but recurses up to RC deep. The sorted version is iterative, so it's safe on a 200 × 200 grid.

---

## 5. Peeling an undirected tree from its leaves

### Worked D4 · [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/)

> An undirected tree with n vertices. Choosing a root gives a rooted tree of some height. Return every root that gives the minimum height.

Running a BFS from every vertex is O(n²). **Reverse the view (Appendix C, move 5):** the best roots are the **centre** of the tree, the middle of its longest path. Find it by **peeling leaves layer by layer**, the undirected cousin of Kahn's algorithm. Each round removes every current leaf, and the vertices that become leaves form the next layer. The tree shrinks from all of its ends at the same speed, so **the last 1 or 2 vertices are the middle of every longest path**, which are the roots of minimum height.

```go
func findMinHeightTrees(n int, edges [][]int) []int {
	if n == 1 {
		return []int{0}
	}
	adj := make([][]int, n)
	degree := make([]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
		degree[e[0]]++
		degree[e[1]]++
	}
	leaves := []int{}
	for v, d := range degree {
		if d == 1 {
			leaves = append(leaves, v)
		}
	}
	remaining := n
	for remaining > 2 { // peel one whole layer per round
		remaining -= len(leaves)
		next := []int{}
		for _, leaf := range leaves {
			for _, v := range adj[leaf] {
				degree[v]--
				if degree[v] == 1 { // v has just become a leaf
					next = append(next, v)
				}
			}
		}
		leaves = next
	}
	return leaves
}
```

O(n). Why at most two survivors: a longest path with an odd number of vertices has one middle vertex, and one with an even number has two.

---

## 6. Where topological sorting breaks

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| The graph has cycles, but you still need an order or a DP | No topological order exists | Collapse each strongly connected component into one vertex; the result is a DAG (Ch 25) |
| "Is the order unique?" | Many orders are usually valid | It's unique exactly when Kahn's queue never holds more than one vertex |
| Shortest paths with weights on a general graph | No DAG order to follow | Dijkstra / Bellman–Ford (Ch 23) |
| Longest *simple* path in a graph with cycles | NP-hard in general | Exploit special structure, or n ≤ 20 bitmask DP (Ch 32) |
| Edges given as `[course, prerequisite]` but read the wrong way | A reversed order, or wrong in-degrees | Comment each edge's meaning |

---

## 7. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| The lexicographically smallest valid order | Kahn's with a min-heap of ready vertices |
| The minimum number of semesters (with unlimited courses per semester) | Kahn's, level by level: the number of levels |
| At most k courses per semester | Bitmask DP (Ch 32, Parallel Courses II) |
| Count the paths from s to t in a DAG | `paths[v] = Σ paths[u]` in topological order (mod p) |
| Reachability between all pairs | Propagate ancestor sets in topological order (practice: All Ancestors / Course Schedule IV) |

---

## 8. Recognition

**Signals:**
* "Prerequisites", "dependencies", "must happen before", "build order", "install order" → a directed graph; **topological sort**.
* "Is it possible to finish all…?" → **cycle detection** via Kahn's count.
* "Earliest finish", "longest chain", "number of ways", along dependencies → **DP in topological order**.
* A grid or sequence where moves go strictly "upward" in some value → an **implicit DAG**; sort by that value.
* "Minimum height / centre of a tree" → **leaf peeling**.

**False friends:** undirected "dependencies" (they're just connectivity), and dependency graphs that contain cycles but need DP anyway (Ch 25).

---

## 9. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Reversed edge direction | Write "edge X → Y means X before Y" next to where the graph is built |
| A duplicate edge counted twice in an in-degree | Use a set of edges, or accept duplicates in both places consistently |
| Forgetting vertices that have no edges at all | Start the ready queue from *every* in-degree-0 vertex |
| Checking only that the queue emptied, not the output count | Compare `taken` with `numCourses` |
| Recursive DFS topological sort on 10⁵ vertices | Kahn's (iterative) |
| 1-indexed input | Convert once, at reading time |

---

## 10. Practice

1. **[Minimum Number of Vertices to Reach All Nodes](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/)** *(Medium)*
2. **[Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/)** *(Medium)*
3. **[All Ancestors of a Node in a Directed Acyclic Graph](https://leetcode.com/problems/all-ancestors-of-a-node-in-a-directed-acyclic-graph/)** *(Medium)*
4. **[Course Schedule IV](https://leetcode.com/problems/course-schedule-iv/)** *(Medium)*
5. **[Loud and Rich](https://leetcode.com/problems/loud-and-rich/)** *(Medium)*
6. **[Build a Matrix With Conditions](https://leetcode.com/problems/build-a-matrix-with-conditions/)** *(Hard)*

**Stretch:** **[Largest Color Value in a Directed Graph](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/)** *(Hard)* · **[Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/)** *(Hard)*

<details><summary>Nudges</summary>

1. Minimum Vertices: every vertex with in-degree 0 must be chosen (nothing else reaches it), and those vertices together reach everything. Prove the second part.
2. Recipes: recipes and ingredients are both vertices; edge ingredient → recipe. Start Kahn's from the supplies.
3. All Ancestors: in topological order, each vertex's ancestor set = the union of (each parent + that parent's ancestors). Use sorted sets or bitsets.
4. Course Schedule IV: compute reachability for all pairs. Propagate in topological order, or use Floyd–Warshall on n ≤ 100 (Ch 23).
5. Loud and Rich: the edge "richer → poorer". In topological order, push down the quietest person found so far.
6. Build a Matrix: one topological sort for the row conditions and one for the column conditions, independently. Place number i at (rowPos[i], colPos[i]).
7. Stretch, Largest Color Value: `count[v][c]` = the most nodes of colour c on any path ending at v; propagate in Kahn's order. If not every node is processed, there's a cycle: return −1.
8. Stretch, Sort Items: two levels of topological sort. First sort the groups (give each ungrouped item its own group), then sort the items inside each group.
</details>

<details><summary>Key</summary>

Min Vertices → the in-degree-zero argument · Recipes → D1 on a mixed graph · All Ancestors → D1 propagating sets (D3 style) · Course Schedule IV → reachability via D1, or Floyd · Loud and Rich → D3 · Matrix With Conditions → two D1 runs · Largest Color Value → D3 with 26 counters + a cycle check · Sort Items → two-level D1
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Minimum Number of Vertices to Reach All Nodes</summary>

**Idea.** A vertex with in-degree 0 can't be reached from anywhere else, so it **must** be in the set. And those vertices are already enough: from any vertex v, walk backwards along incoming edges. In a DAG the walk can't repeat a vertex, so it must stop, and it can only stop at a vertex with in-degree 0. That vertex reaches v. So the answer is exactly the in-degree-0 vertices; no search is needed.

```go
func findSmallestSetOfVertices(n int, edges [][]int) []int {
	hasIncoming := make([]bool, n)
	for _, e := range edges { // e = {from, to}
		hasIncoming[e[1]] = true
	}
	result := []int{}
	for v, reached := range hasIncoming {
		if !reached { // in-degree 0: nothing else can reach v
			result = append(result, v)
		}
	}
	return result
}
```

**Complexity:** O(V + E) time, O(V) space.

**Trap:** Don't run a BFS or a topological sort: counting incoming edges is the whole solution. The "walk backwards" argument needs the graph to be acyclic, which the problem promises. Test `n = 6`, `[[0,1],[0,2],[2,5],[3,4],[4,2]]` → `[0,3]`.

</details>

<details><summary>Solution 2 · Find All Possible Recipes from Given Supplies</summary>

**Idea.** Recipes and ingredients are all vertices, with an edge from each ingredient to every recipe that uses it. A recipe's in-degree is the number of ingredients it still needs. Run Kahn's algorithm (D1), but start the ready queue with the **supplies**: they are available without being made. A recipe whose count reaches 0 can be made, and it becomes available for other recipes.

```go
func findAllRecipes(recipes []string, ingredients [][]string, supplies []string) []string {
	usedIn := map[string][]string{} // edge ingredient -> recipe that needs it
	missing := map[string]int{}     // recipe -> ingredients still missing (in-degree)
	for i, recipe := range recipes {
		missing[recipe] = len(ingredients[i])
		for _, ing := range ingredients[i] {
			usedIn[ing] = append(usedIn[ing], recipe)
		}
	}
	ready := slices.Clone(supplies) // available from the start
	made := []string{}
	for len(ready) > 0 {
		item := ready[0]
		ready = ready[1:]
		for _, recipe := range usedIn[item] {
			missing[recipe]--
			if missing[recipe] == 0 { // its last ingredient is now available
				made = append(made, recipe)
				ready = append(ready, recipe) // and it can be an ingredient itself
			}
		}
	}
	return made
}
```

**Complexity:** O(total number of ingredients listed + number of supplies) map operations, each O(string length) for hashing.

**Trap:** Recipes that need each other in a cycle never reach 0, so they are correctly left out; no extra cycle check is needed. An ingredient that is neither a supply nor a recipe never becomes ready, so its recipes stay blocked. Test example 3: `burger` needs `sandwich`, which needs `bread`, giving `["bread","sandwich","burger"]`.

</details>

<details><summary>Solution 3 · All Ancestors of a Node in a Directed Acyclic Graph</summary>

**Idea.** A vertex's ancestors are its parents plus all of their ancestors. In topological order every parent is finished before its child, so run Kahn's algorithm (D1) and, when `u` comes out of the queue, push `u` and `u`'s whole ancestor set into each child. Storing each set as a row of booleans removes duplicates (two parents often share ancestors), and reading the row from left to right gives a sorted list.

```go
func getAncestors(n int, edges [][]int) [][]int {
	after := make([][]int, n)
	indegree := make([]int, n)
	for _, e := range edges { // e = {from, to}: edge from -> to
		after[e[0]] = append(after[e[0]], e[1])
		indegree[e[1]]++
	}
	isAncestor := make([][]bool, n) // isAncestor[v][a]: a is an ancestor of v
	ready := []int{}
	for v := range n {
		isAncestor[v] = make([]bool, n)
		if indegree[v] == 0 {
			ready = append(ready, v)
		}
	}
	for len(ready) > 0 {
		u := ready[0] // all of u's parents are done: its set is final
		ready = ready[1:]
		for _, v := range after[u] {
			isAncestor[v][u] = true // the parent itself
			for a := range n {      // and everything above it
				if isAncestor[u][a] {
					isAncestor[v][a] = true
				}
			}
			indegree[v]--
			if indegree[v] == 0 {
				ready = append(ready, v)
			}
		}
	}
	result := make([][]int, n)
	for v := range n {
		result[v] = []int{}
		for a := range n { // in increasing order, as the output must be sorted
			if isAncestor[v][a] {
				result[v] = append(result[v], a)
			}
		}
	}
	return result
}
```

**Complexity:** O(E · n log n) time in the worst case (each edge copies up to n ancestors), O(n²) space for the sets. With n ≤ 1000 and E ≤ 2000 that's fine.

**Trap:** Push the parent itself as well as its ancestors; forgetting `add(u)` loses every direct parent. A `List` instead of a set would hold the same ancestor many times. Test example 1 (`n = 8`): node 6 → `[0,1,2,3,4]`.

</details>

<details><summary>Solution 4 · Course Schedule IV</summary>

**Idea.** With up to 10⁴ queries, compute reachability for **all** pairs once, then answer each query in O(1). Propagate it in topological order (D1): when course `u` leaves the queue, its own prerequisites are complete, so each next course `v` gets `u` itself plus every prerequisite of `u`. This is All Ancestors again, stored in an n × n boolean table.

```go
func checkIfPrerequisite(numCourses int, prerequisites [][]int, queries [][]int) []bool {
	n := numCourses
	after := make([][]int, n)
	indegree := make([]int, n)
	for _, p := range prerequisites { // p = {a, b}: a must come before b, edge a -> b
		after[p[0]] = append(after[p[0]], p[1])
		indegree[p[1]]++
	}
	isPre := make([][]bool, n) // isPre[a][b]: a is a (direct or indirect) prerequisite of b
	ready := []int{}
	for c := range n {
		isPre[c] = make([]bool, n)
		if indegree[c] == 0 {
			ready = append(ready, c)
		}
	}
	for len(ready) > 0 {
		u := ready[0] // u's prerequisites are all known now
		ready = ready[1:]
		for _, v := range after[u] {
			isPre[u][v] = true
			for a := range n {
				if isPre[a][u] { // a prerequisite of u is one of v too
					isPre[a][v] = true
				}
			}
			indegree[v]--
			if indegree[v] == 0 {
				ready = append(ready, v)
			}
		}
	}
	answers := make([]bool, len(queries))
	for i, q := range queries {
		answers[i] = isPre[q[0]][q[1]]
	}
	return answers
}
```

**Complexity:** O(n · E + Q) time, where E ≤ n²/2 prerequisites, so at most about 5·10⁵ for n = 100. O(n²) space.

**Trap:** The edge direction is the **opposite** of Course Schedule I: here `[a, b]` means a comes before b, so the edge is `a → b`. Running a BFS per query also works for n = 100, but the table is the clean version. Test `n = 2`, `[[1,0]]`, queries `[[0,1],[1,0]]` → `[false,true]`.

</details>

<details><summary>Solution 5 · Loud and Rich</summary>

**Idea.** Draw an edge from each richer person to each poorer one. The people at least as rich as `x` are `x` and everyone with a path to `x`, so `answer[x]` = the quietest of `x` and of `answer[p]` over x's richer neighbours p. That depends only on predecessors: D3's DP in topological order. Start with `answer[x] = x` and push the quietest person found so far down each edge inside Kahn's loop.

```go
func loudAndRich(richer [][]int, quiet []int) []int {
	n := len(quiet)
	poorer := make([][]int, n) // edge richer -> poorer
	indegree := make([]int, n)
	for _, r := range richer { // r = {a, b}: a is richer than b
		poorer[r[0]] = append(poorer[r[0]], r[1])
		indegree[r[1]]++
	}
	answer := make([]int, n) // the quietest person known to be at least as rich
	ready := []int{}
	for x := range n {
		answer[x] = x // x counts as "at least as rich" as x
		if indegree[x] == 0 {
			ready = append(ready, x)
		}
	}
	for len(ready) > 0 {
		u := ready[0] // everyone richer than u is done: answer[u] is final
		ready = ready[1:]
		for _, v := range poorer[u] {
			if quiet[answer[u]] < quiet[answer[v]] { // push the quietest down
				answer[v] = answer[u]
			}
			indegree[v]--
			if indegree[v] == 0 {
				ready = append(ready, v)
			}
		}
	}
	return answer
}
```

**Complexity:** O(n + E) time and space.

**Trap:** Compare `quiet[answer[u]]` with `quiet[answer[v]]`, the quietness of the best people found, not `quiet[u]` with `quiet[v]`. The answer holds a **person** (an index), not a quietness value. Test `richer = []`, `quiet = [0]` → `[0]`, and example 1 → `[5,5,2,5,4,5,6,7]`.

</details>

<details><summary>Solution 6 · Build a Matrix With Conditions</summary>

**Idea.** The row conditions only care about rows, and the column conditions only about columns, so solve them separately. A topological sort of the row conditions gives the order of the numbers from top to bottom; put the i-th number in row i. Do the same for columns. Each number then gets a unique row and a unique column, so number x goes at `(rowOf[x], colOf[x])` and no two numbers share a cell.

```go
func buildMatrix(k int, rowConditions [][]int, colConditions [][]int) [][]int {
	rowOrder := topoOrder(k, rowConditions) // the rows and the columns are independent
	colOrder := topoOrder(k, colConditions)
	if len(rowOrder) < k || len(colOrder) < k { // a cycle: impossible
		return [][]int{}
	}
	colOf := make([]int, k+1)
	for i, x := range colOrder {
		colOf[x] = i
	}
	matrix := make([][]int, k)
	for i, x := range rowOrder { // the i-th number in row order goes in row i
		matrix[i] = make([]int, k)
		matrix[i][colOf[x]] = x
	}
	return matrix
}

// Kahn's algorithm (D1) on the numbers 1..k; {a, b} means a before b. Shorter than k on a cycle.
func topoOrder(k int, conditions [][]int) []int {
	after := make([][]int, k+1)
	indegree := make([]int, k+1)
	for _, c := range conditions { // a duplicate condition adds to both, consistently
		after[c[0]] = append(after[c[0]], c[1])
		indegree[c[1]]++
	}
	order := []int{} // also the queue
	for x := 1; x <= k; x++ {
		if indegree[x] == 0 {
			order = append(order, x)
		}
	}
	for head := 0; head < len(order); head++ {
		for _, v := range after[order[head]] {
			indegree[v]--
			if indegree[v] == 0 {
				order = append(order, v)
			}
		}
	}
	return order
}
```

**Complexity:** O(k² + n) time, where n is the number of conditions (filling the k × k matrix dominates). O(k²) space.

**Trap:** If either sort leaves numbers out, the conditions have a cycle and the answer is an empty matrix. Conditions can repeat (example 2 has `[2,3]` twice); a list counts a repeat in both the edge list and the in-degree, so it stays consistent. Numbers are 1-indexed, so size the arrays `k + 1`. Test example 2 → `[]`.

</details>

<details><summary>Solution Stretch 1 · Largest Color Value in a Directed Graph</summary>

**Idea.** We can't track "the best path" with one number, because the winning colour differs from path to path. So keep 26 numbers per node: `count[v][c]` = the most nodes of colour c on any path ending at v. In Kahn's order (D3), each node receives the maximum of its predecessors' counters, then adds 1 for its own colour. The answer is the largest counter anywhere. If Kahn's loop processes fewer than n nodes, there is a cycle (D1's shortfall argument), so return -1.

```go
func largestPathValue(colors string, edges [][]int) int {
	n := len(colors)
	after := make([][]int, n)
	indegree := make([]int, n)
	for _, e := range edges { // e = {from, to}
		after[e[0]] = append(after[e[0]], e[1])
		indegree[e[1]]++
	}
	count := make([][26]int, n) // count[v][c] = most nodes of colour c on a path ending at v
	ready := []int{}
	for v, d := range indegree {
		if d == 0 {
			ready = append(ready, v)
		}
	}
	processed, best := 0, 0
	for len(ready) > 0 {
		u := ready[0]
		ready = ready[1:]
		processed++
		count[u][colors[u]-'a']++ // all predecessors are in: now add u itself
		best = max(best, slices.Max(count[u][:]))
		for _, v := range after[u] {
			for c := range 26 { // extend u's paths to v
				count[v][c] = max(count[v][c], count[u][c])
			}
			indegree[v]--
			if indegree[v] == 0 {
				ready = append(ready, v)
			}
		}
	}
	if processed < n { // some node never got free: a cycle
		return -1
	}
	return best
}
```

**Complexity:** O(26 · (n + E)) time, O(26 · n) space.

**Trap:** Add the node's own colour when it is **taken out** of the queue, after all predecessors have pushed into it. Adding it earlier lets a later predecessor's `max` overwrite it. A self-loop (`[[0,0]]`) is a cycle → -1. Test `"abaca"`, `[[0,1],[0,2],[2,3],[3,4]]` → 3.

</details>

<details><summary>Solution Stretch 2 · Sort Items by Groups Respecting Dependencies</summary>

**Idea.** Two topological sorts. First give every ungrouped item a new group of its own, so every item has a group. Each rule "a before b" is an edge between the items, and, if a and b are in different groups, also an edge between their groups. Sort the groups (the order of the blocks) and sort the items (the order inside each block). Then walk the groups in their order, and output each group's items in the item order. If either sort hits a cycle, there is no answer.

```go
func sortItems(n int, m int, group []int, beforeItems [][]int) []int {
	groupOf := slices.Clone(group)
	groups := m
	for i, g := range groupOf {
		if g == -1 { // a group of its own
			groupOf[i] = groups
			groups++
		}
	}
	itemAfter, groupAfter := make([][]int, n), make([][]int, groups)
	for b, before := range beforeItems {
		for _, a := range before { // a must come before b
			itemAfter[a] = append(itemAfter[a], b)
			if ga, gb := groupOf[a], groupOf[b]; ga != gb { // so a's group must come before b's group
				groupAfter[ga] = append(groupAfter[ga], gb)
			}
		}
	}
	itemOrder, groupOrder := topoOrder(itemAfter), topoOrder(groupAfter)
	if len(itemOrder) < n || len(groupOrder) < groups {
		return []int{}
	}
	members := make([][]int, groups)
	for _, item := range itemOrder { // keeps the item order inside each group
		members[groupOf[item]] = append(members[groupOf[item]], item)
	}
	result := []int{}
	for _, g := range groupOrder {
		result = append(result, members[g]...)
	}
	return result
}

// Kahn's algorithm (D1). The result is shorter than the graph if there's a cycle.
func topoOrder(after [][]int) []int {
	indegree := make([]int, len(after))
	for _, next := range after {
		for _, v := range next {
			indegree[v]++
		}
	}
	order := []int{} // also the queue
	for v, d := range indegree {
		if d == 0 {
			order = append(order, v)
		}
	}
	for head := 0; head < len(order); head++ {
		for _, v := range after[order[head]] {
			indegree[v]--
			if indegree[v] == 0 {
				order = append(order, v)
			}
		}
	}
	return order
}
```

**Complexity:** O(n + m + E) time and space, where E is the total length of `beforeItems`.

**Trap:** Ungrouped items (`-1`) must each get their **own** group id; putting them all in one shared "-1 group" forces them together and wrongly creates cycles. Only edges between different groups go into the group graph, or a group gets an edge to itself. Test example 2, where items 3, 4 and 6 (all in group 0) must each come before the next in a circle → `[]`.

</details>

---

## 11. Self-test

<details><summary>1. Prove that every DAG has a vertex with in-degree 0.</summary>

If every vertex had an incoming edge, you could walk backwards along incoming edges forever. With finitely many vertices, the walk would repeat one, and that's a cycle, contradicting acyclicity.
</details>

<details><summary>2. Why does Kahn's algorithm leave vertices unprocessed exactly when there's a cycle?</summary>

Every vertex on a cycle has an incoming edge from the cycle, so its in-degree can never reach 0. Conversely, if vertices are left over, each has an incoming edge from another leftover vertex, and walking backwards finds a cycle.
</details>

<details><summary>3. Why does reverse finishing order (DFS) give a topological order?</summary>

For an edge u → v in a DAG, v finishes before u: either v is explored from u, or it had already finished. So in reverse finishing order, u comes before v.
</details>

<details><summary>4. In the alien alphabet, why compare only adjacent words, and only up to the first difference?</summary>

Lexicographic order is decided by the first differing position, and later positions don't constrain the alphabet. Adjacent pairs suffice because if every adjacent pair is in order, the whole list is.
</details>

<details><summary>5. Why can longest paths be computed efficiently on DAGs but not on general graphs?</summary>

In topological order, each vertex's predecessors are final before it, so one pass suffices. With cycles there's no such order, and longest simple path is NP-hard in general.
</details>

---

## 12. Exit gate

Move on when you can:

* prove the DAG ⟺ topological-order theorem, and explain how the proof becomes Kahn's algorithm;
* write Kahn's algorithm (with cycle detection) and the DFS reverse-finishing-order version from blank files;
* solve the alien alphabet from a blank file, including both contradiction cases;
* write a DP in topological order (Parallel Courses III) and explain why each value is final when it's used;
* solve 5 of the 6 practice problems.
