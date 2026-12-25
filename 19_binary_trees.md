# Chapter 19 — Binary Trees: Information Flow

> **Part IV** · Prerequisites: Ch 6 (recursion contracts), Ch 8 (prefix + hash map), Ch 12 (stacks, queues)
> **Problems:** 10 worked (1 ★) · 11 practice · 2 stretch

Trees are the most heavily tested structure in interviews after arrays and strings. The good news is that nearly every tree problem is the **same recursion** with a different answer to one question:

> **What does each node need to know from above (passed down as a parameter), and what must it report upward (returned to its parent)?**

Get that information flow right and the code is a few lines. Get it wrong and you end up with global variables patched together until the tests pass. This chapter builds trees from zero, then trains that one question through six patterns.

---

## 0. From zero: trees and traversals

### 0.1 Vocabulary

A **tree** is a set of **nodes** connected by parent–child links. There is one **root** at the top, every other node has exactly one **parent**, and there are no cycles. In a **binary tree**, each node has at most two **children**, called left and right.

| Term | Meaning |
| :--- | :--- |
| **Leaf** | A node with no children |
| **Subtree** of v | v together with all of its descendants. It's a tree in its own right |
| **Depth** of v | The number of edges from the root down to v (the root has depth 0) |
| **Height** of v | The number of edges on the longest path from v down to a leaf (a leaf has height 0) |
| **Balanced** | (Interview meaning) for every node, the heights of its two subtrees differ by at most 1 |
| **Complete** | Every level is full except possibly the last, which fills from the left (the shape of a heap, Ch 15) |

All of these on one tree:

```text
                 8              ← root, depth 0          height of 8 = 3 (the path 8 → 3 → 6 → 4)
              /     \
             3       10         ← depth 1                 the parent of 6 is 3; the children of 3 are 1 and 6
            / \        \
           1   6        14      ← depth 2                 leaves: 1, 4, 7, 13
              / \      /
             4   7   13         ← depth 3                 subtree of 3 = {3, 1, 6, 4, 7}
```

It is **not** balanced: at node 10, the left subtree is empty (height −1, by convention) and the right one has height 1. It's not complete either, because level 2 has a gap (10 has no left child).

**Why height matters.** The same 4 values can form a bushy tree or a path:

```text
balanced, height 2:          2              path-shaped, height 3:   1
                           /   \                                       \
                          1     3                                       2
                                 \                                       \
                                  4                                       3
                                                                           \
                                                                            4
```

A tree with n nodes has height between about log₂ n and n − 1. Every algorithm in this chapter costs O(n) time, but **recursion depth and stack space are O(height)**, and a path-shaped tree of 10⁵ nodes makes that 10⁵.

The defining fact: **a binary tree is either empty, or a root plus a left binary tree plus a right binary tree.** That recursive definition is why recursion fits trees so naturally. The recursive contract from Ch 6 (§1) is the main tool of this whole chapter.

```go
type TreeNode struct { // LeetCode's definition
	Val   int
	Left  *TreeNode
	Right *TreeNode
}
```

### 0.2 Building a tree from LeetCode's format

LeetCode writes trees **level by level**, with `null` marking a missing child: `[3, 9, 20, null, null, 15, 7]` is root 3, with children 9 and 20, where 20 has children 15 and 7:

```text
array:  [3,   9, 20,   null, null,   15, 7]
         │    └─┬─┘    └────┬───┘    └─┬─┘
        root  3's kids  9's kids     20's kids

tree:        3
            / \
           9   20
              /  \
             15   7
```

Each non-null value consumes the next two array slots for its own children. That's why 9's two `null`s come before 20's children. In memory, every node is a separate `TreeNode` holding its value and two pointers, `Left` and `Right`, which are `nil` where there's no child, exactly like a linked list with two `Next` pointers. To test locally, you need a builder. It's a small BFS: each node waits in a queue to receive its two children from the array.

### Worked T0a *(custom)* · Build a tree, and print all four traversals

```go
const null = math.MinInt // marks a missing child in the input

func build(values ...int) *TreeNode { // build(3, 9, 20, null, null, 15, 7)
	if len(values) == 0 || values[0] == null {
		return nil
	}
	root := &TreeNode{Val: values[0]}
	waiting := []*TreeNode{root} // nodes whose children haven't been attached yet
	i := 1
	next := func() *TreeNode { // the node for values[i], or nil if it's missing
		if i >= len(values) || values[i] == null {
			i++
			return nil
		}
		node := &TreeNode{Val: values[i]}
		waiting = append(waiting, node)
		i++
		return node
	}
	for i < len(values) {
		parent := waiting[0]
		waiting = waiting[1:]
		parent.Left = next()
		parent.Right = next()
	}
	return root
}
```

The **depth-first traversals** differ only in *when* the node itself is visited relative to its subtrees:

```go
func preorder(n *TreeNode, visit func(int)) {
	if n == nil {
		return
	}
	visit(n.Val) // the node first
	preorder(n.Left, visit)
	preorder(n.Right, visit)
}

func inorder(n *TreeNode, visit func(int)) {
	if n == nil {
		return
	}
	inorder(n.Left, visit)
	visit(n.Val) // the node in the middle
	inorder(n.Right, visit)
}

func postorder(n *TreeNode, visit func(int)) {
	if n == nil {
		return
	}
	postorder(n.Left, visit)
	postorder(n.Right, visit)
	visit(n.Val) // the node last
}
```

