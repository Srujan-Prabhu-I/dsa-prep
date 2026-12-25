# Chapter 25 — Connectivity & Euler Paths

> **Part V** · **S-tier**: hard OAs and harder onsite rounds · Prerequisites: Ch 3 §16 (deep recursion in OAs), Ch 15 (heaps), Ch 21 (DFS), Ch 22 (topological DP)
> **Problems:** 6 worked (1 ★) · 5 practice · 2 stretch

Ch 21 asked whether two vertices are connected. This chapter asks how **robustly** they're connected, and how to exploit structure that plain BFS ignores:
* **Bridges and articulation points:** the single edges and single vertices whose failure disconnects a network. This is the "single point of failure" question in its exact form.
* **Strongly connected components:** in a directed graph, groups in which everyone can reach everyone. Collapsing them turns *any* directed graph into a DAG, so Ch 22's topological DP applies.
* **Euler paths:** walks that use **every edge exactly once**, with a clean existence test and a short algorithm.
* **Functional graphs:** graphs where every vertex has exactly one outgoing edge. Their structure is simple enough to handle in O(n).

All of it rests on one tool: **information recorded during a DFS**.

---

## 0. From zero: DFS timestamps and low-links

Run a DFS on an **undirected** graph and record `tin[u]`, the order in which u is first visited. The edges the DFS follows to new vertices form the **DFS tree**. Every other edge is a **back edge**, and in an undirected DFS a back edge always joins a vertex to one of its **ancestors**. There are no "cross" edges between separate branches, because the DFS would have followed such an edge before leaving the first branch.

> **low[u]** = the smallest `tin` reachable from u's subtree using tree edges downward plus **at most one back edge**. It measures how high u's subtree can climb back up the tree without using the edge into u.

It's computed in the same DFS, bottom-up (Ch 19's "return up"):
* `low[u]` starts at `tin[u]`;
* for each back edge `u – w`, use `tin[w]`;
* for each tree child v, use `low[v]` (anything v's subtree can reach, u's subtree can reach).

**A worked example.** Two triangles joined by one edge, with the DFS starting at 0 and visiting neighbours in edge order:

```text
   0 ─── 1 ─── 3 ─── 4         edges: 0-1, 1-2, 2-0, 1-3, 3-4, 4-5, 5-3
    \   /       \   /          DFS tree: 0 → 1 → 2, and 1 → 3 → 4 → 5
     \ /         \ /           back edges: 2-0 and 5-3
      2           5

vertex   tin   low   why low
0        0     0     itself
1        1     0     its child 2 has low 0 (the back edge 2-0 climbs to 0)
2        2     0     back edge 2-0 reaches tin 0
3        3     3     its subtree {3, 4, 5} climbs only back to 3 (via 5-3)
4        4     3     its child 5 has low 3
5        5     3     back edge 5-3 reaches tin 3
```

* **Bridge 1-3:** `low[3] = 3 > tin[1] = 1`, so nothing below 3 climbs past 3. Every other tree edge has `low[child] ≤ tin[parent]`.
* **Articulation points 1 and 3:** the child 3 of 1 has `low[3] = 3 ≥ tin[1]`, and the child 4 of 3 has `low[4] = 3 ≥ tin[3]`. The root 0 has only one DFS child, so it isn't one.

Check this table against your own hand computation before reading the code.

---

## 1. Attempt first ★

