# Chapter 31 — DP V: Trees, DAGs & Rerooting

> **Part VI** · Prerequisites: Ch 19 (information flow, "return one, record another"), Ch 21 (adjacency lists, BFS), Ch 22 (DP on DAGs), Ch 27
> **Problems:** 4 worked (1 ★) · 7 practice · 2 stretch

Trees are the friendliest structure for DP. A subtree is a self-contained subproblem, and the children of a node are its "smaller instances". **Tree DP** = Ch 19's information flow + Ch 27's state: each node computes a small vector of values (one per state) from its children's vectors, in postorder. This chapter covers the three shapes interviews use (include/exclude, multi-state covering, and diameter-style combining), then **rerooting**, which computes the answer *for every node as the root* in O(n) instead of O(n²).

DP on general DAGs is Ch 22 §4. Everything there applies here too, because a rooted tree is a DAG.

---

## 0. From zero: tree DP on general trees, without deep recursion

Binary trees come as `TreeNode` objects, and recursion is natural (Ch 19). **General trees usually come as an edge list or a parent array**, with n up to 10⁵. Recursing on a path-shaped tree of that size works in Go, whose stack grows, but it would crash in Java or Python (Ch 3 §16). The loop version below is safe in every language, and rerooting (§5) needs its order anyway:

1. **Root the tree** (usually at vertex 0) with a BFS, recording each vertex's `parent` and the **BFS order**.
2. In BFS order, every vertex comes **after its parent**. So iterating the order **backwards** processes every child before its parent, which is all a postorder DP needs. Iterating it **forwards** processes parents first, which top-down passes need (§5).

```go
// Roots the tree at 0. Returns the vertices in BFS order, and each vertex's parent (parent[0] = -1).
func bfsOrder(adj [][]int) (order, parent []int) {
	parent = make([]int, len(adj))
	parent[0] = -1
	order = []int{0}
	for head := 0; head < len(order); head++ { // order doubles as the BFS queue
		u := order[head]
		for _, v := range adj[u] {
			if v != parent[u] { // in a tree, the parent is the only neighbour already seen
				parent[v] = u
				order = append(order, v)
			}
		}
	}
	return order, parent
}
```

---

## 1. Attempt first ★