| Order | Node visited | Natural use |
| :--- | :--- | :--- |
| **Preorder** | before its subtrees | Copying or serialising a tree (the parent must exist before its children) |
| **Inorder** | between its subtrees | Binary search trees: inorder gives sorted order (Ch 20) |
| **Postorder** | after its subtrees | Anything that needs the children's answers first: heights, sums, deletion |
| **Level order** | level by level, using a queue | Anything about depth or levels; shortest paths (Ch 21) |

On the tree from §0.2 (3; children 9 and 20; 20's children 15 and 7):

```text
preorder   (node, left, right):   3  9  20 15 7
inorder    (left, node, right):   9  3  15 20 7
postorder  (left, right, node):   9  15 7  20 3
level order:                      [3]  [9, 20]  [15, 7]
```

A way to check them by hand: walk round the outside of the tree, starting left of the root, keeping the tree on your right. Preorder lists each node when you pass its **left** side, inorder when you pass **underneath** it, and postorder when you pass its **right** side.

**Common misconceptions:**

| Belief | Reality |
| :--- | :--- |
| "A binary tree's height is O(log n)" | Only if it's balanced. In general, height ≤ n − 1 |
| "Inorder of any binary tree is sorted" | Only for a binary **search** tree (Ch 20) |
| "One traversal determines the tree" | Not in general: you need two, e.g. preorder + inorder (Construct Binary Tree, §4), or a format with nulls marked |
| "Depth and height are the same thing" | Depth is measured from the root down to the node; height from the node down to its deepest leaf |
| "Recursion on trees is always safe" | Depth = height, so a path-shaped tree of 10⁵ nodes crashes Java or Python. Go's growing stack copes, using O(height) memory (Ch 3 §16) |

**Iteratively,** with an explicit stack (interviewers ask for this version directly, and languages with a small fixed stack need it for a path-shaped tree of 10⁵ nodes):

```go
func preorderIterative(root *TreeNode) []int {
	out := []int{}
	stack := []*TreeNode{root}
	for len(stack) > 0 {
		node := stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		if node == nil {
			continue
		}
		out = append(out, node.Val)
		stack = append(stack, node.Right, node.Left) // Right goes in first, so it's popped after the whole left subtree
	}
	return out
}
```

Inorder done iteratively is a practice problem: walk left, pushing each node; pop, visit, then go right. **Every traversal visits each node once: O(n) time, O(height) space.**

### Worked T0b · [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

> Return the node values level by level, as a list of lists.

A queue processes nodes in the order they were discovered: first the root, then its children, then theirs. The one trick is knowing where each level ends: **at the start of a level, the queue holds exactly that level's nodes**, so take the whole queue as one level, and collect the children in a new one.

```go
func levelOrder(root *TreeNode) [][]int {
	levels := [][]int{}
	queue := []*TreeNode{}
	if root != nil {
		queue = append(queue, root)
	}
	for len(queue) > 0 {
		level := []int{}
		next := []*TreeNode{}        // the nodes of the next level
		for _, node := range queue { // queue holds exactly the current level
			level = append(level, node.Val)
			if node.Left != nil {
				next = append(next, node.Left)
			}
			if node.Right != nil {
				next = append(next, node.Right)
			}
		}
		levels = append(levels, level)
		queue = next
	}
	return levels
}
```

---

## 1. Information flow: down as parameters, up as returns

### Worked T1 · [Maximum Depth of Binary Tree, both ways](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

**Bottom-up** (information flows **up**). Contract: *"`depth(node)` returns the number of nodes on the longest path from node down to a leaf"*. A node needs its children's answers, so it's a postorder computation.

```go
func maxDepth(node *TreeNode) int {
	if node == nil {
		return 0
	}
	return 1 + max(maxDepth(node.Left), maxDepth(node.Right))
}
```

**Top-down** (information flows **down**). Pass each node its own depth as a parameter, and record the best depth seen at any node:

```go
func maxDepth(root *TreeNode) int {
	deepest := 0
	var visit func(node *TreeNode, depth int) // depth = number of nodes from the root to here
	visit = func(node *TreeNode, depth int) {
		if node == nil {
			return
		}
		deepest = max(deepest, depth)
		visit(node.Left, depth+1)
		visit(node.Right, depth+1)
	}
	visit(root, 1)
	return deepest
}
```

**How to choose.** Ask what each node needs:
* information about its **ancestors** (the path so far, a running maximum, bounds) → **pass it down** as a parameter;
* information about its **descendants** (height, sum, whether the subtree is balanced) → **return it up**.

Many problems need both: Count Good Nodes (practice) passes "the largest value on the path so far" down. And when a node needs to return *more than one* thing, return a small object or array. Balanced Binary Tree (practice) returns the height, using −1 to mean "unbalanced".

---

## 2. Return one thing, record another

The most important pattern for hard tree problems. **The value a node *returns* to its parent is not always the answer to the problem.** It's whatever the *parent* needs. The answer is recorded separately, as a running best, at the node where it's naturally complete.

### Worked T2a · [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)

> Return the number of edges on the longest path between any two nodes. The path need not pass through the root.

Every path has a single **highest node** (the one closest to the root). At that node, the path goes down the left side and down the right side. So:

* the longest path whose highest node is v has `height(v.left) + height(v.right)` edges, counting each side as "nodes on the way down";
* **return** each node's height (the parent needs it); **record** the best left + right seen anywhere.

```go
func diameterOfBinaryTree(root *TreeNode) int {
	diameter := 0

	// Returns the number of nodes on the longest downward path starting at node.
	var height func(node *TreeNode) int
	height = func(node *TreeNode) int {
		if node == nil {
			return 0
		}
		left, right := height(node.Left), height(node.Right)
		diameter = max(diameter, left+right) // edges in the longest path whose highest node is this one
		return 1 + max(left, right)
	}
	height(root)
	return diameter
}
```

### Worked T2b · [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) ★

> **Attempt first (30 minutes).** Node values may be negative. A path is any sequence of nodes connected by edges, each node used at most once, with at least one node. Return the maximum sum of any path.

Apply the same split:
* **Return:** the best sum of a path that **starts at this node and goes down**, because that's what a parent can extend. It can continue along only *one* side; a path that used both sides would branch at this node, and the parent couldn't attach to it.
* **Record:** the best path whose **highest node is this one**: `val + (best down on the left) + (best down on the right)`.
* **Negative branches:** a branch with a negative best-downward sum is better left off, so clamp each side at 0.

```go
func maxPathSum(root *TreeNode) int {
	best := math.MinInt // at least one node: the answer can be negative

	// Returns the best sum of a path that starts at node and goes downward (possibly just node).
	var down func(node *TreeNode) int
	down = func(node *TreeNode) int {
		if node == nil {
			return 0
		}
		left := max(0, down(node.Left)) // a negative branch contributes nothing
		right := max(0, down(node.Right))
		best = max(best, node.Val+left+right) // the best path whose highest node is this one
		return node.Val + max(left, right)    // a parent can use only one side
	}
	down(root)
	return best
}
```

**Why this considers every path:** every path has exactly one highest node, and the recursion visits every node as a candidate highest node, with the best possible extensions on each side.

**The reset matters on LeetCode:** set `best` inside the public method. Instance fields are fresh per test case, but resetting them is the habit that keeps you safe if the same object is ever reused (Ch 3 §7).

---

## 3. Searching a tree: the lowest common ancestor

### Worked T3 · [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)

> Given two nodes p and q in a binary tree, return their **lowest common ancestor**: the deepest node that has both p and q in its subtree (a node counts as its own ancestor).

**Contract:** `lca(node)` returns
* `nil` if neither p nor q is in node's subtree;
* p or q, if exactly one of them is in it;
* the LCA, if both are.

```go
func lowestCommonAncestor(node, p, q *TreeNode) *TreeNode {
	if node == nil || node == p || node == q { // found one (or nothing); no need to look below
		return node
	}
	left := lowestCommonAncestor(node.Left, p, q)
	right := lowestCommonAncestor(node.Right, p, q)
	if left != nil && right != nil { // one on each side: node is the LCA
		return node
	}
	if left != nil { // everything found is on one side
		return left
	}
	return right
}
```

**Why returning early at p (or q) is right:** if the other node is somewhere below p, then p *is* the LCA. If it's elsewhere, some ancestor will receive p from one side and the other node from the other side, and return itself. This relies on both nodes being in the tree, which the problem guarantees. O(n). In a BST you can steer instead of searching both sides (Ch 20), and for many LCA queries on one tree there's binary lifting (Ch 36).

---

## 4. Building trees from traversals, and serialising them

### Worked T4a · [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/)

> Rebuild a tree (with distinct values) from its preorder and inorder sequences.

* **Preorder starts with the root.**
* **In the inorder sequence, the root splits** the values into its left subtree (before it) and its right subtree (after it). So the left subtree has `rootIndexInInorder − inStart` nodes.
* The same two facts hold for each subtree, so recurse.

Use a map from value to inorder index so each lookup is O(1), and a single moving pointer into preorder:

```go
func buildTree(preorder []int, inorder []int) *TreeNode {
	inorderIndex := map[int]int{}
	for i, x := range inorder {
		inorderIndex[x] = i
	}
	pre := 0 // the next preorder index to use

	// Builds the subtree whose values occupy inorder[lo:hi].
	var build func(lo, hi int) *TreeNode
	build = func(lo, hi int) *TreeNode {
		if lo == hi {
			return nil
		}
		root := &TreeNode{Val: preorder[pre]} // preorder visits the root first
		pre++
		mid := inorderIndex[root.Val]
		root.Left = build(lo, mid) // inorder[lo:mid] is the left subtree, built next in preorder
		root.Right = build(mid+1, hi)
		return root
	}
	return build(0, len(inorder))
}
```

Why can a single moving `pre` pointer work? Preorder lists the entire left subtree before the right subtree, and the recursion builds the left subtree before the right one, consuming preorder in exactly that order. **O(n).**

### Worked T4b · [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/)

> Convert a tree to a string and back.

Preorder alone doesn't determine a tree, because many shapes share it. **Preorder with explicit null markers does.** Every node is followed by its complete left subtree, then its complete right subtree, and the markers say exactly where each one ends.

```go
type Codec struct{}

func Constructor() Codec { return Codec{} }

func (c *Codec) serialize(root *TreeNode) string {
	tokens := []string{}
	var write func(node *TreeNode)
	write = func(node *TreeNode) {
		if node == nil {
			tokens = append(tokens, "#")
			return
		}
		tokens = append(tokens, strconv.Itoa(node.Val))
		write(node.Left)
		write(node.Right)
	}
	write(root)
	return strings.Join(tokens, ",")
}

func (c *Codec) deserialize(data string) *TreeNode {
	tokens := strings.Split(data, ",")
	// Reads one complete subtree from the front of tokens: the mirror image of write().
	var read func() *TreeNode
	read = func() *TreeNode {
		t := tokens[0]
		tokens = tokens[1:]
		if t == "#" {
			return nil
		}
		val, _ := strconv.Atoi(t)
		left := read()
		right := read()
		return &TreeNode{val, left, right}
	}
	return read()
}
```

`deserialize` mirrors `serialize` exactly, which is the easiest way to keep them consistent. Both are O(n). (`split(",")` drops the trailing empty string, as Ch 3 §6 noted.)

---

## 5. State along the root-to-node path

### Worked T5 · [Path Sum III](https://leetcode.com/problems/path-sum-iii/)

> Count the paths that go **downward** (parent to child, starting and ending anywhere) and sum to `targetSum`.

A downward path ending at node v is a contiguous piece of the **root-to-v path**. That's Ch 8's "pair of prefixes", with the array replaced by the current root-to-node path. Keep a hash map of the prefix sums *on the current path*:
* entering a node: count the earlier prefixes equal to `current − target`, then add `current` to the map;
* **leaving a node: remove it again**. This is backtracking (Ch 6 §2), so sibling subtrees don't see each other's prefixes.

```go
func pathSum(root *TreeNode, targetSum int) int {
	prefixCount := map[int]int{0: 1} // the empty prefix, above the root

	// Paths ending in node's subtree; `above` is the sum from the root down to node's parent.
	var count func(node *TreeNode, above int) int
	count = func(node *TreeNode, above int) int {
		if node == nil {
			return 0
		}
		current := above + node.Val
		paths := prefixCount[current-targetSum] // paths ending exactly here
		prefixCount[current]++
		paths += count(node.Left, current) + count(node.Right, current)
		prefixCount[current]-- // undo: we're leaving this path
		return paths
	}
	return count(root, 0)
}
```

O(n) instead of O(n²). The prefix sums can reach 10⁹ × a thousand nodes, which needs 64 bits: fine for Go's `int`, a classic bug in Java and C++.

---

## 6. Levels

### Worked T6 · [Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)

> Return the values visible from the right side: the last node of each level.

The level-order loop of T0b records each level's last node. Alternatively, run a DFS that visits **right before left** and records the first node seen at each new depth:

```go
func rightSideView(root *TreeNode) []int {
	view := []int{}
	var see func(node *TreeNode, depth int)
	see = func(node *TreeNode, depth int) {
		if node == nil {
			return
		}
		if depth == len(view) { // the first node reached at this depth is the rightmost
			view = append(view, node.Val)
		}
		see(node.Right, depth+1)
		see(node.Left, depth+1)
	}
	see(root, 0)
	return view
}
```

Zigzag order, maximum width and vertical order (all in the practice set) are level-order variations. Maximum Width numbers the nodes like a heap (children of i at 2i and 2i + 1), which overflows on deep trees unless you **renumber relative to each level's first index**.

---

## 7. Where tree recursion breaks

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| A skewed tree with 10⁵ nodes | The recursion is 10⁵ deep: slow but safe in Go, a crash in Java or Python | An explicit stack (§0.2) if memory is tight |
| A node needs information from its **parent's side**, not just its subtree | One pass can't see it | Two passes (down, then up), i.e. *rerooting* (Ch 31); or convert the tree to a graph |
| Distances that go up *and* down ("all nodes at distance k from a target") | Parent links aren't stored | Record each node's parent, then BFS as if it were a graph (Ch 21; practice) |
| Global fields carried across calls | Wrong answers on reuse | Reset them in the public method, or return tuples |
| Many LCA queries on the same tree | O(n) per query | Binary lifting, O(log n) per query (Ch 36) |

---

## 8. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| A path must go from the root to a leaf | Top-down running sum; check at leaves (Path Sum II, with backtracking) |
| The best path where adjacent nodes differ | T2 shape, with a condition on extending (Ch 31) |
| Maximum independent set ("rob" non-adjacent nodes) | Return two values per node: with it and without it (Ch 31) |
| A binary search tree | Use the order to steer (Ch 20) |
| Build from postorder + inorder | The root is postorder's last element; build the right subtree first |

---

## 9. Recognition

**The first question for every tree problem:** *what does a node need from its children (return value), and what from its ancestors (parameter)?*

**Signals:**
* **Height, depth, balance, subtree sums** → bottom-up returns.
* **The path from the root so far** (a maximum, a sum, a string) → top-down parameters.
* **"Any path"** (diameter, maximum path sum, longest anything) → return the downward best, record the best through the node.
* **"Levels", "nearest", "row by row", "view"** → level-order BFS.
* **Two nodes and their meeting point** → LCA.
* **"Encode / decode / rebuild"** → preorder with null markers, or traversal pairs.

---

## 10. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Returning the recorded answer instead of what the parent needs | Write both down: "returns ___", "records ___" |
| Forgetting that a path can't branch | Return only one side; record both sides |
| Clamping a branch at 0 when the problem forbids empty paths | `best` starts at `math.MinInt`; clamp only the *extensions*, never the node itself |
| Not undoing path state (Path Sum III) | Remove on the way out |
| Not resetting fields between calls | Reset in the public entry point |
| 32-bit prefix sums along long paths | Go's `int` is 64-bit; use a 64-bit type elsewhere |
| Recursion depth on degenerate trees | Iterate, or bound the depth |

---

## 11. Practice

1. **[Balanced Binary Tree](https://leetcode.com/problems/balanced-binary-tree/)** *(Easy)*
2. **[Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/)** *(Easy)*
3. **[Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/)** *(Easy; iterative)*
4. **[Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)** *(Medium)*
5. **[Count Good Nodes in Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/)** *(Medium)*
6. **[Path Sum II](https://leetcode.com/problems/path-sum-ii/)** *(Medium)*
7. **[Flatten Binary Tree to Linked List](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)** *(Medium)*
8. **[Maximum Width of Binary Tree](https://leetcode.com/problems/maximum-width-of-binary-tree/)** *(Medium)*
9. **[Distribute Coins in Binary Tree](https://leetcode.com/problems/distribute-coins-in-binary-tree/)** *(Medium)*
10. **[All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/)** *(Medium)*
11. **[Vertical Order Traversal of a Binary Tree](https://leetcode.com/problems/vertical-order-traversal-of-a-binary-tree/)** *(Hard)*

**Stretch:** **[Step-By-Step Directions From a Binary Tree Node to Another](https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another/)** *(Medium)* · **[Recover a Tree From Preorder Traversal](https://leetcode.com/problems/recover-a-tree-from-preorder-traversal/)** *(Hard)*

<details><summary>Nudges</summary>

1. Balanced: return the height, or −1 if any subtree is unbalanced, so one pass does both jobs.
2. Subtree: for each node of the big tree, check "same tree". Or serialise both trees with null markers and use a substring search.
3. Iterative Inorder: push left children all the way down; pop, visit, then move to the right child.
4. Zigzag: level order, reversing every other level (or adding to the front of a deque).
5. Good Nodes: pass down the maximum value on the path so far.
6. Path Sum II: top-down sum plus a path list, with backtracking; record a copy at each matching leaf.
7. Flatten: process right, then left, then the node, keeping a `prev` pointer (reverse preorder). Or splice each left subtree between the node and its right subtree.
8. Width: level order with heap-style indices; subtract each level's first index before computing children's indices.
9. Coins: return each subtree's excess (coins − nodes). Every coin crossing an edge costs one move, so add |excess| for each child edge.
10. Distance K: record parent pointers (one DFS), then BFS from the target, treating the tree as an undirected graph.
11. Vertical Order: traverse recording (column, row, value), then sort by column, then row, then value.
12. Stretch, Directions: find the root-to-start and root-to-dest paths as strings of L/R; strip their common prefix; replace what's left of the start path with U.
13. Stretch, Recover: parse (depth, value) pairs; keep a stack of the current path, popping until its size equals the depth.
</details>

<details><summary>Key</summary>

Balanced → T2 (height, or −1) · Subtree → T3-style search / serialisation · Iterative Inorder → explicit stack · Zigzag → T6 · Good Nodes → T1 top-down maximum · Path Sum II → T5 with backtracking · Flatten → reverse preorder or T2 · Max Width → T6 with normalised indices · Distribute Coins → T2 (excess flows through edges) · Distance K → tree to graph + BFS · Vertical Order → traversal + sort · Directions → T3 + path strings · Recover → stack by depth
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Balanced Binary Tree</summary>

**Idea.** T2's "return one thing" idea. A node needs both children's heights to judge itself, so compute heights bottom-up. Use −1 as a second meaning of the return value: "something below is unbalanced". Then one pass both measures and checks, and a failure travels straight up to the root.

```go
// LeetCode provides TreeNode
func isBalanced(root *TreeNode) bool { return height(root) != -1 }

// Returns the subtree's height in nodes, or -1 if any subtree inside it is unbalanced.
func height(node *TreeNode) int {
	if node == nil {
		return 0
	}
	left := height(node.Left)
	if left == -1 { // pass the failure straight up
		return -1
	}
	right := height(node.Right)
	if right == -1 {
		return -1
	}
	if left-right > 1 || right-left > 1 { // unbalanced right here
		return -1
	}
	return 1 + max(left, right)
}
```

**Complexity:** O(n) time, O(height) stack.

**Trap:** Checking `|height(left) − height(right)| ≤ 1` at the root only is not enough: every node must pass. Calling a separate `height()` at every node is correct but O(n²) on a path-shaped tree. Test the empty tree (balanced) and `[1,2,2,3,null,null,3,4,null,null,4]`, where the root is fine but its children are not.

</details>

<details><summary>Solution 2 · Subtree of Another Tree</summary>

**Idea.** Search the big tree (T3-style): at each node, ask whether an exact copy of `subRoot` starts there, using a `sameTree` check that compares values and shape together. If not, search the left and right subtrees. `sameTree` treats two `nil`s as equal and one `nil` as a mismatch.

```go
// LeetCode provides TreeNode
func isSubtree(root *TreeNode, subRoot *TreeNode) bool {
	if root == nil { // searched past a leaf: not found here
		return false
	}
	return sameTree(root, subRoot) || // the copy starts at this node
		isSubtree(root.Left, subRoot) || isSubtree(root.Right, subRoot)
}

func sameTree(a, b *TreeNode) bool {
	if a == nil || b == nil { // both empty, or the shapes differ
		return a == b
	}
	return a.Val == b.Val && sameTree(a.Left, b.Left) && sameTree(a.Right, b.Right)
}
```

**Complexity:** O(m · n) time in the worst case (m, n = the two sizes), O(height) stack.

**Trap:** A subtree must match all the way down to the leaves: in `[3,4,5,1,2,null,null,null,null,0]`, node 4 has an extra child 0, so `[4,1,2]` is **not** a subtree. The `root == nil` check must come first, or `root.Left` panics.

</details>

<details><summary>Solution 3 · Binary Tree Inorder Traversal (iterative)</summary>

**Idea.** The stack holds the path of nodes whose left subtree is still being visited. Walk left as far as possible, pushing each node. Pop one: its left subtree is finished, so visit it, then move to its right child and repeat. This is exactly what the recursion does, with the call stack made explicit.

```go
// LeetCode provides TreeNode
func inorderTraversal(root *TreeNode) []int {
	out := []int{}
	stack := []*TreeNode{}
	node := root
	for node != nil || len(stack) > 0 {
		for node != nil { // walk left as far as possible, saving the path
			stack = append(stack, node)
			node = node.Left
		}
		node = stack[len(stack)-1] // its whole left subtree is done
		stack = stack[:len(stack)-1]
		out = append(out, node.Val) // visit it
		node = node.Right           // then do its right subtree the same way
	}
	return out
}
```

**Complexity:** O(n) time, O(height) space.

**Trap:** The loop condition is `node != nil || len(stack) > 0`: after visiting a node with no right child, `node` is `nil` but the stack still holds ancestors. Test the empty tree and `[1,null,2,3]` → `[1,3,2]`.

</details>

<details><summary>Solution 4 · Binary Tree Zigzag Level Order Traversal</summary>

**Idea.** T0b's level-order loop, unchanged. The only extra is the direction: read every level left to right, and reverse the values of every second level. The children are still queued left then right, so the next level is read in normal order.

```go
// LeetCode provides TreeNode
func zigzagLevelOrder(root *TreeNode) [][]int {
	levels := [][]int{}
	queue := []*TreeNode{}
	if root != nil {
		queue = append(queue, root)
	}
	for len(queue) > 0 {
		level := []int{}
		next := []*TreeNode{}
		for _, node := range queue { // the nodes of the current level
			level = append(level, node.Val)
			if node.Left != nil {
				next = append(next, node.Left)
			}
			if node.Right != nil {
				next = append(next, node.Right)
			}
		}
		if len(levels)%2 == 1 { // every second level is read right to left
			slices.Reverse(level)
		}
		levels = append(levels, level)
		queue = next
	}
	return levels
}
```

**Complexity:** O(n) time, O(width) space for the queue.

**Trap:** Don't change the order in which children are queued. Reversing that makes the levels after it wrong. Only the order of the output list changes. Test the empty tree and a tree whose levels have different sizes.

</details>

<details><summary>Solution 5 · Count Good Nodes in Binary Tree</summary>

**Idea.** Information flows **down** (T1 top-down). A node is good if no value on the path above it is bigger, so each node needs only one number from its ancestors: the largest value on the path so far. Pass it down as a parameter, updated with the node's own value.

```go
// LeetCode provides TreeNode
func goodNodes(root *TreeNode) int { return count(root, math.MinInt) }

// Good nodes in node's subtree; maxAbove = the largest value on the path from the root to node's parent.
func count(node *TreeNode, maxAbove int) int {
	if node == nil {
		return 0
	}
	good := 0
	if node.Val >= maxAbove { // nothing above it is bigger
		good = 1
	}
	maxHere := max(maxAbove, node.Val) // passed down to the children
	return good + count(node.Left, maxHere) + count(node.Right, maxHere)
}
```

**Complexity:** O(n) time, O(height) stack.

**Trap:** Start with `math.MinInt` (or the root's own value), so the root always counts. Use `>=`, not `>`: a node equal to the path maximum is still good. Test `[3,3,null,4,2]` → 3.

</details>

<details><summary>Solution 6 · Path Sum II</summary>

**Idea.** T5's path state with backtracking. Pass the remaining sum down and keep one shared `path` list: add the node on the way in and remove it on the way out. At a **leaf** whose remaining sum is 0, save a copy of the path.

```go
// LeetCode provides TreeNode
func pathSum(root *TreeNode, targetSum int) [][]int {
	result := [][]int{}
	path := []int{} // the values from the root down to the current node's parent

	// remaining = targetSum minus the values in path.
	var walk func(node *TreeNode, remaining int)
	walk = func(node *TreeNode, remaining int) {
		if node == nil {
			return
		}
		path = append(path, node.Val)
		remaining -= node.Val
		if node.Left == nil && node.Right == nil && remaining == 0 {
			result = append(result, slices.Clone(path)) // a copy: path keeps changing
		}
		walk(node.Left, remaining)
		walk(node.Right, remaining)
		path = path[:len(path)-1] // backtrack: leaving this node
	}
	walk(root, targetSum)
	return result
}
```

**Complexity:** O(n²) time in the worst case (copying up to n paths of length up to n), O(height) extra space.

**Trap:** Save `slices.Clone(path)`, not `path` itself: the shared array underneath is overwritten by later paths. The path must end at a leaf, so `[1,2]` with target 1 has no answer. Values can be negative, so you can't stop early when the remaining sum drops below 0.

</details>

<details><summary>Solution 7 · Flatten Binary Tree to Linked List</summary>

**Idea.** The flattened list is the preorder. Visit the nodes in **reverse** preorder (right, then left, then the node), keeping `prev` = the node visited just before, which is the node that comes right after it in preorder. Point `node.right` at `prev` and clear `node.left`. Because both subtrees are already finished, changing the node's links breaks nothing.

```go
// LeetCode provides TreeNode
func flatten(root *TreeNode) {
	var prev *TreeNode // the node that comes right after the current one in preorder

	// Visits right, then left, then the node: preorder backwards.
	var reverseWalk func(node *TreeNode)
	reverseWalk = func(node *TreeNode) {
		if node == nil {
			return
		}
		reverseWalk(node.Right)
		reverseWalk(node.Left)
		node.Right = prev // link to the next node in preorder
		node.Left = nil
		prev = node
	}
	reverseWalk(root)
}
```

**Complexity:** O(n) time, O(height) stack.

**Trap:** In normal preorder you would overwrite `node.Right` before visiting it, and lose that subtree. That's why the walk runs backwards. Clear `node.Left` too: the problem requires every left pointer to be `nil`.

</details>

<details><summary>Solution 8 · Maximum Width of Binary Tree</summary>

**Idea.** T6's level order, with heap numbering: the children of index `i` get `2i` and `2i + 1`. A level's width is `last − first + 1`, counting the gaps. At the start of each level, subtract the level's first index from every index, so the numbers start again from 0.

```go
// LeetCode provides TreeNode
func widthOfBinaryTree(root *TreeNode) int {
	type item struct {
		node  *TreeNode
		index int
	}
	best := 0
	queue := []item{{root, 0}}
	for len(queue) > 0 {
		first, last := queue[0].index, queue[len(queue)-1].index // the ends of this level
		best = max(best, last-first+1)
		next := []item{}
		for _, it := range queue {
			index := it.index - first // renumber so this level starts at 0
			if it.node.Left != nil {
				next = append(next, item{it.node.Left, 2 * index})
			}
			if it.node.Right != nil {
				next = append(next, item{it.node.Right, 2*index + 1})
			}
		}
		queue = next
	}
	return best
}
```

**Complexity:** O(n) time, O(width) space.

**Trap:** Without renumbering, each level doubles the indices, and a path that keeps going right for 64 levels overflows even a 64-bit `int`. After renumbering, the indices stay below the width, which the problem guarantees fits in 32 bits. Test a long left path with two leaves at the bottom: the width is 2.

</details>

<details><summary>Solution 9 · Distribute Coins in Binary Tree</summary>

**Idea.** T2's split. **Return** each subtree's excess, coins − nodes: that many coins must cross the edge to the parent (a negative excess means coins flow in). **Record** the moves: every coin that crosses an edge costs one move, and no coin ever needs to cross an edge twice, so add `|excess|` for each child edge.

```go
// LeetCode provides TreeNode
func distributeCoins(root *TreeNode) int {
	moves := 0

	// Returns coins − nodes for node's subtree: what must cross the edge to the parent (negative = flows in).
	var excess func(node *TreeNode) int
	excess = func(node *TreeNode) int {
		if node == nil {
			return 0
		}
		left, right := excess(node.Left), excess(node.Right)
		moves += abs(left) + abs(right)    // each of those coins crosses a child edge once
		return node.Val - 1 + left + right // keep one coin here, pass the rest up
	}
	excess(root)
	return moves
}

func abs(x int) int { return max(x, -x) }
```

**Complexity:** O(n) time, O(height) stack.

**Trap:** Add the absolute value: a deficit of 2 costs 2 moves, the same as a surplus of 2. Each node keeps one coin, hence the `− 1` in `node.val − 1 + left + right`. Sample `[0,3,0]` → 3: two coins move up to the root, and one of them continues down to the right child.

</details>

<details><summary>Solution 10 · All Nodes Distance K in Binary Tree</summary>

**Idea.** From the target, the answer goes **up** as well as down, and tree links only point down. So record every node's parent in one DFS, which turns the tree into an undirected graph (each node has up to three neighbours). Then BFS from the target, one level at a time, and return the level at distance k.

```go
// LeetCode provides TreeNode
func distanceK(root *TreeNode, target *TreeNode, k int) []int {
	parent := map[*TreeNode]*TreeNode{}
	var recordParents func(node, par *TreeNode)
	recordParents = func(node, par *TreeNode) {
		if node == nil {
			return
		}
		parent[node] = par
		recordParents(node.Left, node)
		recordParents(node.Right, node)
	}
	recordParents(root, nil)

	seen := map[*TreeNode]bool{target: true}
	level := []*TreeNode{target} // all nodes at the current distance
	for range k {
		next := []*TreeNode{}
		for _, node := range level {
			for _, nb := range []*TreeNode{node.Left, node.Right, parent[node]} { // the tree as an undirected graph
				if nb != nil && !seen[nb] {
					seen[nb] = true
					next = append(next, nb)
				}
			}
		}
		level = next
	}
	result := []int{}
	for _, node := range level {
		result = append(result, node.Val)
	}
	return result
}
```

**Complexity:** O(n) time and space.

**Trap:** Without the `seen` set, the BFS walks from a child to its parent and back again forever. Key the maps on the `TreeNode` objects, not their values. Test k = 0 (just the target) and a k larger than the tree's height (an empty list).

</details>

<details><summary>Solution 11 · Vertical Order Traversal of a Binary Tree</summary>

**Idea.** One traversal records every node as (column, row, value): the left child is column − 1, the right child column + 1, and both are row + 1. Sort by column, then row, then value, which is exactly the order the problem asks for. Then cut the sorted list into groups at every change of column.

```go
// LeetCode provides TreeNode
func verticalTraversal(root *TreeNode) [][]int {
	type cell struct{ col, row, val int }
	cells := []cell{}
	var collect func(node *TreeNode, row, col int)
	collect = func(node *TreeNode, row, col int) {
		if node == nil {
			return
		}
		cells = append(cells, cell{col, row, node.Val})
		collect(node.Left, row+1, col-1)
		collect(node.Right, row+1, col+1)
	}
	collect(root, 0, 0)
	slices.SortFunc(cells, func(a, b cell) int {
		return cmp.Or(cmp.Compare(a.col, b.col), // left to right,
			cmp.Compare(a.row, b.row), // then top to bottom,
			cmp.Compare(a.val, b.val)) // then smaller value first
	})
	result := [][]int{}
	for i, c := range cells {
		if i == 0 || c.col != cells[i-1].col { // a new column starts
			result = append(result, []int{})
		}
		last := len(result) - 1
		result[last] = append(result[last], c.val)
	}
	return result
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** Nodes in the same row **and** column must come out sorted by value, so a plain BFS that adds values in visiting order fails. Test `[1,2,3,4,6,5,7]`: 5 and 6 share a position, and the answer is `[[4],[2],[1,5,6],[3],[7]]`.

</details>

<details><summary>Solution Stretch 1 · Step-By-Step Directions From a Binary Tree Node to Another</summary>

**Idea.** Find the root-to-start and root-to-dest paths as strings of `L`/`R` moves, with a backtracking DFS. Their common prefix leads to the lowest common ancestor (T3). From the start, climb to the LCA with one `U` per remaining move of the start path, then follow the rest of the dest path down.

```go
// LeetCode provides TreeNode
func getDirections(root *TreeNode, startValue int, destValue int) string {
	toStart := pathTo(root, startValue) // root → start as L/R moves
	toDest := pathTo(root, destValue)   // root → dest
	common := 0                         // the shared part ends at the LCA
	for common < len(toStart) && common < len(toDest) && toStart[common] == toDest[common] {
		common++
	}
	return strings.Repeat("U", len(toStart)-common) + // climb from start up to the LCA
		string(toDest[common:]) // then walk down to dest
}

// The moves from root down to the node holding value.
func pathTo(root *TreeNode, value int) []byte {
	path := []byte{}
	var find func(node *TreeNode) bool // extends path; returns false (path unchanged) if value isn't here
	find = func(node *TreeNode) bool {
		if node == nil {
			return false
		}
		if node.Val == value {
			return true
		}
		path = append(path, 'L')
		if find(node.Left) {
			return true
		}
		path[len(path)-1] = 'R'
		if find(node.Right) {
			return true
		}
		path = path[:len(path)-1] // backtrack
		return false
	}
	find(root)
	return path
}
```

**Complexity:** O(n) time, O(n) space for the paths and the stack.

**Trap:** Only the start path turns into `U`s, and only after the common prefix is removed. Build the path in one `[]byte` that you append to and trim, not with `path + "L"` in every call, which copies the string each time. The tree can be a path of 10⁵ nodes, so the recursion can be 10⁵ deep: fine in Go, but it overflows Java's default stack (Ch 3 §16).

</details>

<details><summary>Solution Stretch 2 · Recover a Tree From Preorder Traversal</summary>

**Idea.** Parse the string into (depth, value) pairs: count the dashes, then read the digits. Keep a stack of the current root-to-node path. For each new node, pop until the stack's size equals its depth; the top is then its parent. Attach it as the left child if that slot is free, otherwise as the right child, and push it.

```go
// LeetCode provides TreeNode
func recoverFromPreorder(traversal string) *TreeNode {
	path := []*TreeNode{} // the nodes from the root down to the last one added
	i, n := 0, len(traversal)
	for i < n {
		depth := 0
		for traversal[i] == '-' {
			depth++
			i++
		}
		value := 0
		for i < n && traversal[i] != '-' {
			value = value*10 + int(traversal[i]-'0')
			i++
		}
		node := &TreeNode{Val: value}
		path = path[:depth] // climb up until the last one is the parent
		if depth > 0 {
			parent := path[depth-1]
			if parent.Left == nil { // a single child is always the left one
				parent.Left = node
			} else {
				parent.Right = node
			}
		}
		path = append(path, node)
	}
	return path[0] // the bottom of the stack is the root
}
```

**Complexity:** O(length of the string) time, O(height) space.

**Trap:** Values can have several digits (up to 10⁹), so read the whole number, not one character. A node with a single child always has it on the left, so "left if free" is safe. The root is the bottom of the stack (`path[0]`), not the top. Test `"1-401--349---90--88"` → `[1,401,null,349,88,90]`.

</details>

---

## 12. Self-test

<details><summary>1. Which traversal do you use to compute subtree heights, and why?</summary>

Postorder, because a node's height needs both children's heights first.
</details>

<details><summary>2. In Maximum Path Sum, why does the function return only one side but record both?</summary>

A path that a parent extends can't branch at this node, so it continues down one side only. The path whose highest node *is* this one can use both sides, and that's the candidate to record.
</details>

<details><summary>3. Why does the LCA recursion return a node as soon as it equals p or q?</summary>

If the other node is below it, it's the LCA. If not, an ancestor will receive it from one side and the other node from the other side, and that ancestor returns itself.
</details>

<details><summary>4. Why does preorder with null markers determine a tree uniquely, when plain preorder doesn't?</summary>

Each node is followed by its complete left subtree and then its complete right subtree, and the null markers show exactly where each one ends, so the parse is forced.
</details>

<details><summary>5. In Path Sum III, what goes wrong if you don't decrement the prefix count when leaving a node?</summary>

Prefixes from one branch stay in the map while the other branch is explored, so you count "paths" that jump between sibling subtrees.
</details>

---

## 13. Exit gate

Move on when you can:

* build a tree from LeetCode's array format and produce all four traversals, both recursively and iteratively;
* for any tree problem, state what flows down and what flows up *before* coding;
* write Maximum Path Sum, LCA, Construct from Preorder/Inorder and Serialize/Deserialize from blank files, each in under 12 minutes;
* explain the "return one, record another" split, with the diameter as your example;
* solve 9 of the 11 practice problems.
