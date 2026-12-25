# Appendix A — The Go Template Library

> Every reusable piece of code in this handbook, in one place, in the form each chapter derived and verified. **This is a rebuild list, not a copy-paste kit.** The curriculum §1 benchmark asks you to rewrite every template here from a blank file, compiling on the first try, within the target time.

**How to use it:**
* Each template gives its **chapter** (for the derivation and the proof), **when** to use it, and a **rebuild target** time.
* Regularly, pick five templates at random and rebuild them in a plain editor (Ch 39 §8). Log any that miss the target, and add them to the re-solve schedule.
* Templates marked *(S)* come from S-tier chapters.

**Imports used below:** `bufio`, `cmp`, `container/heap`, `fmt`, `math`, `math/bits`, `math/rand`, `os`, `slices`. Go rejects unused imports, so take only the ones a template needs. `Heap` is the type of Ch 4 §4 and `TreeMap` the type of Ch 4 §6.

---

## Contents

| # | Template | Ch | Target |
| :-- | :--- | :-: | :-: |
| A1 | OA skeleton: buffered input and output | 3 | 2 min |
| A2 | Rooting a tree without recursion | 31 | 2 min |
| A3 | Stress harness | 5 | 5 min |
| A4 | Boundary binary search, binary search on the answer | 10 | 3 min |
| A5 | Sorting with comparators | 3, 9 | 2 min |
| A6 | Prefix sums + hash counts; difference array | 8 | 3 min |
| A7 | Two pointers; variable sliding window | 11 | 4 min |
| A8 | Monotonic stack; monotonic deque | 12 | 4 min |
| A9 | Backtracking (subsets, permutations) | 6 | 4 min |
| A10 | The `Heap` type; heap top-k; ordered multiset | 4, 15 | 5 min |
| A11 | Trie | 20 | 4 min |
| A12 | Graph building, BFS, grid BFS, iterative DFS | 21 | 5 min |
| A13 | Topological sort (Kahn) | 22 | 4 min |
| A14 | Dijkstra; 0-1 BFS; Bellman–Ford; Floyd–Warshall | 23 | 8 min |
| A15 | DSU; Kruskal | 24 | 5 min |
| A16 | Bridges and articulation points | 25 | 6 min |
| A17 | DP skeletons: memo, table, bitmask, digit DP, LIS | 27–32 | 8 min |
| A18 | Math: gcd, power, binomials, sieve | 18 | 5 min |
| A19 | Fenwick; segment trees; sparse table *(S)* | 34 | 12 min |
| A20 | Prefix function, KMP, Z, rolling hash *(S)* | 35 | 10 min |
| A21 | Binary lifting LCA; Euler tour *(S)* | 36 | 10 min |

---

## A1 · OA skeleton: buffered input and output (Ch 3 §2–3)

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush() // forget this and nothing is printed
	var t int
	fmt.Fscan(in, &t)
	for range t {
		var n int
		fmt.Fscan(in, &n)
		a := make([]int, n)
		for i := range a {
			fmt.Fscan(in, &a[i])
		}
		fmt.Fprintln(out, solve(a))
	}
}

