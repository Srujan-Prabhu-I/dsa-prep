# Chapter 36 — Tree Techniques

> **Part VII** · **S-tier** · Prerequisites: Ch 3 §16 (recursion depth), Ch 17 (binary representation), Ch 19 (Worked T3: LCA for one query), Ch 21 (BFS on adjacency lists), Ch 31 (BFS order on trees), Ch 34 (Fenwick)
> **Problems:** 5 worked (1 ★) · 5 practice

Ch 19 answered **one** question about a tree in O(n): the LCA of two nodes, a path sum, a subtree total. This chapter is about **many** questions (q up to 2·10⁵) on the same tree, where O(n) each is 4·10¹⁰. Two ideas cover almost everything interviews and OAs ask here:
* **Binary lifting:** precompute jumps of length 1, 2, 4, 8, … up the tree, so that any upward walk takes O(log n) jumps. That gives the k-th ancestor, the LCA, distances and path aggregates.
* **Euler tour flattening:** number the nodes in DFS order, so that **every subtree is a contiguous range**. Subtree queries become Ch 34's range queries.

**Recursion depth:** these trees can be paths of 2·10⁵ nodes, deep enough to crash a recursive solution in Java or Python (Ch 3 §16). Go's stack would grow, but every traversal here is iterative, which works everywhere: BFS order (Ch 31) or an explicit stack.

---

## 0. From zero: jumping instead of walking

To find the k-th ancestor of v, the obvious method follows `parent` k times: O(k), up to O(n) on a path-shaped tree. Over 10⁵ queries that's 10¹⁰.

**Write k in binary (Ch 17).** k = 13 = 8 + 4 + 1, so "go up 13" is "go up 8, then 4, then 1". If every node knew its ancestors at distances **1, 2, 4, 8, …**, any k would take at most log₂ k jumps.

**Building the table.** Let `up[j][v]` be the 2ʲ-th ancestor of v. Going up 2ʲ is going up 2ʲ⁻¹ **twice**:

> `up[0][v] = parent[v]`,  `up[j][v] = up[j − 1][ up[j − 1][v] ]`

Each level is computed from the level below, so fill level by level: O(n log n) time and memory. With n = 2·10⁵ and 18 levels, that's 3.6·10⁶ ints, about 14 MB.

**Past the root.** Decide what a jump beyond the root returns. Use −1 when the question is "does the ancestor exist" (L1), or the root itself, so that jumps saturate there (L2, which makes the LCA code simpler).

**A worked table**, using the saturating convention (a jump past the root stays at the root 0):

```text
            0                 depth 0        v       0  1  2  3  4  5  6  7  8
          /   \                              depth   0  1  1  2  2  2  3  3  4
         1     2              depth 1        up[0]   0  0  0  1  2  2  3  5  6    parent
         |    / \                            up[1]   0  0  0  0  0  0  1  2  3    2 steps up
         3   4   5            depth 2        up[2]   0  0  0  0  0  0  0  0  0    4 steps up
         |       |
         6       7            depth 3        e.g. up[1][8] = up[0][ up[0][8] ] = up[0][6] = 3
         |
         8                    depth 4
```

**The 3rd ancestor of 8:** 3 = `011`₂, so take the jumps for bit 0 (1 step) and bit 1 (2 steps): `up[0][8] = 6`, then `up[1][6] = 1`. Check by walking: 8 → 6 → 3 → 1. ✓ Two jumps instead of three steps; for k near 10⁵, about 17 jumps instead of 10⁵ steps.

**Common misconceptions:**

| Belief | Reality |
| :--- | :--- |
| "The jumps must be taken largest first" | For the k-th ancestor, any order of the set bits works; only the LCA walk needs largest-first |
| "The table can be filled node by node in any order" | It must be filled **level by level**: `up[j]` needs all of `up[j − 1]` |
| "The LCA is found by lifting both nodes immediately" | First equalise the depths; otherwise "different ancestors" doesn't mean "below the LCA" |
| "Binary lifting handles updates to the tree" | The table is static; a changed parent means rebuilding |

---

## 1. Attempt first ★

