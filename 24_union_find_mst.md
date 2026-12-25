# Chapter 24 — Union-Find & Minimum Spanning Trees

> **Part V** · Prerequisites: Ch 2 §3 (amortisation), Ch 9 (sorting), Ch 21
> **Problems:** 4 worked (1 ★) · 8 practice · 4 stretch

Some graph questions only ever **add** connections and then ask "are these two in the same group?". Running BFS for every question costs O(V + E) each time. **Union-find** (also called a *disjoint set union*, or DSU) answers each one in **almost O(1)**. It's among the simplest data structures in the book and among the most useful: dynamic connectivity, grouping by an equivalence, cycle detection, and the heart of **Kruskal's minimum spanning tree** algorithm.

---

## 0. From zero: deriving union-find

> **The problem:** n elements, each starting in its own group. Support `union(a, b)` (merge the groups of a and b) and `connected(a, b)` (are they in the same group?), mixed in any order.

**Attempt 1: a group label for each element.** `connected` compares two labels in O(1). But `union` must relabel every member of one group, which is O(n), and O(n²) over a long run of merges.

**Attempt 2: a forest of parent pointers.** Each group is a tree; each element points to a **parent**, and the **root** (the element that points to itself) is the group's representative. `find(x)` follows parents up to the root. `union` links one root under the other, in O(1) after the two finds. `connected(a, b)` asks whether `find(a) == find(b)`. Now unions are cheap, but a bad sequence of links can build a tall chain, making each `find` O(n).

**Fix 1: union by size.** Always attach the **smaller** tree under the root of the **larger**.

> **Claim:** every tree then has height ≤ log₂ n. *Proof:* a node's depth grows by 1 only when its tree is attached under a tree **at least as large**, so the size of the tree containing it at least **doubles**. A size can double at most log₂ n times before reaching n.

**Fix 2: path compression.** After `find(x)` reaches the root, point **every node on the path directly at the root**, so later finds from those nodes take one step.

**A trace** with n = 6 and union by size (ties: the second root goes under the first), showing the `parent` array and the forest it encodes:

```text
start            parent = [0 1 2 3 4 5]    six trees of one node: every element is its own root
union(0, 1)      parent = [0 0 2 3 4 5]    1 goes under 0
union(2, 3)      parent = [0 0 2 2 4 5]    3 goes under 2
union(0, 2)      parent = [0 0 0 2 4 5]    equal sizes (2 and 2): root 2 goes under root 0
union(4, 5)      parent = [0 0 0 2 4 4]

forest:        0           4          connected(3, 1)?  find(3) = 0 and find(1) = 0: yes
             /   \         |          connected(3, 5)?  find(3) = 0, find(5) = 4: no
            1     2        5
                  |
                  3
```

**`find(3)` with path compression:** it walks 3 → 2 → 0, finds the root 0, then points 3 directly at 0:

```text
before:  0 ← 2 ← 3            parent = [0 0 0 2 4 4]
after:   0 ← 2,  0 ← 3        parent = [0 0 0 0 4 4]     the next find(3) takes one step
```

**Without union by size,** a bad but legal linking rule builds a chain. With "first root goes under second root":

```text
union(0, 1): 0 → 1        union(1, 2): root 1 → 2        union(2, 3): root 2 → 3   …
result: 0 → 1 → 2 → 3 → … → n−1, height n − 1, so find(0) walks n − 1 steps
```

Union by size refuses this: the growing chain is always the larger tree, so the single new element goes under it, not the other way round.

**Together:** a sequence of m operations costs O(m · α(n)), where α is the *inverse Ackermann* function. It grows so slowly that α(n) ≤ 4 for any n you'll ever meet. In interviews, say "**amortised almost O(1)**".

```go
type DSU struct {
	parent, size []int
	components   int
}

func NewDSU(n int) *DSU {
	d := &DSU{make([]int, n), make([]int, n), n}
	for i := range n { // n groups of one
		d.parent[i] = i
		d.size[i] = 1
	}
	return d
}

func (d *DSU) find(x int) int {
	root := x
	for d.parent[root] != root {
		root = d.parent[root]
	}
	for d.parent[x] != root { // path compression: point every node on the path at the root
		d.parent[x], x = root, d.parent[x]
	}
	return root
}

// Merges the groups of a and b. Returns false if they were already in the same group.
func (d *DSU) union(a, b int) bool {
	ra, rb := d.find(a), d.find(b)
	if ra == rb {
		return false
	}
	if d.size[ra] < d.size[rb] { // union by size: smaller under larger
		ra, rb = rb, ra
	}
	d.parent[rb] = ra
	d.size[ra] += d.size[rb]
	d.components--
	return true
}

func (d *DSU) connected(a, b int) bool { return d.find(a) == d.find(b) }
func (d *DSU) sizeOf(x int) int        { return d.size[d.find(x)] }
```

**Two details:** `find` is **iterative**, so a long chain (before compression) costs no stack. And `union` **returns whether a merge happened**, which is how cycle detection and Kruskal's algorithm use it.