func solve(a []int) int { return 0 }
```

**When:** every stdin/stdout OA and CSES problem. Space-separated output: `fmt.Fprint(out, x, " ")` in a loop, never `fmt.Println(slice)`, which prints brackets. More than about 10⁶ numbers: use the `FastReader` of Ch 3 §21.1.

## A2 · Rooting a tree without recursion (Ch 31 §0)

```go
// Roots the tree at 0. Returns the vertices in BFS order, and each vertex's parent (parent[0] = -1).
func bfsOrder(adj [][]int) (order, parent []int) {
	parent = make([]int, len(adj))
	parent[0] = -1
	order = []int{0}
	for head := 0; head < len(order); head++ { // order doubles as the BFS queue
		u := order[head]
		for _, v := range adj[u] {
			if v != parent[u] {
				parent[v] = u
				order = append(order, v)
			}
		}
	}
	return order, parent
}
```

**When:** tree DP on an edge list. Go through `order` backwards to handle children before parents, and forwards for parents before children. Go's stack grows, so plain recursion also works at depth 10⁵ (Ch 3 §16); this version is safe in every language.

## A3 · Stress harness (Ch 5 §6)

```go
func main() {
	seed := time.Now().UnixNano()
	if len(os.Args) > 1 { // replay: go run main.go <seed>
		seed, _ = strconv.ParseInt(os.Args[1], 10, 64)
	}
	rng := rand.New(rand.NewSource(seed))
	for iter := 1; iter <= 100_000; iter++ {
		a := make([]int, 1+rng.Intn(min(10, 1+iter/5_000)))
		for i := range a {
			a[i] = rng.Intn(7) - 3 // tiny values: ties, zeros, negatives
		}
		expected, actual := brute(slices.Clone(a)), solve(slices.Clone(a))
		if expected != actual {
			fmt.Println("seed", seed, "input", a, "expected", expected, "actual", actual)
			return
		}
	}
	fmt.Println("all passed, seed", seed)
}
```

**When:** after every non-trivial solution, and whenever a hidden test fails (Ch 39 §6). For problems with several valid answers, replace the comparison with a checker (Ch 5 §6.3).

## A4 · Binary search (Ch 10)

```go
// Invariant: ok(lo) is false, ok(hi) is true. lo and hi may be virtual sentinels; ok is never called on them.
func firstTrue(lo, hi int, ok func(x int) bool) int {
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if ok(mid) {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi // the first value with ok true; hi - 1 is the last value with ok false
}

// Lower bound: the first index with a[i] >= x (len(a) if none). For "> x", change the comparison.
func lowerBound(a []int, x int) int {
	return firstTrue(-1, len(a), func(i int) bool { return a[i] >= x })
}

// The library versions: i, found := slices.BinarySearch(a, x)  and  sort.Search(n, ok) for the first true in [0, n).
```

**When:** a sorted array (index search), or **feasibility monotone in the answer** (search on the answer: capacity, time, distance). For "the largest value that works", swap the roles: `ok(lo)` true, `ok(hi)` false, return `lo`.

## A5 · Sorting with comparators (Ch 3 §14, Ch 9)

```go
slices.SortFunc(intervals, func(a, b []int) int { return cmp.Compare(a[0], b[0]) }) // [][]int by column 0
slices.SortFunc(intervals, func(a, b []int) int {
	return cmp.Or(cmp.Compare(a[0], b[0]), cmp.Compare(b[1], a[1])) // then column 1 descending
})
order := make([]int, n) // sort indices by a key
for i := range order {
	order[i] = i
}
slices.SortFunc(order, func(a, b int) int { return cmp.Compare(key[a], key[b]) })
```

**Never** write `return a - b`: it can overflow (Ch 3 §14). `slices.SortFunc` isn't stable; when equal elements must keep their order, use `slices.SortStableFunc`.

## A6 · Prefix sums + hash counts; difference array (Ch 8)

```go
// The number of subarrays with sum exactly k (works with negatives).
func subarraySum(nums []int, k int) int {
	seen := map[int]int{0: 1} // the empty prefix
	prefix, count := 0, 0
	for _, x := range nums {
		prefix += x
		count += seen[prefix-k] // earlier prefixes P with prefix - P = k
		seen[prefix]++
	}
	return count
}

// Difference array: many range additions {l, r, v}, read once at the end.
func rangeAdditions(n int, updates [][3]int) []int {
	diff := make([]int, n+1)
	for _, u := range updates { // add v to a[l..r]
		diff[u[0]] += u[2]
		diff[u[1]+1] -= u[2]
	}
	for i := 1; i < n; i++ {
		diff[i] += diff[i-1] // a[i] = diff[0] + ... + diff[i]
	}
	return diff[:n]
}
```

**When:** a subarray property that is a function of two prefix states (sum, remainder, XOR, parity mask).

## A7 · Two pointers; variable sliding window (Ch 11)

```go
// The longest window satisfying a condition that shrinking can only restore (here: at most k distinct values).
func longestAtMostKDistinct(a []int, k int) int {
	count := map[int]int{}
	best, left := 0, 0
	for right, x := range a {
		count[x]++           // grow
		for len(count) > k { // shrink until valid again
			count[a[left]]--
			if count[a[left]] == 0 {
				delete(count, a[left])
			}
			left++
		}
		best = max(best, right-left+1) // the window [left, right] is valid
	}
	return best
}
```

**When:** the window's validity is monotone (a valid window's sub-windows are valid). **Exactly k** = atMost(k) − atMost(k − 1). For pairs in a sorted array, move whichever pointer can only improve the answer (Ch 11 §2).

## A8 · Monotonic stack; monotonic deque (Ch 12)

```go
// For each i, the index of the next strictly greater element to the right (-1 if none).
func nextGreater(a []int) []int {
	answer := make([]int, len(a))
	stack := []int{} // indices whose values are non-increasing
	for i, x := range a {
		answer[i] = -1
		for len(stack) > 0 && a[stack[len(stack)-1]] < x {
			answer[stack[len(stack)-1]] = i
			stack = stack[:len(stack)-1]
		}
		stack = append(stack, i)
	}
	return answer
}

// The maximum of every window of size k.
func windowMax(a []int, k int) []int {
	result := []int{}
	window := []int{} // indices, values strictly decreasing
	for i, x := range a {
		if len(window) > 0 && window[0] <= i-k { // expired
			window = window[1:]
		}
		for len(window) > 0 && a[window[len(window)-1]] <= x { // dominated
			window = window[:len(window)-1]
		}
		window = append(window, i)
		if i >= k-1 {
			result = append(result, a[window[0]])
		}
	}
	return result
}
```

**When:** nearest greater/smaller, spans, histogram areas, contributions (strict on one side, non-strict on the other for ties); window extremes; DP over the last k states (Ch 33).

## A9 · Backtracking (Ch 6)

```go
// Choose → explore → un-choose. All subsets of nums (each index: take it or skip it).
func subsets(nums []int) [][]int {
	out, chosen := [][]int{}, []int{}
	var walk func(i int)
	walk = func(i int) {
		if i == len(nums) {
			out = append(out, slices.Clone(chosen)) // copy: chosen keeps changing
			return
		}
		chosen = append(chosen, nums[i])
		walk(i + 1)
		chosen = chosen[:len(chosen)-1] // un-choose
		walk(i + 1)
	}
	walk(0)
	return out
}

// All permutations, with a used slice.
func permute(nums []int) [][]int {
	out, path, used := [][]int{}, []int{}, make([]bool, len(nums))
	var walk func()
	walk = func() {
		if len(path) == len(nums) {
			out = append(out, slices.Clone(path))
			return
		}
		for i, x := range nums {
			if used[i] {
				continue
			}
			used[i], path = true, append(path, x)
			walk()
			used[i], path = false, path[:len(path)-1]
		}
	}
	walk()
	return out
}
```

**When:** "list every …", n ≤ ~20 for subsets, ≤ ~10 for permutations. Duplicates: sort first and skip `nums[i] == nums[i − 1]` when `i − 1` isn't used (Ch 6).

## A10 · The `Heap` type; heap top-k; ordered multiset (Ch 4 §4, Ch 15)

```go
// uses TreeMap (Ch 4 §6)
type Heap[T any] struct {
	items []T
	less  func(a, b T) bool // true if a must come out before b
}

func (h *Heap[T]) Len() int           { return len(h.items) }
func (h *Heap[T]) Less(i, j int) bool { return h.less(h.items[i], h.items[j]) }
func (h *Heap[T]) Swap(i, j int)      { h.items[i], h.items[j] = h.items[j], h.items[i] }
func (h *Heap[T]) Push(x any)         { h.items = append(h.items, x.(T)) }
func (h *Heap[T]) Pop() any {
	last := h.items[len(h.items)-1]
	h.items = h.items[:len(h.items)-1]
	return last
}

// The k largest values: a min-heap of size k; its top is the k-th largest.
func kthLargest(a []int, k int) int {
	pq := &Heap[int]{less: func(a, b int) bool { return a < b }}
	for _, x := range a {
		heap.Push(pq, x)  // container/heap
		if pq.Len() > k { // drop the smallest
			heap.Pop(pq)
		}
	}
	return pq.items[0]
}

// An ordered multiset: value -> count, in the TreeMap of Ch 4 §6.
func addTo(ms *TreeMap[int, int], x int) {
	count := 1
	if e := ms.Get(x); e != nil {
		count += e.Value
	}
	ms.Put(x, count)
}

func removeFrom(ms *TreeMap[int, int], x int) { // x must be present
	if e := ms.Get(x); e.Value == 1 {
		ms.Delete(x)
	} else {
		ms.Put(x, e.Value-1)
	}
}

// ms := NewTreeMap[int, int](cmp.Compare[int])
// min / max: ms.Min().Key, ms.Max().Key;  neighbours: ms.Floor(x), ms.Ceiling(x) (nil if none)
```

**When:** a heap for "the current best" with insertions and removals of the best only; the multiset when arbitrary elements are removed or neighbours are needed.

## A11 · Trie (Ch 20)

```go
type node struct {
	child  [26]*node
	isWord bool
}

type Trie struct{ root node }

func (t *Trie) insert(word string) {
	n := &t.root
	for i := range word {
		c := word[i] - 'a'
		if n.child[c] == nil {
			n.child[c] = &node{}
		}
		n = n.child[c]
	}
	n.isWord = true
}

func (t *Trie) walk(s string) *node { // the node at the end of s, or nil
	n := &t.root
	for i := 0; i < len(s) && n != nil; i++ {
		n = n.child[s[i]-'a']
	}
	return n
}

func (t *Trie) search(word string) bool {
	n := t.walk(word)
	return n != nil && n.isWord
}

func (t *Trie) startsWith(prefix string) bool { return t.walk(prefix) != nil }
```

**When:** prefix lookups across many words; walking a grid or string in step with the dictionary. A binary trie (2 children, highest bit first) answers maximum-XOR questions (Ch 20).

## A12 · Graphs: building, BFS, grid BFS, iterative DFS (Ch 21)

```go
func adjacencyList(n int, edges [][]int, directed bool) [][]int {
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		if !directed {
			adj[e[1]] = append(adj[e[1]], e[0])
		}
	}
	return adj
}