> **[House Robber III](https://leetcode.com/problems/house-robber-iii/) (25 minutes).** The houses form a binary tree, and robbing two directly linked houses alerts the police. Return the most money you can rob.

---

## 2. Include or exclude: two values per node

### Worked R1 · [House Robber III](https://leetcode.com/problems/house-robber-iii/) ★

The Ch 27 state "`best[i]` for the first i houses" becomes "the best for **this subtree**". One value isn't enough, though. Whether a node can be robbed depends on whether its **children** were, so return **two** values:

> `robbed` = the best for the subtree **with** this node robbed (so both children must be skipped);
> `skipped` = the best **without** this node (each child is free to be robbed or not).

```go
func rob(root *TreeNode) int {
	robbed, skipped := robOrSkip(root)
	return max(robbed, skipped)
}

// Returns the best total if this node is robbed, and if it isn't.
func robOrSkip(node *TreeNode) (robbed, skipped int) {
	if node == nil {
		return 0, 0
	}
	leftRobbed, leftSkipped := robOrSkip(node.Left)
	rightRobbed, rightSkipped := robOrSkip(node.Right)
	robbed = node.Val + leftSkipped + rightSkipped                          // children must be skipped
	skipped = max(leftRobbed, leftSkipped) + max(rightRobbed, rightSkipped) // children are free
	return robbed, skipped
}
```

That's O(n). **This is the maximum-weight independent set on a tree**, a problem that's NP-hard on general graphs but linear on trees, because the subtrees of different children never interact. CSES Tree Matching (practice) is the same idea with "is this node matched to one of its children?" as the state.

---

## 3. More than two states: covering

### Worked R2 · [Binary Tree Cameras](https://leetcode.com/problems/binary-tree-cameras/)

> A camera at a node covers the node itself, its parent and its children. Return the fewest cameras that cover every node.

Each node ends in one of three states, from its parent's point of view:

| State | Meaning | What the parent must do |
| :--- | :--- | :--- |
| `HAS_CAMERA` | A camera here | Nothing; and the parent is covered |
| `COVERED` | No camera, but a child's camera covers it | Nothing |
| `NOT_COVERED` | Nobody covers it yet | **The parent must have a camera** |

**Decide each node from its children's states, as late as possible:**
* if any child is `NOT_COVERED`, this node **must** hold a camera;
* otherwise, if any child has a camera, this node is `COVERED`;
* otherwise, leave it `NOT_COVERED` and let its parent cover it.

**Why "as late as possible" is optimal (exchange):** a camera placed one level higher covers a superset of the useful nodes. Take an optimal solution with a camera on a leaf: moving it to the leaf's parent still covers the leaf, and it also covers the parent's parent and the leaf's siblings. So cameras on parents of uncovered nodes are never worse.

```go
const (
	notCovered = iota
	covered
	hasCamera
)

func minCameraCover(root *TreeNode) int {
	cameras := 0
	var state func(node *TreeNode) int
	state = func(node *TreeNode) int {
		if node == nil { // an empty child needs nothing and offers nothing
			return covered
		}
		left, right := state(node.Left), state(node.Right)
		if left == notCovered || right == notCovered { // a child depends on us
			cameras++
			return hasCamera
		}
		if left == hasCamera || right == hasCamera {
			return covered
		}
		return notCovered // leave it to our parent: higher cameras cover more
	}
	if state(root) == notCovered { // there's nobody above to cover the root
		cameras++
	}
	return cameras
}
```

That's O(n). It's a tree DP whose transitions became deterministic because the exchange argument settled every choice in advance. When no such argument exists, keep all three states as *costs*, `best[node][state]`, and take minimums, which is the general version that Maximum Sum BST (practice) needs.

---

## 4. Combining children: diameter-style DP on general trees

### Worked R3 · [Longest Path With Different Adjacent Characters](https://leetcode.com/problems/longest-path-with-different-adjacent-characters/)

> A tree is given as a parent array, with a letter on each node. Return the length (in nodes) of the longest path on which no two adjacent nodes have the same letter.

This is Ch 19's diameter on a **general tree, with a condition**:
* **Return** (to the parent): the longest valid **downward** chain starting at v, which is 1 + the longest child chain whose child letter differs from v's.
* **Record:** the best path whose highest node is v, which is 1 + the **two** longest such child chains.

Keep the top two child values per node, and process children before parents in reverse BFS order:

```go
func longestPath(parent []int, s string) int {
	n := len(parent)
	children := make([][]int, n)
	for i := 1; i < n; i++ {
		children[parent[i]] = append(children[parent[i]], i)
	}
	order := []int{0} // BFS order from the root (node 0)
	for head := 0; head < len(order); head++ {
		order = append(order, children[order[head]]...)
	}
	down := make([]int, n) // longest valid downward chain from v, in nodes
	answer := 1
	for i := n - 1; i >= 0; i-- { // children before parents
		v := order[i]
		first, second := 0, 0 // the two longest usable child chains
		for _, c := range children[v] {
			if s[c] == s[v] { // the same letter can't be adjacent on the path
				continue
			}
			if down[c] > first {
				first, second = down[c], first
			} else if down[c] > second {
				second = down[c]
			}
		}
		down[v] = 1 + first                  // return: one arm
		answer = max(answer, 1+first+second) // record: both arms through v
	}
	return answer
}
```

That's O(n), with no recursion. **Keeping the top two child values** is a pattern you'll reuse whenever a path bends at a node.

---

## 5. Rerooting: the answer for every node as root

Some problems ask for a value **for every node, as if that node were the root**: the sum of distances, the farthest node, or the number of correct guesses. Recomputing a tree DP from each root costs O(n²). **Rerooting does it in O(n) with two passes:**

1. **Down pass** (children before parents): compute subtree values for one fixed root.
2. **Up pass** (parents before children): derive each child's whole-tree answer from its **parent's** whole-tree answer, adjusting for the one edge that changes direction.

### Worked R4 · [Sum of Distances in Tree](https://leetcode.com/problems/sum-of-distances-in-tree/)

> For every node, return the sum of its distances to all other nodes. (n ≤ 3·10⁴.)

**Down pass, rooted at 0:** `size[v]` = the number of nodes in v's subtree, and `sub[v]` = the sum of distances from v to the nodes **in its subtree**. Each child c contributes `sub[c] + size[c]`, because every node in c's subtree is one edge further from v than from c.

**The root's answer** is `sub[0]`, since its subtree is the whole tree.

**Up pass: moving the root from p to a child c.** The size[c] nodes in c's subtree each get **1 closer**; the other n − size[c] nodes each get **1 farther**. So

> `answer[c] = answer[p] − size[c] + (n − size[c])`.

```go
func sumOfDistancesInTree(n int, edges [][]int) []int {
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	order, parent := bfsOrder(adj) // §0, rooted at 0
	size, sub := make([]int, n), make([]int, n)
	for i := n - 1; i >= 0; i-- { // down pass: children before parents
		v, p := order[i], parent[order[i]]
		size[v]++ // v itself (its children were already added)
		if p >= 0 {
			size[p] += size[v]
			sub[p] += sub[v] + size[v] // v's whole subtree is one edge further from the parent
		}
	}
	answer := make([]int, n)
	answer[0] = sub[0]
	for _, c := range order[1:] { // up pass: parents before children
		answer[c] = answer[parent[c]] - size[c] + (n - size[c]) // re-root across the edge parent–c
	}
	return answer
}
```

That's O(n).

**The general rerooting recipe.** To move the root across an edge p – c, you need "the answer for p's side *without* c's subtree". When values combine by sums, as here, you can **subtract** c's contribution. When they combine by **max** (the farthest node), you can't subtract a max, so keep each node's **top two** child values (as in §4), or prefix and suffix maxima over its children, and use the best value that didn't come from c. Count Number of Possible Root Nodes (practice) is the sum version; CSES Tree Distances I is the max version.

---

## 6. Where tree DP breaks

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Recursion on 10⁵-node trees | Fine in Go; a stack overflow in Java or Python | The reverse-BFS-order pattern (§0) works in every language |
| Treating the undirected adjacency of a tree as directed | Revisiting the parent loops forever | Skip the parent (parent array, or a visited flag) |
| "For every root" done as n separate DPs | O(n²) | Rerooting (§5) |
| Rerooting a max-combined value by subtraction | You can't subtract a max | Top-two child values, or prefix/suffix maxima |
| The structure isn't a tree (it has cycles) | Subtrees aren't independent | Graph techniques, or collapse the SCCs and use DAG DP (Ch 25) |

---

## 7. Recognition

**Signals:**
* A tree, plus "choose nodes with constraints between neighbours" (no two adjacent, cover all) → **include/exclude** or **multi-state** tree DP.
* "The longest / best **path** in a tree with a condition" → return one arm, record two arms.
* "**For every node** as the root / as the meeting point / as the capital" → **rerooting**.
* "Moves along edges toward a root" (fuel, coins) → subtree sizes per edge.

---

## 8. Implementation traps

| Trap | Fix |
| :--- | :--- |
| A single value per node when the parent's choice needs more | Return a vector of states |
| Forgetting the root's own special case (Cameras) | Handle it after the DP finishes |
| `+1`s in the wrong place when counting nodes versus edges | Comment whether lengths count nodes or edges |
| Rerooting formulas off by the size of the moved subtree | Re-derive the "closer/farther" counts with a three-node example |
| Overflow in distance sums for large n | Fine in Go's 64-bit `int`; use a 64-bit type elsewhere |

---

## 9. Practice

1. **[Number of Nodes in the Sub-Tree With the Same Label](https://leetcode.com/problems/number-of-nodes-in-the-sub-tree-with-the-same-label/)** *(Medium)*
2. **[Minimum Fuel Cost to Report to the Capital](https://leetcode.com/problems/minimum-fuel-cost-to-report-to-the-capital/)** *(Medium)*
3. **[Most Profitable Path in a Tree](https://leetcode.com/problems/most-profitable-path-in-a-tree/)** *(Medium)*
4. **[CSES Tree Matching](https://cses.fi/problemset/task/1130)** *(Medium; stdin/stdout)*
5. **[CSES Tree Distances I](https://cses.fi/problemset/task/1132)** *(Medium; stdin/stdout)*
6. **[Maximum Sum BST in Binary Tree](https://leetcode.com/problems/maximum-sum-bst-in-binary-tree/)** *(Hard)*
7. **[Count Number of Possible Root Nodes](https://leetcode.com/problems/count-number-of-possible-root-nodes/)** *(Hard)*

**Stretch:** **[Minimize the Total Price of the Trips](https://leetcode.com/problems/minimize-the-total-price-of-the-trips/)** *(Hard)* · **[Difference Between Maximum and Minimum Price Sum](https://leetcode.com/problems/difference-between-maximum-and-minimum-price-sum/)** *(Hard)*

<details><summary>Nudges</summary>

1. Same Label: each node returns a 26-count array for its subtree; its answer is the count of its own letter.
2. Fuel Cost: the people from v's subtree all cross the edge from v to its parent, needing ⌈size[v] / seats⌉ cars.
3. Profitable Path: compute Bob's arrival time at each node on his path to 0. Alice's DFS gains the full amount, half or nothing, depending on who arrives first.
4. Tree Matching: two states, `free[v]` (v unmatched) and `matched[v]` (v matched to one child): try matching each child and pick the best gain.
5. Tree Distances I: the farthest node from each vertex. Rerooting with the top-two downward depths, or the two diameter endpoints plus two BFS runs.
6. Max Sum BST: each node returns (is this a BST, min, max, sum) and records the best sum.
7. Possible Roots: count the correct guesses for root 0, then reroot. Moving the root across the edge p–c flips only the guesses about that edge.
8. Stretch, Total Price: count how many trips pass through each node (path counting with LCA or DFS), then House Robber III on the weights count · price, halving prices for "robbed" nodes.
9. Stretch, Price Sum: for each root, (the maximum path sum from it) − its own price. Rerooting with the top-two child values.
</details>

<details><summary>Key</summary>

Same Label → subtree counts per letter · Fuel Cost → subtree sizes per edge · Profitable Path → Bob's arrival times + DFS · Tree Matching → R1 · Tree Distances I → R4 (max version) or two BFS · Max Sum BST → R2-style tuple return · Possible Roots → R4 counting correct guesses · Total Price → path counts + R1 · Price Sum → R4 with top-two children
</details>

### Solutions

Open a solution only **after** an honest attempt (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode; full programs are given where the judge reads input itself. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Number of Nodes in the Sub-Tree With the Same Label</summary>

**Idea.** Each node needs a count of every letter in its subtree, and a parent's counts are just the sum of its children's counts plus its own letter. So root the tree with §0's `bfsOrder`, walk it backwards (children first), and pass each node's 26 counts up to its parent. A node's answer is the count of its own letter.

```go
// uses bfsOrder (§0)
func countSubTrees(n int, edges [][]int, labels string) []int {
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	order, parent := bfsOrder(adj)
	count := make([][26]int, n) // count[v][c] = nodes with letter c in v's subtree
	answer := make([]int, n)
	for i := n - 1; i >= 0; i-- { // children before parents
		v := order[i]
		own := labels[v] - 'a'
		count[v][own]++ // v itself (its children were already added)
		answer[v] = count[v][own]
		if parent[v] >= 0 { // pass the counts up
			for c, x := range count[v] {
				count[parent[v]][c] += x
			}
		}
	}
	return answer
}
```

**Complexity:** O(26·n) time and space.

**Trap:** The edges are undirected and node 0 is the root, so you must root the tree first; `bfsOrder` skips the parent for you. The loop over the BFS order also avoids recursing down a 10⁵-node path.

</details>

<details><summary>Solution 2 · Minimum Fuel Cost to Report to the Capital</summary>

**Idea.** Count the fuel edge by edge. Everyone in v's subtree has to cross the edge from v to its parent, and they can all gather before crossing, so that edge needs ⌈size[v] / seats⌉ cars, each burning one litre. Subtree sizes come from the reverse-BFS pass, exactly as in R4's down pass.

```go
// uses bfsOrder (§0)
func minimumFuelCost(roads [][]int, seats int) int64 {
	n := len(roads) + 1
	adj := make([][]int, n)
	for _, r := range roads {
		adj[r[0]] = append(adj[r[0]], r[1])
		adj[r[1]] = append(adj[r[1]], r[0])
	}
	order, parent := bfsOrder(adj) // rooted at the capital, city 0
	size := make([]int, n)
	fuel := 0
	for i := n - 1; i > 0; i-- { // children before parents; the capital itself drives nowhere
		v := order[i]
		size[v]++ // the representative of v itself
		size[parent[v]] += size[v]
		fuel += (size[v] + seats - 1) / seats // ceil(size / seats) cars cross the edge v -> parent
	}
	return int64(fuel)
}
```

**Complexity:** O(n) time and space.

**Trap:** The total can pass 2·10⁹ (a path of 10⁵ cities with 1 seat needs about 5·10⁹ litres), which is why the signature returns an `int64`. Round **up**: `(size + seats − 1) / seats`. No roads at all means 0.

</details>

<details><summary>Solution 3 · Most Profitable Path in a Tree</summary>

**Idea.** Bob's route is fixed: it's the path from `bob` up to 0, so walking up the `parent` array gives his arrival time at each node on it. Alice reaches node v at time `depth[v]`. Comparing the two times tells you whether she gets all of `amount[v]`, half, or nothing. Then a top-down pass adds up her income along every root-to-leaf path.

```go
// uses bfsOrder (§0)
func mostProfitablePath(edges [][]int, bob int, amount []int) int {
	n := len(edges) + 1
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	order, parent := bfsOrder(adj)
	bobTime := make([]int, n) // when Bob reaches each node; MaxInt = never
	for v := range bobTime {
		bobTime[v] = math.MaxInt
	}
	for v, t := bob, 0; v != -1; v, t = parent[v], t+1 { // Bob walks up to 0
		bobTime[v] = t
	}
	depth, income := make([]int, n), make([]int, n) // Alice reaches v at time depth[v]
	best := math.MinInt
	for _, v := range order { // parents before children
		if v != 0 {
			depth[v] = depth[parent[v]] + 1
			income[v] = income[parent[v]]
		}
		if depth[v] < bobTime[v] { // Alice first: all of it
			income[v] += amount[v]
		} else if depth[v] == bobTime[v] { // together: share it
			income[v] += amount[v] / 2
		} // otherwise Bob already opened it: 0
		if v != 0 && len(adj[v]) == 1 { // a leaf
			best = max(best, income[v])
		}
	}
	return best
}
```

**Complexity:** O(n) time and space.

**Trap:** A leaf is a node **other than 0** with one neighbour: node 0 can have degree 1 and is still not a leaf. The answer can be negative, so start `best` at `math.MinInt`, not 0. Equal arrival times split the amount (the problem says every amount is even).

</details>

<details><summary>Solution 4 · CSES Tree Matching</summary>

**Idea.** R1's two values per node. `free[v]` = the best matching in v's subtree when v is unmatched: every child takes its better value. `matched[v]` = the best when v is matched to one child c: that child must be free, and the edge v–c adds 1. Try every child and keep the best gain.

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
	var n int
	fmt.Fscan(in, &n)
	adj := make([][]int, n)
	for range n - 1 {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1 // 1-indexed input
		adj[a] = append(adj[a], b)
		adj[b] = append(adj[b], a)
	}
	order, parent := bfsOrder(adj)
	free := make([]int, n)        // best in v's subtree with v NOT matched
	matched := make([]int, n)     // best in v's subtree with v matched to one of its children
	for i := n - 1; i >= 0; i-- { // children before parents
		v := order[i]
		sum := 0 // every child at its best
		for _, c := range adj[v] {
			if c != parent[v] {
				sum += max(free[c], matched[c])
			}
		}
		free[v] = sum
		matched[v] = math.MinInt / 2 // impossible for a leaf
		for _, c := range adj[v] {
			if c != parent[v] {
				withEdge := sum - max(free[c], matched[c]) + free[c] + 1 // c must be free; +1 for edge v-c
				matched[v] = max(matched[v], withEdge)
			}
		}
	}
	fmt.Println(max(free[0], matched[0]))
}

// §0: roots the tree at 0. Returns the BFS order and each vertex's parent.
func bfsOrder(adj [][]int) (order, parent []int) {
	parent = make([]int, len(adj))
	parent[0] = -1
	order = []int{0}
	for head := 0; head < len(order); head++ {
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

**Complexity:** O(n) time and space.

**Trap:** Up to 2·10⁵ nodes: use a buffered reader (Ch 3 §2) and the reverse-BFS loop. A leaf can't be matched downwards, so `matched` starts as "impossible" (`math.MinInt / 2`), and the `max` with `free` hides it. `n = 1` prints 0.

</details>

<details><summary>Solution 5 · CSES Tree Distances I</summary>

**Idea.** Rerooting with a max, so keep the **top two** downward arms of each node, and which child gave the best one. The down pass gives `best1[v]`, the farthest node below v. The up pass gives `out[c]`, the farthest node whose path leaves c through its parent p: one step to p, then either p's own way up or p's best arm that does **not** go back through c.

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
	var n int
	fmt.Fscan(in, &n)
	adj := make([][]int, n)
	for range n - 1 {
		var a, b int
		fmt.Fscan(in, &a, &b)
		a, b = a-1, b-1 // 1-indexed input
		adj[a] = append(adj[a], b)
		adj[b] = append(adj[b], a)
	}
	order, parent := bfsOrder(adj)
	// Down pass: the two longest downward arms of each node (in edges), and which child gave the longest.
	best1, best2, best1Child := make([]int, n), make([]int, n), make([]int, n)
	for i := n - 1; i > 0; i-- { // children before parents
		v, p := order[i], parent[order[i]]
		arm := best1[v] + 1 // p's arm through v
		if arm > best1[p] {
			best1[p], best2[p], best1Child[p] = arm, best1[p], v
		} else if arm > best2[p] {
			best2[p] = arm
		}
	}
	// Up pass: up[v] = the farthest distance from v when its first step goes to its parent.
	up := make([]int, n)
	for _, c := range order[1:] { // parents before children
		p := parent[c]
		other := best1[p] // p's best arm NOT through c
		if best1Child[p] == c {
			other = best2[p]
		}
		up[c] = 1 + max(up[p], other)
	}
	for v := range n {
		fmt.Fprint(out, max(best1[v], up[v]), " ") // farthest: down, or up through the parent
	}
	fmt.Fprintln(out)
}

// §0: roots the tree at 0. Returns the BFS order and each vertex's parent.
func bfsOrder(adj [][]int) (order, parent []int) {
	parent = make([]int, len(adj))
	parent[0] = -1
	order = []int{0}
	for head := 0; head < len(order); head++ {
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

**Complexity:** O(n) time and space.

**Trap:** You can't subtract a max, so when c gave p's best arm, use p's **second**-best arm. With no other arm, `best2` is 0, which means "stop at p", and that is correct. Write through a `bufio.Writer`: 2·10⁵ unbuffered prints are too slow.

</details>

<details><summary>Solution 6 · Maximum Sum BST in Binary Tree</summary>

**Idea.** The R2-style tuple return. Each node returns four facts about its subtree: is it a BST, its smallest value, its largest value, and its sum. A node's subtree is a BST when both children are BSTs and `left.max < val < right.min`. Every BST found records its sum.

```go
// LeetCode provides TreeNode
type info struct {
	isBST          bool
	low, high, sum int // smallest value, largest value, sum of the subtree
}

func maxSumBST(root *TreeNode) int {
	best := 0 // the empty tree is a BST with sum 0

	// Return the facts the parent needs; record the best BST sum on the way.
	var check func(node *TreeNode) info
	check = func(node *TreeNode) info {
		if node == nil {
			return info{true, math.MaxInt, math.MinInt, 0}
		}
		left, right := check(node.Left), check(node.Right)
		if !left.isBST || !right.isBST || left.high >= node.Val || node.Val >= right.low {
			return info{} // not a BST: the other fields don't matter
		}
		sum := left.sum + node.Val + right.sum
		best = max(best, sum)
		return info{true, min(left.low, node.Val), max(right.high, node.Val), sum}
	}
	check(root)
	return best
}
```

**Complexity:** O(n) time, O(height) stack.

**Trap:** An empty subtree must say "BST, min = `math.MaxInt`, max = `math.MinInt`" so that any value fits between them. Start `best` at 0: if every key is negative, the empty BST wins. Equal keys break a BST (`[2, 2]` → 2, not 4). The recursion is as deep as the tree is tall, which Go's growing stack handles.

</details>

<details><summary>Solution 7 · Count Number of Possible Root Nodes</summary>

**Idea.** R4 counting correct guesses instead of distances. Count the correct guesses for root 0 by comparing each guess with `parent[]`. Moving the root from p to its child c flips only the edge p–c: the guess "p is c's parent" stops being correct, and the guess "c is p's parent" starts being correct. Every other edge keeps its direction.

```go
// uses bfsOrder (§0)
func rootCount(edges [][]int, guesses [][]int, k int) int {
	n := len(edges) + 1
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	guessed := map[[2]int]bool{} // {u, v}: the guess "u is the parent of v"
	for _, g := range guesses {
		guessed[[2]int{g[0], g[1]}] = true
	}
	order, parent := bfsOrder(adj)
	correct := make([]int, n)     // correct[v] = correct guesses when v is the root
	for _, v := range order[1:] { // root 0: count the guesses that match parent
		if guessed[[2]int{parent[v], v}] {
			correct[0]++
		}
	}
	answer := 0
	for _, c := range order { // up pass: parents before children
		if c != 0 {
			p := parent[c]
			correct[c] = correct[p]
			if guessed[[2]int{p, c}] { // "p is c's parent" becomes wrong
				correct[c]--
			}
			if guessed[[2]int{c, p}] { // "c is p's parent" becomes right
				correct[c]++
			}
		}
		if correct[c] >= k {
			answer++
		}
	}
	return answer
}
```

**Complexity:** O(n + number of guesses) time and space.

**Trap:** A guess is a slice, which can't be a map key: store it as a `[2]int`. The key is ordered, so `(p, c)` and `(c, p)` are different guesses. `k = 0` means every node counts.

</details>

<details><summary>Solution Stretch 1 · Minimize the Total Price of the Trips</summary>

**Idea.** Two steps. First count how many trips pass through each node: for each trip, climb from the deeper end until the two ends meet (n ≤ 50, so this simple climb is enough). Then a node costs `uses · price`, and halving a set of non-adjacent nodes is exactly R1's include/exclude DP, minimising instead of maximising.

```go
// uses bfsOrder (§0)
func minimumTotalPrice(n int, edges [][]int, price []int, trips [][]int) int {
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	order, parent := bfsOrder(adj)
	depth := make([]int, n)
	for _, v := range order[1:] {
		depth[v] = depth[parent[v]] + 1
	}
	uses := make([]int, n) // how many trips pass through each node
	for _, t := range trips {
		a, b := t[0], t[1]
		for a != b { // climb the deeper end until the two ends meet
			if depth[a] < depth[b] {
				a, b = b, a
			}
			uses[a]++
			a = parent[a]
		}
		uses[a]++ // the meeting node
	}
	// House Robber III, minimising: a "halved" node forces its children to stay full price.
	halved, full := make([]int, n), make([]int, n)
	for i := n - 1; i >= 0; i-- { // children before parents
		v, p := order[i], parent[order[i]]
		halved[v] += uses[v] * price[v] / 2
		full[v] += uses[v] * price[v]
		if p >= 0 {
			halved[p] += full[v]               // parent halved: v must be full
			full[p] += min(halved[v], full[v]) // parent full: v is free to choose
		}
	}
	return min(halved[0], full[0])
}
```

**Complexity:** O(n · number of trips) for the counting, O(n) for the DP.

**Trap:** The node where the two ends meet must be counted **once**, after the loop. A trip from a node to itself still visits that node (`[0, 0]` costs `price[0]`). In the DP, the "halved" parent forces its children to `full`, not the other way round.

</details>

<details><summary>Solution Stretch 2 · Difference Between Maximum and Minimum Price Sum</summary>

**Idea.** All prices are positive, so from any root the cheapest path is the root alone, and the cost is (the best path from the root) − `price[root]`. The best path from v either goes down into its subtree (`down[v]`) or starts by stepping up to its parent (`out[v]`). That's Tree Distances I with prices in place of edge lengths: top-two child values in the down pass, and the best arm **not** through v in the up pass.

```go
// uses bfsOrder (§0)
func maxOutput(n int, edges [][]int, price []int) int64 {
	adj := make([][]int, n)
	for _, e := range edges {
		adj[e[0]] = append(adj[e[0]], e[1])
		adj[e[1]] = append(adj[e[1]], e[0])
	}
	order, parent := bfsOrder(adj)
	// Down pass: down[v] = the largest price sum of a path from v down into its subtree (v included).
	down, best1, best2 := make([]int, n), make([]int, n), make([]int, n) // best1, best2: top two child down values
	best1Child := make([]int, n)
	for i := n - 1; i >= 0; i-- { // children before parents
		v, p := order[i], parent[order[i]]
		down[v] = price[v] + best1[v]
		if p < 0 {
			continue
		}
		if down[v] > best1[p] {
			best1[p], best2[p], best1Child[p] = down[v], best1[p], v
		} else if down[v] > best2[p] {
			best2[p] = down[v]
		}
	}
	// Up pass: up[v] = the largest sum of a path that starts at v's parent and avoids v's subtree.
	up := make([]int, n)
	answer := 0
	for _, v := range order { // parents before children
		if p := parent[v]; p >= 0 {
			other := best1[p] // p's best arm NOT through v
			if best1Child[p] == v {
				other = best2[p]
			}
			up[v] = price[p] + max(up[p], other)
		}
		// Rooted at v, the cheapest path is v alone, so the cost is (the best path) - price[v].
		answer = max(answer, down[v]-price[v], up[v])
	}
	return int64(answer)
}
```

**Complexity:** O(n) time and space.

**Trap:** The sums reach 10⁵ × 10⁵ = 10¹⁰, past 32 bits, which is why the signature returns an `int64`. Don't forget the case where the best path from v goes **up** (`up[v]`): a leaf's answer comes entirely from there. A single node gives 0.

</details>

---

## 10. Self-test

<details><summary>1. Why can tree DP solve maximum independent set in O(n), when it's NP-hard on general graphs?</summary>

The subtrees of different children share no edges, so once a node's choice is fixed, its children's subproblems are independent and can be combined by simple sums.
</details>

<details><summary>2. Why is reverse BFS order a valid substitute for postorder?</summary>

In BFS order every vertex appears after its parent, so reading the order backwards visits every child before its parent, and that's the only thing the bottom-up DP needs.
</details>

<details><summary>3. Derive the rerooting formula for Sum of Distances.</summary>

Moving the root from p to c makes the size[c] nodes of c's subtree one edge closer and the other n − size[c] nodes one edge farther. So answer[c] = answer[p] − size[c] + (n − size[c]).
</details>

<details><summary>4. Why can't you reroot a "farthest distance" value by subtraction?</summary>

Max isn't invertible: removing the child that achieved the maximum doesn't tell you the next-best value. Keep the top two values (or prefix/suffix maxima).
</details>

<details><summary>5. Why place cameras as high as possible in Binary Tree Cameras?</summary>

By exchange: moving a camera from a leaf to its parent still covers the leaf and covers a superset of its other useful nodes, so it's never worse.
</details>

---

## 11. Exit gate

Move on when you can:

* root a general tree iteratively and run a bottom-up DP in reverse BFS order;
* write House Robber III and Binary Tree Cameras from blank files, with the state meanings stated;
* write the top-two-children path DP (Longest Path With Different Adjacent Characters);
* derive and code Sum of Distances by rerooting, and say how you'd handle a max-combined value;
* solve 6 of the 7 practice problems.