**Common misconceptions:**

| Belief | Reality |
| :--- | :--- |
| "`parent[x]` is x's group" | Only `find(x)`, the **root**, identifies the group. `parent[x]` may be any ancestor |
| "Compare `parent[a] == parent[b]` to test connectivity" | Compare `find(a) == find(b)` |
| "Union-find can split groups" | It can't. For deletions, reverse time (Ch 37 §4) or recompute |
| "`union(a, b)` makes a's root point to b" | It links the two **roots**, never the original elements |
| "Path compression alone is enough" | Alone, it's already O(log n) amortised; with union by size it's almost O(1). Use both |

**Component metadata.** Anything you can combine when two groups merge (size, minimum, maximum, sum, count of edges) is kept at the root and merged in `union`. CSES Road Construction (practice) needs the number of components and the largest size after each new road.

---

## 1. Attempt first ★

> **[Redundant Connection](https://leetcode.com/problems/redundant-connection/) (15 minutes).** A tree with n nodes had one extra edge added. Given the edges in order, return an edge whose removal leaves a tree. If several work, return the one that appears last.

---

## 2. Cycle detection

### Worked U1 · [Redundant Connection](https://leetcode.com/problems/redundant-connection/) ★

Add the edges one at a time. An edge whose endpoints are **already connected** closes a cycle, because there was already a path between them. The first such edge is the answer. It's the last edge of the (only) cycle in input order, and every other edge on that cycle came before it.

```go
func findRedundantConnection(edges [][]int) []int {
	dsu := NewDSU(len(edges) + 1) // nodes are 1..n, and there are n edges
	for _, e := range edges {
		if !dsu.union(e[0], e[1]) { // already connected: this edge closes the cycle
			return e
		}
	}
	return nil // unreachable: one edge is always redundant
}
```

That's O(n · α(n)), against O(n²) for running a DFS after each edge. In undirected graphs, union-find is often the shortest way to detect a cycle. (In directed graphs it doesn't work. Use Ch 21 §7.)

---

## 3. Grouping by an equivalence

When a relation is **transitive** ("shares an email with", "is equal to", "is connected by a swap"), the groups it defines are exactly the components of union-find.

### Worked U2 · [Accounts Merge](https://leetcode.com/problems/accounts-merge/)

> Each account is `[name, email1, email2, …]`. Two accounts belong to the same person if they **share any email**. Merge them, and return each person's emails sorted.

**The model:** each account is an element. For each email, union the current account with the **first account seen with that email**. Accounts that share an email, even through a chain of other accounts, end up in one group.

```go
func accountsMerge(accounts [][]string) [][]string {
	dsu := NewDSU(len(accounts))
	ownerOf := map[string]int{} // email -> the first account seen with it
	for i, acc := range accounts {
		for _, email := range acc[1:] {
			if first, seen := ownerOf[email]; seen { // a shared email: the same person
				dsu.union(i, first)
			} else {
				ownerOf[email] = i
			}
		}
	}
	emailsOf := map[int][]string{} // group root -> its emails
	for email, i := range ownerOf {
		root := dsu.find(i)
		emailsOf[root] = append(emailsOf[root], email)
	}
	result := [][]string{}
	for root, emails := range emailsOf {
		slices.Sort(emails)
		name := accounts[root][0]
		result = append(result, append([]string{name}, emails...))
	}
	return result
}
```

O(total emails · log) for the sorting. The same idea, "union by a shared attribute", underlies Most Stones Removed (rows and columns become elements), Smallest String With Swaps (positions connected by allowed swaps) and Satisfiability of Equality Equations (practice).

---

## 4. Minimum spanning trees

A **spanning tree** of a connected, undirected, weighted graph is a subset of its edges that connects every vertex and has no cycle, which means exactly V − 1 edges. A **minimum spanning tree (MST)** is one with the smallest total weight: the cheapest way to connect everything.

### 4.1 The cut property: why greedy works

> **Cut property.** Split the vertices into any two non-empty groups S and V − S. **The lightest edge crossing between them belongs to some MST.**
>
> *Proof (exchange, Appendix D §5).* Let e be that lightest crossing edge, and take an MST T without e. Adding e to T creates a cycle. That cycle crosses from S to V − S along e, so it must cross back along some other edge e′, and e′ weighs at least as much as e (e was the lightest crossing edge). Removing e′ breaks the cycle and leaves a spanning tree whose weight is no greater. So some MST contains e. ∎

Both classic algorithms just keep applying the cut property.

### 4.2 Kruskal: sort the edges, add the ones that join different components

Process edges from lightest to heaviest. **Add an edge if it joins two different components**, and skip it if it would form a cycle. Each added edge is the lightest edge leaving its component (every lighter edge has already been handled), so the cut property says it's safe.

