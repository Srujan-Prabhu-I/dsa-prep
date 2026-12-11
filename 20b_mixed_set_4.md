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
| 5 | Postorder with a "delete" set | 19 | Return null for deleted nodes; their surviving children become new roots |
| 6 | Path parity mask | 17, 19 | Toggle bit `val` down the path; at a leaf, the mask has at most one bit set |
| 7 | Bottom-up (depth, node) | 19 | Return the deepest depth and the LCA of the deepest leaves in each subtree |
| 8 | Inorder → rebuild | 20 | Inorder gives a sorted list; build from the middle (Sorted Array to BST) |
| 9 | Level sums + heap / sort | 19, 15 | Sum each level; return the k-th largest (`long`) |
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

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. Every problem here is on LeetCode: each solution is the method only (paste it into LeetCode's `Solution` class), and the design problem gives the whole class. Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Maximum Difference Between Node and Ancestor</summary>

**Idea.** The best pair on any root-to-leaf path is that path's largest value minus its smallest. So pass the path's min and max **down**. When the path ends (a null child), its spread `max − min` is a candidate, and the answer is the best candidate over all paths.

```java
public int maxAncestorDiff(TreeNode root) {
    return dfs(root, root.val, root.val);
}

// min and max = the smallest and largest values on the path from the root down to here
private int dfs(TreeNode node, int min, int max) {
    if (node == null) return max - min;          // the path ended: its spread is the best pair on it
    min = Math.min(min, node.val);
    max = Math.max(max, node.val);
    return Math.max(dfs(node.left, min, max), dfs(node.right, min, max));
}
```

**Complexity:** O(n) time, O(h) stack for the recursion (h = the tree's height).

**Trap:** Comparing each node only with its parent misses ancestors further up. Test the chain `[1,null,2,null,0,3]` → 3: the best pair (3, 0) is not parent and child.

</details>

<details><summary>Solution 2 · Convert BST to Greater Tree</summary>

**Idea.** In a BST, reverse inorder (right, node, left) visits the values from largest to smallest. Keep a running total of everything visited so far. When you reach a node, every value already added is larger than it, so its new value is the total plus itself.

```java
private int sum = 0;                    // total of every value visited so far: all larger than the current node

public TreeNode convertBST(TreeNode root) {
    if (root == null) return null;
    convertBST(root.right);             // larger values first
    sum += root.val;
    root.val = sum;                     // itself + everything larger
    convertBST(root.left);              // then the smaller ones
    return root;
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Visit the right subtree **first**. Normal inorder gives each node the sum of the smaller values instead. `sum` is a field, so it keeps growing across calls; LeetCode makes a fresh `Solution` for each test, so you don't need to reset it. Test negatives: `[-5,-3]` → `[-5,-8]`.

</details>

<details><summary>Solution 3 · Find Duplicate Subtrees</summary>

**Idea.** Describe each subtree as a string, built bottom-up: left string, right string, then the value, with `#` for an empty child. Two subtrees are identical exactly when their strings are equal. Count each string in a `HashMap`, and add a node to the answer when its string is seen for the **second** time, so each shape is reported once.

```java
public List<TreeNode> findDuplicateSubtrees(TreeNode root) {
    List<TreeNode> result = new ArrayList<>();
    serialize(root, new HashMap<>(), result);
    return result;
}

// Returns a string that describes the subtree's shape and values exactly (postorder, "#" for null).
private String serialize(TreeNode node, Map<String, Integer> count, List<TreeNode> result) {
    if (node == null) return "#";
    String key = serialize(node.left, count, result) + "," + serialize(node.right, count, result) + "," + node.val;
    int seen = count.merge(key, 1, Integer::sum);
    if (seen == 2) result.add(node);    // report each shape once: on its second sighting only
    return key;
}
```

**Complexity:** O(n²) time in the worst case, because the strings can be O(n) long and they are copied as they are joined. O(n²) space for the map. That's fine for n ≤ 5000.

**Trap:** The `#` markers and the commas are what make the string unique. Without commas, values 1 and 11 next to each other read the same as 11 and 1. Without `#`, a left child and a right child give the same string. Report on `seen == 2` only, not `≥ 2`, or a shape that appears three times is reported twice.

</details>

<details><summary>Solution 4 · Even Odd Tree</summary>

**Idea.** The rules are per level, so walk the tree level by level with BFS, using the queue's size to know where each level ends. On even levels every value must be odd and strictly increasing; on odd levels every value must be even and strictly decreasing. `prev` restarts at each level.

```java
public boolean isEvenOddTree(TreeNode root) {
    Deque<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);
    boolean evenLevel = true;                                   // level 0 is even
    while (!queue.isEmpty()) {
        int size = queue.size();                                // exactly this level's nodes
        int prev = evenLevel ? Integer.MIN_VALUE : Integer.MAX_VALUE;
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            if (evenLevel && (node.val % 2 == 0 || node.val <= prev)) return false;   // odd, strictly increasing
            if (!evenLevel && (node.val % 2 == 1 || node.val >= prev)) return false;  // even, strictly decreasing
            prev = node.val;
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        evenLevel = !evenLevel;
    }
    return true;
}
```

**Complexity:** O(n) time, O(width) space for the queue.

**Trap:** "Strictly": two equal values on one level fail, so compare with `<=` and `>=`. Reset `prev` at the start of every level, to `MIN_VALUE` for an increasing level and `MAX_VALUE` for a decreasing one. Test `[1,4,4]` → false.

</details>

<details><summary>Solution 5 · Delete Nodes And Return Forest</summary>

**Idea.** Postorder: fix the children before the node. The helper returns what the parent should keep as its child: the node itself, or `null` if the node is deleted. When a node is deleted, its surviving children have lost their parent, so they become new roots. At the end, the original root is a tree too if it survived.

```java
public List<TreeNode> delNodes(TreeNode root, int[] to_delete) {
    Set<Integer> delete = new HashSet<>();
    for (int v : to_delete) delete.add(v);
    List<TreeNode> forest = new ArrayList<>();
    root = prune(root, delete, forest);
    if (root != null) forest.add(root);                 // the original root survived: it's a tree too
    return forest;
}

// Returns the node to hang under the parent: the node itself, or null if it was deleted.
private TreeNode prune(TreeNode node, Set<Integer> delete, List<TreeNode> forest) {
    if (node == null) return null;
    node.left = prune(node.left, delete, forest);       // children first (postorder)
    node.right = prune(node.right, delete, forest);
    if (!delete.contains(node.val)) return node;
    if (node.left != null) forest.add(node.left);       // orphans become new roots
    if (node.right != null) forest.add(node.right);
    return null;                                        // the parent's link to this node is cut
}
```

**Complexity:** O(n) time, O(n) for the set and the result.

**Trap:** Cut the parent's link by assigning `node.left = prune(...)`. Just adding the children to the forest isn't enough; the old parent would still point at the deleted node. Test deleting the root (`[1,2,3]`, delete 1 → `[2]`, `[3]`) and deleting every node (empty list).

</details>

<details><summary>Solution 6 · Pseudo-Palindromic Paths in a Binary Tree</summary>

**Idea.** A sequence can be rearranged into a palindrome when at most one digit appears an odd number of times. Keep one bit per digit, and flip bit `val` going down the path: the mask holds exactly the digits with odd counts. At a leaf, check that at most one bit is set with `mask & (mask − 1) == 0`.

```java
public int pseudoPalindromicPaths(TreeNode root) {
    return count(root, 0);
}

// bit d of mask = 1 when digit d has appeared an odd number of times on the path so far
private int count(TreeNode node, int mask) {
    if (node == null) return 0;
    mask ^= 1 << node.val;                               // flip the parity of this digit
    if (node.left == null && node.right == null) {
        return (mask & (mask - 1)) == 0 ? 1 : 0;         // at most one bit set: at most one odd digit
    }
    return count(node.left, mask) + count(node.right, mask);
}
```

**Complexity:** O(n) time, O(h) stack. The mask is an `int` passed by value, so there's nothing to undo.

**Trap:** Count only at **leaves**, not at every node. `mask & (mask − 1)` clears the lowest set bit, so it is 0 for both "no bits" and "one bit"; both count. Test a single node `[9]` → 1 and `[1,2]` → 0.

</details>

<details><summary>Solution 7 · Lowest Common Ancestor of Deepest Leaves</summary>

**Idea.** Each subtree returns two things: its height, and the LCA of its own deepest leaves. If the left side is taller, all the deepest leaves are on the left, so pass up the left answer. If the right is taller, pass up the right one. If both are equally tall, the deepest leaves are on both sides and this node is their LCA.

```java
record Result(int depth, TreeNode lca) {}   // height of the subtree, and the LCA of its deepest leaves

public TreeNode lcaDeepestLeaves(TreeNode root) {
    return solve(root).lca();
}

private Result solve(TreeNode node) {
    if (node == null) return new Result(0, null);
    Result left = solve(node.left), right = solve(node.right);
    if (left.depth() > right.depth()) return new Result(left.depth() + 1, left.lca());    // deepest leaves all on the left
    if (right.depth() > left.depth()) return new Result(right.depth() + 1, right.lca());  // all on the right
    return new Result(left.depth() + 1, node);                                            // on both sides: they meet here
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Computing the height again at every node is O(n²) on a chain; return the height and the node together in one pass. Test a single node (it is its own answer) and `[0,1,3,null,2]` → node 2, where the only deepest leaf is its own LCA.

</details>

<details><summary>Solution 8 · Balance a Binary Search Tree</summary>

**Idea.** Inorder of a BST gives its nodes in sorted order. Then rebuild as in Sorted Array to BST: the middle node becomes the root, and the two halves become its left and right subtrees, recursively. The two halves differ in size by at most one, so the result is balanced.

```java
public TreeNode balanceBST(TreeNode root) {
    List<TreeNode> sorted = new ArrayList<>();
    inorder(root, sorted);                          // a BST's inorder is sorted
    return build(sorted, 0, sorted.size() - 1);
}

private void inorder(TreeNode node, List<TreeNode> out) {
    if (node == null) return;
    inorder(node.left, out);
    out.add(node);
    inorder(node.right, out);
}

// The middle element becomes the root; the halves on each side become its subtrees.
private TreeNode build(List<TreeNode> sorted, int lo, int hi) {
    if (lo > hi) return null;
    int mid = (lo + hi) >>> 1;
    TreeNode node = sorted.get(mid);                // reuse the node, just relink it
    node.left = build(sorted, lo, mid - 1);
    node.right = build(sorted, mid + 1, hi);
    return node;
}
```

**Complexity:** O(n) time, O(n) for the list.

**Trap:** Pick the middle with `(lo + hi) >>> 1` and stop when `lo > hi`. The input can be a chain of 10⁴ nodes, so the inorder recursion goes 10⁴ deep; that was tested and fits Java's default stack. Reusing the old nodes is fine, but every `left`/`right` link must be reassigned, including to `null`.

</details>

<details><summary>Solution 9 · Kth Largest Sum in a Binary Tree</summary>

**Idea.** BFS level by level, adding each level's values. Then sort the sums in descending order and return the k-th one, or −1 if the tree has fewer than k levels.

```java
public long kthLargestLevelSum(TreeNode root, int k) {
    List<Long> sums = new ArrayList<>();
    Deque<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int size = queue.size();
        long sum = 0;                                   // up to 10^5 × 10^6: needs long
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            sum += node.val;
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        sums.add(sum);
    }
    if (sums.size() < k) return -1;                     // fewer than k levels
    sums.sort(Collections.reverseOrder());
    return sums.get(k - 1);
}
```

**Complexity:** O(n + L log L) time, where L is the number of levels; O(n) space.

**Trap:** A level can hold up to 10⁵ values of up to 10⁶ each, about 10¹¹, so the sums must be `long`. Check `sums.size() < k` before `get(k − 1)`. Equal sums count separately: `[5,5]` with k = 2 → 5.

</details>

<details><summary>Solution 10 · Create Binary Tree From Descriptions</summary>

**Idea.** Create each node the first time its value appears, with `computeIfAbsent`, so a node mentioned in several rows is one object. Link the child on the side `isLeft` says, and remember every value that is someone's child. The root is the only value that is never a child.

```java
public TreeNode createBinaryTree(int[][] descriptions) {
    Map<Integer, TreeNode> nodes = new HashMap<>();     // value → its node, created on first sight
    Set<Integer> children = new HashSet<>();
    for (int[] d : descriptions) {
        TreeNode parent = nodes.computeIfAbsent(d[0], TreeNode::new);
        TreeNode child = nodes.computeIfAbsent(d[1], TreeNode::new);
        if (d[2] == 1) parent.left = child;
        else parent.right = child;
        children.add(d[1]);
    }
    for (int[] d : descriptions) {
        if (!children.contains(d[0])) return nodes.get(d[0]);   // never anyone's child: the root
    }
    return null;
}
```

**Complexity:** O(n) time and space.

**Trap:** A child can appear before its own parent's row, so you can't assume the first row holds the root. Look the nodes up in the map; creating a `new TreeNode` per row would split one node into copies. Test a single row: `[[7,3,0]]` → `[7,null,3]`.

</details>

<details><summary>Solution 11 · Populating Next Right Pointers in Each Node II</summary>

**Idea.** Use the level you've already linked to link the next one. Walk the current level through its `next` pointers. Every child you meet is appended to the next level's chain, which starts at a dummy node, so the first child needs no special case. When the walk ends, `dummy.next` is the start of the next level.

```java
// LeetCode provides Node (val, left, right, next)
public Node connect(Node root) {
    Node levelStart = root;                          // leftmost node of the level being walked
    while (levelStart != null) {
        Node dummy = new Node(0);                    // stands just before the next level's first node
        Node tail = dummy;                           // last node linked so far on the next level
        for (Node cur = levelStart; cur != null; cur = cur.next) {   // walk this level by its next pointers
            if (cur.left != null) { tail.next = cur.left; tail = tail.next; }
            if (cur.right != null) { tail.next = cur.right; tail = tail.next; }
        }
        levelStart = dummy.next;                     // the next level is now fully linked
    }
    return root;
}
```

**Complexity:** O(n) time, O(1) extra space (no queue).

**Trap:** The tree isn't perfect, so a node may have one child or none, and a level may have gaps. Make a **fresh** dummy for each level, or the old chain stays attached. Test `[1,2,3,4,null,null,5]`, where 4 must point across the gap to 5, and the empty tree.

</details>

<details><summary>Solution 12 · Smallest String Starting From Leaf</summary>

**Idea.** DFS, keeping the root-to-node letters in a `StringBuilder`. At each leaf, reverse a copy to get the leaf-to-root string and keep the smallest. Remove the last letter on the way back up, so the builder always holds the current path.

```java
private String best = null;                              // smallest leaf-to-root string found so far

public String smallestFromLeaf(TreeNode root) {
    dfs(root, new StringBuilder());
    return best;
}

private void dfs(TreeNode node, StringBuilder path) {    // path = root-to-node letters
    if (node == null) return;
    path.append((char) ('a' + node.val));
    if (node.left == null && node.right == null) {
        String candidate = new StringBuilder(path).reverse().toString();   // leaf-to-root
        if (best == null || candidate.compareTo(best) < 0) best = candidate;
    }
    dfs(node.left, path);
    dfs(node.right, path);
    path.deleteCharAt(path.length() - 1);                // undo before going back up
}
```

**Complexity:** O(n · h) time: each leaf builds a string of length up to h.

**Trap:** Choosing the smaller child at each step doesn't work: what decides the comparison is near the **leaf**, not the root. Compare whole strings. A shorter string that is a prefix of a longer one is smaller (`"ab" < "abc"`), and `compareTo` handles that. Test `[2,2,1,null,1,0,null,0]` → `"abc"`.

</details>

<details><summary>Solution 13 · Count Nodes Equal to Average of Subtree</summary>

**Idea.** Each subtree reports its sum and its size to its parent. At each node, add up the two children's reports plus the node itself; that's exactly its own subtree's sum and size. Compare `sum / size` (integer division rounds down) with the node's value.

```java
record Info(int sum, int size) {}               // what each subtree reports to its parent

private int count = 0;

public int averageOfSubtree(TreeNode root) {
    collect(root);
    return count;
}

private Info collect(TreeNode node) {
    if (node == null) return new Info(0, 0);
    Info left = collect(node.left), right = collect(node.right);
    int sum = left.sum() + right.sum() + node.val;
    int size = left.size() + right.size() + 1;
    if (sum / size == node.val) count++;        // the average, rounded down
    return new Info(sum, size);
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Recomputing each subtree's sum from scratch is O(n²); report both numbers upward in one pass. The average is **rounded down**, and integer division does exactly that. Test a single node → 1, and `[1,0,2]` → 3.

</details>

<details><summary>Solution 14 · Validate Binary Tree Nodes</summary>

**Idea.** A valid tree needs three things. No node has two parents (in-degree ≤ 1). Exactly one node has no parent: that's the root. And every node can be reached from the root. The last check catches a separate cycle: in that case each node still has one parent, but the cycle hangs off nothing.

```java
public boolean validateBinaryTreeNodes(int n, int[] leftChild, int[] rightChild) {
    int[] inDegree = new int[n];
    for (int i = 0; i < n; i++) {
        if (leftChild[i] != -1 && ++inDegree[leftChild[i]] > 1) return false;     // two parents
        if (rightChild[i] != -1 && ++inDegree[rightChild[i]] > 1) return false;
    }
    int root = -1;
    for (int i = 0; i < n; i++) {
        if (inDegree[i] == 0) {
            if (root != -1) return false;            // two nodes without a parent
            root = i;
        }
    }
    if (root == -1) return false;                    // everyone has a parent: there's a cycle
    int reached = 0;                                 // every node must hang below the root
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(root);
    while (!stack.isEmpty()) {
        int node = stack.pop();
        reached++;
        if (leftChild[node] != -1) stack.push(leftChild[node]);
        if (rightChild[node] != -1) stack.push(rightChild[node]);
    }
    return reached == n;                             // fewer: a separate cycle elsewhere
}
```

**Complexity:** O(n) time and space.

**Trap:** Each of the three checks fails on its own example: two parents (`[1,-1,3,-1]`, `[2,3,-1,-1]`), no root (`[1,0]`, a 2-cycle), and a valid-looking root plus a separate cycle elsewhere. The same child listed as both left and right also counts as two parents.

</details>

<details><summary>Solution 15 · Longest Univalue Path</summary>

**Idea.** Each node **returns** the longest straight-down arm of its own value: one more than the child's arm when that child has the same value, else 0. Separately, it **records** left arm + right arm as a candidate, because a path can bend through this node. Only one arm can continue upward, so it returns the longer one.

```java
private int best = 0;                            // longest same-value path seen anywhere, in edges

public int longestUnivaluePath(TreeNode root) {
    arm(root);
    return best;
}

// Returns the longest same-value path going straight down from node (in edges).
private int arm(TreeNode node) {
    if (node == null) return 0;
    int left = arm(node.left), right = arm(node.right);
    int leftArm = (node.left != null && node.left.val == node.val) ? left + 1 : 0;
    int rightArm = (node.right != null && node.right.val == node.val) ? right + 1 : 0;
    best = Math.max(best, leftArm + rightArm);   // record: a path may bend through this node
    return Math.max(leftArm, rightArm);          // return: going up, only one side can continue
}
```

**Complexity:** O(n) time, O(h) stack.

**Trap:** Return and record are different things: return `max(left, right)` and record `left + right`. Count **edges**, not nodes, so a single node is 0. Compute the children's arms even when their values differ, because a better path may sit lower down.

</details>

<details><summary>Solution 16 · Cousins in Binary Tree II</summary>

**Idea.** A node's cousins are its whole level minus itself and its sibling. So the new value = (the sum of the level) − (the node + its sibling). The parent knows both of its children, so work one level ahead: while standing on a level, sum the whole next level, then let each parent set its children's values.

```java
public TreeNode replaceValueInTree(TreeNode root) {
    root.val = 0;                                          // the root has no cousins
    List<TreeNode> level = List.of(root);
    while (!level.isEmpty()) {
        int nextSum = 0;                                   // sum of the whole next level (≤ 10^5 × 10^4 fits in int)
        for (TreeNode p : level) {
            if (p.left != null) nextSum += p.left.val;
            if (p.right != null) nextSum += p.right.val;
        }
        List<TreeNode> next = new ArrayList<>();
        for (TreeNode p : level) {                         // a parent sets its own children's values
            int siblings = (p.left == null ? 0 : p.left.val) + (p.right == null ? 0 : p.right.val);
            if (p.left != null) { p.left.val = nextSum - siblings; next.add(p.left); }
            if (p.right != null) { p.right.val = nextSum - siblings; next.add(p.right); }
        }
        level = next;
    }
    return root;
}
```

**Complexity:** O(n) time, O(width) space.

**Trap:** Read the siblings' sum **before** overwriting the children's values. The root and its children always become 0 (no cousins). The sums are at most 10⁵ × 10⁴ = 10⁹, which fits in `int`. Test `[3,1,2]` → `[0,0,0]`.

</details>

<details><summary>Solution 17 · Number of Good Leaf Nodes Pairs</summary>

**Idea.** Each node returns `count[i]`, the number of leaves exactly i edges below it, for `i < distance`. At a node, a leaf i below the left child and a leaf j below the right child are `(i + 1) + (j + 1)` apart, and their path turns at this node. So multiply the counts for every such pair within `distance`. Then shift both arrays by one edge and add them to get this node's own counts.

```java
private int pairs = 0;

public int countPairs(TreeNode root, int distance) {
    leaves(root, distance);
    return pairs;
}

// count[i] = how many leaves are exactly i edges below node (only i < distance is kept)
private int[] leaves(TreeNode node, int distance) {
    int[] count = new int[distance];
    if (node == null) return count;
    if (node.left == null && node.right == null) {
        count[0] = 1;                                    // the leaf itself, 0 edges away
        return count;
    }
    int[] left = leaves(node.left, distance), right = leaves(node.right, distance);
    for (int i = 0; i < distance; i++)                   // a left leaf i below the child is i + 1 below node
        for (int j = 0; j < distance; j++)
            if ((i + 1) + (j + 1) <= distance) pairs += left[i] * right[j];   // pairs that meet here
    for (int i = 0; i + 1 < distance; i++) count[i + 1] = left[i] + right[i];  // one edge further from the parent
    return count;
}
```

**Complexity:** O(n · d²) time with d = distance ≤ 10, O(h · d) space.

**Trap:** Each good pair is counted only at its LCA, where it crosses from left to right, so nothing is counted twice. A leaf is 0 edges from itself, and the parent shifts that to 1. Drop the counts that go past `distance`. Test `distance = 1` → 0, since two leaves are at least 2 apart.

</details>

<details><summary>Solution 18 · Sum of Prefix Scores of Strings</summary>

**Idea.** Insert every word into a trie and add 1 to a `pass` counter on every node along its path. Then `pass` at the node for prefix p is the number of words that start with p. A word's score is the sum of `pass` along its own path, so walk each word again and add them up.

```java
private static final class Node {
    final Node[] child = new Node[26];
    int pass;                                   // how many words go through this prefix
}

public int[] sumPrefixScores(String[] words) {
    Node root = new Node();
    for (String w : words) {                    // insert, counting each prefix on the way down
        Node node = root;
        for (int i = 0; i < w.length(); i++) {
            int c = w.charAt(i) - 'a';
            if (node.child[c] == null) node.child[c] = new Node();
            node = node.child[c];
            node.pass++;
        }
    }
    int[] answer = new int[words.length];
    for (int k = 0; k < words.length; k++) {    // a word's score = the sum of its prefixes' counts
        Node node = root;
        for (int i = 0; i < words[k].length(); i++) {
            node = node.child[words[k].charAt(i) - 'a'];
            answer[k] += node.pass;
        }
    }
    return answer;
}
```

**Complexity:** O(total letters) time and space.

**Trap:** Count at every node on the path, not only where a word ends; that is the whole difference from a normal trie. Duplicate words count separately: `["a","a"]` → `[2,2]`. The largest score is 1000 × 1000 = 10⁶, which fits in `int`.

</details>

<details><summary>Solution 19 · Stream of Characters</summary>

**Idea.** A query asks whether some word ends at the newest letter. Put the words into a trie **reversed**. Each query then walks the trie from the newest letter backwards through the stream, and stops as soon as a node marks the end of a word (true) or the path breaks (false). It never needs to look further back than the longest word.

```java
class StreamChecker {
    private static final class Node {
        final Node[] child = new Node[26];
        boolean isWord;
    }
    private final Node root = new Node();
    private final StringBuilder stream = new StringBuilder();   // every letter so far, newest at the end
    private int longest = 0;                                     // no need to look further back than this

    public StreamChecker(String[] words) {
        for (String w : words) {
            longest = Math.max(longest, w.length());
            Node node = root;
            for (int i = w.length() - 1; i >= 0; i--) {          // insert the word reversed
                int c = w.charAt(i) - 'a';
                if (node.child[c] == null) node.child[c] = new Node();
                node = node.child[c];
            }
            node.isWord = true;
        }
    }

    public boolean query(char letter) {
        stream.append(letter);
        Node node = root;
        int stop = Math.max(0, stream.length() - longest);
        for (int i = stream.length() - 1; i >= stop; i--) {     // walk back from the newest letter
            node = node.child[stream.charAt(i) - 'a'];
            if (node == null) return false;                      // no word ends with this suffix
            if (node.isWord) return true;                        // a word ends exactly at the newest letter
        }
        return false;
    }
}
```

**Complexity:** Constructor O(total letters). Each query O(longest word), at most 200 steps.

**Trap:** A forward trie would have to track every word that might be in progress; the reversed trie avoids that. Return true at the **first** word end you meet, since a shorter word can end at the same letter as a longer one. Test the sample stream `a…l` with `["cd","f","kl"]`.

</details>

<details><summary>Solution 20 · Maximum Genetic Difference Query</summary>

**Idea.** Each query needs the maximum XOR of `val` with any node on the path from the root to `node`. Do one DFS from the root, keeping a binary trie that holds exactly the current path: insert a node going down and remove it coming back up, using `pass` counts. When the DFS is at a node, answer that node's queries with the usual opposite-bit walk, skipping branches whose count is 0.

```java
private static final int BITS = 18;              // every value is below 2^18 = 262144
private int[][] child;                           // binary trie: child[b][node], 0 = no child
private int[] pass;                              // how many stored numbers go through each trie node
private int nodes = 1;                           // node 0 is the root

public int[] maxGeneticDifference(int[] parents, int[][] queries) {
    int n = parents.length, root = -1;
    List<List<Integer>> kids = new ArrayList<>();
    List<List<Integer>> asked = new ArrayList<>();       // asked.get(v) = indexes of the queries at node v
    for (int i = 0; i < n; i++) { kids.add(new ArrayList<>()); asked.add(new ArrayList<>()); }
    for (int i = 0; i < n; i++) {
        if (parents[i] == -1) root = i;
        else kids.get(parents[i]).add(i);
    }
    for (int q = 0; q < queries.length; q++) asked.get(queries[q][0]).add(q);

    child = new int[2][n * BITS + 1];
    pass = new int[n * BITS + 1];
    int[] answer = new int[queries.length];
    Deque<Integer> stack = new ArrayDeque<>();           // iterative DFS: a chain of 10^5 nodes would overflow recursion
    stack.push(root);
    while (!stack.isEmpty()) {
        int v = stack.pop();
        if (v >= 0) {                                    // going down into v
            update(v, +1);                               // the trie now holds exactly the root-to-v path
            for (int q : asked.get(v)) answer[q] = bestXor(queries[q][1]);
            stack.push(~v);                              // marker: remove v once its subtree is done
            for (int kid : kids.get(v)) stack.push(kid);
        } else {
            update(~v, -1);                              // going back up out of v
        }
    }
    return answer;
}

private void update(int x, int delta) {                  // insert (+1) or remove (-1) x
    int node = 0;
    for (int bit = BITS - 1; bit >= 0; bit--) {
        int b = (x >> bit) & 1;
        if (child[b][node] == 0) child[b][node] = nodes++;
        node = child[b][node];
        pass[node] += delta;
    }
}

private int bestXor(int val) {                           // the trie is never empty here: it holds v itself
    int node = 0, xor = 0;
    for (int bit = BITS - 1; bit >= 0; bit--) {
        int b = (val >> bit) & 1;
        int opposite = child[1 - b][node];
        if (opposite != 0 && pass[opposite] > 0) {       // a stored number has the other bit: XOR bit is 1
            xor |= 1 << bit;
            node = opposite;
        } else {
            node = child[b][node];
        }
    }
    return xor;
}
```

**Complexity:** O((n + q) · 18) time, O(n · 18) space for the trie.

**Trap:** Answer the queries **offline**, at their own node, and store each at its original index. A removed number leaves its nodes behind with `pass` 0, so the walk must check `pass > 0`, not just that a child exists. The tree can be a chain of 10⁵ nodes, so the DFS uses an explicit stack (`~v` marks "leave v"); recursion would overflow. Values are below 2¹⁸, so 18 bits are enough.

</details>

<details><summary>Solution 21 · Longest Subarray With Maximum Bitwise AND</summary>

**Idea.** AND can only keep bits or clear them, never add one, so the AND of a subarray is at most its smallest element. The largest possible AND is therefore the array's maximum value, reached only by subarrays made entirely of that value. The answer is the longest run of the maximum.

```java
public int longestSubarray(int[] nums) {
    int max = 0;
    for (int x : nums) max = Math.max(max, x);   // AND never grows, so the best AND is the maximum itself
    int best = 0, run = 0;
    for (int x : nums) {
        run = (x == max) ? run + 1 : 0;          // any other value would pull the AND below max
        best = Math.max(best, run);
    }
    return best;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Find the maximum **first**, then measure runs; two different runs of the maximum don't join. Test `[5,5,1,5,5,5]` → 3, and a single element → 1.

</details>

<details><summary>Solution 22 · Minimum Operations to Halve Array Sum</summary>

**Idea.** Each operation should remove as much as possible, and halving the current largest value removes the most. Exchange argument: if a best plan halves some smaller value first, swapping in the largest removes at least as much at that step, so the plan can't get worse. Keep the values in a max-heap and put each half back, since it may be halved again.

```java
public int halveArray(int[] nums) {
    PriorityQueue<Double> heap = new PriorityQueue<>(Collections.reverseOrder());   // max-heap
    double sum = 0;
    for (int x : nums) {
        heap.offer((double) x);
        sum += x;
    }
    double target = sum / 2, reduced = 0;
    int ops = 0;
    while (reduced < target) {
        double largest = heap.poll();            // halving the largest removes the most
        reduced += largest / 2;
        heap.offer(largest / 2);                 // the half stays and can be halved again later
        ops++;
    }
    return ops;
}
```

**Complexity:** O((n + ops) log n) time, and ops ≤ n, because halving every element once already removes exactly half. O(n) space.

**Trap:** Use `double`. With integer halving, 1 / 2 becomes 0 and the totals go wrong. Push the halved value back into the heap. Stop at `reduced ≥ sum / 2`, "at least half". Test `[1]` → 1.

</details>