func bfs(adj [][]int, source int) []int {
	dist := make([]int, len(adj))
	for i := range dist {
		dist[i] = -1
	}
	dist[source] = 0 // mark when ENQUEUED
	queue := []int{source}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		for _, v := range adj[u] {
			if dist[v] == -1 {
				dist[v] = dist[u] + 1
				queue = append(queue, v)
			}
		}
	}
	return dist
}

// Steps from (sr, sc) to every open cell ('.') of a grid; -1 if unreachable.
func gridBfs(grid [][]byte, sr, sc int) [][]int {
	rows, cols := len(grid), len(grid[0])
	dist := make([][]int, rows)
	for r := range dist {
		dist[r] = make([]int, cols)
		for c := range dist[r] {
			dist[r][c] = -1
		}
	}
	dist[sr][sc] = 0
	queue := [][2]int{{sr, sc}}
	for len(queue) > 0 {
		cell := queue[0]
		queue = queue[1:]
		for _, d := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
			r, c := cell[0]+d[0], cell[1]+d[1]
			if r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '.' || dist[r][c] != -1 {
				continue
			}
			dist[r][c] = dist[cell[0]][cell[1]] + 1
			queue = append(queue, [2]int{r, c})
		}
	}
	return dist
}

func reachable(adj [][]int, source int) []bool { // DFS with an explicit stack
	seen := make([]bool, len(adj))
	seen[source] = true
	stack := []int{source}
	for len(stack) > 0 {
		u := stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		for _, v := range adj[u] {
			if !seen[v] {
				seen[v] = true
				stack = append(stack, v)
			}
		}
	}
	return seen
}
```

**When:** BFS for fewest steps (unweighted) and multi-source spreading (enqueue every source at distance 0); DFS for reachability, components and flood fill. State-space BFS: the "vertex" is a tuple (cell, keys, steps left), encoded as an int or a small struct (Ch 21 §8).

## A13 · Topological sort, Kahn (Ch 22)

```go
// Edges u -> v mean "u before v". Returns an order, or nil if there's a cycle.
func topoOrder(after [][]int) []int {
	indegree := make([]int, len(after))
	for _, next := range after {
		for _, v := range next {
			indegree[v]++
		}
	}
	order := []int{} // doubles as the queue of ready nodes
	for u, d := range indegree {
		if d == 0 {
			order = append(order, u)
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
	if len(order) < len(after) {
		return nil
	}
	return order
}
```

**When:** dependencies, cycle detection in directed graphs, and any DP on a DAG (process in this order). Write the edge's meaning in a comment: `[a, b]` usually means b → a.

## A14 · Shortest paths (Ch 23)

```go
// uses Heap (Ch 4 §4)
const inf = math.MaxInt / 4

type edge struct{ to, w int }
type item struct{ dist, node int }

func infinite(n int) []int {
	dist := make([]int, n)
	for i := range dist {
		dist[i] = inf
	}
	return dist
}

// Dijkstra, non-negative weights.
func dijkstra(adj [][]edge, source int) []int {
	dist := infinite(len(adj))
	dist[source] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, source})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		if top.dist > dist[top.node] { // stale entry
			continue
		}
		for _, e := range adj[top.node] {
			if nd := top.dist + e.w; nd < dist[e.to] {
				dist[e.to] = nd
				heap.Push(pq, item{nd, e.to})
			}
		}
	}
	return dist
}