```go
func kruskal(n int, edges [][]int) int { // edges: {u, v, w}
	sorted := slices.Clone(edges)
	slices.SortFunc(sorted, func(a, b []int) int { return cmp.Compare(a[2], b[2]) })
	dsu := NewDSU(n)
	total := 0
	for _, e := range sorted {
		if dsu.union(e[0], e[1]) { // joins two components: safe by the cut property
			total += e[2]
		}
		if dsu.components == 1 { // a spanning tree is complete
			return total
		}
	}
	if dsu.components > 1 { // the graph is disconnected
		return -1
	}
	return total
}
```

That's **O(E log E)**, dominated by the sort. It's the right choice for sparse graphs given as an edge list (CSES Road Reparation, practice).

### 4.3 Prim: grow one tree, always taking the cheapest edge out of it

Start from any vertex and repeatedly add **the cheapest edge leaving the current tree**. With S = the tree, that's the cut property directly. With a heap it's O(E log V), like Dijkstra. For a **dense** graph, where every pair is connected, a plain array of "cheapest edge into the tree" for each outside vertex gives **O(V²)** with no heap at all.

### Worked U3 · [Min Cost to Connect All Points](https://leetcode.com/problems/min-cost-to-connect-all-points/)

> n ≤ 1000 points; connecting two points costs their Manhattan distance. Return the minimum total cost to connect all of them.

Every pair is a possible edge: n² ≈ 10⁶ edges. Kruskal would sort them all (O(n² log n)). **Prim's O(n²) array version** is simpler and faster:

```go
func minCostConnectPoints(points [][]int) int {
	n := len(points)
	best := make([]int, n) // cheapest edge from each outside point into the tree so far
	for i := range best {
		best[i] = math.MaxInt
	}
	best[0] = 0 // start the tree at point 0
	inTree := make([]bool, n)
	total := 0
	for range n {
		u := -1
		for v := range n { // the outside point with the cheapest connection
			if !inTree[v] && (u == -1 || best[v] < best[u]) {
				u = v
			}
		}
		inTree[u] = true
		total += best[u]
		for v := range n { // u's edges may give outside points cheaper connections
			if !inTree[v] {
				d := abs(points[u][0]-points[v][0]) + abs(points[u][1]-points[v][1])
				best[v] = min(best[v], d)
			}
		}
	}
	return total
}

func abs(x int) int { return max(x, -x) }
```

**MSTs also solve minimax paths.** The path between u and v *inside the MST* minimises the **largest edge** on any u–v path. So "the cheapest way to get from a to b where the cost is the worst step" can be answered with Kruskal: add edges in increasing order until a and b become connected. The weight of the last edge added is the answer. That's a third way to solve Swim in Rising Water and Path With Minimum Effort (Ch 23).

---

## 5. Offline queries: sort the questions too

### Worked U4 · [Checking Existence of Edge Length Limited Paths](https://leetcode.com/problems/checking-existence-of-edge-length-limited-paths/)

> An undirected graph with weighted edges, and queries `(p, q, limit)`: is there a path from p to q using only edges with weight **strictly less than** `limit`? (Up to 10⁵ edges and 10⁵ queries.)