> **[Kth Ancestor of a Tree Node](https://leetcode.com/problems/kth-ancestor-of-a-tree-node/) (30 minutes).** n ≤ 5·10⁴ nodes given by `parent[]` (with `parent[0] = −1`), and up to 5·10⁴ calls to `getKthAncestor(node, k)`, which returns −1 if there's no such ancestor. Make each call O(log n).

---

## 2. Binary lifting

### Worked L1 · [Kth Ancestor of a Tree Node](https://leetcode.com/problems/kth-ancestor-of-a-tree-node/) ★

```go
type TreeAncestor struct {
	up [][]int // up[j][v] = the 2^j-th ancestor of v, or -1
}

func Constructor(n int, parent []int) TreeAncestor {
	levels := bits.Len(uint(n)) // 2^levels > n > any depth
	up := make([][]int, levels)
	up[0] = parent
	for j := 1; j < levels; j++ {
		up[j] = make([]int, n)
		for v, half := range up[j-1] {
			up[j][v] = -1
			if half >= 0 {
				up[j][v] = up[j-1][half]
			}
		}
	}
	return TreeAncestor{up}
}

func (t *TreeAncestor) GetKthAncestor(node int, k int) int {
	if k >= len(t.up[0]) { // deeper than any node can be
		return -1
	}
	for j := 0; k>>j > 0 && node >= 0; j++ {
		if k>>j&1 == 1 { // take the 2^j jump if bit j of k is set
			node = t.up[j][node]
		}
	}
	return node
}
```

**Why the order of jumps doesn't matter:** going up a then b lands in the same place as b then a; both are a + b steps up the same root path. **Why the table doesn't need any node order:** level j reads only level j − 1, which is complete. That's why `parent[]` can list nodes in any order. **O(n log n) build, O(log n) per query.**

**Alternative, in prose:** do one DFS that records each node's root path on a stack, and answer the query as `stack[depth − k]`. That works offline (all queries known in advance) in O(n + q).

### Worked L2a · [CSES Company Queries II (LCA)](https://cses.fi/problemset/task/1688)

> n employees (n, q ≤ 2·10⁵); employee 1 is the general director, and each other employee's boss is given. For each query (a, b), print their lowest common boss: the deepest employee who is a boss-ancestor of both (an employee counts as their own ancestor).

**From Ch 19:** the one-query LCA searched both subtrees, O(n). **With lifting:**
1. **Equalise the depths.** Lift the deeper node by the depth difference, using L1's method. If the two nodes are now equal, that node is the LCA (one was an ancestor of the other).
2. **Lift both together**, from the largest jump to the smallest, taking a jump only if it lands them on **different** nodes.
3. They end as two different children of the LCA, so the answer is their parent.

**Why step 2 works.** Let d be the number of steps from a (and b) up to the LCA, so d ≥ 1. A jump keeps them apart exactly when it is **shorter** than their current distance to the LCA. Trying the jumps from the largest down and taking each one that keeps them apart adds up to exactly d − 1: it's d − 1 written in binary, the same reasoning as binary search on bits. So they stop one step below the LCA.

**On the §0 tree, lca(8, 7):**

```text
step 1   depth 4 vs 3: lift 8 by 1 → 6.                      a = 6, b = 7 (both depth 3, different)
step 2   j = 2: up[2][6] = 0, up[2][7] = 0: same → skip      (a jump of 4 would overshoot)
         j = 1: up[1][6] = 1, up[1][7] = 2: different → take  a = 1, b = 2
         j = 0: up[0][1] = 0, up[0][2] = 0: same → skip
step 3   answer = up[0][a] = up[0][1] = 0                     8 and 7 meet only at the root
```

One class serves L2 and L3. It uses the **saturating** convention (the root's parent is the root):

```go
type LCA struct {
	up    [][]int // up[j][v] = the 2^j-th ancestor of v (the root is its own ancestor)
	depth []int
}

func NewLCA(parent, depth []int) *LCA { // parent[root] == root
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

func (t *LCA) lift(v, k int) int { // the k-th ancestor; k <= depth[v]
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
	a = t.lift(a, t.depth[a]-t.depth[b]) // step 1: same depth
	if a == b {
		return a
	}
	for j := len(t.up) - 1; j >= 0; j-- { // step 2: the largest jumps that keep them apart
		if t.up[j][a] != t.up[j][b] {
			a, b = t.up[j][a], t.up[j][b]
		}
	}
	return t.up[0][a] // step 3
}
```

**Parents and depths without recursion:** BFS from the root over an undirected adjacency list (Ch 31's BFS order): the node a vertex is first reached from is its parent, and its depth is one more than that parent's.

```go
// BFS from node 0. Returns the BFS order, and each node's parent (parent[0] = 0) and depth.
func rootAt0(adj [][]int) (order, parent, depth []int) {
	parent, depth = make([]int, len(adj)), make([]int, len(adj))
	order = []int{0}
	for head := 0; head < len(order); head++ { // order doubles as the queue
		u := order[head]
		for _, v := range adj[u] {
			if v != parent[u] {
				parent[v] = u
				depth[v] = depth[u] + 1
				order = append(order, v)
			}
		}
	}
	return order, parent, depth
}
```

For Company Queries II, add each (employee, boss) pair as an undirected edge, convert to 0-based, call `rootAt0`, build the `LCA`, and print `lca(a − 1, b − 1) + 1` for each query. Buffer the input and the output (Ch 3 §2).

### Worked L2b · [CSES Distance Queries](https://cses.fi/problemset/task/1135)

> A tree with n nodes (n, q ≤ 2·10⁵). For each query (a, b), print the number of edges on the path between them.

**The path from a to b goes up to their LCA, then down**, so

> `dist(a, b) = depth[a] + depth[b] − 2 · depth[lca(a, b)]`

The `depth[lca]` term is subtracted twice because the part of the root path above the LCA is shared by both nodes' depths.

```go
func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()
	var n, q int
	fmt.Fscan(in, &n, &q)
	adj := make([][]int, n)
	for range n - 1 {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1
		adj[a] = append(adj[a], b)
		adj[b] = append(adj[b], a)
	}
	_, parent, depth := rootAt0(adj)
	tree := NewLCA(parent, depth)
	for range q {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1
		fmt.Fprintln(out, depth[a]+depth[b]-2*depth[tree.lca(a, b)])
	}
}
```

**The same identity works for any invertible path aggregate**: keep the value from the root to each node, and combine `value[a] + value[b] − 2 · value[lca]`. Weighted distances are an example (add the LCA's own value back once if nodes, not edges, carry the weights). **Alternative LCA methods, in prose:** the Euler tour plus a sparse table (Ch 34 §7) answers each query in O(1) after an O(n log n) build. Tarjan's offline LCA uses DSU (Ch 24). Lifting is the easiest to write correctly.

### Worked L3 · [Minimum Edge Weight Equilibrium Queries in a Tree](https://leetcode.com/problems/minimum-edge-weight-equilibrium-queries-in-a-tree/)

> A tree with n ≤ 10⁴ nodes, edge weights in 1..26. For each query (a, b), return the fewest edge-weight changes that make every edge on the a–b path equal. q ≤ 2·10⁴.

**The answer for one path:** keep the most common weight and change everything else, so it's (path length) − (the count of the most common weight on the path). With only 26 weights, we need **the count of each weight on the path**.

**Counts are invertible**, so use the root-prefix identity of L2b with one counter per weight: `cnt[v][w]` = the number of weight-w edges between the root and v. Then the count on the a–b path is `cnt[a][w] + cnt[b][w] − 2·cnt[l][w]` with l = lca(a, b).

```go
func minOperationsQueries(n int, edges [][]int, queries [][]int) []int {
	type edge struct{ to, w int }
	adj := make([][]edge, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], edge{e[1], e[2]})
		adj[e[1]] = append(adj[e[1]], edge{e[0], e[2]})
	}
	parent, depth := make([]int, n), make([]int, n)
	count := make([][27]int, n) // count[v][w]: weight-w edges on the root-to-v path
	queue := []int{0}
	for len(queue) > 0 {
		u := queue[0]
		queue = queue[1:]
		for _, e := range adj[u] {
			if e.to == parent[u] {
				continue
			}
			parent[e.to] = u
			depth[e.to] = depth[u] + 1
			count[e.to] = count[u] // assigning an array copies it
			count[e.to][e.w]++
			queue = append(queue, e.to)
		}
	}
	tree := NewLCA(parent, depth)
	answer := make([]int, len(queries))
	for i, q := range queries {
		a, b := q[0], q[1]
		l, most := tree.lca(a, b), 0
		for w := 1; w <= 26; w++ {
			most = max(most, count[a][w]+count[b][w]-2*count[l][w])
		}
		answer[i] = depth[a] + depth[b] - 2*depth[l] - most
	}
	return answer
}
```

O((n + q)·(26 + log n)). **When the aggregate isn't invertible** (the **max** edge weight on a path, say), the root-prefix trick fails, because you can't subtract a max. Instead, **lift the aggregate alongside the jump**: `best[j][v]` = the max edge weight over the 2ʲ edges above v, with `best[j][v] = max(best[j−1][v], best[j−1][up[j−1][v]])`. Then collect the max over every jump the LCA walk takes, on both sides. That's the general "path aggregates by lifting" pattern.

---

## 3. Euler tour: subtrees become ranges

**The idea.** Number the nodes in **DFS preorder** (a node, then everything below it). A DFS finishes all of v's subtree before it leaves v, so the subtree of v receives **consecutive** numbers:

> `subtree(v)` = the nodes numbered `tin[v] .. tin[v] + size[v] − 1`

On the §0 tree, a preorder that visits children left to right numbers the nodes like this:

```text
preorder:   0  1  3  6  8  2  4  5  7
tin:        0  1  2  3  4  5  6  7  8          (tin[v] = v's position in this order)

subtree(1) = {1, 3, 6, 8}:  tin[1] = 1, size 4 → positions 1..4   ✓ contiguous
subtree(2) = {2, 4, 5, 7}:  tin[2] = 5, size 4 → positions 5..8   ✓ contiguous
subtree(5) = {5, 7}:        tin[5] = 7, size 2 → positions 7..8
```

Any DFS order works, including the stack-based one below, which visits children in reverse; only "all of v's subtree before leaving v" matters.

A subtree sum is then a range sum, and a node update is a point update: exactly Ch 34's Fenwick tree.

**Preorder without recursion.** Pop a node from an explicit stack, number it, and push its children. A node's descendants are all pushed above everything that was already on the stack, so they're all numbered before the stack returns below them: the subtree stays contiguous. Subtree sizes come from the reverse of that order, as in Ch 31.

### Worked L4 · [CSES Subtree Queries](https://cses.fi/problemset/task/1137)

> A rooted tree (root 1) with a value at each node; n, q ≤ 2·10⁵. Queries: `1 s x` sets node s's value to x; `2 s` prints the sum of the values in s's subtree.

```go
func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()
	var n, q int
	fmt.Fscan(in, &n, &q)
	value := make([]int, n)
	for i := range value {
		fmt.Fscan(in, &value[i])
	}
	adj := make([][]int, n)
	for range n - 1 {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1
		adj[a] = append(adj[a], b)
		adj[b] = append(adj[b], a)
	}

	tin, size, parent := make([]int, n), make([]int, n), make([]int, n)
	order := []int{} // preorder: order[tin[u]] = u
	parent[0] = -1
	stack := []int{0}
	for len(stack) > 0 { // iterative preorder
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
	for i := n - 1; i >= 0; i-- { // children are numbered after their parent
		u := order[i]
		size[u]++
		if parent[u] >= 0 {
			size[parent[u]] += size[u]
		}
	}

	sums := NewFenwick(n) // Ch 34 §3, 1-based: node u sits at tin[u] + 1
	for u, x := range value {
		sums.add(tin[u]+1, x)
	}
	for range q {
		var kind, s int
		fmt.Fscan(in, &kind, &s)
		s--
		if kind == 1 {
			var x int
			fmt.Fscan(in, &x)
			sums.add(tin[s]+1, x-value[s])
			value[s] = x
		} else {
			fmt.Fprintln(out, sums.prefix(tin[s]+size[s])-sums.prefix(tin[s]))
		}
	}
}
```

O((n + q) log n). **Each node is pushed at most once**, so the stack never holds more than n entries.

**The other direction.** If an update applies to a whole subtree and the query asks about one node, it's a range update with a point query: a Fenwick tree over the **difference** array (Ch 34 §8). CSES Path Queries (practice) uses it: changing node s's value changes the root-path sum of every node in s's subtree.

---

## 4. Where these break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Updates **and** queries on arbitrary paths (path max with edge updates) | Lifting tables are static; the Euler tour flattens subtrees, not paths | Heavy-light decomposition: out of scope (Ch 37) |
| The tree itself changes (links and cuts) | Every table must be rebuilt | Link-cut trees: out of scope |
| "Count paths with property X" over all pairs | Pairs are Θ(n²) | Centroid decomposition: out of scope (Ch 37); for small properties, a tree DP (Ch 31) |
| Memory with n = 10⁶ | n log n ints ≈ 80 MB | The Euler tour + sparse table, or offline Tarjan LCA |
| Recursive DFS on a 2·10⁵-node path | Fine in Go; a stack overflow in Java or Python | BFS order or an explicit stack works in every language (Ch 3 §16) |

---

## 5. Recognition

**Signals:**
* A **static** tree with **many** queries (10⁴–2·10⁵) about ancestors, LCAs, distances or path summaries: binary lifting.
* "The k-th ancestor", "after k steps", with k up to 10⁹ in a **functional graph** (each node has exactly one successor): lifting works on any graph where each node has one "next", not just trees.
* Subtree sums or counts **with updates**: Euler tour + Fenwick.
* "Mark every node on many paths, then report counts": a difference on the tree (+1 at a and b, −1 at the LCA and the LCA's parent), then subtree sums.

**False friends:**
* **One** LCA query: Ch 19's O(n) recursion is simpler.
* LCA in a **BST**: steer by values (Ch 20).
* Sums over all subtrees, **without updates**: one bottom-up pass (Ch 31).

---

## 6. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Too few lifting levels | `levels = 32 − numberOfLeadingZeros(n)` guarantees 2^levels > n |
| Mixing the −1 and the saturating conventions | Choose one per class; with −1, guard every `up[j][-1]` |
| Lifting both nodes before equalising depths | Equalise first, then lift together |
| Recursion on deep trees | Iterative BFS or an explicit stack |
| Euler range off by one | The subtree is `[tin, tin + size − 1]`; with a 1-based Fenwick, sum `prefix(tin + size) − prefix(tin)` |
| A `[27]int` per node at n = 2·10⁵ | Fine at 10⁴ (L3); at larger n it takes 43 MB, so use `[27]int32` |

---

## 7. Practice

1. **[CSES Company Queries I](https://cses.fi/problemset/task/1687)** *(Easy; stdin/stdout)*
2. **[CSES Planets Queries I](https://cses.fi/problemset/task/1750)** *(Medium; stdin/stdout)*
3. **[Cycle Length Queries in a Tree](https://leetcode.com/problems/cycle-length-queries-in-a-tree/)** *(Hard)*
4. **[CSES Counting Paths](https://cses.fi/problemset/task/1136)** *(Medium; stdin/stdout)*
5. **[CSES Path Queries](https://cses.fi/problemset/task/1138)** *(Medium; stdin/stdout)*

<details><summary>Nudges</summary>

1. Company Queries I: the k-th boss, or −1. That's L1 directly.
2. Planets Queries I: every planet has exactly one teleport target, so `up[j][v]` is well defined for **every** node, with no −1. k ≤ 10⁹ needs 30 levels.
3. Cycle Length: the tree is a complete binary tree labelled like a heap, so the parent of v is v / 2. No table needed: repeatedly halve the **larger** label until the two meet, counting the steps. The cycle is that path plus the new edge.
4. Counting Paths: for each path (a, b), add +1 at a and b, −1 at the LCA and −1 at the LCA's parent (if it exists). Then each node's answer is the sum over its subtree, computed in reverse BFS order.
5. Path Queries: the query is the sum on the root-to-s path. Changing node s by δ changes that sum for every node in s's subtree: a range add on `[tin, tin + size − 1]` and a point query at `tin` (a Fenwick tree over the difference array).
</details>

<details><summary>Key</summary>

Company I → L1 · Planets Queries I → L1 on a functional graph · Cycle Length → LCA in an implicit heap · Counting Paths → L2 + difference on tree · Path Queries → L4 with range update / point query
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode; full programs are given where the judge reads input itself. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · CSES Company Queries I</summary>

**Idea.** "The k-th boss of x" is the k-th ancestor of x in the tree rooted at the general director. That's L1 exactly: build the lifting table with −1 past the root, then take the 2ʲ jump for every set bit j of k. Only the input and output change: the bosses come as a list, and everything is 1-based.

```go
package main

import (
	"bufio"
	"fmt"
	"math/bits"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()
	var n, q int
	fmt.Fscan(in, &n, &q)
	parent := make([]int, n)
	parent[0] = -1 // the general director has no boss
	for i := 1; i < n; i++ {
		fmt.Fscan(in, &parent[i])
		parent[i]-- // 0-based
	}
	bosses := Constructor(n, parent)
	for range q {
		var x, k int
		fmt.Fscan(in, &x, &k)
		boss := bosses.GetKthAncestor(x-1, k)
		if boss >= 0 { // back to 1-based, but -1 stays -1
			boss++
		}
		fmt.Fprintln(out, boss)
	}
}

type TreeAncestor struct { // L1's type
	up [][]int // up[j][v] = the 2^j-th ancestor of v, or -1
}

func Constructor(n int, parent []int) TreeAncestor {
	levels := bits.Len(uint(n)) // 2^levels > n > any depth
	up := make([][]int, levels)
	up[0] = parent
	for j := 1; j < levels; j++ {
		up[j] = make([]int, n)
		for v, half := range up[j-1] {
			up[j][v] = -1
			if half >= 0 {
				up[j][v] = up[j-1][half]
			}
		}
	}
	return TreeAncestor{up}
}

func (t *TreeAncestor) GetKthAncestor(node int, k int) int {
	if k >= len(t.up[0]) { // deeper than any node can be
		return -1
	}
	for j := 0; k>>j > 0 && node >= 0; j++ {
		if k>>j&1 == 1 { // take the 2^j jump if bit j of k is set
			node = t.up[j][node]
		}
	}
	return node
}
```

**Complexity:** O(n log n) to build, O(log n) per query, O(n log n) memory.

**Trap:** Keep the −1 convention and stop jumping once the node is −1, or `up[j][-1]` panics. Convert to 0-based on input and back on output, but print −1 as it is, not as 0. Test k larger than x's depth (the sample's `4 3` → −1).

</details>

<details><summary>Solution 2 · CSES Planets Queries I</summary>

**Idea.** Each planet has exactly one teleport target, so "after k teleports" is the k-th step along a fixed `next` link: binary lifting works on this functional graph just as on a tree. `up[0]` is the target, and `up[j][v] = up[j − 1][up[j − 1][v]]`. Every planet has a next planet, so there's no −1 to guard, and cycles cause no trouble.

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
	var n, q int
	fmt.Fscan(in, &n, &q)
	const levels = 30 // 2^30 > 10^9 >= k
	var up [levels][]int
	up[0] = make([]int, n)
	for v := range n { // every planet has a target: no -1 anywhere
		fmt.Fscan(in, &up[0][v])
		up[0][v]--
	}
	for j := 1; j < levels; j++ {
		up[j] = make([]int, n)
		for v, half := range up[j-1] {
			up[j][v] = up[j-1][half] // 2^j steps = 2^(j-1) steps, twice
		}
	}
	for range q {
		var x, k int
		fmt.Fscan(in, &x, &k)
		x--
		for j := 0; k>>j > 0; j++ {
			if k>>j&1 == 1 { // take the 2^j jump if bit j of k is set
				x = up[j][x]
			}
		}
		fmt.Fprintln(out, x+1)
	}
}
```

**Complexity:** O(n log k) to build, O(log k) per query; 30 levels × 2·10⁵ ints ≈ 24 MB.

**Trap:** k goes up to 10⁹, not n, so the number of levels comes from k: 30 levels, since 2³⁰ > 10⁹. `32 − numberOfLeadingZeros(n)` would be too few. Test a planet that teleports to itself with k = 10⁹.

</details>

<details><summary>Solution 3 · Cycle Length Queries in a Tree</summary>

**Idea.** The tree is labelled like a heap, so the parent of v is v / 2 and no table is needed. A larger label is never shallower than a smaller one, so repeatedly halve the **larger** of the two labels until they meet (at their LCA), counting the edges. The cycle is that path plus the one new edge.

```go
func cycleLengthQueries(n int, queries [][]int) []int {
	answer := make([]int, len(queries))
	for i, q := range queries {
		a, b, edges := q[0], q[1], 0
		for a != b { // a larger label is never shallower: lift it first
			if a > b { // the parent of v is v / 2 (heap labels)
				a /= 2
			} else {
				b /= 2
			}
			edges++
		}
		answer[i] = edges + 1 // the tree path, plus the new edge that closes the cycle
	}
	return answer
}
```

**Complexity:** O(n) per query (at most 2n halvings), O(1) extra space.

**Trap:** Add 1 for the new edge: the path from 5 to 3 has 3 edges, and the answer is 4. Halve the larger label, not both at once: at different depths, halving both can skip past the LCA.

</details>

<details><summary>Solution 4 · CSES Counting Paths</summary>

**Idea.** A difference array on the tree. For a path (a, b) with LCA l, add +1 at a and at b, −1 at l, and −1 at l's parent. Then each node's answer is the sum of `diff` over its subtree. Inside the path, the two +1s reach exactly the path's nodes; l collects both, so it gives one back; above l nothing remains. Subtree sums come from adding each node into its parent in reverse BFS order.

```go
package main

import (
	"bufio"
	"fmt"
	"math/bits"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()
	var n, m int
	fmt.Fscan(in, &n, &m)
	adj := make([][]int, n)
	for range n - 1 {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1
		adj[a] = append(adj[a], b)
		adj[b] = append(adj[b], a)
	}
	order, parent, depth := rootAt0(adj)
	tree := NewLCA(parent, depth)

	diff := make([]int, n) // difference on the tree
	for range m {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1
		l := tree.lca(a, b)
		diff[a]++
		diff[b]++
		diff[l]--   // a and b both counted l: keep it once
		if l != 0 { // and stop the count above l
			diff[parent[l]]--
		}
	}
	for i := n - 1; i > 0; i-- { // reverse BFS order: children before parents
		v := order[i]
		diff[parent[v]] += diff[v] // diff[v] is now v's subtree sum
	}
	for _, x := range diff {
		fmt.Fprint(out, x, " ")
	}
	fmt.Fprintln(out)
}

// L2a's rootAt0 and LCA, unchanged.
func rootAt0(adj [][]int) (order, parent, depth []int) {
	parent, depth = make([]int, len(adj)), make([]int, len(adj))
	order = []int{0}
	for head := 0; head < len(order); head++ {
		u := order[head]
		for _, v := range adj[u] {
			if v != parent[u] {
				parent[v] = u
				depth[v] = depth[u] + 1
				order = append(order, v)
			}
		}
	}
	return order, parent, depth
}

type LCA struct {
	up    [][]int
	depth []int
}

func NewLCA(parent, depth []int) *LCA { // parent[root] == root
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

func (t *LCA) lift(v, k int) int { // the k-th ancestor; k <= depth[v]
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
	a = t.lift(a, t.depth[a]-t.depth[b]) // step 1: same depth
	if a == b {
		return a
	}
	for j := len(t.up) - 1; j >= 0; j-- { // step 2: the largest jumps that keep them apart
		if t.up[j][a] != t.up[j][b] {
			a, b = t.up[j][a], t.up[j][b]
		}
	}
	return t.up[0][a] // step 3
}
```

**Complexity:** O((n + m) log n) time, O(n log n) memory for the lifting table.

**Trap:** Skip the "−1 at l's parent" when l is the root. With the saturating convention `parent[0]` is 0 itself, so it would cancel the root's own count. A path from a node to itself (a = b) still counts that node once. The tree can be a path of 2·10⁵ nodes, so no recursion.

</details>

<details><summary>Solution 5 · CSES Path Queries</summary>

**Idea.** The answer for s is the sum of the values on the root-to-s path. Node u's value appears in that sum for every s in u's subtree, and the subtree is the Euler range `[tin[u], tin[u] + size[u] − 1]` (L4). So store a range add per node, and answer a query as a point read. That's a Fenwick tree over the difference array: a range add is two point adds, and a point read is a prefix sum.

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
	var n, q int
	fmt.Fscan(in, &n, &q)
	value := make([]int, n)
	for i := range value {
		fmt.Fscan(in, &value[i])
	}
	adj := make([][]int, n)
	for range n - 1 {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1
		adj[a] = append(adj[a], b)
		adj[b] = append(adj[b], a)
	}

	tin, size, parent := make([]int, n), make([]int, n), make([]int, n)
	order := []int{}
	parent[0] = -1
	stack := []int{0}
	for len(stack) > 0 { // iterative preorder (L4)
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
	for i := n - 1; i >= 0; i-- {
		u := order[i]
		size[u]++
		if parent[u] >= 0 {
			size[parent[u]] += size[u]
		}
	}

	// Point tin[v] + 1 holds the root-to-v sum. Node u's value is added to every node in its subtree:
	// a range add on [tin[u] + 1, tin[u] + size[u]], stored as a Fenwick tree over the differences.
	diff := NewFenwick(n + 1)
	addOnSubtree := func(u, delta int) {
		diff.add(tin[u]+1, delta)          // the range starts here...
		diff.add(tin[u]+size[u]+1, -delta) // ...and ends just before here
	}
	for u, x := range value {
		addOnSubtree(u, x)
	}
	for range q {
		var kind, s int
		fmt.Fscan(in, &kind, &s)
		s--
		if kind == 1 {
			var x int
			fmt.Fscan(in, &x)
			addOnSubtree(s, x-value[s]) // every root path through s changes
			value[s] = x
		} else {
			fmt.Fprintln(out, diff.prefix(tin[s]+1)) // point query = prefix of the differences
		}
	}
}

type Fenwick []int // Ch 34 §3: t[i] = sum of a(i - lowbit(i), i], 1-based

func NewFenwick(n int) Fenwick { return make(Fenwick, n+1) }

func (t Fenwick) add(i, delta int) { // a[i] += delta
	for ; i < len(t); i += i & -i {
		t[i] += delta
	}
}

func (t Fenwick) prefix(i int) int { // a[1] + ... + a[i]; prefix(0) = 0
	sum := 0
	for ; i > 0; i -= i & -i {
		sum += t[i]
	}
	return sum
}
```

**Complexity:** O((n + q) log n) time, O(n) space.

**Trap:** The roles are swapped from L4: the update is on a **range** (the subtree) and the query on a **point**. The range end `tin + size + 1` can be n + 1, so the Fenwick tree needs room for it. An update sets a value, so add `x − value[s]` and remember the new value.

</details>

---

## 8. Self-test

<details><summary>1. Why is up[j][v] = up[j − 1][up[j − 1][v]] correct, and in what order must the table be filled?</summary>

Going up 2ʲ is going up 2ʲ⁻¹ twice. Fill it level by level: level j needs only level j − 1, so the node order doesn't matter.
</details>

<details><summary>2. In the LCA walk, why take a jump only if it lands the nodes on different vertices?</summary>

A jump that lands them on the same vertex might overshoot the LCA. Taking only the "still different" jumps, largest first, adds up to exactly d − 1, which leaves both one step below the LCA.
</details>

<details><summary>3. Why does dist(a, b) subtract 2 · depth[lca]?</summary>

depth[a] + depth[b] counts the shared part of the root path, from the root down to the LCA, twice. The real path never uses it.
</details>

<details><summary>4. Why can't the root-prefix trick give the max edge weight on a path, and what replaces it?</summary>

You can't "subtract" a max. Store the max over each jump, `best[j][v]`, alongside `up[j][v]`, and combine it over the jumps of the LCA walk.
</details>

<details><summary>5. Why is a subtree a contiguous range in DFS preorder?</summary>

A DFS numbers v and then everything below v before it numbers anything outside v's subtree.
</details>

---

## 9. Exit gate

Move on when you can:

* build a lifting table and answer k-th ancestor and LCA queries from blank files in 10 minutes;
* derive the distance formula and explain when the root-prefix trick applies and when lifting aggregates are needed;
* flatten a tree with an iterative DFS and answer subtree queries with a Fenwick tree;
* solve 4 of the 5 practice problems.