// 0-1 BFS: weights 0 or 1. A 0-edge joins the current layer, a 1-edge the next one.
func zeroOneBfs(adj [][]edge, source int) []int {
	dist := infinite(len(adj))
	dist[source] = 0
	for layer, d := []int{source}, 0; len(layer) > 0; d++ {
		next := []int{}
		for len(layer) > 0 {
			u := layer[len(layer)-1]
			layer = layer[:len(layer)-1]
			if dist[u] < d { // stale entry
				continue
			}
			for _, e := range adj[u] {
				if d+e.w < dist[e.to] {
					dist[e.to] = d + e.w
					if e.w == 0 {
						layer = append(layer, e.to)
					} else {
						next = append(next, e.to)
					}
				}
			}
		}
		layer = next
	}
	return dist
}

// Bellman–Ford: negative edges; edges {u, v, w}. Returns nil if a negative cycle is reachable.
func bellmanFord(n int, edges [][]int, source int) []int {
	dist := infinite(n)
	dist[source] = 0
	for round := 1; round <= n; round++ {
		improved := false
		for _, e := range edges {
			if dist[e[0]] != inf && dist[e[0]]+e[2] < dist[e[1]] {
				dist[e[1]] = dist[e[0]] + e[2]
				improved = true
			}
		}
		if !improved {
			return dist
		}
	}
	return nil // still improving in round n
}