> **[Critical Connections in a Network](https://leetcode.com/problems/critical-connections-in-a-network/) (30 minutes).** n servers and undirected connections. A connection is **critical** if removing it makes some server unable to reach another. Return all critical connections. (n ≤ 10⁵.) Removing each edge and running a BFS is O(E · (V + E)). Find the structural test.

---

## 2. Bridges

### Worked C1 · [Critical Connections in a Network](https://leetcode.com/problems/critical-connections-in-a-network/) ★

> **Bridge test.** A tree edge `p – u` (with p the parent) is a **bridge** exactly when **`low[u] > tin[p]`**.
>
> *Why:* `low[u] > tin[p]` says that nothing in u's subtree has a back edge to p or anything above it. So the only way out of u's subtree is the edge `p – u`, and removing it cuts the subtree off. Conversely, if some back edge from the subtree reaches p or higher, that edge and the tree path together form a cycle through `p – u`, so removing `p – u` leaves an alternative route. A back edge can never be a bridge, since it always lies on a cycle.

```go
func criticalConnections(n int, connections [][]int) [][]int {
	type edge struct{ to, id int }
	adj := make([][]edge, n)
	for id, c := range connections {
		adj[c[0]] = append(adj[c[0]], edge{c[1], id})
		adj[c[1]] = append(adj[c[1]], edge{c[0], id})
	}
	tin, low := make([]int, n), make([]int, n) // tin 0 = not visited yet
	timer := 0
	bridges := [][]int{}

	var dfs func(u, parentEdge int)
	dfs = func(u, parentEdge int) {
		timer++
		tin[u], low[u] = timer, timer
		for _, e := range adj[u] {
			v := e.to
			if e.id == parentEdge { // skip only the edge we arrived on (keeps parallel edges correct)
				continue
			}
			if tin[v] != 0 { // a back edge to an ancestor
				low[u] = min(low[u], tin[v])
				continue
			}
			dfs(v, e.id)
			low[u] = min(low[u], low[v])
			if low[v] > tin[u] { // v's subtree can't climb back to u or above
				bridges = append(bridges, []int{u, v})
			}
		}
	}
	for u := range n {
		if tin[u] == 0 {
			dfs(u, -1)
		}
	}
	return bridges
}
```

That's **O(V + E)**. Skip the parent **edge** by id, not the parent **vertex**: if there are two parallel edges between u and its parent, the second one is a genuine back edge, and neither edge is a bridge.

**Recursion depth** can reach V, which is 10⁵ here. LeetCode's environment usually copes. In an OA, run the solver in a thread with a big stack (Ch 3 §16), or rewrite the DFS with an explicit stack of (vertex, next-edge index).

---

## 3. Articulation points

### Worked C2 *(custom)* · Critical Routers

> Given a connected undirected network, return every router whose failure (removing the vertex and its edges) disconnects the rest. Verify your solution against the brute force "remove each vertex, then count components with BFS" on small random graphs.

> **Articulation-point test.**
> * A **non-root** vertex u is an articulation point exactly when some DFS child v has **`low[v] ≥ tin[u]`**: v's subtree can climb at most back to u itself, so removing u strands it.
> * The **root** is an articulation point exactly when it has **two or more DFS children**. The children's subtrees can't connect except through the root, because there are no cross edges.

Compare this with the bridge test: `≥` where bridges use `>`. Reaching exactly u is enough to survive the loss of the *edge* p – u, but not the loss of the *vertex* u.

```go
// The same adj, tin, low and timer as in C1; isCut[u] becomes true for every articulation point.
var dfsAP func(u, parentEdge int)
dfsAP = func(u, parentEdge int) {
	timer++
	tin[u], low[u] = timer, timer
	children := 0
	for _, e := range adj[u] {
		v := e.to
		if e.id == parentEdge {
			continue
		}
		if tin[v] != 0 {
			low[u] = min(low[u], tin[v])
			continue
		}
		children++
		dfsAP(v, e.id)
		low[u] = min(low[u], low[v])
		if parentEdge != -1 && low[v] >= tin[u] { // non-root rule
			isCut[u] = true
		}
	}
	if parentEdge == -1 && children >= 2 { // root rule
		isCut[u] = true
	}
}
```

Minimum Number of Days to Disconnect Island (practice) needs this idea in its exact form: the answer is always 0, 1 or 2, and it's 1 exactly when the island has an articulation cell.

---

## 4. Strongly connected components

In a **directed** graph, a **strongly connected component (SCC)** is a maximal set of vertices in which **every vertex can reach every other**. Contract each SCC to a single vertex and you get the **condensation**, which is always a **DAG**: a cycle between components would merge them into one.

### 4.1 Kosaraju's algorithm

1. Run a DFS on G and record the vertices in **finishing order**.
2. Reverse every edge. Run DFS on the reversed graph, **starting from vertices in decreasing finishing time**. Each new DFS tree is exactly one SCC.

*Why it works:* the vertex that finishes **last** in step 1 lies in a **source** component of the condensation, one that no other component can reach. In the **reversed** graph that component becomes a sink: a DFS from it can't escape, so it collects exactly that SCC. Removing it and repeating peels off the components one at a time. The order in which step 2 finds them is a **topological order of the condensation** (sources first), which is ready-made for DP.

### Worked C3a · [CSES Planets and Kingdoms](https://cses.fi/problemset/task/1683)

> n planets (≤ 10⁵) and m one-way teleporters (≤ 2·10⁵). Two planets are in the same kingdom when each can reach the other. Print the number of kingdoms, then a kingdom label for each planet. (stdin/stdout)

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
	defer out.Flush()

	var n, m int
	fmt.Fscan(in, &n, &m)
	g, rg := make([][]int, n), make([][]int, n)
	for range m {
		var a, b int
		fmt.Fscan(in, &a, &b)
		g[a-1] = append(g[a-1], b-1)
		rg[b-1] = append(rg[b-1], a-1) // the reversed graph
	}

	seen := make([]bool, n)
	finishOrder := []int{}
	var order func(u int) // pass 1: finishing order on G
	order = func(u int) {
		seen[u] = true
		for _, v := range g[u] {
			if !seen[v] {
				order(v)
			}
		}
		finishOrder = append(finishOrder, u) // u finishes after everything it reaches
	}
	for v := range n {
		if !seen[v] {
			order(v)
		}
	}

	comp := make([]int, n) // 1-based kingdom of each planet, 0 = not assigned yet
	components := 0
	var assign func(u int) // pass 2: decreasing finish time, on reversed G
	assign = func(u int) {
		comp[u] = components
		for _, v := range rg[u] {
			if comp[v] == 0 {
				assign(v)
			}
		}
	}
	for i := n - 1; i >= 0; i-- {
		if v := finishOrder[i]; comp[v] == 0 {
			components++
			assign(v)
		}
	}

	fmt.Fprintln(out, components)
	for _, c := range comp {
		fmt.Fprint(out, c, " ")
	}
	fmt.Fprintln(out)
}
```

O(V + E). Tarjan's algorithm finds the same components in one pass using low-links. It's equally valid; know one of the two well.

### Worked C3b · [CSES Coin Collector](https://cses.fi/problemset/task/1686)

> Each room has some coins, and the tunnels are one-way. Starting anywhere and moving along tunnels, collect as many coins as possible. Coins can be collected once per room, and you may revisit rooms.

**Inside an SCC you can visit every room and come back**, so entering a component means collecting **all of its coins**. That makes this a **longest-path problem on the condensation DAG**, with weights on the vertices: Ch 22's topological DP. Kosaraju already lists the components in topological order (sources first), so process them **in reverse**, so that every component's successors are finished first:

```go
// after Kosaraju: comp[v] in [0, components), numbered in topological order (sources first)
coinsIn := make([]int, components)
for v := range n {
	coinsIn[comp[v]] += coins[v]
}
best := make([]int, components) // the most coins on a path starting in each component
answer := 0
for c := components - 1; c >= 0; c-- { // reverse topological order: successors are final
	best[c] = coinsIn[c] // a path that stays in c
	for _, v := range membersOf[c] {
		for _, w := range g[v] {
			if comp[w] != c {
				best[c] = max(best[c], coinsIn[c]+best[comp[w]])
			}
		}
	}
	answer = max(answer, best[c])
}
```

(`membersOf` groups the vertices by component.) **Use this whenever a DP must run on a directed graph that has cycles:** collapse the SCCs, then run the DP on the DAG.

---

## 5. Euler paths: every edge exactly once

An **Euler path** uses every edge exactly once; an **Euler circuit** is one that also ends where it started.

> **Existence (directed graph).** Every vertex has in-degree = out-degree, except possibly one **start** with out = in + 1 and one **end** with in = out + 1. Also, every edge must be reachable from the start. For a circuit, every vertex is balanced. (Undirected: zero or two vertices of odd degree.)

**Hierholzer's algorithm.** From the start, walk along unused edges, deleting each one as you use it. When you get stuck at a vertex (it has no unused edges left), that vertex is **finished**: put it in the output. Keep doing this, backing up the walk, and the output **reversed** is an Euler path.

*Why getting stuck is safe:* by the degree conditions, you can only get stuck at the end of the remaining trail. Any loop of edges you skipped past is spliced in when the walk backs up to it.

### Worked C4 · [Reconstruct Itinerary](https://leetcode.com/problems/reconstruct-itinerary/)

> Tickets `[from, to]` form an itinerary starting at `"JFK"` that uses every ticket exactly once. If there are several, return the lexicographically smallest.

The airports are vertices and the tickets are edges. A valid itinerary is an Euler path from JFK. **For the lexicographically smallest one**, always take the smallest available destination first: keep each airport's outgoing tickets in a **min-heap** (Ch 15).

```go
func findItinerary(tickets [][]string) []string {
	out := map[string][]string{} // airport -> its unused destinations
	for _, t := range tickets {
		out[t[0]] = append(out[t[0]], t[1])
	}
	for _, next := range out { // the smallest destination first
		slices.Sort(next)
	}
	route := []string{}

	// Hierholzer: use up every remaining ticket out of `airport`, then record it as finished.
	var visit func(airport string)
	visit = func(airport string) {
		for len(out[airport]) > 0 {
			next := out[airport][0]
			out[airport] = out[airport][1:] // delete the edge
			visit(next)
		}
		route = append(route, airport)
	}
	visit("JFK")
	slices.Reverse(route) // airports were added as they finished
	return route
}
```

That's O(E log E). **The tempting wrong approach** is a greedy walk that just follows the smallest destination and stops when stuck. It can reach a dead end early and leave tickets unused. Hierholzer's *finish-then-reverse* is what splices those detours back in correctly.

**Euler versus Hamilton.** An Euler path visits every **edge** once and takes linear time. A **Hamiltonian** path visits every **vertex** once, which is NP-hard in general, so bitmask DP is needed for n ≤ 20 (Ch 32). Telling the two apart is a classic recognition test.

---

## 6. Functional graphs: one outgoing edge per vertex

When **every vertex has exactly one outgoing edge** (`next[i]`), the graph's shape is forced. Each weakly connected piece is **one cycle with trees hanging into it**, a "ρ" shape. Following `next` from any vertex eventually enters a cycle. You saw this with Floyd's algorithm in Ch 13 §3.

### Worked C5 · [Longest Cycle in a Graph](https://leetcode.com/problems/longest-cycle-in-a-graph/)

> `edges[i]` is the single destination of vertex i, or −1 if there is none. Return the length of the longest cycle, or −1.

Walk from each unvisited vertex, stamping every vertex with **which walk reached it** and **at which step**. A walk stops when it hits −1 or a vertex that's already stamped:
* if that vertex was stamped **by this walk**, you've gone round a cycle, and its length is (current step − that vertex's step);
* if it was stamped by an **earlier** walk, this walk has merged into explored territory, and any cycle there was already counted.

```go
func longestCycle(edges []int) int {
	n := len(edges)
	walk := make([]int, n) // which walk first reached each vertex (0 = none yet)
	step := make([]int, n) // the step at which that walk reached it
	best := -1
	for start := range n {
		if walk[start] != 0 {
			continue
		}
		id, u, s := start+1, start, 0
		for u != -1 && walk[u] == 0 { // the path is unique: just follow it
			walk[u] = id
			step[u] = s
			s++
			u = edges[u]
		}
		if u != -1 && walk[u] == id { // came back to this walk: a cycle
			best = max(best, s-step[u])
		}
	}
	return best
}
```

Each vertex is stamped once, so this is **O(n)**. Count Visited Nodes (practice) adds the tails: a vertex's answer is its distance to the cycle plus the cycle's length. Planets Queries (Ch 36) jumps k steps at a time using binary lifting.

---

## 7. Where these break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Skipping the parent *vertex* instead of the parent *edge* | Parallel edges are misreported as bridges | Skip by edge id |
| Recursive low-link or Kosaraju on 10⁵+ vertices | A crash in Java or Python; Go's stack grows, up to 1 GB | Nothing to do in Go; an iterative DFS elsewhere |
| Bridges in **directed** graphs | The concept differs (you'd want strong connectivity) | SCCs / dominators (beyond scope) |
| A greedy walk for an Euler path | It gets stuck with edges left over | Hierholzer |
| "Visit every **vertex** once" | NP-hard (Hamiltonian) | Bitmask DP for n ≤ 20 (Ch 32) |

---

## 8. Recognition

**Signals:**
* "Critical connection", "single point of failure", "removing one edge / node disconnects" → **bridges / articulation points**.
* "Mutually reachable", "groups where everyone reaches everyone", or a DP on a directed graph **with cycles** → **SCCs + condensation**.
* "Use every ticket / edge / domino exactly once", "a sequence containing every combination" (de Bruijn) → **Euler path**.
* "Each node has exactly one next", "follow pointers", "the first repeated state" → **functional graph**.

---

## 9. Practice

1. **[CSES Flight Routes Check](https://cses.fi/problemset/task/1682)** *(Medium; stdin/stdout)*
2. **[CSES Mail Delivery](https://cses.fi/problemset/task/1691)** *(Hard; stdin/stdout)*
3. **[Count Visited Nodes in a Directed Graph](https://leetcode.com/problems/count-visited-nodes-in-a-directed-graph/)** *(Hard)*
4. **[Valid Arrangement of Pairs](https://leetcode.com/problems/valid-arrangement-of-pairs/)** *(Hard)*
5. **[Minimum Number of Days to Disconnect Island](https://leetcode.com/problems/minimum-number-of-days-to-disconnect-island/)** *(Hard)*

**Stretch:** **[Cracking the Safe](https://leetcode.com/problems/cracking-the-safe/)** *(Hard)* · **[Maximum Employees to Be Invited to a Meeting](https://leetcode.com/problems/maximum-employees-to-be-invited-to-a-meeting/)** *(Hard)*

<details><summary>Nudges</summary>

1. Flight Routes Check: everyone can reach everyone ⟺ vertex 1 reaches everything in G and in reversed G. Print a counterexample pair otherwise.
2. Mail Delivery: an Euler circuit in an undirected graph. Check that every degree is even and that all edges are reachable; use Hierholzer with "used edge" flags and an iterative stack.
3. Count Visited: find each cycle's vertices and length (§6); for tail vertices, answer = 1 + answer of next, computed in reverse visiting order.
4. Valid Arrangement: the pairs are edges; start at the vertex with out = in + 1 (or anywhere if all are balanced); Hierholzer.
5. Disconnect Island: if it's already 0 or ≥ 2 islands, the answer is 0; if one cell's removal disconnects it (an articulation cell, or brute force over the cells), 1; otherwise 2.
6. Stretch, Cracking the Safe: the vertices are (n − 1)-digit strings, and each edge appends a digit. An Euler circuit visits every n-digit combination exactly once.
7. Stretch, Max Employees: in a functional graph, the answer is the larger of (the longest cycle of length ≥ 3) and (the sum over all 2-cycles of 2 + the longest chains hanging into each end).
</details>

<details><summary>Key</summary>

Flight Routes Check → reachability on G and reversed G · Mail Delivery → C4 circuit + degree check · Count Visited → C5 cycle lengths + tail DP · Valid Arrangement → C4 on a directed graph · Disconnect Island → answer ≤ 2; C2 or brute force · Cracking the Safe → C4 on a de Bruijn graph · Max Employees → C5 (2-cycles + chains versus the longest cycle)
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode; full programs are given where the judge reads input itself. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · CSES Flight Routes Check</summary>

**Idea.** Every city reaches every other exactly when city 1 reaches all cities **and** all cities reach city 1: any a → b can then go a → 1 → b. The first is a BFS from 1 on the graph. The second is a BFS from 1 on the **reversed** graph, as in Kosaraju's second pass. A city missed by either BFS gives the counterexample pair.

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"slices"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	var n, m int
	fmt.Fscan(in, &n, &m)
	g, rg := make([][]int, n), make([][]int, n)
	for range m {
		var a, b int
		fmt.Fscan(in, &a, &b)
		g[a-1] = append(g[a-1], b-1)
		rg[b-1] = append(rg[b-1], a-1) // the reversed graph
	}
	if v := firstUnreached(g); v != -1 { // a city that city 1 can't reach
		fmt.Println("NO")
		fmt.Println(1, v+1)
	} else if v := firstUnreached(rg); v != -1 { // a city that can't reach city 1
		fmt.Println("NO")
		fmt.Println(v+1, 1)
	} else {
		fmt.Println("YES") // 1 reaches all, all reach 1: so all reach all
	}
}

// BFS from vertex 0; returns the first vertex it can't reach, or -1 if it reaches them all.
func firstUnreached(graph [][]int) int {
	seen := make([]bool, len(graph))
	seen[0] = true
	queue := []int{0}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		for _, w := range graph[u] {
			if !seen[w] {
				seen[w] = true
				queue = append(queue, w)
			}
		}
	}
	return slices.Index(seen, false)
}
```