A BFS per query is O(Q · (V + E)) ≈ 10¹⁰. But a query with a larger limit allows **every edge a smaller limit allows, and more**. So **answer the queries in increasing order of limit** (*offline*: you're allowed to reorder them, as long as each answer goes back to its original position). Sweep through the edges sorted by weight, unioning each one whose weight is below the current limit, then check `connected(p, q)`.

```go
func distanceLimitedPathsExist(n int, edgeList [][]int, queries [][]int) []bool {
	edges := slices.Clone(edgeList)
	slices.SortFunc(edges, func(a, b []int) int { return cmp.Compare(a[2], b[2]) })
	order := make([]int, len(queries)) // query indices, by increasing limit
	for i := range order {
		order[i] = i
	}
	slices.SortFunc(order, func(a, b int) int { return cmp.Compare(queries[a][2], queries[b][2]) })
	dsu := NewDSU(n)
	answer := make([]bool, len(queries))
	e := 0
	for _, qi := range order {
		limit := queries[qi][2]
		for e < len(edges) && edges[e][2] < limit { // every edge allowed by this limit
			dsu.union(edges[e][0], edges[e][1])
			e++
		}
		answer[qi] = dsu.connected(queries[qi][0], queries[qi][1]) // stored at the query's ORIGINAL index
	}
	return answer
}
```

That's O((E + Q) log + (E + Q) α(n)). **Offline processing** (sort the queries along with the data, sweep once, and write each answer back to its original position) reappears in Ch 34 and Ch 37. Number of Good Paths (stretch) is the same sweep, ordered by node value.

**Deletions** are the one thing union-find can't do: groups can merge but never split. When a problem *removes* edges over time, **reverse time**. Start from the final graph and add the removed edges back in reverse order (Ch 37, Bricks Falling When Hit).

---

## 6. Where union-find breaks

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Edges are **removed** | Groups can't be split | Process in reverse, as additions; or recompute per query |
| You need the actual **path** between a and b | DSU only knows "same group" | BFS/DFS (Ch 21), or the MST's tree path |
| **Directed** reachability | "Same group" is symmetric; reachability isn't | BFS/DFS, SCCs (Ch 25) |
| Relations with **weights** (a/b = 2.5) | A plain DSU loses the ratios | A *weighted* DSU: store each node's ratio to its parent, multiplied along `find` (Evaluate Division) |
| No union by size or path compression | Chains lead to O(n) finds | Always use both |

---

## 7. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| Count the edges needed to connect everything | Number of components − 1, provided there are enough edges (practice) |
| Union-find on a grid | Element id = `r * cols + c` (Ch 5 §1) |
| Two edge types, each person must see a connected graph | Two DSUs; use the shared edges first (stretch) |
| Which MST edges are essential / optional | Re-run Kruskal excluding each edge, or forcing it in (stretch) |
| Connectivity by shared prime factors | Union each number with its prime factors (Ch 18 SPF; stretch) |

---

## 8. Recognition

**Signals:**
* "Connected", "groups", "merge", "union", "same group", "friend circles", "**equivalence**" (a transitive relation).
* Edges or relations **arrive over time**, followed by "are a and b connected (yet)?".
* "Does adding this edge create a cycle?" (undirected).
* "**Minimum cost to connect** all …", "build roads / cables / pipes" → **MST**.
* Queries with **thresholds** (≤ limit, ≥ value) → sort the queries and sweep with a DSU.

**False friends:** directed dependencies (Ch 22), and shortest paths (Ch 23). A DSU knows *whether* two vertices are connected, not *how far apart* they are.

---

## 9. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Recursive `find` on long chains | Iterative (as above), or rely on union by size |
| `parent[a] = b` instead of linking the *roots* | Always `find` both first |
| Forgetting `components--` | Decrement inside a successful `union` only |
| Answering offline queries in sorted order but returning them in that order | Write each answer at the query's original index |
| Kruskal without sorting by weight (or sorting the caller's slice) | Sort a clone with `cmp.Compare` on the weight |
| 32-bit MST totals with large weights | Go's `int` is 64-bit; use a 64-bit type elsewhere |

---

## 10. Practice

1. **[Number of Operations to Make Network Connected](https://leetcode.com/problems/number-of-operations-to-make-network-connected/)** *(Medium)*
2. **[Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/)** *(Medium)*
3. **[CSES Road Construction](https://cses.fi/problemset/task/1676)** *(Medium; stdin/stdout)*
4. **[Most Stones Removed with Same Row or Column](https://leetcode.com/problems/most-stones-removed-with-same-row-or-column/)** *(Medium)*
5. **[Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/)** *(Medium)*
6. **[Lexicographically Smallest Equivalent String](https://leetcode.com/problems/lexicographically-smallest-equivalent-string/)** *(Medium)*
7. **[Evaluate Division](https://leetcode.com/problems/evaluate-division/)** *(Medium)*
8. **[CSES Road Reparation](https://cses.fi/problemset/task/1675)** *(Medium; stdin/stdout)*

**Stretch:** **[Remove Max Number of Edges to Keep Graph Fully Traversable](https://leetcode.com/problems/remove-max-number-of-edges-to-keep-graph-fully-traversable/)** *(Hard)* · **[Number of Good Paths](https://leetcode.com/problems/number-of-good-paths/)** *(Hard)* · **[Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree](https://leetcode.com/problems/find-critical-and-pseudo-critical-edges-in-minimum-spanning-tree/)** *(Hard)* · **[Largest Component Size by Common Factor](https://leetcode.com/problems/largest-component-size-by-common-factor/)** *(Hard)*

<details><summary>Nudges</summary>

1. Network Connected: with fewer than n − 1 cables it's impossible. Otherwise the answer is (components − 1).
2. Equality Equations: union all the `==` pairs first, then check that no `!=` pair ends up in the same group.
3. Road Construction: a DSU tracking the component count and the largest component size; print both after each road (fast I/O).
4. Stones: union each stone's row with its column (offset the column ids). The answer is stones − (number of groups).
5. Swaps: positions connected by swaps form groups; within each group, sort the characters and place them back in sorted position order.
6. Equivalent String: a DSU over 26 letters where the root is always the smallest letter (link the larger root under the smaller).
7. Evaluate Division: a graph with weighted edges a → b (value) and b → a (1/value), then DFS/BFS multiplying along the path. Or a weighted DSU.
8. Road Reparation: Kruskal; print `IMPOSSIBLE` if fewer than n − 1 edges get used.
9. Stretch, Fully Traversable: two DSUs (Alice, Bob); add the type-3 edges to both first, then the type-1 and type-2 edges; count the edges that were never needed.
10. Stretch, Good Paths: process the nodes by increasing value, unioning with already-processed neighbours; within each new group, count pairs of nodes with the current value.
11. Stretch, Critical Edges: for each edge, compare the MST weight without it (if it rises, the edge is critical) and with it forced in (if it's unchanged, the edge is pseudo-critical).
12. Stretch, Common Factor: union each number with each of its prime factors (using an SPF sieve, Ch 18); the answer is the largest group.
</details>

<details><summary>Key</summary>

Network Connected → count components; check edges ≥ n − 1 · Equality Equations → U1 (unions first, then the ≠ checks) · Road Construction → U0 with size and count metadata · Stones → U2 (rows and columns as elements) · Swaps → U2 + sort each group · Equivalent String → U0 with the smallest letter as root · Evaluate Division → weighted DSU or BFS · Road Reparation → Kruskal · Fully Traversable → two DSUs, shared edges first · Good Paths → U4 by value · Critical Edges → Kruskal with exclusion/forcing · Common Factor → U2 over prime factors
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (where one says `uses DSU`, paste the DSU of §0 with it); full programs are given where the judge reads input itself. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Number of Operations to Make Network Connected</summary>

**Idea.** Connecting n computers needs at least n − 1 cables, so with fewer it's impossible. With enough cables, every component except one must be joined to the rest. Each join takes one moved cable, and a spare cable always exists, because a component with a cycle has more cables than it needs. So the answer is (components − 1).

```go
// uses DSU (§0)
func makeConnected(n int, connections [][]int) int {
	if len(connections) < n-1 { // n computers need at least n − 1 cables
		return -1
	}
	dsu := NewDSU(n)
	for _, c := range connections {
		dsu.union(c[0], c[1])
	}
	return dsu.components - 1 // each moved cable joins two components
}
```

**Complexity:** O(n + E·α(n)) time, O(n) space.

**Trap:** Check `len(connections) < n − 1` **first**: counting components alone gives a number even when there aren't enough cables (example 3 must give −1). `components` drops only inside a successful `union`.

</details>

<details><summary>Solution 2 · Satisfiability of Equality Equations</summary>

**Idea.** Equality is transitive, so all the `==` equations together split the letters into groups that must be equal. Union all of them **first**. Then every `!=` equation must join two letters in **different** groups; one that joins the same group is a contradiction.

```go
// uses DSU (§0)
func equationsPossible(equations []string) bool {
	dsu := NewDSU(26) // one element per letter
	for _, e := range equations {
		if e[1] == '=' { // all the "==" first
			dsu.union(int(e[0]-'a'), int(e[3]-'a'))
		}
	}
	for _, e := range equations {
		if e[1] == '!' && dsu.connected(int(e[0]-'a'), int(e[3]-'a')) {
			return false // "a!=b", but a and b are forced equal
		}
	}
	return true
}
```

**Complexity:** O(n·α(26)) time, O(1) space (26 elements).

**Trap:** Doing the unions and the `!=` checks in one pass fails when a later `==` links two letters that an earlier `!=` already separated. Test `"a!=a"` (false) and example 1.

</details>

<details><summary>Solution 3 · CSES Road Construction</summary>

**Idea.** Each new road is one `union`. The DSU already counts the components (one fewer on each successful merge) and knows every group's size. Only the freshly merged group can become the new largest, so one `max` after each merge is enough.

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

// Paste the DSU type of §0 here.

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout) // up to 2·10^5 lines: buffer them
	defer out.Flush()

	var n, m int
	fmt.Fscan(in, &n, &m)
	dsu := NewDSU(n)
	largest := 1
	for range m {
		var a, b int
		fmt.Fscan(in, &a, &b)
		dsu.union(a-1, b-1)
		largest = max(largest, dsu.sizeOf(a-1)) // only the merged group can be a new largest
		fmt.Fprintln(out, dsu.components, largest)
	}
}
```

**Complexity:** O(n + m·α(n)) time, O(n) space.

**Trap:** A road between two cities already in one group (or from a city to itself) changes nothing, but you still print a line for it. With 2·10⁵ lines of output, use a buffered writer and flush it at the end.

</details>

<details><summary>Solution 4 · Most Stones Removed with Same Row or Column</summary>

**Idea.** Stones that share a row or a column, directly or through a chain, form one group, and any group can be removed down to a single stone. So the answer is stones − groups. Use the rows and the columns themselves as DSU elements (U2's "union by a shared attribute"): each stone unions its row with its column.

```go
// uses DSU (§0)
func removeStones(stones [][]int) int {
	const col = 10_001 // column c becomes element col + c: no clash with rows
	dsu := NewDSU(2 * col)
	for _, s := range stones { // a stone links its row and its column
		dsu.union(s[0], col+s[1])
	}
	groups := map[int]bool{}
	for _, s := range stones { // count only groups that hold stones
		groups[dsu.find(s[0])] = true
	}
	return len(stones) - len(groups) // each group can shrink to one stone
}
```

**Complexity:** O(n·α) time, O(10⁴) space for the elements.

**Trap:** Rows and columns share the same number range, so shift the columns (`COL + c`), otherwise row 5 and column 5 become one element. Count only the groups that contain stones: the DSU also holds unused rows and columns, so `components()` would be wrong. Test `[[5,7],[7,5]]` (answer 0).

</details>

<details><summary>Solution 5 · Smallest String With Swaps</summary>

**Idea.** Swaps are transitive: if positions a–b and b–c can be swapped, then any order of the letters at a, b and c can be reached. So the positions split into DSU groups. Inside each group, sort the letters and put the smallest letter at the smallest position.

```go
// uses DSU (§0)
func smallestStringWithSwaps(s string, pairs [][]int) string {
	dsu := NewDSU(len(s))
	for _, p := range pairs {
		dsu.union(p[0], p[1])
	}
	lettersOf := map[int][]byte{} // group root -> its letters
	for i := range s {
		root := dsu.find(i)
		lettersOf[root] = append(lettersOf[root], s[i])
	}
	for _, letters := range lettersOf { // any order is reachable inside a group
		slices.Sort(letters)
	}
	result := make([]byte, len(s))
	for i := range s { // each position takes its group's smallest letter that's left
		root := dsu.find(i)
		result[i] = lettersOf[root][0]
		lettersOf[root] = lettersOf[root][1:]
	}
	return string(result)
}
```

**Complexity:** O(n log n + P·α(n)) time, O(n) space.

**Trap:** Placing letters into **sorted positions** is the whole idea: `positionsOf` lists each group's positions in increasing order because `i` runs upward. It was checked against a BFS over every reachable string on short inputs. A pair like `[0, 0]` is harmless.

</details>

<details><summary>Solution 6 · Lexicographically Smallest Equivalent String</summary>

**Idea.** Equivalence is transitive, so the letters form DSU groups. Make each group's root its **smallest** letter: when two roots merge, always put the larger root under the smaller one. Then each letter of `baseStr` is replaced by its root.

```go
func smallestEquivalentString(s1 string, s2 string, baseStr string) string {
	var parent [26]byte // one element per letter
	for i := range parent {
		parent[i] = byte(i)
	}
	find := func(x byte) byte {
		for parent[x] != x {
			parent[x] = parent[parent[x]] // path halving: a short form of path compression
			x = parent[x]
		}
		return x
	}
	for i := range s1 {
		a, b := find(s1[i]-'a'), find(s2[i]-'a')
		parent[max(a, b)] = min(a, b) // the smaller letter always stays the root
	}
	result := []byte(baseStr)
	for i, c := range result {
		result[i] = 'a' + find(c-'a') // root = smallest
	}
	return string(result)
}
```

**Complexity:** O((n + |baseStr|)·log 26) time, O(1) space.

**Trap:** Union by size is dropped here on purpose: the root must be the smallest letter, and with only 26 elements the tree height doesn't matter. Compare the two **roots** (`a < b`), not the original letters. Check example 1, `"parser"` → `"makkek"`.

</details>

<details><summary>Solution 7 · Evaluate Division</summary>

**Idea.** A *weighted* DSU (§6): each variable also stores `ratio(x) = x / parent(x)`. `find` multiplies the ratios along the path, so afterwards `ratio(x) = x / root`. Then for c and d in the same group, `c / d = ratio(c) / ratio(d)`. A union sets the ratio of one root to the other from the equation `a / b = value`.

```go
func calcEquation(equations [][]string, values []float64, queries [][]string) []float64 {
	parent := map[string]string{}
	ratio := map[string]float64{} // ratio[x] = x / parent[x]

	// Returns x's root, and leaves ratio[x] = x / root, with x pointing straight at the root.
	var find func(x string) string
	find = func(x string) string {
		p, known := parent[x]
		if !known { // a new variable: its own root, x / x = 1
			parent[x], ratio[x] = x, 1
			return x
		}
		if p == x {
			return x
		}
		root := find(p)      // now ratio[p] = p / root
		ratio[x] *= ratio[p] // x / root = (x / p) · (p / root)
		parent[x] = root
		return root
	}

	for i, eq := range equations { // a / b = values[i]
		a, b := eq[0], eq[1]
		ra, rb := find(a), find(b)
		if ra != rb {
			parent[ra] = rb // ra / rb = (a / b) · (b / rb) / (a / ra)
			ratio[ra] = values[i] * ratio[b] / ratio[a]
		}
	}
	answer := make([]float64, len(queries))
	for i, q := range queries {
		c, d := q[0], q[1]
		_, knownC := parent[c]
		_, knownD := parent[d]
		if !knownC || !knownD || find(c) != find(d) {
			answer[i] = -1 // unknown variable, or no link between them
		} else {
			answer[i] = ratio[c] / ratio[d] // (c / root) / (d / root) = c / d
		}
	}
	return answer
}
```

**Complexity:** O((E + Q)·α) time, O(E) space.

**Trap:** A variable that never appears in any equation gives −1, even for `x / x` (example 1). `find` here is recursive: it must update the ratio **after** the parent's own ratio is fixed. That's safe because there are at most 20 equations. Compare doubles with a tolerance in your own tests. The weighted DSU was checked against hidden values: give each variable a random value and build the equations from those.

</details>

<details><summary>Solution 8 · CSES Road Reparation</summary>

**Idea.** The cheapest set of roads that connects every city is a minimum spanning tree, so this is Kruskal (§4.2). Sort the roads by cost, then add each road that joins two different components. If fewer than n − 1 roads were added, the graph is disconnected.

```go
package main

import (
	"bufio"
	"cmp"
	"fmt"
	"os"
	"slices"
)

// Paste the DSU type of §0 here.

func main() {
	in := bufio.NewReader(os.Stdin)
	var n, m int
	fmt.Fscan(in, &n, &m)
	type road struct{ a, b, cost int }
	roads := make([]road, m)
	for i := range roads {
		fmt.Fscan(in, &roads[i].a, &roads[i].b, &roads[i].cost)
	}
	slices.SortFunc(roads, func(x, y road) int { return cmp.Compare(x.cost, y.cost) }) // cheapest first
	dsu := NewDSU(n)
	total := 0
	for _, r := range roads {
		if dsu.union(r.a-1, r.b-1) { // joins two components: safe by the cut property
			total += r.cost
		}
	}
	if dsu.components == 1 {
		fmt.Println(total)
	} else {
		fmt.Println("IMPOSSIBLE")
	}
}
```

**Complexity:** O(m log m) time for the sort, O(n + m) space.

**Trap:** The total can reach about 10⁵ × 10⁹ = 10¹⁴, which is past 32 bits. Print `IMPOSSIBLE` when more than one component is left. Test n = 1 with no roads (answer 0) and a disconnected graph.

</details>

<details><summary>Solution Stretch 1 · Remove Max Number of Edges to Keep Graph Fully Traversable</summary>

**Idea.** Keep two DSUs, one for Alice and one for Bob. Shared (type 3) edges help both, so add them **first**. A type 3 edge is needed if it merges something, and because both DSUs have seen the same edges so far, they always agree. Then add each person's own edges to their DSU. Every edge that didn't merge anything can be removed. If either person's graph isn't connected, return −1.

```go
// uses DSU (§0)
func maxNumEdgesToRemove(n int, edges [][]int) int {
	alice, bob := NewDSU(n), NewDSU(n) // nodes are 1..n: use node − 1
	needed := 0
	for _, e := range edges { // 1. shared (type 3) edges first: they serve both
		if e[0] != 3 {
			continue
		}
		merged := alice.union(e[1]-1, e[2]-1)
		bob.union(e[1]-1, e[2]-1) // same edges so far, so the same answer
		if merged {
			needed++
		}
	}
	for _, e := range edges { // 2. then each person's own edges
		if e[0] == 1 && alice.union(e[1]-1, e[2]-1) || e[0] == 2 && bob.union(e[1]-1, e[2]-1) {
			needed++
		}
	}
	if alice.components != 1 || bob.components != 1 { // someone can't reach everything
		return -1
	}
	return len(edges) - needed // every edge that wasn't needed can go
}
```

**Complexity:** O(E·α(n)) time, O(n) space.

**Trap:** For the shared edges, don't write `if alice.union(...) || bob.union(...)`: when the first is true, `||` skips the second call, so Bob never gets the edge. Doing type 3 later than the others loses edges that could serve both. It was checked against trying every subset of edges on small graphs.

</details>

<details><summary>Solution Stretch 2 · Number of Good Paths</summary>

**Idea.** Use U4's offline sweep, ordered by node value. Open the nodes in increasing value. A node of value v unions with neighbours whose value is ≤ v, so each group holds only nodes that are ≤ v. Two value-v nodes in the same group are joined by a path whose maximum is v, which is a good path. So count, inside each group, the pairs of value-v nodes, and add the n single-node paths.

```go
// uses DSU (§0)
func numberOfGoodPaths(vals []int, edges [][]int) int {
	n := len(vals)
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	order := make([]int, n) // nodes by increasing value
	for i := range order {
		order[i] = i
	}
	slices.SortFunc(order, func(a, b int) int { return cmp.Compare(vals[a], vals[b]) })
	dsu := NewDSU(n)
	good := n // every single node is a good path
	for i := 0; i < n; {
		v, j := vals[order[i]], i
		for j < n && vals[order[j]] == v { // order[i:j] all have value v
			j++
		}
		for _, u := range order[i:j] { // open them: join neighbours with value ≤ v
			for _, w := range adj[u] {
				if vals[w] <= v {
					dsu.union(u, w)
				}
			}
		}
		inGroup := map[int]int{} // group root -> value-v nodes seen in it
		for _, u := range order[i:j] {
			root := dsu.find(u)
			good += inGroup[root] // a new path to each earlier one in its group
			inGroup[root]++
		}
		i = j
	}
	return good
}
```

**Complexity:** O(n log n) time for the sort, plus O(n·α) for the unions; O(n) space.

**Trap:** Open **all** nodes of value v before counting, otherwise two value-v nodes linked through a third value-v node are missed. Test example 3, a single node (answer 1).

</details>

<details><summary>Solution Stretch 3 · Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree</summary>

**Idea.** Find the MST weight once with Kruskal. An edge is **critical** if leaving it out makes the best tree heavier, or makes connecting everything impossible. Otherwise it's **pseudo-critical** if forcing it in first still gives the minimum weight. With at most 200 edges, rerunning Kruskal twice per edge is fast.

```go
// uses DSU (§0)
func findCriticalAndPseudoCriticalEdges(n int, edges [][]int) [][]int {
	order := make([]int, len(edges)) // edge indices by increasing weight
	for i := range order {
		order[i] = i
	}
	slices.SortFunc(order, func(a, b int) int { return cmp.Compare(edges[a][2], edges[b][2]) })

	// Kruskal's total, skipping edge `skip` and taking edge `force` first. MaxInt if it can't connect everything.
	mst := func(skip, force int) int {
		dsu := NewDSU(n)
		total := 0
		if force != -1 {
			dsu.union(edges[force][0], edges[force][1])
			total += edges[force][2]
		}
		for _, i := range order {
			if i != skip && dsu.union(edges[i][0], edges[i][1]) {
				total += edges[i][2]
			}
		}
		if dsu.components > 1 {
			return math.MaxInt
		}
		return total
	}

	best := mst(-1, -1)
	critical, pseudo := []int{}, []int{}
	for i := range edges {
		if mst(i, -1) > best { // without it, the MST gets worse
			critical = append(critical, i)
		} else if mst(-1, i) == best { // forced in, still minimum
			pseudo = append(pseudo, i)
		}
	}
	return [][]int{critical, pseudo}
}
```

**Complexity:** O(E² · α(n)) time after one O(E log E) sort, O(n + E) space.

**Trap:** Test critical **before** pseudo-critical, with `else`: a critical edge also passes the forcing test, and must not be listed twice. Leaving out a bridge disconnects the graph, so `mst` returns `math.MaxInt`, which counts as "heavier". It was checked against listing every spanning tree on small graphs.

</details>

<details><summary>Solution Stretch 4 · Largest Component Size by Common Factor</summary>

**Idea.** Two numbers are linked when they share a prime factor, so let the **primes** be extra DSU elements (U2's "union by a shared attribute"). Factorise each number with an SPF sieve (Ch 18) and union it with each of its primes. Numbers that share a prime, even through a chain, end up in one group. The answer is the largest group, counting only the numbers.

```go
// uses DSU (§0)
func largestComponentSize(nums []int) int {
	limit := slices.Max(nums)
	spf := make([]int, limit+1) // spf[x] = smallest prime factor of x (Ch 18)
	for i := 2; i <= limit; i++ {
		if spf[i] != 0 {
			continue
		}
		for j := i; j <= limit; j += i {
			if spf[j] == 0 {
				spf[j] = i
			}
		}
	}
	dsu := NewDSU(limit + 1) // elements: the numbers AND the primes
	for _, x := range nums {
		for rest := x; rest > 1; {
			p := spf[rest]
			dsu.union(x, p) // x joins the group of each of its primes
			for rest%p == 0 {
				rest /= p
			}
		}
	}
	inGroup := map[int]int{} // count only the numbers, not the primes
	best := 0
	for _, x := range nums {
		root := dsu.find(x)
		inGroup[root]++
		best = max(best, inGroup[root])
	}
	return best
}
```

**Complexity:** O(M log log M) for the sieve (M = the largest number), plus O(n log M) for the factorising; O(M) space.

**Trap:** Comparing every pair with `gcd` is O(n²), too slow for 2·10⁴ numbers. Count only `nums` in each group, not the prime elements. The number 1 has no prime factors and stays alone. Test example 3 (answer 8).

</details>

---

## 11. Self-test

<details><summary>1. Why does union by size keep every tree's height at most log₂ n?</summary>

A node's depth grows only when its tree is attached under one at least as large, which at least doubles the size of the tree containing it. A size can double at most log₂ n times.
</details>

<details><summary>2. State the cut property and sketch its proof.</summary>

The lightest edge crossing any cut belongs to some MST. Add it to an MST that lacks it: the resulting cycle crosses the cut again along an edge at least as heavy. Remove that edge, and you have a spanning tree that's no heavier.
</details>

<details><summary>3. Why is Prim's O(V²) array version better than Kruskal for 1000 points with all pairs connected?</summary>

There are about 5·10⁵ edges. Kruskal must generate and sort all of them, while array-based Prim does V rounds of O(V) work with no sorting and no heap.
</details>

<details><summary>4. Why can the limit queries be answered in sorted order?</summary>

A larger limit allows a superset of the edges a smaller limit allows, so the DSU state only ever grows as the limit increases. Sort the queries, sweep the edges once, and store each answer at its original index.
</details>

<details><summary>5. Why can't union-find support edge deletions directly?</summary>

Merging loses the information about which edges created a group, so there's no way to split it again. Problems with deletions are solved by reversing time, so deletions become additions.
</details>

---

## 12. Exit gate

Move on when you can:

* derive union-find from the naive versions, and prove the log-height bound;
* write the DSU class (iterative `find`, union by size, component count) from a blank file in under 5 minutes;
* state and prove the cut property, and explain why Kruskal and Prim are both applications of it;
* solve an offline threshold-query problem by sorting the queries;
* solve 7 of the 8 practice problems.