// Floyd–Warshall: all pairs, V <= ~400. dist[i][i] = 0, missing edges = inf.
func floydWarshall(dist [][]int) {
	for k := range dist { // k outermost
		for i := range dist {
			for j := range dist {
				dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j])
			}
		}
	}
}
```

**When:** Dijkstra for non-negative weights (and for max/min path costs, Ch 23 §3); 0-1 BFS for 0/1 weights; Bellman–Ford for negative edges or an edge-count limit (relax from a copy of the previous round, Ch 23 §6); Floyd–Warshall for all pairs at small V. Augmented states: `dist[state][node]` (Ch 23 §5).

## A15 · DSU; Kruskal (Ch 24)

```go
type DSU struct {
	parent, size []int
	components   int
}

func NewDSU(n int) *DSU {
	d := &DSU{make([]int, n), make([]int, n), n}
	for i := range n {
		d.parent[i], d.size[i] = i, 1
	}
	return d
}

func (d *DSU) find(x int) int {
	for d.parent[x] != x {
		d.parent[x] = d.parent[d.parent[x]] // path compression: skip a level
		x = d.parent[x]
	}
	return x
}

func (d *DSU) union(a, b int) bool {
	a, b = d.find(a), d.find(b)
	if a == b {
		return false
	}
	if d.size[a] < d.size[b] { // union by size
		a, b = b, a
	}
	d.parent[b] = a
	d.size[a] += d.size[b]
	d.components--
	return true
}

func (d *DSU) sizeOf(x int) int { return d.size[d.find(x)] }

func kruskal(n int, edges [][]int) int { // edges {u, v, w}; -1 if disconnected
	sorted := slices.Clone(edges)
	slices.SortFunc(sorted, func(a, b []int) int { return cmp.Compare(a[2], b[2]) })
	dsu := NewDSU(n)
	total := 0
	for _, e := range sorted {
		if dsu.union(e[0], e[1]) {
			total += e[2]
		}
	}
	if dsu.components > 1 {
		return -1
	}
	return total
}
```

**When:** dynamic connectivity with merges only, grouping by equivalence, cycle detection while adding undirected edges, MST. Deletions: reverse time (Ch 37 §4).

## A16 · Bridges and articulation points (Ch 25)

```go
type halfEdge struct{ to, id int }

