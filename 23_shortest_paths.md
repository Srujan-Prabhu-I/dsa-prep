# Chapter 23 — Shortest Paths

> **Part V** · Prerequisites: Ch 15 (heaps, lazy deletion), Ch 21 (BFS and its layer proof), Ch 22 (DP in topological order), Ch 3 §2 (fast I/O for CSES)
> **Problems:** 7 worked (1 ★) · 8 practice · 3 stretch

BFS finds shortest paths when every edge costs 1 (Ch 21 §0.3). Real problems have **costs**: travel times, prices, risks. This chapter derives the shortest-path algorithms from that one starting point. **Dijkstra** is BFS with a heap, **0-1 BFS** is BFS with a deque, and **Bellman–Ford** and **Floyd–Warshall** are DP. You'll learn exactly which condition each one needs, and the counterexample showing what goes wrong without it. Choosing the right algorithm from the problem's constraints is half the score in these questions.

---

## 0. From zero: weighted paths and relaxation

The **cost** of a path is the sum of its edge weights. The **single-source shortest path** problem asks for the cheapest cost from one source s to every vertex.

Every algorithm in this chapter is built from one operation, **relaxation**:

> If going through u is cheaper than the best known way to reach v, i.e. `dist[u] + w(u, v) < dist[v]`, then set `dist[v] = dist[u] + w(u, v)`.

`dist[v]` starts at ∞ (and `dist[s] = 0`), and it only ever decreases. It is always the cost of *some* real path, so it never drops below the true shortest distance. **The algorithms differ only in the order in which they relax edges**, and in what that order guarantees.

**Why BFS isn't enough:** with weights, a path with more edges can be cheaper. With A→B costing 10, and A→C, C→B costing 1 each, BFS reaches B first through the direct, expensive edge.

---

## 1. Attempt first ★

