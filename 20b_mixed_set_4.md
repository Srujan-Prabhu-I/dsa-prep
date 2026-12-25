# Mixed Set IV — after Chapter 20

> 22 problems, unlabeled, drawn from Ch 1–20

Same rules as before. Before coding, write the restatement and budget, the bottleneck, the **top two candidates with their structural reasons**, and the proof sentence. For tree problems, also write **what flows down and what flows up** (Ch 19 §1). Perform mode: Medium 25 minutes, Hard 45 minutes. The target is ≥ 70% solved and ≥ 70% chosen correctly.

---

## The set

1. [Maximum Difference Between Node and Ancestor](https://leetcode.com/problems/maximum-difference-between-node-and-ancestor/)
2. [Convert BST to Greater Tree](https://leetcode.com/problems/convert-bst-to-greater-tree/)
3. [Find Duplicate Subtrees](https://leetcode.com/problems/find-duplicate-subtrees/)
4. [Even Odd Tree](https://leetcode.com/problems/even-odd-tree/)
5. [Delete Nodes And Return Forest](https://leetcode.com/problems/delete-nodes-and-return-forest/)
6. [Pseudo-Palindromic Paths in a Binary Tree](https://leetcode.com/problems/pseudo-palindromic-paths-in-a-binary-tree/)
7. [Lowest Common Ancestor of Deepest Leaves](https://leetcode.com/problems/lowest-common-ancestor-of-deepest-leaves/)
8. [Balance a Binary Search Tree](https://leetcode.com/problems/balance-a-binary-search-tree/)
9. [Kth Largest Sum in a Binary Tree](https://leetcode.com/problems/kth-largest-sum-in-a-binary-tree/)
10. [Create Binary Tree From Descriptions](https://leetcode.com/problems/create-binary-tree-from-descriptions/)
11. [Populating Next Right Pointers in Each Node II](https://leetcode.com/problems/populating-next-right-pointers-in-each-node-ii/)
12. [Smallest String Starting From Leaf](https://leetcode.com/problems/smallest-string-starting-from-leaf/)
13. [Count Nodes Equal to Average of Subtree](https://leetcode.com/problems/count-nodes-equal-to-average-of-subtree/)
14. [Validate Binary Tree Nodes](https://leetcode.com/problems/validate-binary-tree-nodes/)
15. [Longest Univalue Path](https://leetcode.com/problems/longest-univalue-path/)
16. [Cousins in Binary Tree II](https://leetcode.com/problems/cousins-in-binary-tree-ii/)
17. [Number of Good Leaf Nodes Pairs](https://leetcode.com/problems/number-of-good-leaf-nodes-pairs/)
18. [Sum of Prefix Scores of Strings](https://leetcode.com/problems/sum-of-prefix-scores-of-strings/)
19. [Stream of Characters](https://leetcode.com/problems/stream-of-characters/)
20. [Maximum Genetic Difference Query](https://leetcode.com/problems/maximum-genetic-difference-query/)
21. [Longest Subarray With Maximum Bitwise AND](https://leetcode.com/problems/longest-subarray-with-maximum-bitwise-and/)
22. [Minimum Operations to Halve Array Sum](https://leetcode.com/problems/minimum-operations-to-halve-array-sum/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Top-down min/max along the path | 19 | Pass the path's min and max down; the answer at a leaf is max − min |
| 2 | Reverse inorder | 20 | Visit right, node, left, keeping a running sum of the larger values |
| 3 | Serialisation + hashing | 19, 7 | Serialise each subtree bottom-up; a repeated string means a duplicate |
| 4 | Level-order BFS | 19 | Check parity and strict monotonicity within each level |
| 5 | Postorder with a "delete" set | 19 | Return nil for deleted nodes; their surviving children become new roots |
| 6 | Path parity mask | 17, 19 | Toggle bit `val` down the path; at a leaf, the mask has at most one bit set |
| 7 | Bottom-up (depth, node) | 19 | Return the deepest depth and the LCA of the deepest leaves in each subtree |
| 8 | Inorder → rebuild | 20 | Inorder gives a sorted list; build from the middle (Sorted Array to BST) |
| 9 | Level sums + heap / sort | 19, 15 | Sum each level; return the k-th largest |
| 10 | Hashing child flags to find the root | 7 | Build the nodes in a map; the root is the one that's never a child |
| 11 | O(1)-space level linking | 19 | Walk the current level through its `next` pointers while building the next level with a dummy |
| 12 | DFS with path strings | 19 | Build the leaf-to-root string at each leaf; keep the smallest |
| 13 | Bottom-up (sum, count) | 19 | Return the subtree sum and size; compare the average at each node |
| 14 | In-degrees + one root + connectivity | 19 (Ch 21 preview) | Exactly one node with in-degree 0, none with in-degree > 1, and every node reachable from it |
| 15 | Return vs record | 19 | Return the longest same-value arm down; record left + right arms through the node |
| 16 | Level sums | 19 | New value = level sum − (the node and its sibling's sum), computed one level ahead |
| 17 | Bottom-up distance counts | 19 | Return the counts of leaves at each distance ≤ d; pair counts across the two children |
| 18 | Trie with prefix counts | 20 | Store how many words pass through each node; a word's score is the sum along its path |
| 19 | Reversed trie | 20 | Insert reversed words; keep a buffer of recent characters and walk the trie backwards |
| 20 | Offline DFS + binary trie with deletion | 20 | Insert the path values going down, remove them going up, answer each node's queries at the node |
| 21 | AND only shrinks | 17 | The answer is the longest run of the array's maximum value |
| 22 | Greedy max-heap | 15 | Always halve the current largest value; prove it with an exchange argument |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. Every problem here is on LeetCode: each solution is just the function (paste it in as it is), and the design problem gives the whole type. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Maximum Difference Between Node and Ancestor</summary>

**Idea.** The best pair on any root-to-leaf path is that path's largest value minus its smallest. So pass the path's min and max **down**. When the path ends (a nil child), its spread `max − min` is a candidate, and the answer is the best candidate over all paths.

```go
func maxAncestorDiff(root *TreeNode) int { return dfs(root, root.Val, root.Val) }

// lo and hi = the smallest and largest values on the path from the root down to here
func dfs(node *TreeNode, lo, hi int) int {
	if node == nil { // the path ended: its spread is the best pair on it
		return hi - lo
	}
	lo = min(lo, node.Val)
	hi = max(hi, node.Val)
	return max(dfs(node.Left, lo, hi), dfs(node.Right, lo, hi))
}
```

**Complexity:** O(n) time, O(h) stack for the recursion (h = the tree's height).

**Trap:** Comparing each node only with its parent misses ancestors further up. Test the chain `[1,null,2,null,0,3]` → 3: the best pair (3, 0) is not parent and child.

</details>

<details><summary>Solution 2 · Convert BST to Greater Tree</summary>

**Idea.** In a BST, reverse inorder (right, node, left) visits the values from largest to smallest. Keep a running total of everything visited so far. When you reach a node, every value already added is larger than it, so its new value is the total plus itself.

```go
func convertBST(root *TreeNode) *TreeNode {
	sum := 0 // total of every value visited so far: all larger than the current node
	var visit func(node *TreeNode)
	visit = func(node *TreeNode) {
		if node == nil {
			return
		}
		visit(node.Right) // larger values first
		sum += node.Val
		node.Val = sum   // itself + everything larger
		visit(node.Left) // then the smaller ones
	}
	visit(root)
	return root
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Visit the right subtree **first**. Normal inorder gives each node the sum of the smaller values instead. `sum` is a field, so it keeps growing across calls; LeetCode makes a fresh `Solution` for each test, so you don't need to reset it. Test negatives: `[-5,-3]` → `[-5,-8]`.

</details>

<details><summary>Solution 3 · Find Duplicate Subtrees</summary>

**Idea.** Describe each subtree as a string, built bottom-up: left string, right string, then the value, with `#` for an empty child. Two subtrees are identical exactly when their strings are equal. Count each string in a map, and add a node to the answer when its string is seen for the **second** time, so each shape is reported once.

```go
func findDuplicateSubtrees(root *TreeNode) []*TreeNode {
	result := []*TreeNode{}
	count := map[string]int{}

	// Returns a string that describes the subtree's shape and values exactly (postorder, "#" for nil).
	var serialize func(node *TreeNode) string
	serialize = func(node *TreeNode) string {
		if node == nil {
			return "#"
		}
		key := serialize(node.Left) + "," + serialize(node.Right) + "," + strconv.Itoa(node.Val)
		count[key]++
		if count[key] == 2 { // report each shape once: on its second sighting only
			result = append(result, node)
		}
		return key
	}
	serialize(root)
	return result
}
```

**Complexity:** O(n²) time in the worst case, because the strings can be O(n) long and they are copied as they are joined. O(n²) space for the map. That's fine for n ≤ 5000.

**Trap:** The `#` markers and the commas are what make the string unique. Without commas, values 1 and 11 next to each other read the same as 11 and 1. Without `#`, a left child and a right child give the same string. Report on `seen == 2` only, not `≥ 2`, or a shape that appears three times is reported twice.

</details>

<details><summary>Solution 4 · Even Odd Tree</summary>

**Idea.** The rules are per level, so walk the tree level by level with BFS, using the queue's size to know where each level ends. On even levels every value must be odd and strictly increasing; on odd levels every value must be even and strictly decreasing. `prev` restarts at each level.

```go
func isEvenOddTree(root *TreeNode) bool {
	level := []*TreeNode{root}
	for even := true; len(level) > 0; even = !even { // level 0 is even
		next := []*TreeNode{}
		for i, node := range level {
			if even && (node.Val%2 == 0 || i > 0 && node.Val <= level[i-1].Val) { // odd, strictly increasing
				return false
			}
			if !even && (node.Val%2 == 1 || i > 0 && node.Val >= level[i-1].Val) { // even, strictly decreasing
				return false
			}
			if node.Left != nil {
				next = append(next, node.Left)
			}
			if node.Right != nil {
				next = append(next, node.Right)
			}
		}
		level = next
	}
	return true
}
```

**Complexity:** O(n) time, O(width) space for the queue.

**Trap:** "Strictly": two equal values on one level fail, so compare with `<=` and `>=`. Reset `prev` at the start of every level, to `math.MinInt` for an increasing level and `math.MaxInt` for a decreasing one. Test `[1,4,4]` → false.

</details>

<details><summary>Solution 5 · Delete Nodes And Return Forest</summary>

**Idea.** Postorder: fix the children before the node. The helper returns what the parent should keep as its child: the node itself, or `nil` if the node is deleted. When a node is deleted, its surviving children have lost their parent, so they become new roots. At the end, the original root is a tree too if it survived.

```go
func delNodes(root *TreeNode, to_delete []int) []*TreeNode {
	deleted := map[int]bool{}
	for _, v := range to_delete {
		deleted[v] = true
	}
	forest := []*TreeNode{}

	// Returns the node to hang under the parent: the node itself, or nil if it was deleted.
	var prune func(node *TreeNode) *TreeNode
	prune = func(node *TreeNode) *TreeNode {
		if node == nil {
			return nil
		}
		node.Left = prune(node.Left) // children first (postorder)
		node.Right = prune(node.Right)
		if !deleted[node.Val] {
			return node
		}
		if node.Left != nil { // orphans become new roots
			forest = append(forest, node.Left)
		}
		if node.Right != nil {
			forest = append(forest, node.Right)
		}
		return nil // the parent's link to this node is cut
	}
	if root = prune(root); root != nil { // the original root survived: it's a tree too
		forest = append(forest, root)
	}
	return forest
}
```

**Complexity:** O(n) time, O(n) for the set and the result.

**Trap:** Cut the parent's link by assigning `node.left = prune(...)`. Just adding the children to the forest isn't enough; the old parent would still point at the deleted node. Test deleting the root (`[1,2,3]`, delete 1 → `[2]`, `[3]`) and deleting every node (empty list).

</details>

<details><summary>Solution 6 · Pseudo-Palindromic Paths in a Binary Tree</summary>

**Idea.** A sequence can be rearranged into a palindrome when at most one digit appears an odd number of times. Keep one bit per digit, and flip bit `val` going down the path: the mask holds exactly the digits with odd counts. At a leaf, check that at most one bit is set with `mask & (mask − 1) == 0`.

```go
func pseudoPalindromicPaths(root *TreeNode) int { return count(root, 0) }

// bit d of mask = 1 when digit d has appeared an odd number of times on the path so far
func count(node *TreeNode, mask int) int {
	if node == nil {
		return 0
	}
	mask ^= 1 << node.Val // flip the parity of this digit
	if node.Left == nil && node.Right == nil {
		if mask&(mask-1) == 0 { // at most one bit set: at most one odd digit
			return 1
		}
		return 0
	}
	return count(node.Left, mask) + count(node.Right, mask)
}
```

**Complexity:** O(n) time, O(h) stack. The mask is an `int` passed by value, so there's nothing to undo.

**Trap:** Count only at **leaves**, not at every node. `mask & (mask − 1)` clears the lowest set bit, so it is 0 for both "no bits" and "one bit"; both count. Test a single node `[9]` → 1 and `[1,2]` → 0.

</details>

<details><summary>Solution 7 · Lowest Common Ancestor of Deepest Leaves</summary>

**Idea.** Each subtree returns two things: its height, and the LCA of its own deepest leaves. If the left side is taller, all the deepest leaves are on the left, so pass up the left answer. If the right is taller, pass up the right one. If both are equally tall, the deepest leaves are on both sides and this node is their LCA.

```go
func lcaDeepestLeaves(root *TreeNode) *TreeNode {
	_, lca := solve(root)
	return lca
}

// Returns the height of the subtree, and the LCA of its deepest leaves.
func solve(node *TreeNode) (int, *TreeNode) {
	if node == nil {
		return 0, nil
	}
	leftDepth, leftLCA := solve(node.Left)
	rightDepth, rightLCA := solve(node.Right)
	if leftDepth > rightDepth { // deepest leaves all on the left
		return leftDepth + 1, leftLCA
	}
	if rightDepth > leftDepth { // all on the right
		return rightDepth + 1, rightLCA
	}
	return leftDepth + 1, node // on both sides: they meet here
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Computing the height again at every node is O(n²) on a chain; return the height and the node together in one pass. Test a single node (it is its own answer) and `[0,1,3,null,2]` → node 2, where the only deepest leaf is its own LCA.

</details>

<details><summary>Solution 8 · Balance a Binary Search Tree</summary>

**Idea.** Inorder of a BST gives its nodes in sorted order. Then rebuild as in Sorted Array to BST: the middle node becomes the root, and the two halves become its left and right subtrees, recursively. The two halves differ in size by at most one, so the result is balanced.

```go
func balanceBST(root *TreeNode) *TreeNode {
	sorted := []*TreeNode{} // a BST's inorder is sorted
	var inorder func(node *TreeNode)
	inorder = func(node *TreeNode) {
		if node == nil {
			return
		}
		inorder(node.Left)
		sorted = append(sorted, node)
		inorder(node.Right)
	}
	inorder(root)
	return build(sorted)
}

// The middle element becomes the root; the halves on each side become its subtrees.
func build(sorted []*TreeNode) *TreeNode {
	if len(sorted) == 0 {
		return nil
	}
	mid := (len(sorted) - 1) / 2
	node := sorted[mid] // reuse the node, just relink it
	node.Left = build(sorted[:mid])
	node.Right = build(sorted[mid+1:])
	return node
}
```

**Complexity:** O(n) time, O(n) for the list.

**Trap:** Stop at the empty slice, not at one element. The input can be a chain of 10⁴ nodes, so the inorder recursion goes 10⁴ deep, which is no problem in Go. Reusing the old nodes is fine, but every `Left`/`Right` link must be reassigned, including to `nil`.

</details>

<details><summary>Solution 9 · Kth Largest Sum in a Binary Tree</summary>

**Idea.** BFS level by level, adding each level's values. Then sort the sums in descending order and return the k-th one, or −1 if the tree has fewer than k levels.

```go
func kthLargestLevelSum(root *TreeNode, k int) int64 {
	sums := []int{}
	level := []*TreeNode{root}
	for len(level) > 0 {
		sum := 0 // up to 10^5 × 10^6: more than 32 bits
		next := []*TreeNode{}
		for _, node := range level {
			sum += node.Val
			if node.Left != nil {
				next = append(next, node.Left)
			}
			if node.Right != nil {
				next = append(next, node.Right)
			}
		}
		sums = append(sums, sum)
		level = next
	}
	if len(sums) < k { // fewer than k levels
		return -1
	}
	slices.Sort(sums)
	return int64(sums[len(sums)-k])
}
```

**Complexity:** O(n + L log L) time, where L is the number of levels; O(n) space.

**Trap:** A level can hold up to 10⁵ values of up to 10⁶ each, about 10¹¹, which is why the signature returns an `int64`. Check `len(sums) < k` before indexing. Equal sums count separately: `[5,5]` with k = 2 → 5.

</details>

<details><summary>Solution 10 · Create Binary Tree From Descriptions</summary>

**Idea.** Create each node the first time its value appears (the `get` helper), so a node mentioned in several rows is one object. Link the child on the side `isLeft` says, and remember every value that is someone's child. The root is the only value that is never a child.

```go
func createBinaryTree(descriptions [][]int) *TreeNode {
	nodes := map[int]*TreeNode{} // value → its node, created on first sight
	get := func(val int) *TreeNode {
		if nodes[val] == nil {
			nodes[val] = &TreeNode{Val: val}
		}
		return nodes[val]
	}
	isChild := map[int]bool{}
	for _, d := range descriptions {
		parent, child := get(d[0]), get(d[1])
		if d[2] == 1 {
			parent.Left = child
		} else {
			parent.Right = child
		}
		isChild[d[1]] = true
	}
	for _, d := range descriptions {
		if !isChild[d[0]] { // never anyone's child: the root
			return nodes[d[0]]
		}
	}
	return nil
}
```

**Complexity:** O(n) time and space.

**Trap:** A child can appear before its own parent's row, so you can't assume the first row holds the root. Look the nodes up in the map; creating a new `TreeNode` per row would split one node into copies. Test a single row: `[[7,3,0]]` → `[7,null,3]`.

</details>

<details><summary>Solution 11 · Populating Next Right Pointers in Each Node II</summary>

**Idea.** Use the level you've already linked to link the next one. Walk the current level through its `next` pointers. Every child you meet is appended to the next level's chain, which starts at a dummy node, so the first child needs no special case. When the walk ends, `dummy.next` is the start of the next level.

```go
// LeetCode provides Node (Val, Left, Right, Next)
func connect(root *Node) *Node {
	levelStart := root // leftmost node of the level being walked
	for levelStart != nil {
		dummy := &Node{}                                    // stands just before the next level's first node
		tail := dummy                                       // last node linked so far on the next level
		for cur := levelStart; cur != nil; cur = cur.Next { // walk this level by its Next pointers
			if cur.Left != nil {
				tail.Next = cur.Left
				tail = tail.Next
			}
			if cur.Right != nil {
				tail.Next = cur.Right
				tail = tail.Next
			}
		}
		levelStart = dummy.Next // the next level is now fully linked
	}
	return root
}
```

**Complexity:** O(n) time, O(1) extra space (no queue).

**Trap:** The tree isn't perfect, so a node may have one child or none, and a level may have gaps. Make a **fresh** dummy for each level, or the old chain stays attached. Test `[1,2,3,4,null,null,5]`, where 4 must point across the gap to 5, and the empty tree.

</details>

<details><summary>Solution 12 · Smallest String Starting From Leaf</summary>

**Idea.** DFS, keeping the root-to-node letters in a `[]byte`. At each leaf, reverse a copy to get the leaf-to-root string and keep the smallest. Remove the last letter on the way back up, so the slice always holds the current path.

```go
func smallestFromLeaf(root *TreeNode) string {
	best := ""       // smallest leaf-to-root string found so far ("" = none yet)
	path := []byte{} // root-to-node letters
	var dfs func(node *TreeNode)
	dfs = func(node *TreeNode) {
		if node == nil {
			return
		}
		path = append(path, byte('a'+node.Val))
		if node.Left == nil && node.Right == nil {
			reversed := slices.Clone(path)
			slices.Reverse(reversed) // leaf-to-root
			if candidate := string(reversed); best == "" || candidate < best {
				best = candidate
			}
		}
		dfs(node.Left)
		dfs(node.Right)
		path = path[:len(path)-1] // undo before going back up
	}
	dfs(root)
	return best
}
```

**Complexity:** O(n · h) time: each leaf builds a string of length up to h.

**Trap:** Choosing the smaller child at each step doesn't work: what decides the comparison is near the **leaf**, not the root. Compare whole strings. A shorter string that is a prefix of a longer one is smaller (`"ab" < "abc"`), and Go's `<` on strings handles that. Test `[2,2,1,null,1,0,null,0]` → `"abc"`.

</details>

<details><summary>Solution 13 · Count Nodes Equal to Average of Subtree</summary>

**Idea.** Each subtree reports its sum and its size to its parent. At each node, add up the two children's reports plus the node itself; that's exactly its own subtree's sum and size. Compare `sum / size` (integer division rounds down) with the node's value.

```go
func averageOfSubtree(root *TreeNode) int {
	count := 0
	var collect func(node *TreeNode) (sum, size int) // what each subtree reports to its parent
	collect = func(node *TreeNode) (int, int) {
		if node == nil {
			return 0, 0
		}
		leftSum, leftSize := collect(node.Left)
		rightSum, rightSize := collect(node.Right)
		sum := leftSum + rightSum + node.Val
		size := leftSize + rightSize + 1
		if sum/size == node.Val { // the average, rounded down
			count++
		}
		return sum, size
	}
	collect(root)
	return count
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Recomputing each subtree's sum from scratch is O(n²); report both numbers upward in one pass. The average is **rounded down**, and integer division does exactly that. Test a single node → 1, and `[1,0,2]` → 3.

</details>

<details><summary>Solution 14 · Validate Binary Tree Nodes</summary>

**Idea.** A valid tree needs three things. No node has two parents (in-degree ≤ 1). Exactly one node has no parent: that's the root. And every node can be reached from the root. The last check catches a separate cycle: in that case each node still has one parent, but the cycle hangs off nothing.

```go
func validateBinaryTreeNodes(n int, leftChild []int, rightChild []int) bool {
	inDegree := make([]int, n)
	for _, child := range slices.Concat(leftChild, rightChild) {
		if child == -1 {
			continue
		}
		inDegree[child]++
		if inDegree[child] > 1 { // two parents
			return false
		}
	}
	root := -1
	for i, d := range inDegree {
		if d == 0 {
			if root != -1 { // two nodes without a parent
				return false
			}
			root = i
		}
	}
	if root == -1 { // everyone has a parent: there's a cycle
		return false
	}
	reached := 0 // every node must hang below the root
	stack := []int{root}
	for len(stack) > 0 {
		node := stack[len(stack)-1]
		stack = stack[:len(stack)-1]
		reached++
		if leftChild[node] != -1 {
			stack = append(stack, leftChild[node])
		}
		if rightChild[node] != -1 {
			stack = append(stack, rightChild[node])
		}
	}
	return reached == n // fewer: a separate cycle elsewhere
}
```

**Complexity:** O(n) time and space.

**Trap:** Each of the three checks fails on its own example: two parents (`[1,-1,3,-1]`, `[2,3,-1,-1]`), no root (`[1,0]`, a 2-cycle), and a valid-looking root plus a separate cycle elsewhere. The same child listed as both left and right also counts as two parents.

</details>

<details><summary>Solution 15 · Longest Univalue Path</summary>

**Idea.** Each node **returns** the longest straight-down arm of its own value: one more than the child's arm when that child has the same value, else 0. Separately, it **records** left arm + right arm as a candidate, because a path can bend through this node. Only one arm can continue upward, so it returns the longer one.

```go
func longestUnivaluePath(root *TreeNode) int {
	best := 0 // longest same-value path seen anywhere, in edges

	// Returns the longest same-value path going straight down from node (in edges).
	var arm func(node *TreeNode) int
	arm = func(node *TreeNode) int {
		if node == nil {
			return 0
		}
		left, right := arm(node.Left), arm(node.Right)
		leftArm, rightArm := 0, 0
		if node.Left != nil && node.Left.Val == node.Val {
			leftArm = left + 1
		}
		if node.Right != nil && node.Right.Val == node.Val {
			rightArm = right + 1
		}
		best = max(best, leftArm+rightArm) // record: a path may bend through this node
		return max(leftArm, rightArm)      // return: going up, only one side can continue
	}
	arm(root)
	return best
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Return and record are different things: return `max(left, right)` and record `left + right`. Count **edges**, not nodes, so a single node is 0. Compute the children's arms even when their values differ, because a better path may sit lower down.

</details>

<details><summary>Solution 16 · Cousins in Binary Tree II</summary>

**Idea.** A node's cousins are its whole level minus itself and its sibling. So the new value = (the sum of the level) − (the node + its sibling). The parent knows both of its children, so work one level ahead: while standing on a level, sum the whole next level, then let each parent set its children's values.

```go
func replaceValueInTree(root *TreeNode) *TreeNode {
	root.Val = 0 // the root has no cousins
	level := []*TreeNode{root}
	for len(level) > 0 {
		nextSum := 0 // sum of the whole next level
		for _, p := range level {
			nextSum += childSum(p)
		}
		next := []*TreeNode{}
		for _, p := range level { // a parent sets its own children's values
			siblings := childSum(p)
			for _, child := range []*TreeNode{p.Left, p.Right} {
				if child != nil {
					child.Val = nextSum - siblings
					next = append(next, child)
				}
			}
		}
		level = next
	}
	return root
}

func childSum(p *TreeNode) int {
	sum := 0
	if p.Left != nil {
		sum += p.Left.Val
	}
	if p.Right != nil {
		sum += p.Right.Val
	}
	return sum
}
```

**Complexity:** O(n) time, O(width) space.

**Trap:** Read the siblings' sum **before** overwriting the children's values. The root and its children always become 0 (no cousins). Test `[3,1,2]` → `[0,0,0]`.

</details>

<details><summary>Solution 17 · Number of Good Leaf Nodes Pairs</summary>

**Idea.** Each node returns `count[i]`, the number of leaves exactly i edges below it, for `i < distance`. At a node, a leaf i below the left child and a leaf j below the right child are `(i + 1) + (j + 1)` apart, and their path turns at this node. So multiply the counts for every such pair within `distance`. Then shift both arrays by one edge and add them to get this node's own counts.

```go
func countPairs(root *TreeNode, distance int) int {
	pairs := 0

	// count[i] = how many leaves are exactly i edges below node (only i < distance is kept)
	var leaves func(node *TreeNode) []int
	leaves = func(node *TreeNode) []int {
		count := make([]int, distance)
		if node == nil {
			return count
		}
		if node.Left == nil && node.Right == nil {
			count[0] = 1 // the leaf itself, 0 edges away
			return count
		}
		left, right := leaves(node.Left), leaves(node.Right)
		for i := range left { // a left leaf i below the child is i + 1 below node
			for j := range right {
				if (i+1)+(j+1) <= distance {
					pairs += left[i] * right[j] // pairs that meet here
				}
			}
		}
		for i := 0; i+1 < distance; i++ { // one edge further from the parent
			count[i+1] = left[i] + right[i]
		}
		return count
	}
	leaves(root)
	return pairs
}
```

**Complexity:** O(n · d²) time with d = distance ≤ 10, O(h · d) space.

**Trap:** Each good pair is counted only at its LCA, where it crosses from left to right, so nothing is counted twice. A leaf is 0 edges from itself, and the parent shifts that to 1. Drop the counts that go past `distance`. Test `distance = 1` → 0, since two leaves are at least 2 apart.

</details>

<details><summary>Solution 18 · Sum of Prefix Scores of Strings</summary>

**Idea.** Insert every word into a trie and add 1 to a `pass` counter on every node along its path. Then `pass` at the node for prefix p is the number of words that start with p. A word's score is the sum of `pass` along its own path, so walk each word again and add them up.

```go
type trieNode struct {
	child [26]*trieNode
	pass  int // how many words go through this prefix
}

func sumPrefixScores(words []string) []int {
	root := &trieNode{}
	for _, w := range words { // insert, counting each prefix on the way down
		node := root
		for i := 0; i < len(w); i++ {
			c := w[i] - 'a'
			if node.child[c] == nil {
				node.child[c] = &trieNode{}
			}
			node = node.child[c]
			node.pass++
		}
	}
	answer := make([]int, len(words))
	for k, w := range words { // a word's score = the sum of its prefixes' counts
		node := root
		for i := 0; i < len(w); i++ {
			node = node.child[w[i]-'a']
			answer[k] += node.pass
		}
	}
	return answer
}
```

**Complexity:** O(total letters) time and space.

**Trap:** Count at every node on the path, not only where a word ends; that is the whole difference from a normal trie. Duplicate words count separately: `["a","a"]` → `[2,2]`.

</details>

<details><summary>Solution 19 · Stream of Characters</summary>

**Idea.** A query asks whether some word ends at the newest letter. Put the words into a trie **reversed**. Each query then walks the trie from the newest letter backwards through the stream, and stops as soon as a node marks the end of a word (true) or the path breaks (false). It never needs to look further back than the longest word.

```go
type trieNode struct {
	child  [26]*trieNode
	isWord bool
}

type StreamChecker struct {
	root    *trieNode
	stream  []byte // every letter so far, newest at the end
	longest int    // no need to look further back than this
}

func Constructor(words []string) StreamChecker {
	s := StreamChecker{root: &trieNode{}}
	for _, w := range words {
		s.longest = max(s.longest, len(w))
		node := s.root
		for i := len(w) - 1; i >= 0; i-- { // insert the word reversed
			c := w[i] - 'a'
			if node.child[c] == nil {
				node.child[c] = &trieNode{}
			}
			node = node.child[c]
		}
		node.isWord = true
	}
	return s
}

func (s *StreamChecker) Query(letter byte) bool {
	s.stream = append(s.stream, letter)
	node := s.root
	stop := max(0, len(s.stream)-s.longest)
	for i := len(s.stream) - 1; i >= stop; i-- { // walk back from the newest letter
		node = node.child[s.stream[i]-'a']
		if node == nil { // no word ends with this suffix
			return false
		}
		if node.isWord { // a word ends exactly at the newest letter
			return true
		}
	}
	return false
}
```

**Complexity:** Constructor O(total letters). Each query O(longest word), at most 200 steps.

**Trap:** A forward trie would have to track every word that might be in progress; the reversed trie avoids that. Return true at the **first** word end you meet, since a shorter word can end at the same letter as a longer one. Test the sample stream `a…l` with `["cd","f","kl"]`.

</details>

<details><summary>Solution 20 · Maximum Genetic Difference Query</summary>

**Idea.** Each query needs the maximum XOR of `val` with any node on the path from the root to `node`. Do one DFS from the root, keeping a binary trie that holds exactly the current path: insert a node going down and remove it coming back up, using `pass` counts. When the DFS is at a node, answer that node's queries with the usual opposite-bit walk, skipping branches whose count is 0.

```go
const topBit = 17 // every value is below 2^18 = 262144

type node struct {
	child [2]int32 // 0 = no child
	pass  int32    // how many stored numbers go through this node
}

type xorTrie struct {
	nodes []node // nodes[0] is the root
}

func (t *xorTrie) update(x int, delta int32) { // insert (+1) or remove (-1) x
	at := int32(0)
	for bit := topBit; bit >= 0; bit-- {
		b := x >> bit & 1
		if t.nodes[at].child[b] == 0 {
			t.nodes[at].child[b] = int32(len(t.nodes))
			t.nodes = append(t.nodes, node{})
		}
		at = t.nodes[at].child[b]
		t.nodes[at].pass += delta
	}
}

func (t *xorTrie) bestXor(val int) int { // the trie is never empty here: it holds the queried node itself
	at, xor := int32(0), 0
	for bit := topBit; bit >= 0; bit-- {
		b := val >> bit & 1
		opposite := t.nodes[at].child[1-b]
		if opposite != 0 && t.nodes[opposite].pass > 0 { // a stored number has the other bit: XOR bit is 1
			xor |= 1 << bit
			at = opposite
		} else {
			at = t.nodes[at].child[b]
		}
	}
	return xor
}

func maxGeneticDifference(parents []int, queries [][]int) []int {
	n, root := len(parents), -1
	kids := make([][]int, n)
	asked := make([][]int, n) // asked[v] = indexes of the queries at node v
	for v, p := range parents {
		if p == -1 {
			root = v
		} else {
			kids[p] = append(kids[p], v)
		}
	}
	for i, q := range queries {
		asked[q[0]] = append(asked[q[0]], i)
	}

	trie := &xorTrie{nodes: make([]node, 1)}
	answer := make([]int, len(queries))
	var visit func(v int)
	visit = func(v int) {
		trie.update(v, +1) // the trie now holds exactly the root-to-v path
		for _, i := range asked[v] {
			answer[i] = trie.bestXor(queries[i][1])
		}
		for _, kid := range kids[v] {
			visit(kid)
		}
		trie.update(v, -1) // going back up out of v
	}
	visit(root)
	return answer
}
```

**Complexity:** O((n + q) · 18) time, O(n · 18) space for the trie.

**Trap:** Answer the queries **offline**, at their own node, and store each at its original index. A removed number leaves its nodes behind with `pass` 0, so the walk must check `pass > 0`, not just that a child exists. The tree can be a chain of 10⁵ nodes, so the recursion can be 10⁵ deep: fine in Go, but Java or Python would need an explicit stack. Values are below 2¹⁸, so 18 bits are enough.

</details>

<details><summary>Solution 21 · Longest Subarray With Maximum Bitwise AND</summary>

**Idea.** AND can only keep bits or clear them, never add one, so the AND of a subarray is at most its smallest element. The largest possible AND is therefore the array's maximum value, reached only by subarrays made entirely of that value. The answer is the longest run of the maximum.

```go
func longestSubarray(nums []int) int {
	largest := slices.Max(nums) // AND never grows, so the best AND is the maximum itself
	best, run := 0, 0
	for _, x := range nums {
		if x == largest {
			run++
		} else { // any other value would pull the AND below the maximum
			run = 0
		}
		best = max(best, run)
	}
	return best
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Find the maximum **first**, then measure runs; two different runs of the maximum don't join. Test `[5,5,1,5,5,5]` → 3, and a single element → 1.

</details>

<details><summary>Solution 22 · Minimum Operations to Halve Array Sum</summary>

**Idea.** Each operation should remove as much as possible, and halving the current largest value removes the most. Exchange argument: if a best plan halves some smaller value first, swapping in the largest removes at least as much at that step, so the plan can't get worse. Keep the values in a max-heap and put each half back, since it may be halved again.

```go
// uses Heap (Ch 4 §4)
func halveArray(nums []int) int {
	pq := &Heap[float64]{less: func(a, b float64) bool { return a > b }} // max-heap
	sum := 0.0
	for _, x := range nums {
		heap.Push(pq, float64(x))
		sum += float64(x)
	}
	target, reduced := sum/2, 0.0
	ops := 0
	for reduced < target {
		half := heap.Pop(pq).(float64) / 2 // halving the largest removes the most
		reduced += half
		heap.Push(pq, half) // the half stays and can be halved again later
		ops++
	}
	return ops
}
```

**Complexity:** O((n + ops) log n) time, and ops ≤ n, because halving every element once already removes exactly half. O(n) space.

**Trap:** Use `double`. With integer halving, 1 / 2 becomes 0 and the totals go wrong. Push the halved value back into the heap. Stop at `reduced ≥ sum / 2`, "at least half". Test `[1]` → 1.

</details>