// adj[u] holds {neighbour, edge id}. Returns the bridges and which vertices are articulation points.
func bridgesAndCuts(adj [][]halfEdge) (bridges [][2]int, isCut []bool) {
	n := len(adj)
	tin, low := make([]int, n), make([]int, n) // tin 0 = not visited yet
	isCut = make([]bool, n)
	timer := 0
	var dfs func(u, parentEdge int)
	dfs = func(u, parentEdge int) {
		timer++
		tin[u], low[u] = timer, timer
		children := 0
		for _, e := range adj[u] {
			if e.id == parentEdge { // skip the arrival EDGE, not the vertex
				continue
			}
			if tin[e.to] != 0 { // back edge
				low[u] = min(low[u], tin[e.to])
				continue
			}
			children++
			dfs(e.to, e.id)
			low[u] = min(low[u], low[e.to])
			if low[e.to] > tin[u] {
				bridges = append(bridges, [2]int{u, e.to})
			}
			if parentEdge != -1 && low[e.to] >= tin[u] {
				isCut[u] = true
			}
		}
		if parentEdge == -1 && children >= 2 { // the root rule
			isCut[u] = true
		}
	}
	for u := range adj {
		if tin[u] == 0 {
			dfs(u, -1)
		}
	}
	return bridges, isCut
}
```

**When:** "removing one edge / vertex disconnects". Recursion depth can reach V, which Go's growing stack handles (Ch 3 §16).

## A17 · DP skeletons (Ch 27–32)

```go
// Top-down: a memo map (or a slice filled with a "not computed" sentinel).
memo := map[int]int{}
var best func(i int) int
best = func(i int) int {
	if i >= n { // base case
		return 0
	}
	if v, ok := memo[i]; ok {
		return v
	}
	result := 0 // combine best(smaller states) over the last decision
	memo[i] = result
	return result
}

// Bottom-up, rolled to two rows: dp[i][j] needs only row i - 1.
prev := make([]int, m+1)
for i := 1; i <= n; i++ {
	cur := make([]int, m+1)
	for j := range cur {
		cur[j] = 0 // from prev[...] and cur[j-1]
	}
	prev = cur
}

// Bitmask DP: the set of used items is the state; smaller masks first.
dp := make([]int, 1<<n)
for mask := range dp {
	dp[mask] = inf
}
dp[0] = 0
for mask := range dp {
	if dp[mask] == inf {
		continue
	}
	for j := range n {
		if mask>>j&1 == 0 {
			dp[mask|1<<j] = min(dp[mask|1<<j], dp[mask]+cost(mask, j))
		}
	}
}

// Digit DP: count numbers in [0, N] by a digit property. Memoise only when !tight && started.
var count func(pos, state int, tight, started bool) int
count = func(pos, state int, tight, started bool) int {
	if pos == len(digits) {
		if started && accept(state) {
			return 1
		}
		return 0
	}
	if !tight && started && memoDigits[pos][state] != -1 {
		return memoDigits[pos][state]
	}
	limit := 9
	if tight {
		limit = int(digits[pos] - '0')
	}
	ways := 0
	for d := 0; d <= limit; d++ {
		if !started && d == 0 {
			ways += count(pos+1, state, tight && d == limit, false)
		} else {
			ways += count(pos+1, next(state, d), tight && d == limit, true)
		}
	}
	if !tight && started {
		memoDigits[pos][state] = ways
	}
	return ways
}

// LIS in O(n log n): tails[k] = the smallest tail of an increasing subsequence of length k + 1.
tails := []int{}
for _, x := range nums {
	k, _ := slices.BinarySearch(tails, x) // the first k with tails[k] >= x
	if k == len(tails) {
		tails = append(tails, x)
	} else {
		tails[k] = x
	}
}
```

**When:** write the six steps of Ch 27 §1 first (state in English, transition, base, order, answer, cost); the skeleton is only the container. Counting DPs: `% mod` at every step. Transitions that loop over a range of states: Ch 33's shapes.

## A18 · Math (Ch 18)

```go
const mod = 1_000_000_007

func gcd(a, b int) int {
	for b != 0 {
		a, b = b, a%b
	}
	return a
}

func lcm(a, b int) int { return a / gcd(a, b) * b } // divide first

func power(base, exp, m int) int {
	result := 1 % m
	base = (base%m + m) % m
	for ; exp > 0; exp >>= 1 {
		if exp&1 == 1 {
			result = result * base % m
		}
		base = base * base % m
	}
	return result
}

type Binomial struct{ fact, invFact []int } // C(n, k) mod a prime, O(1) per query

func NewBinomial(maxN int) *Binomial {
	b := &Binomial{make([]int, maxN+1), make([]int, maxN+1)}
	b.fact[0] = 1
	for i := 1; i <= maxN; i++ {
		b.fact[i] = b.fact[i-1] * i % mod
	}
	b.invFact[maxN] = power(b.fact[maxN], mod-2, mod) // Fermat
	for i := maxN; i > 0; i-- {
		b.invFact[i-1] = b.invFact[i] * i % mod
	}
	return b
}