**Complexity:** O(n + m) time and space.

**Trap:** The order of the pair matters. A city v missed by the forward BFS gives `1 v` (1 can't reach v), and one missed on the reversed graph gives `v 1` (v can't reach 1). On the sample this prints `4 1`, not the sample's `4 2`; CSES accepts any valid pair.

</details>

<details><summary>Solution 2 · CSES Mail Delivery</summary>

**Idea.** The route uses every street exactly once and returns to 1, so it's an Euler circuit in an undirected graph. It exists only if every degree is even and every street can be reached from 1. Run Hierholzer (C4) with an explicit stack: mark each street used when you walk it, and pop a vertex into the circuit when it has no unused streets left. If the circuit has fewer than m + 1 vertices, some street was out of reach.

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"slices"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()

	var n, m int
	fmt.Fscan(in, &n, &m)
	from, to := make([]int, m), make([]int, m)
	adj := make([][]int, n+1) // adj[u] holds edge ids
	for id := range m {
		fmt.Fscan(in, &from[id], &to[id])
		adj[from[id]] = append(adj[from[id]], id)
		adj[to[id]] = append(adj[to[id]], id)
	}
	for _, ids := range adj {
		if len(ids)%2 != 0 { // an odd degree: no circuit
			fmt.Fprintln(out, "IMPOSSIBLE")
			return
		}
	}
	// Hierholzer with an explicit stack: walk unused edges; when stuck, the vertex is finished.
	used := make([]bool, m)
	stack, circuit := []int{1}, []int{}
	for len(stack) > 0 {
		u := stack[len(stack)-1]
		if len(adj[u]) == 0 { // stuck: u is finished
			circuit = append(circuit, u)
			stack = stack[:len(stack)-1]
			continue
		}
		id := adj[u][0]
		adj[u] = adj[u][1:]
		if used[id] { // already used from the other end
			continue
		}
		used[id] = true                          // delete the edge from both ends at once
		stack = append(stack, from[id]+to[id]-u) // the other end
	}
	if len(circuit) != m+1 { // some streets can't be reached from 1
		fmt.Fprintln(out, "IMPOSSIBLE")
		return
	}
	slices.Reverse(circuit) // vertices were added as they finished
	for _, u := range circuit {
		fmt.Fprint(out, u, " ")
	}
	fmt.Fprintln(out)
}
```

**Complexity:** O(n + m) time and space. The `next[u]` pointer means each street is checked at most twice.

**Trap:** Each street is in **two** adjacency lists, so one `used[id]` flag must delete it from both ends. The stack is explicit, so the walk of up to 2·10⁵ edges works in any language. Check the degrees first; then `len(circuit) != m + 1` catches streets that 1 can't reach (test two separate loops: IMPOSSIBLE). With no streets at all, the answer is just `1`.

</details>

<details><summary>Solution 3 · Count Visited Nodes in a Directed Graph</summary>

**Idea.** Every node has one outgoing edge, so this is a functional graph (§6). Walk from each unvisited node, stamping it with the walk's id and its step, exactly as in C5. If the walk comes back into itself, the nodes from that point on form a cycle, and each of them visits exactly the cycle's length. Every earlier node on the walk is a tail node: it visits itself plus everything its next node visits, so fill them in **reverse** walk order.

```go
func countVisitedNodes(edges []int) []int {
	n := len(edges)
	answer := make([]int, n)
	walk := make([]int, n) // which walk first reached each node (0 = none)
	step := make([]int, n) // its position in that walk
	for start := range n {
		if walk[start] != 0 {
			continue
		}
		id, u := start+1, start
		path := []int{}    // this walk's nodes, in order
		for walk[u] == 0 { // the path is unique: just follow it
			walk[u] = id
			step[u] = len(path)
			path = append(path, u)
			u = edges[u]
		}
		tail := path       // the nodes that aren't on a new cycle
		if walk[u] == id { // came back into this walk: a new cycle
			cycle := path[step[u]:]
			for _, v := range cycle {
				answer[v] = len(cycle)
			}
			tail = path[:step[u]]
		}
		for k := len(tail) - 1; k >= 0; k-- { // from the one nearest the cycle outwards
			v := tail[k]
			answer[v] = 1 + answer[edges[v]] // v itself, then everything its next node visits
		}
	}
	return answer
}
```

**Complexity:** O(n) time and space. Every node is stamped once.

**Trap:** Fill the tail nodes from the one **nearest** the cycle outwards. In walk order, `answer[next]` isn't known yet. When a walk runs into an earlier walk, there's no new cycle, and every node on it is a tail node. Check example 1, `[1,2,0,0]` → `[3,3,3,4]`.

</details>

<details><summary>Solution 4 · Valid Arrangement of Pairs</summary>

**Idea.** Each pair is a directed edge, and a valid arrangement is an Euler path through all of them (C4). Start at the vertex with out-degree = in-degree + 1 if there is one; otherwise every vertex is balanced, and any start gives a circuit. Hierholzer with an explicit stack builds the vertex sequence, and consecutive vertices become the pairs.

```go
func validArrangement(pairs [][]int) [][]int {
	out := map[int][]int{}   // vertex -> its unused outgoing edges
	balance := map[int]int{} // out-degree minus in-degree
	for _, p := range pairs {
		out[p[0]] = append(out[p[0]], p[1])
		balance[p[0]]++
		balance[p[1]]--
	}
	start := pairs[0][0] // all balanced: a circuit can start anywhere
	for v, b := range balance {
		if b == 1 { // out = in + 1: the path must start here
			start = v
		}
	}
	// Hierholzer with an explicit stack: walk unused edges; when stuck, the vertex is finished.
	stack, path := []int{start}, []int{}
	for len(stack) > 0 {
		u := stack[len(stack)-1]
		if next := out[u]; len(next) > 0 { // use (and delete) the edge u → next
			stack = append(stack, next[len(next)-1])
			out[u] = next[:len(next)-1]
		} else { // stuck: u is finished
			path = append(path, u)
			stack = stack[:len(stack)-1]
		}
	}
	slices.Reverse(path) // vertices were added as they finished
	result := make([][]int, len(pairs))
	for i := range result {
		result[i] = []int{path[i], path[i+1]}
	}
	return result
}
```

**Complexity:** O(n) expected time with the hash maps, O(n) space.

**Trap:** The values go up to 10⁹, so use maps, not slices indexed by value. Starting at an arbitrary vertex when one is unbalanced fails (example 1 must start at 11).

</details>

<details><summary>Solution 5 · Minimum Number of Days to Disconnect Island</summary>

**Idea.** The answer is never more than 2: take the land cell that is highest, then leftmost. It has at most two land neighbours (right and below), and removing them cuts it off. So the answer is 0 if the grid isn't exactly one island, and 1 if one cell's removal splits it, which is exactly an articulation cell (C2's test on the grid graph). A single land cell also gives 1. Otherwise the answer is 2.

```go
func minDays(grid [][]int) int {
	rows, cols := len(grid), len(grid[0])
	tin, low := make([][]int, rows), make([][]int, rows) // tin 0 = not visited yet
	for r := range rows {
		tin[r], low[r] = make([]int, cols), make([]int, cols)
	}
	timer := 0
	hasCut := false // found an articulation cell?

	var dfs func(r, c, pr, pc int) // (pr, pc) = DFS parent, -1 for the root
	dfs = func(r, c, pr, pc int) {
		timer++
		tin[r][c], low[r][c] = timer, timer
		children := 0
		for _, d := range [][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} {
			nr, nc := r+d[0], c+d[1]
			if nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid[nr][nc] == 0 {
				continue
			}
			if nr == pr && nc == pc { // the edge we came in on (a grid has no parallel edges)
				continue
			}
			if tin[nr][nc] != 0 { // a back edge to an ancestor
				low[r][c] = min(low[r][c], tin[nr][nc])
				continue
			}
			children++
			dfs(nr, nc, r, c)
			low[r][c] = min(low[r][c], low[nr][nc])
			if pr != -1 && low[nr][nc] >= tin[r][c] { // non-root rule
				hasCut = true
			}
		}
		if pr == -1 && children >= 2 { // root rule
			hasCut = true
		}
	}

	islands, land := 0, 0
	for r := range rows {
		for c := range cols {
			if grid[r][c] == 0 {
				continue
			}
			land++
			if tin[r][c] == 0 {
				islands++
				dfs(r, c, -1, -1)
			}
		}
	}
	if islands != 1 { // already disconnected (0 or 2+ islands)
		return 0
	}
	if land == 1 || hasCut { // removing the only cell leaves no island
		return 1
	}
	return 2 // 2 always works: cut a corner cell's neighbours
}
```

**Complexity:** O(rows·cols) time and space.

**Trap:** Three edge cases: no land at all (0), a single land cell (1, since 0 islands counts as disconnected), and two cells side by side (`[[1,1]]` gives 2: neither cell is an articulation point). Use the root rule for the DFS root (2+ children). It was checked against removing every single cell and every pair of cells on small grids.

</details>

<details><summary>Solution Stretch 1 · Cracking the Safe</summary>

**Idea.** Make each (n − 1)-digit string a vertex, and each n-digit code an edge: from its first n − 1 digits to its last n − 1 digits. Every vertex has k edges in and k out, so an Euler circuit exists (a de Bruijn sequence). It uses each code exactly once, and the shortest answer is the start vertex's digits followed by one digit per edge. Hierholzer records each edge's digit as it finishes; reversing that list gives the circuit in order.

```go
func crackSafe(n int, k int) string {
	nodes := 1 // vertices: every (n − 1)-digit string, as a number
	for range n - 1 {
		nodes *= k
	}
	used := make([]bool, nodes*k) // edge u·k + d = the n-digit code "u, then d"
	digits := []byte{}

	// Hierholzer: use up every unused edge out of `node`, recording each edge's digit as it finishes.
	var visit func(node int)
	visit = func(node int) {
		for d := range k {
			code := node*k + d
			if used[code] {
				continue
			}
			used[code] = true   // delete the edge
			visit(code % nodes) // the new node: drop the first digit
			digits = append(digits, byte('0'+d))
		}
	}
	visit(0)
	// The circuit starts at node 00…0, then each edge appends one digit. Finished-first order is reversed.
	slices.Reverse(digits)
	return strings.Repeat("0", n-1) + string(digits)
}
```

**Complexity:** O(kⁿ) time and space (at most 4096 codes).

**Trap:** With n = 1 there's one vertex (the empty string) and k self-loops: `nodes = k⁰ = 1`, and the code still works. The answer must be exactly kⁿ + n − 1 characters. Any valid answer is accepted, so test with a checker that counts the distinct codes, not by comparing with `"01100"`.

</details>

<details><summary>Solution Stretch 2 · Maximum Employees to Be Invited to a Meeting</summary>

**Idea.** `favorite` is a functional graph. There are two ways to fill a table. (1) One whole cycle of length ≥ 3: nobody else fits, because each person must sit next to their favourite. (2) Mutual pairs (2-cycles), each with the longest line of people leading into either end. Each such group is a straight line, and all of them can share one table. Peel the tails first (Kahn, Ch 22) to get `chain[v]`, the longest line into v. Then walk each remaining cycle once, as in C5.

```go
func maximumInvitations(favorite []int) int {
	n := len(favorite)
	indegree := make([]int, n)
	for _, f := range favorite {
		indegree[f]++
	}
	// 1. Peel off the tails (Kahn, Ch 22). chain[v] = the longest line of people leading into v.
	chain := make([]int, n)
	queue := []int{}
	for v, d := range indegree {
		if d == 0 {
			queue = append(queue, v)
		}
	}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		v := favorite[u]
		chain[v] = max(chain[v], chain[u]+1)
		indegree[v]--
		if indegree[v] == 0 {
			queue = append(queue, v)
		}
	}
	// 2. Everyone left lies on a cycle. Walk each cycle once, marking it done.
	longestCycle, pairsTotal := 0, 0
	for start := range n {
		length := 0 // stays 0 if start was peeled, or is on a cycle already counted
		for u := start; indegree[u] != 0; u = favorite[u] {
			indegree[u] = 0
			length++
		}
		if length == 2 { // a mutual pair plus two lines
			pairsTotal += 2 + chain[start] + chain[favorite[start]]
		} else {
			longestCycle = max(longestCycle, length)
		}
	}
	return max(longestCycle, pairsTotal) // all pair-groups can share one table
}
```

**Complexity:** O(n) time and space.

**Trap:** The 2-cycle groups **add up**, but longer cycles don't: take `max(longestCycle, sum of all pair groups)`. Example 3 needs a pair plus its chains (answer 4), and `[1,0,3,2]` needs two pairs together (answer 4). It was checked against trying every seating on up to 7 people.

</details>

---

## 10. Self-test

<details><summary>1. State the bridge and articulation-point tests, and explain the difference between > and ≥.</summary>

Bridge: tree edge p–u with `low[u] > tin[p]`. Articulation point (non-root): a child v with `low[v] ≥ tin[u]`; the root: two or more children. Reaching exactly u saves the subtree when the *edge* p–u is removed, but not when the *vertex* u is removed.
</details>

<details><summary>2. Why is the condensation of a directed graph always a DAG?</summary>

A cycle between components would let every vertex in them reach every other, which would make them one component.
</details>

<details><summary>3. Why does Kosaraju's second pass start from the vertex that finished last?</summary>

That vertex lies in a source component of the condensation. In the reversed graph, that component becomes a sink, so a DFS from it collects exactly that SCC and nothing more.
</details>

<details><summary>4. Why does a greedy walk fail to find Euler paths, while Hierholzer succeeds?</summary>

A greedy walk can reach a dead end while edges remain elsewhere. Hierholzer records a vertex only when it's stuck there, and backtracks to splice the remaining loops into the path.
</details>

<details><summary>5. In a functional graph, why does each walk either find a new cycle or merge into an old one?</summary>

Each vertex has exactly one successor, so the walk is forced. It either revisits one of its own vertices (a new cycle) or reaches a vertex an earlier walk already stamped, which leads only into explored structure.
</details>

---

## 11. Exit gate

Move on when you can:

* compute `tin` and `low` by hand on a small graph, and state both cut tests with their proofs;
* write Critical Connections and the articulation-point DFS from blank files, and pass the brute-force comparison;
* write Kosaraju, and use the condensation for a DP (Coin Collector);
* write Hierholzer (Reconstruct Itinerary), and state the Euler existence conditions;
* solve 4 of the 5 practice problems.