> **[Network Delay Time](https://leetcode.com/problems/network-delay-time/) (25 minutes).** A signal is sent from node k across directed edges `times[i] = [u, v, w]` (w = travel time ≥ 0). Return the time it takes for all n nodes to receive it, or −1 if some never do.

---

## 2. Dijkstra: BFS ordered by distance

**Derivation.** BFS works because it processes vertices in order of distance. With weights, keep that idea, but order by **cost**: repeatedly take the unfinished vertex with the **smallest tentative distance**, declare it final, and relax its outgoing edges. "Repeatedly take the smallest" is exactly what a **heap** is for (Ch 15). The heap is the *frontier* of Ch 15 §3.

> **Claim (requires every weight ≥ 0):** when u has the smallest tentative distance among unfinished vertices, `dist[u]` is its true shortest distance.
>
> *Proof.* Take any path from s to u. It starts inside the finished set, so it must leave the finished set somewhere, along an edge into some unfinished vertex x. The part of the path up to x costs at least `dist[x]` (x was relaxed from a finished vertex), and `dist[x] ≥ dist[u]` because u was the smallest. **The rest of the path, from x to u, costs ≥ 0, because weights are non-negative.** So the whole path costs at least `dist[u]`. ∎

**Lazy deletion** (Ch 15 §4). Our `Heap` (Ch 4 §4) can't find an entry to lower its key. So push a new entry each time `dist[v]` improves, and when an entry pops whose distance is bigger than the current `dist[v]`, it's **stale**: skip it.

**A trace** from A (heap entries are `(distance, vertex)`):

```text
      A ──4──▶ B ──1──▶ D
      │        ▲        ▲
      1        2        5
      ▼        │        │
      C ───────┴────────┘          edges: A→B 4, A→C 1, C→B 2, B→D 1, C→D 5

pop      action                                   dist (A B C D)     heap afterwards
(0,A)    relax B = 4, C = 1                       0  4  1  ∞         (1,C) (4,B)
(1,C)    B: 1+2 = 3 < 4 → 3;  D: 1+5 = 6          0  3  1  6         (3,B) (4,B) (6,D)
(3,B)    D: 3+1 = 4 < 6 → 4                       0  3  1  4         (4,B) (4,D) (6,D)
(4,B)    stale: 4 > dist[B] = 3, skip
(4,D)    final; no outgoing edges
(6,D)    stale, skip                              final: A 0, B 3, C 1, D 4
```

B was first reached at cost 4 but finalised at 3, through C. That's exactly the case BFS gets wrong, and the stale `(4,B)` entry is the lazy-deletion leftover.

### Worked SP1 · [Network Delay Time](https://leetcode.com/problems/network-delay-time/) ★

```go
// uses Heap (Ch 4 §4)
type edge struct{ to, w int }
type item struct{ dist, node int } // a heap entry

func networkDelayTime(times [][]int, n int, k int) int {
	adj := make([][]edge, n+1) // nodes are 1..n
	for _, t := range times {
		adj[t[0]] = append(adj[t[0]], edge{t[1], t[2]})
	}
	dist := make([]int, n+1)
	for i := range dist {
		dist[i] = math.MaxInt
	}
	dist[k] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, k})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		d, u := top.dist, top.node
		if d > dist[u] { // stale: u was already finalised with a smaller distance
			continue
		}
		for _, e := range adj[u] {
			if nd := d + e.w; nd < dist[e.to] {
				dist[e.to] = nd
				heap.Push(pq, item{nd, e.to}) // the old entry for e.to stays, and is skipped later
			}
		}
	}
	worst := slices.Max(dist[1:])
	if worst == math.MaxInt {
		return -1
	}
	return worst
}
```

**O((V + E) log V)**: each edge pushes at most one entry. Path sums can pass 32 bits when weights are large (CSES uses weights up to 10⁹). Go's `int` is 64-bit, so nothing to do here, but remember it in Java or C++. One habit matters in every language: **never mark a vertex visited when it's pushed**, as BFS does. In Dijkstra, a vertex is final only when it's **popped**, because a cheaper route may still be found after the first push.

**Where Dijkstra breaks: negative edges.** Edges A→B = 2, A→C = 3, C→B = −2. Dijkstra pops B with distance 2 and finalises it, but A→C→B costs 1. The proof's last step, "the rest of the path costs ≥ 0", is exactly what failed. **Negative edge → Bellman–Ford (§6).**

---

## 3. When the cost isn't a sum

### Worked SP2 · [Path With Minimum Effort](https://leetcode.com/problems/path-with-minimum-effort/)

> Moving between adjacent cells costs the absolute height difference. A path's **effort** is its **largest single step**. Return the minimum effort from the top-left to the bottom-right.

The path cost is now a **maximum**, not a sum. Does Dijkstra still work? Re-read the proof: it needs only that **extending a path never makes it cheaper**. `max(effort so far, next step) ≥ effort so far` holds, so Dijkstra applies, with `max` in place of `+`.

```go
// uses Heap (Ch 4 §4)
type item struct{ effort, r, c int }

func minimumEffortPath(heights [][]int) int {
	rows, cols := len(heights), len(heights[0])
	effort := make([][]int, rows)
	for r := range effort {
		effort[r] = make([]int, cols)
		for c := range effort[r] {
			effort[r][c] = math.MaxInt
		}
	}
	effort[0][0] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.effort < b.effort }}
	heap.Push(pq, item{0, 0, 0})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		e, r, c := top.effort, top.r, top.c
		if e > effort[r][c] {
			continue
		}
		if r == rows-1 && c == cols-1 { // popped means final: stop early
			return e
		}
		for _, d := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nr >= rows || nc < 0 || nc >= cols {
				continue
			}
			step := heights[nr][nc] - heights[r][c]
			ne := max(e, step, -step) // a path's cost is its largest step
			if ne < effort[nr][nc] {
				effort[nr][nc] = ne
				heap.Push(pq, item{ne, nr, nc})
			}
		}
	}
	return 0
}
```

**The general rule:** Dijkstra works for any path cost that **never decreases when you extend the path**: sums of non-negative weights, maximums, products of probabilities ≤ 1 (maximised, in Path with Maximum Probability, practice). Two other approaches give the same answer: binary search on the effort with a BFS check (Ch 10), and adding edges in increasing weight order until the corners connect (Ch 24).

---

## 4. Weights 0 and 1: the deque

### Worked SP3 · [Minimum Cost to Make at Least One Valid Path in a Grid](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/)

> Each cell has an arrow (right, left, down, up). Following the arrow is free; moving in any other direction costs 1 (you change the arrow). Return the minimum cost to get from the top-left to the bottom-right.

Every edge costs **0 or 1**. Dijkstra works, but a deque does better. **0-1 BFS:** a vertex reached through a 0-edge has the *same* distance as the current one, so push it to the **front**. One reached through a 1-edge has distance + 1, so push it to the **back**. The deque then only ever holds two consecutive distance values, in order, so it behaves like Dijkstra's heap with O(1) operations.

```go
func minCost(grid [][]int) int {
	rows, cols := len(grid), len(grid[0])
	dirs := [4][2]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}} // index = arrow value - 1: right, left, down, up
	cost := make([][]int, rows)
	for r := range cost {
		cost[r] = make([]int, cols)
		for c := range cost[r] {
			cost[r][c] = math.MaxInt
		}
	}
	cost[0][0] = 0
	// The deque is two slices: a stack for its front half, and a list for the cells one step further away.
	front, back := [][2]int{{0, 0}}, [][2]int{}
	for len(front) > 0 {
		cell := front[len(front)-1]
		front = front[:len(front)-1]
		r, c := cell[0], cell[1]
		for i, d := range dirs {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nr >= rows || nc < 0 || nc >= cols {
				continue
			}
			w := 1
			if grid[r][c] == i+1 { // following the arrow is free
				w = 0
			}
			if cost[r][c]+w < cost[nr][nc] {
				cost[nr][nc] = cost[r][c] + w
				if w == 0 {
					front = append(front, [2]int{nr, nc}) // the same distance: front
				} else {
					back = append(back, [2]int{nr, nc}) // distance + 1: back
				}
			}
		}
		if len(front) == 0 { // this distance is done: move on to the next one
			front, back = back, nil
		}
	}
	return cost[rows-1][cols-1]
}
```

That's **O(V + E)**. A cell's cost can improve at most once after it's first set (from d + 1 to d), so each cell enters the deque at most twice. Minimum Obstacle Removal (practice) is the same algorithm.

---

## 5. Dijkstra on augmented state

Ch 21 §8 added information to BFS states. Do the same here: **the vertex becomes (node, extra state)**, and Dijkstra runs on that bigger graph.

### Worked SP4 · [CSES Flight Discount](https://cses.fi/problemset/task/1195)

> n cities (≤ 10⁵), m directed flights (≤ 2·10⁵) with prices up to 10⁹. You have **one coupon** that halves one flight's price (rounded down). Find the cheapest route from city 1 to city n. (Read from standard input; print one number.)

**What must a state record?** Whether the coupon has been used. So the state is `(city, used ∈ {0, 1})`, with three kinds of edge for each flight u → v of price c:
* (u, 0) → (v, 0) at cost c, keeping the coupon;
* (u, 0) → (v, 1) at cost ⌊c/2⌋, spending it;
* (u, 1) → (v, 1) at cost c, the coupon already gone.

```go
package main

import (
	"bufio"
	"container/heap"
	"fmt"
	"math"
	"os"
)

type edge struct{ to, price int }
type state struct{ cost, city, used int }

// Paste the Heap type of Ch 4 §4 here.

func main() {
	in := bufio.NewReader(os.Stdin)
	var n, m int
	fmt.Fscan(in, &n, &m)
	adj := make([][]edge, n)
	for range m {
		var a, b, c int
		fmt.Fscan(in, &a, &b, &c)
		adj[a-1] = append(adj[a-1], edge{b - 1, c})
	}
	var dist [2][]int // dist[used][city]
	for used := range dist {
		dist[used] = make([]int, n)
		for city := range dist[used] {
			dist[used][city] = math.MaxInt
		}
	}
	pq := &Heap[state]{less: func(a, b state) bool { return a.cost < b.cost }}
	relax := func(cost, city, used int) {
		if cost < dist[used][city] {
			dist[used][city] = cost
			heap.Push(pq, state{cost, city, used})
		}
	}
	relax(0, 0, 0)
	for pq.Len() > 0 {
		s := heap.Pop(pq).(state)
		if s.cost > dist[s.used][s.city] {
			continue
		}
		for _, e := range adj[s.city] {
			relax(s.cost+e.price, e.to, s.used) // pay full price
			if s.used == 0 {
				relax(s.cost+e.price/2, e.to, 1) // spend the coupon here
			}
		}
	}
	fmt.Println(dist[1][n-1]) // spending the coupon somewhere never costs more
}
```

The state space is 2n, so the cost is still O((V + E) log V). **The same move handles** "at most k free edges" (states × (k + 1)), "arrive by time T" (state = (node, time), Minimum Cost to Reach Destination in Time, practice), and "the parity of the number of steps".

---

## 6. Bellman–Ford: negative edges, and limits on the number of edges

**Derivation, as a DP over the number of edges.** Let `dᵢ[v]` be the cheapest cost to reach v **using at most i edges**. A cheapest path with at most i + 1 edges is either one with at most i edges, or one with at most i edges to some u, followed by the edge u → v. So **one pass relaxing every edge** takes you from round i to round i + 1.

> **After round i, `dist[v]` ≤ the cheapest path to v with at most i edges.** A shortest path never needs more than V − 1 edges, unless a **negative cycle** lets you keep lowering the cost by going round it. So:
> * after **V − 1 rounds**, every distance is final;
> * if a **V-th round** still improves something, a negative cycle is reachable.

That's O(V · E), much slower than Dijkstra, but it's correct with negative edges, and it can **count edges**.

```go
// Plain Bellman–Ford with negative-cycle detection (CSES High Score, practice, builds on this).
dist := make([]int, n)
for i := range dist {
	dist[i] = inf
}
dist[source] = 0
for round := 1; round < n; round++ {
	for _, e := range edges { // e = {u, v, w}
		if dist[e[0]] != inf && dist[e[0]]+e[2] < dist[e[1]] {
			dist[e[1]] = dist[e[0]] + e[2]
		}
	}
}
// one more round: any further improvement means a negative cycle is reachable from source
```

### Worked SP5 · [Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/)

> The cheapest price from `src` to `dst` with **at most k stops** (k + 1 flights), or −1.

Dijkstra minimises cost but ignores the number of edges, and the cheapest route might have too many stops. Bellman–Ford's rounds **are** edge counts, so run exactly k + 1 of them. Each round must relax **only from the previous round's values**, though. Updating in place lets one round chain several flights, which silently breaks the edge limit.

```go
func findCheapestPrice(n int, flights [][]int, src int, dst int, k int) int {
	const inf = math.MaxInt
	dist := make([]int, n) // cheapest cost using at most `round` flights
	for i := range dist {
		dist[i] = inf
	}
	dist[src] = 0
	for round := 1; round <= k+1; round++ {
		next := slices.Clone(dist) // read from the last round, write into a copy
		for _, f := range flights {
			u, v, w := f[0], f[1], f[2]
			if dist[u] != inf && dist[u]+w < next[v] {
				next[v] = dist[u] + w
			}
		}
		dist = next
	}
	if dist[dst] == inf {
		return -1
	}
	return dist[dst]
}
```

That's O(k · E). The `dist[u] != inf` guard prevents `inf + w` from overflowing into a negative number.

---

## 7. Counting the shortest paths

### Worked SP6 · [Number of Ways to Arrive at Destination](https://leetcode.com/problems/number-of-ways-to-arrive-at-destination/)

> An undirected graph with travel times (≥ 1). Count the **shortest** paths from 0 to n − 1, modulo 10⁹ + 7.

Run Dijkstra and keep `ways[v]` alongside `dist[v]`:
* a **strictly shorter** route to v replaces everything: `ways[v] = ways[u]`;
* an **equally short** route adds: `ways[v] += ways[u]`.

**Why the counts are right when they're used:** with weights ≥ 1, every predecessor of v on a shortest path has a strictly smaller distance, so it's popped, and its `ways` is final, before v is popped. That's the topological-order DP of Ch 22, on the "shortest-path DAG".

```go
// uses Heap (Ch 4 §4)
type edge struct{ to, w int }
type item struct{ dist, node int }

func countPaths(n int, roads [][]int) int {
	const mod = 1_000_000_007
	adj := make([][]edge, n)
	for _, r := range roads {
		adj[r[0]] = append(adj[r[0]], edge{r[1], r[2]})
		adj[r[1]] = append(adj[r[1]], edge{r[0], r[2]})
	}
	dist, ways := make([]int, n), make([]int, n)
	for i := range dist {
		dist[i] = math.MaxInt
	}
	dist[0], ways[0] = 0, 1
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, 0})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		d, u := top.dist, top.node
		if d > dist[u] {
			continue
		}
		for _, e := range adj[u] {
			v, nd := e.to, d+e.w
			if nd < dist[v] { // strictly shorter: it replaces all earlier routes
				dist[v] = nd
				ways[v] = ways[u]
				heap.Push(pq, item{nd, v})
			} else if nd == dist[v] { // another shortest route
				ways[v] = (ways[v] + ways[u]) % mod
			}
		}
	}
	return ways[n-1]
}
```

With **zero-weight** edges this breaks: a predecessor and v could share a distance, and v might be processed first. That's why the weights-≥-1 constraint matters here.

---

## 8. All pairs: Floyd–Warshall

**Derivation, as a DP over the intermediate vertices.** Let `dₖ[i][j]` be the cheapest path from i to j whose **intermediate** vertices all come from `{0, …, k}`. Such a path either avoids vertex k, costing `dₖ₋₁[i][j]`, or passes through it exactly once, costing `dₖ₋₁[i][k] + dₖ₋₁[k][j]`. So:

```go
for k := range n { // k MUST be the outermost loop
	for i := range n {
		for j := range n {
			dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j])
		}
	}
}
```

**Why k is outermost:** the recurrence needs every pair's answer for the set `{0, …, k − 1}` before it allows k. Putting k inside computes something else, and gets wrong answers. That's O(V³), so use it for **V ≤ about 400**. It handles negative edges (but not negative cycles: if `dist[i][i] < 0` afterwards, one exists) and gives every pair at once.

### Worked SP7 · [Find the City With the Smallest Number of Neighbors at a Threshold Distance](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/)

> n ≤ 100 cities, weighted undirected roads. For each city, count the cities reachable within `distanceThreshold`. Return the city with the fewest such neighbours (ties: the largest index).

```go
func findTheCity(n int, edges [][]int, distanceThreshold int) int {
	const inf = math.MaxInt / 4 // inf + inf still fits
	dist := make([][]int, n)
	for i := range dist {
		dist[i] = make([]int, n)
		for j := range dist[i] {
			dist[i][j] = inf
		}
		dist[i][i] = 0
	}
	for _, e := range edges {
		dist[e[0]][e[1]] = min(dist[e[0]][e[1]], e[2])
		dist[e[1]][e[0]] = min(dist[e[1]][e[0]], e[2])
	}
	for k := range n {
		for i := range n {
			for j := range n {
				dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j])
			}
		}
	}
	bestCity, fewest := -1, n
	for i := range n {
		reachable := 0
		for j := range n {
			if i != j && dist[i][j] <= distanceThreshold {
				reachable++
			}
		}
		if reachable <= fewest { // <= so that ties go to the larger index
			fewest = reachable
			bestCity = i
		}
	}
	return bestCity
}
```

**Choosing `inf`.** It must be big enough to mean "unreachable", yet small enough that `inf + inf` doesn't overflow. `math.MaxInt / 4` satisfies both, which saves an `if` in the innermost loop.

---

## 9. Which algorithm?

| Edge weights | Question | Algorithm | Cost |
| :--- | :--- | :--- | :--- |
| All equal (unweighted) | Single source | **BFS** (Ch 21) | O(V + E) |
| Only 0 and 1 | Single source | **0-1 BFS** | O(V + E) |
| Non-negative | Single source | **Dijkstra** | O((V + E) log V) |
| Any, on a **DAG** | Single source | **Topological DP** (Ch 22) | O(V + E) |
| Negative allowed, or **at most k edges** | Single source | **Bellman–Ford** | O(V · E) or O(k · E) |
| Any (no negative cycles), V ≤ ~400 | **All pairs** | **Floyd–Warshall** | O(V³) |
| Non-negative, all pairs, V large and graph sparse | All pairs | Dijkstra from every vertex | O(V (V + E) log V) |

---

## 10. Where shortest-path algorithms break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Dijkstra with negative edges | A finalised vertex can later get cheaper (§2) | Bellman–Ford |
| A negative cycle on the way to the target | No shortest path exists (it's −∞) | Detect it (the V-th round), and say so |
| Bellman–Ford with a stop limit, updated in place | Several edges get used in one round | Relax from a copy of the last round |
| Dijkstra marking vertices visited when pushed | Locks in a too-early distance | Finalise on pop; skip stale entries |
| `inf + w` overflows | Negative "distances" | Guard with `dist[u] != inf`, or choose `inf = math.MaxInt / 4` |
| Floyd with k as an inner loop | Wrong answers | k outermost |

---

## 11. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| The **second** shortest path / time | Keep the two best distinct values per vertex (stretch) |
| Edges you're required to use / a meeting point | Run Dijkstra from several sources, including on the reversed graph, then combine (stretch, Minimum Weighted Subgraph) |
| Which edges lie on *some* shortest path | Dijkstra from both ends: an edge (u, v, w) qualifies iff `d₁[u] + w + d₂[v] = d₁[target]` (practice) |
| The cheapest path minimising its largest edge | A minimax path: Dijkstra with `max`, or MST (Ch 24) |
| Waiting is allowed at vertices with time windows | Dijkstra over time, with waiting rules (stretch) |

---

## 12. Recognition

**Signals:**
* "Cheapest / fastest / minimum cost / minimum time" with **varying costs** → weighted shortest path; choose with §9.
* Costs that are only **0 or 1** ("free if …, otherwise 1") → **0-1 BFS**.
* "**At most k** stops / edges / changes" → Bellman–Ford rounds, or a state including the count.
* "Coupons", "fuel", "time windows", "the parity of steps" → **augmented state**.
* "Minimise the **maximum** edge on a path" → Dijkstra with `max` (or MST, Ch 24).
* "**Number of** shortest paths" → Dijkstra + counting.
* "**Every pair** of cities", with n ≤ 400 → Floyd–Warshall.

**False friends:** "the shortest path visiting **every** vertex" isn't a shortest-path problem. It's a travelling-salesman problem, and bitmask DP handles it for n ≤ 20 (Ch 32).

---

## 13. Implementation traps

| Trap | Fix |
| :--- | :--- |
| A `less` function with `<=` instead of `<` | A strict `<`: `less` must be false for equal entries |
| A missing stale-entry check | `if (d > dist[u]) continue;` |
| Using `math.MaxInt` as `inf` and then adding to it | Guard the addition, or use `math.MaxInt / 4` |
| Undirected edges added once | Add both directions |
| 1-indexed nodes | Size arrays n + 1, or subtract 1 at input |
| Returning the moment the target is *pushed* | Return when it's *popped* (only then is it final) |

---

## 14. Practice

1. **[CSES Shortest Routes I](https://cses.fi/problemset/task/1671)** *(Medium; stdin/stdout)*
2. **[Path with Maximum Probability](https://leetcode.com/problems/path-with-maximum-probability/)** *(Medium)*
3. **[Minimum Obstacle Removal to Reach Corner](https://leetcode.com/problems/minimum-obstacle-removal-to-reach-corner/)** *(Hard)*
4. **[Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/)** *(Hard)*
5. **[CSES Shortest Routes II](https://cses.fi/problemset/task/1672)** *(Medium; stdin/stdout)*
6. **[CSES High Score](https://cses.fi/problemset/task/1673)** *(Hard; stdin/stdout)*
7. **[Find Edges in Shortest Paths](https://leetcode.com/problems/find-edges-in-shortest-paths/)** *(Hard)*
8. **[Minimum Cost to Reach Destination in Time](https://leetcode.com/problems/minimum-cost-to-reach-destination-in-time/)** *(Hard)*

**Stretch:** **[Minimum Weighted Subgraph With the Required Paths](https://leetcode.com/problems/minimum-weighted-subgraph-with-the-required-paths/)** *(Hard)* · **[Second Minimum Time to Reach Destination](https://leetcode.com/problems/second-minimum-time-to-reach-destination/)** *(Hard)* · **[Minimum Time to Visit a Cell In a Grid](https://leetcode.com/problems/minimum-time-to-visit-a-cell-in-a-grid/)** *(Hard)*

<details><summary>Nudges</summary>

1. Shortest Routes I: SP1 with buffered I/O; print all n distances.
2. Max Probability: maximise a product of probabilities ≤ 1. Extending a path never increases it, so use Dijkstra with a max-heap.
3. Obstacle Removal: entering an obstacle costs 1 and an empty cell costs 0, so 0-1 BFS.
4. Swim: a path's cost is the highest cell on it (SP2). Or binary search on the time with a BFS check.
5. Shortest Routes II: Floyd–Warshall, n ≤ 500; queries print −1 when unreachable.
6. High Score: maximise the score = negate the weights and minimise. A negative cycle matters only if it's reachable from 1 **and** can reach n (check both directions).
7. Edges in Shortest Paths: Dijkstra from 0 and from n − 1; check `d₀[u] + w + dₙ[v] == d₀[n − 1]` in either direction.
8. Destination in Time: the state is (city, time spent), with cost = fees. Dijkstra by fee, pruning states over maxTime. Or a DP over time.
9. Stretch, Weighted Subgraph: Dijkstra from src1, from src2, and from dest on the *reversed* graph; minimise over meeting points m of `d₁[m] + d₂[m] + d₃[m]`.
10. Stretch, Second Minimum: BFS keeping the first two distinct arrival times per vertex; compute the travel time with the traffic-signal waits.
11. Stretch, Visit a Cell: Dijkstra; if you arrive too early, bounce back and forth, so the wait depends on parity. It's impossible only if both first moves are blocked.
</details>

<details><summary>Key</summary>

Routes I → SP1 with buffered I/O · Max Probability → SP1 maximising a product · Obstacle Removal → SP3 · Swim → SP2 (or binary search + BFS, or DSU) · Routes II → SP7 · High Score → Bellman–Ford + two-way reachability for negative cycles · Edges in Shortest Paths → Dijkstra from both ends · Destination in Time → SP4 (city, time) · Weighted Subgraph → three Dijkstras, one reversed · Second Minimum → BFS keeping two distances · Visit a Cell → SP1 with waiting parity
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode; full programs are given where the judge reads input itself. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · CSES Shortest Routes I</summary>

**Idea.** This is SP1 on a bigger input. Every price is ≥ 1, so Dijkstra with lazy deletion gives the cheapest cost from city 1 to every city. The only changes are buffered input and printing all n distances at once.

```go
package main

import (
	"bufio"
	"container/heap"
	"fmt"
	"math"
	"os"
)

type edge struct{ to, price int }
type item struct{ dist, city int }

// Paste the Heap type of Ch 4 §4 here.

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout) // n numbers: buffer them
	defer out.Flush()

	var n, m int
	fmt.Fscan(in, &n, &m)
	adj := make([][]edge, n)
	for range m {
		var a, b, c int
		fmt.Fscan(in, &a, &b, &c)
		adj[a-1] = append(adj[a-1], edge{b - 1, c}) // one-way flight
	}
	dist := make([]int, n)
	for i := range dist {
		dist[i] = math.MaxInt
	}
	dist[0] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, 0})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		if top.dist > dist[top.city] { // stale entry: skip
			continue
		}
		for _, e := range adj[top.city] {
			if nd := top.dist + e.price; nd < dist[e.to] {
				dist[e.to] = nd
				heap.Push(pq, item{nd, e.to})
			}
		}
	}
	for _, d := range dist {
		fmt.Fprint(out, d, " ")
	}
	fmt.Fprintln(out)
}
```

**Complexity:** O((n + m) log m) time, O(n + m) space.

**Trap:** A route can use up to 10⁵ flights of 10⁹ each, about 10¹⁴, which needs 64 bits: Go's `int` has them, Java's doesn't. Flights are one-way: add each edge once. Test a long chain of 10⁹ prices and parallel flights between the same two cities.

</details>

<details><summary>Solution 2 · Path with Maximum Probability</summary>

**Idea.** A path's value is the product of its edge probabilities. Each probability is ≤ 1, so extending a path never makes it better. That is the mirror image of "never cheaper", so Dijkstra works: a **max-heap** pops the most likely unfinished node, and that value is final.

```go
// uses Heap (Ch 4 §4)
type edge struct {
	to   int
	prob float64
}
type item struct {
	prob float64
	node int
}

func maxProbability(n int, edges [][]int, succProb []float64, start_node int, end_node int) float64 {
	adj := make([][]edge, n)
	for i, e := range edges { // undirected: both directions
		adj[e[0]] = append(adj[e[0]], edge{e[1], succProb[i]})
		adj[e[1]] = append(adj[e[1]], edge{e[0], succProb[i]})
	}
	best := make([]float64, n) // best probability so far; 0 = not reached
	best[start_node] = 1
	pq := &Heap[item]{less: func(a, b item) bool { return a.prob > b.prob }} // max-heap
	heap.Push(pq, item{1, start_node})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		p, u := top.prob, top.node
		if p < best[u] { // stale entry: skip
			continue
		}
		if u == end_node { // popped means final
			return p
		}
		for _, e := range adj[u] {
			if np := p * e.prob; np > best[e.to] { // multiplying by ≤ 1 never makes it better
				best[e.to] = np
				heap.Push(pq, item{np, e.to})
			}
		}
	}
	return 0 // end_node can't be reached
}
```

**Complexity:** O((V + E) log V) time, O(V + E) space.

**Trap:** The heap must be a max-heap (`a.prob > b.prob` in `less`), and the stale check flips to `p < best[u]`. The graph is undirected, so add both directions. If the end can't be reached, return `0.0` (example 3). An edge with probability 0 must not count as a way to reach a node.

</details>

<details><summary>Solution 3 · Minimum Obstacle Removal to Reach Corner</summary>

**Idea.** Moving into an empty cell costs 0 and moving into an obstacle costs 1 (you remove it). With only 0 and 1 weights, use 0-1 BFS exactly as in SP3: a 0-move goes to the front of the deque, a 1-move to the back.

```go
func minimumObstacles(grid [][]int) int {
	rows, cols := len(grid), len(grid[0])
	removed := make([][]int, rows) // fewest obstacles removed to reach each cell
	for r := range removed {
		removed[r] = make([]int, cols)
		for c := range removed[r] {
			removed[r][c] = math.MaxInt
		}
	}
	removed[0][0] = 0
	front, back := [][2]int{{0, 0}}, [][2]int{} // the deque as two slices (SP3)
	for len(front) > 0 {
		cell := front[len(front)-1]
		front = front[:len(front)-1]
		r, c := cell[0], cell[1]
		for _, d := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nr >= rows || nc < 0 || nc >= cols {
				continue
			}
			w := grid[nr][nc] // entering an obstacle costs 1, an empty cell 0
			if removed[r][c]+w < removed[nr][nc] {
				removed[nr][nc] = removed[r][c] + w
				if w == 0 {
					front = append(front, [2]int{nr, nc}) // the same distance: front
				} else {
					back = append(back, [2]int{nr, nc}) // distance + 1: back
				}
			}
		}
		if len(front) == 0 { // this distance is done: move on to the next one
			front, back = back, nil
		}
	}
	return removed[rows-1][cols-1]
}
```

**Complexity:** O(m·n) time and space. Each cell enters the deque at most twice.

**Trap:** The weight belongs to the cell you **enter**, `grid[nr][nc]`, not the cell you leave. Don't mark cells visited when pushed: a cell first reached through an obstacle can later be reached for free. Test a 1×2 grid and a grid with no obstacles (answer 0).

</details>

<details><summary>Solution 4 · Swim in Rising Water</summary>

**Idea.** You can reach a cell at time t only if every cell on your path is ≤ t. So a path's cost is its **highest** cell, the same `max` cost as SP2. Extending a path never lowers its maximum, so Dijkstra applies with `max(t, grid[nr][nc])` in place of a sum.

```go
// uses Heap (Ch 4 §4)
type item struct{ time, r, c int }

func swimInWater(grid [][]int) int {
	n := len(grid)
	time := make([][]int, n) // earliest time each cell can be reached
	for r := range time {
		time[r] = make([]int, n)
		for c := range time[r] {
			time[r][c] = math.MaxInt
		}
	}
	time[0][0] = grid[0][0] // even the start cell must be under water
	pq := &Heap[item]{less: func(a, b item) bool { return a.time < b.time }}
	heap.Push(pq, item{grid[0][0], 0, 0})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		t, r, c := top.time, top.r, top.c
		if t > time[r][c] { // stale entry: skip
			continue
		}
		if r == n-1 && c == n-1 { // popped means final
			return t
		}
		for _, d := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nr >= n || nc < 0 || nc >= n {
				continue
			}
			nt := max(t, grid[nr][nc]) // a path's cost is its highest cell
			if nt < time[nr][nc] {
				time[nr][nc] = nt
				heap.Push(pq, item{nt, nr, nc})
			}
		}
	}
	return -1 // never reached: the grid is connected
}
```

**Complexity:** O(n² log n) time, O(n²) space.

**Trap:** Start at `grid[0][0]`, not 0: you must wait for your own cell too. Test `[[3,2],[1,0]]`, where the start is the highest cell (answer 3), and a 1×1 grid (answer `grid[0][0]`).

</details>

<details><summary>Solution 5 · CSES Shortest Routes II</summary>

**Idea.** With n ≤ 500 and up to 10⁵ questions about different pairs, compute every pair once with Floyd–Warshall (SP7), then answer each query by a table lookup. `inf = math.MaxInt / 4` means "no route" and is printed as −1.

```go
package main

import (
	"bufio"
	"fmt"
	"math"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout) // up to 10^5 answers: buffer them
	defer out.Flush()

	const inf = math.MaxInt / 4 // inf + inf still fits
	var n, m, q int
	fmt.Fscan(in, &n, &m, &q)
	dist := make([][]int, n)
	for i := range dist {
		dist[i] = make([]int, n)
		for j := range dist[i] {
			dist[i][j] = inf
		}
		dist[i][i] = 0
	}
	for range m {
		var a, b, c int
		fmt.Fscan(in, &a, &b, &c)
		a, b = a-1, b-1
		dist[a][b] = min(dist[a][b], c) // keep only the cheapest of parallel roads
		dist[b][a] = dist[a][b]         // roads go both ways
	}
	for k := range n { // k MUST be the outermost loop
		for i := range n {
			for j := range n {
				dist[i][j] = min(dist[i][j], dist[i][k]+dist[k][j])
			}
		}
	}
	for range q {
		var a, b int
		fmt.Fscan(in, &a, &b)
		if d := dist[a-1][b-1]; d == inf {
			fmt.Fprintln(out, -1)
		} else {
			fmt.Fprintln(out, d)
		}
	}
}
```

**Complexity:** O(n³ + m + q) time, O(n²) space. About 1.25·10⁸ simple steps; it took about 0.3–0.45 s on a max-size test.

**Trap:** Roads are two-way, and there can be several roads between the same pair: keep the **cheapest** one, don't overwrite it with the last one read. A road joining a city to itself must not change `dist[i][i] = 0`. Unreachable pairs stay exactly `inf`, because `inf` plus a non-negative number is never smaller than `inf`.

</details>

<details><summary>Solution 6 · CSES High Score</summary>

**Idea.** Maximising the score is the same as minimising its negative, so negate every weight and run Bellman–Ford from room 1 for n − 1 rounds. Then do one more check round without updating. An edge that can still improve belongs to, or comes after, a negative cycle (an endlessly growing score). The answer is −1 only if such an edge leads into a room that can still **reach room n**. A reverse BFS from n finds those rooms.

```go
package main

import (
	"bufio"
	"fmt"
	"math"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	var n, m int
	fmt.Fscan(in, &n, &m)
	type edge struct{ from, to, score int }
	edges := make([]edge, m)
	radj := make([][]int, n) // the reversed graph
	for i := range edges {
		var a, b, x int
		fmt.Fscan(in, &a, &b, &x)
		edges[i] = edge{a - 1, b - 1, x}
		radj[b-1] = append(radj[b-1], a-1)
	}
	// 1. Which rooms can reach room n? BFS from n on the reversed graph.
	reachesEnd := make([]bool, n)
	reachesEnd[n-1] = true
	queue := []int{n - 1}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		for _, v := range radj[u] {
			if !reachesEnd[v] {
				reachesEnd[v] = true
				queue = append(queue, v)
			}
		}
	}
	// 2. Bellman–Ford on the negated scores: maximising a score = minimising its negative.
	const inf = math.MaxInt / 4
	dist := make([]int, n)
	for i := range dist {
		dist[i] = inf
	}
	dist[0] = 0
	for round := 1; round < n; round++ {
		for _, e := range edges {
			if dist[e.from] != inf {
				dist[e.to] = min(dist[e.to], dist[e.from]-e.score)
			}
		}
	}
	// 3. Round n: an edge that still improves, into a room that can reach n, means an endless score.
	for _, e := range edges {
		if dist[e.from] != inf && dist[e.from]-e.score < dist[e.to] && reachesEnd[e.to] {
			fmt.Println(-1)
			return
		}
	}
	fmt.Println(-dist[n-1]) // undo the negation
}
```

**Complexity:** O(n·m) time, about 1.25·10⁷ steps; O(n + m) space.

**Trap:** A positive cycle that you can't reach from room 1, or that can't reach room n, does **not** make the answer −1 (the tests check both cases). `dist[u] != inf` covers "reachable from 1", and `reachesEnd` covers "can reach n". Remember to print the negated distance.

</details>

<details><summary>Solution 7 · Find Edges in Shortest Paths</summary>

**Idea.** Run Dijkstra twice: from 0 (`fromStart`) and from n − 1 (`fromEnd`). An edge u–v of weight w lies on some shortest path exactly when going 0 → u, across the edge, then v → n − 1 costs the shortest distance: `fromStart[u] + w + fromEnd[v] == shortest`. The edge is undirected, so try both directions.

```go
// uses Heap (Ch 4 §4)
const inf = math.MaxInt / 4 // inf + w + inf still fits

type edge struct{ to, w int }
type item struct{ dist, node int }

func findAnswer(n int, edges [][]int) []bool {
	adj := make([][]edge, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], edge{e[1], e[2]})
		adj[e[1]] = append(adj[e[1]], edge{e[0], e[2]})
	}
	fromStart, fromEnd := dijkstra(adj, 0), dijkstra(adj, n-1)
	shortest := fromStart[n-1]
	answer := make([]bool, len(edges))
	if shortest == inf { // n − 1 unreachable: every edge is false
		return answer
	}
	for i, e := range edges {
		u, v, w := e[0], e[1], e[2]
		answer[i] = fromStart[u]+w+fromEnd[v] == shortest || // used as u → v
			fromStart[v]+w+fromEnd[u] == shortest // or as v → u
	}
	return answer
}

func dijkstra(adj [][]edge, source int) []int {
	dist := make([]int, len(adj))
	for i := range dist {
		dist[i] = inf
	}
	dist[source] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, source})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		if top.dist > dist[top.node] {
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
```

**Complexity:** O((n + m) log n) time, O(n + m) space.

**Trap:** If n − 1 can't be reached, every answer is `false`: return early. Use `inf = math.MaxInt / 4`, so that adding an unreachable side never overflows into a wrong match. Test example 2 and a graph where n − 1 is unreachable.

</details>

<details><summary>Solution 8 · Minimum Cost to Reach Destination in Time</summary>

**Idea.** Fees are the cost to minimise, but time is a limit. So, as in SP4, the state is `(city, time used)`, and Dijkstra orders the states by fee. Moves that would go over `maxTime` are pruned. The first time city n − 1 is popped, its fee is the cheapest one that arrives in time.

```go
// uses Heap (Ch 4 §4)
type edge struct{ to, minutes int }
type state struct{ fee, city, time int }

func minCost(maxTime int, edges [][]int, passingFees []int) int {
	n := len(passingFees)
	adj := make([][]edge, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], edge{e[1], e[2]})
		adj[e[1]] = append(adj[e[1]], edge{e[0], e[2]})
	}
	best := make([][]int, n) // best[city][time]: cheapest fees for this state
	for city := range best {
		best[city] = make([]int, maxTime+1)
		for t := range best[city] {
			best[city][t] = math.MaxInt
		}
	}
	best[0][0] = passingFees[0] // the start city's fee is paid too
	pq := &Heap[state]{less: func(a, b state) bool { return a.fee < b.fee }}
	heap.Push(pq, state{passingFees[0], 0, 0})
	for pq.Len() > 0 {
		s := heap.Pop(pq).(state)
		if s.fee > best[s.city][s.time] { // stale entry: skip
			continue
		}
		if s.city == n-1 { // the cheapest state at the target, in time
			return s.fee
		}
		for _, e := range adj[s.city] {
			next := state{s.fee + passingFees[e.to], e.to, s.time + e.minutes}
			if next.time > maxTime { // too late: prune this state
				continue
			}
			if next.fee < best[next.city][next.time] {
				best[next.city][next.time] = next.fee
				heap.Push(pq, next)
			}
		}
	}
	return -1 // no route within maxTime
}
```

**Complexity:** O(S log S) time with S ≤ n·(maxTime + 1) states plus their moves; O(n·maxTime) space.

**Trap:** Minimising fees alone (plain Dijkstra on cities) fails: the cheapest route may be too slow, and a dearer one may be needed (examples 1 and 2 give 11 and 48). The fee of the **start** city counts too. Return −1 when nothing arrives in time (example 3).

</details>

<details><summary>Solution Stretch 1 · Minimum Weighted Subgraph With the Required Paths</summary>

**Idea.** In the best subgraph, the two paths meet at some node m and share the rest of the way to `dest`. So the answer is the minimum over all m of `d₁[m] + d₂[m] + d₃[m]`. Here d₁ and d₂ are Dijkstra from src1 and src2, and d₃[m], the distance from m **to** dest, is Dijkstra from dest on the **reversed** graph.

```go
// uses Heap (Ch 4 §4)
const inf = math.MaxInt / 4

type edge struct{ to, w int }
type item struct{ dist, node int }

func minimumWeight(n int, edges [][]int, src1 int, src2 int, dest int) int64 {
	adj, radj := make([][]edge, n), make([][]edge, n) // radj = reversed edges
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], edge{e[1], e[2]})
		radj[e[1]] = append(radj[e[1]], edge{e[0], e[2]})
	}
	d1, d2 := dijkstra(adj, src1), dijkstra(adj, src2)
	d3 := dijkstra(radj, dest) // d3[m] = distance from m TO dest
	best := inf
	for m := range n { // m = where the two paths meet
		if d1[m] != inf && d2[m] != inf && d3[m] != inf {
			best = min(best, d1[m]+d2[m]+d3[m])
		}
	}
	if best == inf {
		return -1
	}
	return int64(best)
}

func dijkstra(adj [][]edge, source int) []int {
	dist := make([]int, len(adj))
	for i := range dist {
		dist[i] = inf
	}
	dist[source] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.dist < b.dist }}
	heap.Push(pq, item{0, source})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		if top.dist > dist[top.node] {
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
```

**Complexity:** O((n + m) log n) time for three Dijkstras, O(n + m) space.

**Trap:** The edges are directed, so d₃ must come from the reversed graph. Skip any m where one of the three is `inf` before adding, otherwise the sum of `inf`s looks like a real answer. The total can reach about 10¹⁰, which is why the signature returns an `int64`. It was checked against trying every subset of edges on small graphs.

</details>

<details><summary>Solution Stretch 2 · Second Minimum Time to Reach Destination</summary>

**Idea.** Every edge takes the same time, and waiting at signals only depends on the time so far, so more edges always means a **later** arrival. The second minimum time therefore comes from the second smallest **distinct** number of edges on a walk from 1 to n. BFS keeps two values per node, `first` and `second`. Then a short simulation turns that edge count into a time.

```go
func secondMinimum(n int, edges [][]int, time int, change int) int {
	adj := make([][]int, n+1) // nodes are 1..n
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	first, second := make([]int, n+1), make([]int, n+1) // the two smallest DISTINCT edge counts
	for v := range first {
		first[v], second[v] = math.MaxInt, math.MaxInt
	}
	first[1] = 0
	type item struct{ node, edges int }
	queue := []item{{1, 0}}
	for len(queue) > 0 {
		cur := queue[0]
		queue = queue[1:]
		steps := cur.edges + 1
		for _, v := range adj[cur.node] {
			if steps < first[v] { // a new smallest count
				first[v] = steps
				queue = append(queue, item{v, steps})
			} else if steps > first[v] && steps < second[v] { // strictly bigger: the second smallest
				second[v] = steps
				queue = append(queue, item{v, steps})
			}
		}
	}
	t := 0 // more edges always means a later arrival
	for range second[n] {
		if t/change%2 == 1 { // red signal: wait for green
			t = (t/change + 1) * change
		}
		t += time
	}
	return t
}
```

**Complexity:** O(V + E) time for the BFS (each node is queued at most twice), plus O(steps) for the time calculation.

**Trap:** The second value must be **strictly** larger than the first, so `steps > first[v]` is required. Walks may revisit nodes: going back and forth along one edge gives `first + 2`, so a second value always exists. Signals are green during even blocks of `change`, so you wait only when `(t / change) % 2 == 1`. Check example 2 (11).

</details>

<details><summary>Solution Stretch 3 · Minimum Time to Visit a Cell In a Grid</summary>

**Idea.** This is Dijkstra on the earliest arrival time, with a waiting rule. You can't stand still, but you can step back and forth between two cells, which costs 2 minutes per round trip. So if you arrive too early, the arrival time becomes `grid` when the gap is even, or `grid + 1` when it's odd. The only way to get stuck is at the start: if both first moves are blocked, return −1.

```go
// uses Heap (Ch 4 §4)
type item struct{ time, r, c int }

func minimumTime(grid [][]int) int {
	if grid[0][1] > 1 && grid[1][0] > 1 { // stuck at the start: nowhere to bounce
		return -1
	}
	rows, cols := len(grid), len(grid[0])
	best := make([][]int, rows) // earliest arrival time at each cell
	for r := range best {
		best[r] = make([]int, cols)
		for c := range best[r] {
			best[r][c] = math.MaxInt
		}
	}
	best[0][0] = 0
	pq := &Heap[item]{less: func(a, b item) bool { return a.time < b.time }}
	heap.Push(pq, item{0, 0, 0})
	for pq.Len() > 0 {
		top := heap.Pop(pq).(item)
		t, r, c := top.time, top.r, top.c
		if t > best[r][c] { // stale entry: skip
			continue
		}
		if r == rows-1 && c == cols-1 {
			return t
		}
		for _, d := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nr >= rows || nc < 0 || nc >= cols {
				continue
			}
			nt := t + 1
			if gap := grid[nr][nc] - nt; gap > 0 { // too early: bounce back and forth first
				nt = grid[nr][nc] + gap%2 // each bounce costs 2 minutes, so an odd gap costs one extra
			}
			if nt < best[nr][nc] {
				best[nr][nc] = nt
				heap.Push(pq, item{nt, nr, nc})
			}
		}
	}
	return -1
}
```

**Complexity:** O(m·n log(m·n)) time, O(m·n) space.

**Trap:** The −1 check is only for the very first move. After one step there is always a cell to bounce on. Getting the parity backwards gives answers that are off by one. Test example 2 (−1) and `[[0,1],[1,1]]` (answer 2).

</details>

---

## 15. Self-test

<details><summary>1. Where exactly does Dijkstra's proof use non-negative weights?</summary>

In the last step: the remainder of any alternative path, from the first unfinished vertex x to u, must cost ≥ 0, so the whole path costs at least `dist[x] ≥ dist[u]`.
</details>

<details><summary>2. Give a three-vertex graph where Dijkstra fails.</summary>

A→B = 2, A→C = 3, C→B = −2. Dijkstra finalises B at 2; the true distance is 1.
</details>

<details><summary>3. Why must Cheapest Flights relax from a copy of the previous round?</summary>

Updating in place lets a single round use an edge relaxed earlier in the same round, which chains several flights and breaks the "at most i edges after round i" guarantee.
</details>

<details><summary>4. Why must k be the outermost loop in Floyd–Warshall?</summary>

The recurrence for allowing intermediate vertex k needs every pair's answer using only intermediates {0, …, k − 1}. Only when k is outermost are all of those complete.
</details>

<details><summary>5. Why does 0-1 BFS push 0-edges to the front?</summary>

A vertex reached through a 0-edge has the same distance as the current one, so it belongs with the vertices being processed now. Pushing it to the front keeps the deque sorted by distance.
</details>

---

## 16. Exit gate

Move on when you can:

* prove Dijkstra's greedy step and give the negative-edge counterexample;
* write Dijkstra with lazy deletion, 0-1 BFS, k-round Bellman–Ford and Floyd–Warshall from blank files, each in under 10 minutes;
* choose the right algorithm for a new problem from §9 alone;
* model a coupon / fuel / time constraint as augmented state;
* solve 6 of the 8 practice problems.