func (b *Binomial) Choose(n, k int) int {
	if k < 0 || k > n {
		return 0
	}
	return b.fact[n] * b.invFact[k] % mod * b.invFact[n-k] % mod
}

func sieve(n int) []bool { // isPrime[0..n]
	isPrime := make([]bool, n+1)
	for i := 2; i <= n; i++ {
		isPrime[i] = true
	}
	for i := 2; i*i <= n; i++ {
		if isPrime[i] {
			for j := i * i; j <= n; j += i {
				isPrime[j] = false
			}
		}
	}
	return isPrime
}
```

**When:** modular counting, fast exponentiation, binomials for counting paths and arrangements, primes up to 10⁷. Subtraction mod p: `(a - b + mod) % mod`.

## A19 · Range queries *(S)* (Ch 34)

```go
type Fenwick []int // 1-based; point add, prefix sum

func NewFenwick(n int) Fenwick { return make(Fenwick, n+1) }

func (t Fenwick) add(i, delta int) {
	for ; i < len(t); i += i & -i {
		t[i] += delta
	}
}

func (t Fenwick) prefix(i int) int {
	sum := 0
	for ; i > 0; i -= i & -i {
		sum += t[i]
	}
	return sum
}

// Recursive segment tree with lazy "add to range", answering range minimum. Call with (1, 0, n-1, ...).
type LazyTree struct{ low, add []int } // 4n entries each

func (t *LazyTree) push(node int) {
	for c := 2 * node; c <= 2*node+1; c++ {
		t.low[c] += t.add[node]
		t.add[c] += t.add[node]
	}
	t.add[node] = 0
}

func (t *LazyTree) update(node, l, r, ql, qr, v int) {
	if qr < l || r < ql {
		return
	}
	if ql <= l && r <= qr {
		t.low[node] += v
		t.add[node] += v
		return
	}
	t.push(node)
	mid := (l + r) / 2
	t.update(2*node, l, mid, ql, qr, v)
	t.update(2*node+1, mid+1, r, ql, qr, v)
	t.low[node] = min(t.low[2*node], t.low[2*node+1])
}

func (t *LazyTree) query(node, l, r, ql, qr int) int {
	if qr < l || r < ql {
		return math.MaxInt
	}
	if ql <= l && r <= qr {
		return t.low[node]
	}
	t.push(node)
	mid := (l + r) / 2
	return min(t.query(2*node, l, mid, ql, qr), t.query(2*node+1, mid+1, r, ql, qr))
}

// Iterative segment tree: point update, range query on [lo, hi), commutative combine (max here).
type MaxTree []int // 2 * size entries; leaves at t[size + i]

func (t MaxTree) set(i, v int) {
	i += len(t) / 2
	t[i] = v
	for ; i > 1; i /= 2 {
		t[i/2] = max(t[i], t[i^1])
	}
}

func (t MaxTree) maxOn(lo, hi int) int {
	res := math.MinInt
	for lo, hi = lo+len(t)/2, hi+len(t)/2; lo < hi; lo, hi = lo/2, hi/2 {
		if lo%2 == 1 {
			res = max(res, t[lo])
			lo++
		}
		if hi%2 == 1 {
			hi--
			res = max(res, t[hi])
		}
	}
	return res
}

// Sparse table: static range minimum in O(1).
func sparseTable(a []int) [][]int {
	sp := [][]int{a}
	for size := 2; size <= len(a); size *= 2 {
		last := sp[len(sp)-1]
		row := make([]int, len(a)-size+1)
		for i := range row {
			row[i] = min(last[i], last[i+size/2])
		}
		sp = append(sp, row)
	}
	return sp
}

func rangeMin(sp [][]int, l, r int) int { // min of a[l..r]
	j := bits.Len(uint(r-l+1)) - 1
	return min(sp[j][l], sp[j][r-1<<j+1])
}
```

**When:** the Ch 34 §8 table. The iterative tree starts filled with the combine's identity (here `math.MinInt`, or 0 when every value is ≥ 0).

## A20 · Strings *(S)* (Ch 35)

```go
func prefixFunction(s string) []int {
	pi := make([]int, len(s))
	for i := 1; i < len(s); i++ {
		k := pi[i-1]
		for k > 0 && s[i] != s[k] {
			k = pi[k-1]
		}
		if s[i] == s[k] {
			k++
		}
		pi[i] = k
	}
	return pi
}

func countOccurrences(text, pattern string) int { // KMP
	pi := prefixFunction(pattern)
	k, count := 0, 0
	for i := range text {
		for k > 0 && text[i] != pattern[k] {
			k = pi[k-1]
		}
		if text[i] == pattern[k] {
			k++
		}
		if k == len(pattern) {
			count++
			k = pi[k-1]
		}
	}
	return count
}

func zFunction(s string) []int {
	n := len(s)
	z := make([]int, n)
	z[0] = n
	for i, l, r := 1, 0, 0; i < n; i++ {
		if i < r {
			z[i] = min(r-i, z[i-l])
		}
		for i+z[i] < n && s[z[i]] == s[i+z[i]] {
			z[i]++
		}
		if i+z[i] > r {
			l, r = i, i+z[i]
		}
	}
	return z
}

const m1 = 1_000_000_007
const m2 = 998_244_353

var base = 911 + rand.Intn(100_000)

type Hasher struct{ h1, h2, p1, p2 []int } // double polynomial hash, random base

func NewHasher(s string) *Hasher {
	n := len(s)
	h := &Hasher{make([]int, n+1), make([]int, n+1), make([]int, n+1), make([]int, n+1)}
	h.p1[0], h.p2[0] = 1, 1
	for i := range n {
		h.h1[i+1] = (h.h1[i]*base + int(s[i])) % m1
		h.h2[i+1] = (h.h2[i]*base + int(s[i])) % m2
		h.p1[i+1] = h.p1[i] * base % m1
		h.p2[i+1] = h.p2[i] * base % m2
	}
	return h
}

func (h *Hasher) get(l, r int) int { // s[l:r], both hashes in one int
	a := ((h.h1[r]-h.h1[l]*h.p1[r-l])%m1 + m1) % m1
	b := ((h.h2[r]-h.h2[l]*h.p2[r-l])%m2 + m2) % m2
	return a*m2 + b
}
```

**When:** borders, periods and matching (prefix function); "LCP of each suffix with the whole string" (Z); substring equality at scale (hash, with binary search on the length).

## A21 · Trees *(S)* (Ch 36)

```go
type LCA struct {
	up    [][]int
	depth []int
}

func NewLCA(parent, depth []int) *LCA { // parent[root] == root; depth from a BFS
	n := len(parent)
	up := make([][]int, bits.Len(uint(n)))
	up[0] = parent
	for j := 1; j < len(up); j++ {
		up[j] = make([]int, n)
		for v, half := range up[j-1] {
			up[j][v] = up[j-1][half]
		}
	}
	return &LCA{up, depth}
}

func (t *LCA) lift(v, k int) int {
	for j := 0; k>>j > 0; j++ {
		if k>>j&1 == 1 {
			v = t.up[j][v]
		}
	}
	return v
}

func (t *LCA) lca(a, b int) int {
	if t.depth[a] < t.depth[b] {
		a, b = b, a
	}
	a = t.lift(a, t.depth[a]-t.depth[b])
	if a == b {
		return a
	}
	for j := len(t.up) - 1; j >= 0; j-- {
		if t.up[j][a] != t.up[j][b] {
			a, b = t.up[j][a], t.up[j][b]
		}
	}
	return t.up[0][a]
}

// dist(a, b) = depth[a] + depth[b] - 2 * depth[lca(a, b)]

// Euler tour (iterative preorder): subtree(u) = positions tin[u] .. tin[u] + size[u] - 1.
func eulerTour(adj [][]int, root int) (tin, size []int) {
	n := len(adj)
	tin, size = make([]int, n), make([]int, n)
	parent, order := make([]int, n), []int{}
	parent[root] = -1
	stack := []int{root}
	for len(stack) > 0 {
		u := stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		tin[u] = len(order)
		order = append(order, u)
		for _, v := range adj[u] {
			if v != parent[u] {
				parent[v] = u
				stack = append(stack, v)
			}
		}
	}
	for i := n - 1; i >= 0; i-- { // children before parents
		u := order[i]
		size[u]++
		if parent[u] >= 0 {
			size[parent[u]] += size[u]
		}
	}
	return tin, size
}
```

**When:** many ancestor, LCA, distance or path queries on a static tree; subtree queries with updates (Euler tour + A19's Fenwick).
