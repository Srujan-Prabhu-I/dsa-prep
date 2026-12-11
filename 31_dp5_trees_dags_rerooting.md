# Chapter 31 — DP V: Trees, DAGs & Rerooting

> **Part VI** · Prerequisites: Ch 19 (information flow, "return one, record another"), Ch 21 (adjacency lists, BFS), Ch 22 (DP on DAGs), Ch 27
> **Problems:** 4 worked (1 ★) · 7 practice · 2 stretch

Trees are the friendliest structure for DP. A subtree is a self-contained subproblem, and the children of a node are its "smaller instances". **Tree DP** = Ch 19's information flow + Ch 27's state: each node computes a small vector of values (one per state) from its children's vectors, in postorder. This chapter covers the three shapes interviews use (include/exclude, multi-state covering, and diameter-style combining), then **rerooting**, which computes the answer *for every node as the root* in O(n) instead of O(n²).

DP on general DAGs is Ch 22 §4. Everything there applies here too, because a rooted tree is a DAG.

---

## 0. From zero: tree DP on general trees, without deep recursion

Binary trees come as `TreeNode` objects, and recursion is natural (Ch 19). **General trees usually come as an edge list or a parent array**, with n up to 10⁵. Recursing on a path-shaped tree of that size overflows Java's stack (Ch 3 §16). The standard fix:

1. **Root the tree** (usually at vertex 0) with a BFS, recording each vertex's `parent` and the **BFS order**.
2. In BFS order, every vertex comes **after its parent**. So iterating the order **backwards** processes every child before its parent, which is all a postorder DP needs. Iterating it **forwards** processes parents first, which top-down passes need (§5).

```java
// Roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
    int n = adj.size();
    int[] order = new int[n];
    Arrays.fill(parent, -2);                 // -2 = not visited yet
    parent[0] = -1;
    order[0] = 0;
    for (int head = 0, tail = 1; head < tail; head++) {
        int u = order[head];
        for (int v : adj.get(u)) {
            if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
            parent[v] = u;
            order[tail++] = v;
        }
    }
    return order;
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

```java
public int rob(TreeNode root) {
    int[] best = robOrSkip(root);
    return Math.max(best[0], best[1]);
}

// Returns {best if this node is robbed, best if it isn't}.
private int[] robOrSkip(TreeNode node) {
    if (node == null) return new int[] {0, 0};
    int[] left = robOrSkip(node.left), right = robOrSkip(node.right);
    int robbed = node.val + left[1] + right[1];                                // children must be skipped
    int skipped = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);  // children are free
    return new int[] {robbed, skipped};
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

```java
private static final int NOT_COVERED = 0, COVERED = 1, HAS_CAMERA = 2;
private int cameras;

public int minCameraCover(TreeNode root) {
    cameras = 0;
    if (state(root) == NOT_COVERED) cameras++;          // there's nobody above to cover the root
    return cameras;
}

private int state(TreeNode node) {
    if (node == null) return COVERED;                    // an empty child needs nothing and offers nothing
    int left = state(node.left), right = state(node.right);
    if (left == NOT_COVERED || right == NOT_COVERED) {   // a child depends on us
        cameras++;
        return HAS_CAMERA;
    }
    if (left == HAS_CAMERA || right == HAS_CAMERA) return COVERED;
    return NOT_COVERED;                                   // leave it to our parent: higher cameras cover more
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

```java
public int longestPath(int[] parent, String s) {
    int n = parent.length;
    List<List<Integer>> children = new ArrayList<>();
    for (int i = 0; i < n; i++) children.add(new ArrayList<>());
    for (int i = 1; i < n; i++) children.get(parent[i]).add(i);
    int[] order = new int[n];                              // BFS order from the root (node 0)
    for (int head = 0, tail = 1; head < tail; head++) for (int c : children.get(order[head])) order[tail++] = c;
    int[] down = new int[n];                               // longest valid downward chain from v, in nodes
    int answer = 1;
    for (int idx = n - 1; idx >= 0; idx--) {               // children before parents
        int v = order[idx], first = 0, second = 0;         // the two longest usable child chains
        for (int c : children.get(v)) {
            if (s.charAt(c) == s.charAt(v)) continue;      // the same letter can't be adjacent on the path
            if (down[c] > first) { second = first; first = down[c]; }
            else if (down[c] > second) second = down[c];
        }
        down[v] = 1 + first;                               // return: one arm
        answer = Math.max(answer, 1 + first + second);     // record: both arms through v
    }
    return answer;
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

```java
public int[] sumOfDistancesInTree(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    int[] parent = new int[n];
    int[] order = bfsOrder(adj, parent);                   // §0, rooted at 0
    int[] size = new int[n], sub = new int[n];
    for (int i = n - 1; i >= 0; i--) {                     // down pass: children before parents
        int v = order[i];
        size[v] += 1;                                      // v itself (its children were already added)
        if (parent[v] >= 0) {
            size[parent[v]] += size[v];
            sub[parent[v]] += sub[v] + size[v];            // v's whole subtree is one edge further from the parent
        }
    }
    int[] answer = new int[n];
    answer[0] = sub[0];
    for (int i = 1; i < n; i++) {                          // up pass: parents before children
        int c = order[i], p = parent[c];
        answer[c] = answer[p] - size[c] + (n - size[c]);   // re-root across the edge p–c
    }
    return answer;
}
```

That's O(n). The answers are at most about n²/2 ≈ 4.5·10⁸, which fits in `int`. For larger n, use `long`.

**The general rerooting recipe.** To move the root across an edge p – c, you need "the answer for p's side *without* c's subtree". When values combine by sums, as here, you can **subtract** c's contribution. When they combine by **max** (the farthest node), you can't subtract a max, so keep each node's **top two** child values (as in §4), or prefix and suffix maxima over its children, and use the best value that didn't come from c. Count Number of Possible Root Nodes (practice) is the sum version; CSES Tree Distances I is the max version.

---

## 6. Where tree DP breaks

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Recursion on 10⁵-node trees | Stack overflow | The reverse-BFS-order pattern (§0), or a big thread stack in OAs |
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
| `int` overflow in distance sums for large n | `long` |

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
2. Fuel Cost: the people from v's subtree all cross the edge from v to its parent, needing ⌈size[v] / seats⌉ cars. Use `long`.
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

Open a solution only **after** an honest attempt (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class); full programs are given where the judge reads input itself. Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Number of Nodes in the Sub-Tree With the Same Label</summary>

**Idea.** Each node needs a count of every letter in its subtree, and a parent's counts are just the sum of its children's counts plus its own letter. So root the tree with §0's `bfsOrder`, walk it backwards (children first), and pass each node's 26 counts up to its parent. A node's answer is the count of its own letter.

```java
public int[] countSubTrees(int n, int[][] edges, String labels) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    int[] parent = new int[n];
    int[] order = bfsOrder(adj, parent);
    int[][] count = new int[n][26];          // count[v][c] = nodes with letter c in v's subtree
    int[] answer = new int[n];
    for (int i = n - 1; i >= 0; i--) {       // children before parents
        int v = order[i];
        int own = labels.charAt(v) - 'a';
        count[v][own]++;                     // v itself (its children were already added)
        answer[v] = count[v][own];
        if (parent[v] >= 0) {
            for (int c = 0; c < 26; c++) count[parent[v]][c] += count[v][c];   // pass the counts up
        }
    }
    return answer;
}

// §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
    int n = adj.size();
    int[] order = new int[n];
    Arrays.fill(parent, -2);                 // -2 = not visited yet
    parent[0] = -1;
    order[0] = 0;
    for (int head = 0, tail = 1; head < tail; head++) {
        int u = order[head];
        for (int v : adj.get(u)) {
            if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
            parent[v] = u;
            order[tail++] = v;
        }
    }
    return order;
}
```

**Complexity:** O(26·n) time and space.

**Trap:** The edges are undirected and node 0 is the root, so you must root the tree first; `bfsOrder` skips the parent for you. Recursion on a 10⁵-node path overflows the stack, which is why the loop runs over the BFS order instead.

</details>

<details><summary>Solution 2 · Minimum Fuel Cost to Report to the Capital</summary>

**Idea.** Count the fuel edge by edge. Everyone in v's subtree has to cross the edge from v to its parent, and they can all gather before crossing, so that edge needs ⌈size[v] / seats⌉ cars, each burning one litre. Subtree sizes come from the reverse-BFS pass, exactly as in R4's down pass.

```java
public long minimumFuelCost(int[][] roads, int seats) {
    int n = roads.length + 1;
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] r : roads) { adj.get(r[0]).add(r[1]); adj.get(r[1]).add(r[0]); }
    int[] parent = new int[n];
    int[] order = bfsOrder(adj, parent);     // rooted at the capital, city 0
    int[] size = new int[n];
    long fuel = 0;                           // up to ~10^5 edges × 10^5 cars: long
    for (int i = n - 1; i >= 0; i--) {       // children before parents
        int v = order[i];
        size[v] += 1;
        if (parent[v] >= 0) {
            size[parent[v]] += size[v];
            fuel += (size[v] + seats - 1) / seats;   // ceil(size / seats) cars cross the edge v -> parent
        }
    }
    return fuel;
}

// §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
    int n = adj.size();
    int[] order = new int[n];
    Arrays.fill(parent, -2);                 // -2 = not visited yet
    parent[0] = -1;
    order[0] = 0;
    for (int head = 0, tail = 1; head < tail; head++) {
        int u = order[head];
        for (int v : adj.get(u)) {
            if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
            parent[v] = u;
            order[tail++] = v;
        }
    }
    return order;
}
```

**Complexity:** O(n) time and space.

**Trap:** The total can pass 2·10⁹ (a path of 10⁵ cities with 1 seat needs about 5·10⁹ litres), so `fuel` must be `long`. Round **up**: `(size + seats − 1) / seats`. No roads at all means 0.

</details>

<details><summary>Solution 3 · Most Profitable Path in a Tree</summary>

**Idea.** Bob's route is fixed: it's the path from `bob` up to 0, so walking up the `parent` array gives his arrival time at each node on it. Alice reaches node v at time `depth[v]`. Comparing the two times tells you whether she gets all of `amount[v]`, half, or nothing. Then a top-down pass adds up her income along every root-to-leaf path.

```java
public int mostProfitablePath(int[][] edges, int bob, int[] amount) {
    int n = edges.length + 1;
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    int[] parent = new int[n];
    int[] order = bfsOrder(adj, parent);
    int[] bobTime = new int[n];              // when Bob reaches each node; MAX_VALUE = never
    Arrays.fill(bobTime, Integer.MAX_VALUE);
    for (int v = bob, t = 0; v != -1; v = parent[v], t++) bobTime[v] = t;   // Bob walks up to 0
    int[] depth = new int[n], income = new int[n];   // Alice reaches v at time depth[v]
    int best = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {            // parents before children
        int v = order[i];
        if (v != 0) depth[v] = depth[parent[v]] + 1;
        int gain;
        if (depth[v] < bobTime[v]) gain = amount[v];           // Alice first: all of it
        else if (depth[v] == bobTime[v]) gain = amount[v] / 2; // together: share it
        else gain = 0;                                          // Bob already opened it
        income[v] = (v == 0 ? 0 : income[parent[v]]) + gain;
        if (v != 0 && adj.get(v).size() == 1) best = Math.max(best, income[v]);   // a leaf
    }
    return best;
}

// §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
    int n = adj.size();
    int[] order = new int[n];
    Arrays.fill(parent, -2);                 // -2 = not visited yet
    parent[0] = -1;
    order[0] = 0;
    for (int head = 0, tail = 1; head < tail; head++) {
        int u = order[head];
        for (int v : adj.get(u)) {
            if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
            parent[v] = u;
            order[tail++] = v;
        }
    }
    return order;
}
```

**Complexity:** O(n) time and space.

**Trap:** A leaf is a node **other than 0** with one neighbour: node 0 can have degree 1 and is still not a leaf. The answer can be negative, so start `best` at `MIN_VALUE`, not 0. Equal arrival times split the amount (the problem says every amount is even).

</details>

<details><summary>Solution 4 · CSES Tree Matching</summary>

**Idea.** R1's two values per node. `free[v]` = the best matching in v's subtree when v is unmatched: every child takes its better value. `matched[v]` = the best when v is matched to one child c: that child must be free, and the edge v–c adds 1. Try every child and keep the best gain.

```java
import java.io.*;
import java.util.*;

public class TreeMatching {
    public static void main(String[] args) throws IOException {
        FastReader in = new FastReader(System.in);
        int n = in.nextInt();
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        for (int i = 0; i < n - 1; i++) {
            int a = in.nextInt() - 1, b = in.nextInt() - 1;   // 1-indexed input
            adj.get(a).add(b);
            adj.get(b).add(a);
        }
        int[] parent = new int[n];
        int[] order = bfsOrder(adj, parent);
        int[] free = new int[n];        // best in v's subtree with v NOT matched
        int[] matched = new int[n];     // best in v's subtree with v matched to one of its children
        for (int i = n - 1; i >= 0; i--) {                     // children before parents
            int v = order[i];
            int sum = 0;                                       // every child at its best
            for (int c : adj.get(v)) if (c != parent[v]) sum += Math.max(free[c], matched[c]);
            free[v] = sum;
            matched[v] = Integer.MIN_VALUE / 2;                // impossible for a leaf
            for (int c : adj.get(v)) {
                if (c == parent[v]) continue;
                int withEdge = sum - Math.max(free[c], matched[c]) + free[c] + 1;   // c must be free; +1 for edge v-c
                matched[v] = Math.max(matched[v], withEdge);
            }
        }
        System.out.println(Math.max(free[0], matched[0]));
    }

    // §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
    static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
        int n = adj.size();
        int[] order = new int[n];
        Arrays.fill(parent, -2);                 // -2 = not visited yet
        parent[0] = -1;
        order[0] = 0;
        for (int head = 0, tail = 1; head < tail; head++) {
            int u = order[head];
            for (int v : adj.get(u)) {
                if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
                parent[v] = u;
                order[tail++] = v;
            }
        }
        return order;
    }

    static final class FastReader {
        private final BufferedReader reader;
        private StringTokenizer tokens;

        FastReader(InputStream stream) {
            reader = new BufferedReader(new InputStreamReader(stream), 1 << 16);
        }

        /** Next whitespace-separated token, or null at end of input. */
        String next() throws IOException {
            while (tokens == null || !tokens.hasMoreTokens()) {
                String line = reader.readLine();
                if (line == null) return null;          // end of input
                tokens = new StringTokenizer(line);
            }
            return tokens.nextToken();
        }

        int nextInt() throws IOException { return Integer.parseInt(next()); }
        long nextLong() throws IOException { return Long.parseLong(next()); }
        double nextDouble() throws IOException { return Double.parseDouble(next()); }

        /** A whole raw line, spaces included. Discards any unread tokens on the current line. */
        String nextLine() throws IOException {
            tokens = null;
            return reader.readLine();
        }
    }
}
```

**Complexity:** O(n) time and space.

**Trap:** Up to 2·10⁵ nodes: use `FastReader` and the reverse-BFS loop, because recursion on a path that long overflows the stack. A leaf can't be matched downwards, so `matched` starts as "impossible" (`MIN_VALUE / 2`), and the `max` with `free` hides it. `n = 1` prints 0.

</details>

<details><summary>Solution 5 · CSES Tree Distances I</summary>

**Idea.** Rerooting with a max, so keep the **top two** downward arms of each node, and which child gave the best one. The down pass gives `best1[v]`, the farthest node below v. The up pass gives `out[c]`, the farthest node whose path leaves c through its parent p: one step to p, then either p's own way up or p's best arm that does **not** go back through c.

```java
import java.io.*;
import java.util.*;

public class TreeDistancesI {
    public static void main(String[] args) throws IOException {
        FastReader in = new FastReader(System.in);
        int n = in.nextInt();
        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        for (int i = 0; i < n - 1; i++) {
            int a = in.nextInt() - 1, b = in.nextInt() - 1;   // 1-indexed input
            adj.get(a).add(b);
            adj.get(b).add(a);
        }
        int[] parent = new int[n];
        int[] order = bfsOrder(adj, parent);
        // Down pass: the two longest downward arms of each node (in edges), and which child gave the longest.
        int[] best1 = new int[n], best2 = new int[n], best1Child = new int[n];
        Arrays.fill(best1Child, -1);
        for (int i = n - 1; i >= 0; i--) {                     // children before parents
            int v = order[i], p = parent[v];
            if (p < 0) continue;
            int arm = best1[v] + 1;                            // p's arm through v
            if (arm > best1[p]) { best2[p] = best1[p]; best1[p] = arm; best1Child[p] = v; }
            else if (arm > best2[p]) best2[p] = arm;
        }
        // Up pass: out[v] = the farthest distance from v when its first step goes to its parent.
        int[] out = new int[n];
        for (int i = 1; i < n; i++) {                          // parents before children
            int c = order[i], p = parent[c];
            int other = (best1Child[p] == c) ? best2[p] : best1[p];   // p's best arm NOT through c
            out[c] = 1 + Math.max(out[p], other);
        }
        StringBuilder sb = new StringBuilder();
        for (int v = 0; v < n; v++) {
            if (v > 0) sb.append(' ');
            sb.append(Math.max(best1[v], out[v]));             // farthest: down, or up through the parent
        }
        PrintWriter pw = new PrintWriter(new BufferedWriter(new OutputStreamWriter(System.out)));
        pw.println(sb);
        pw.flush();
    }

    // §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
    static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
        int n = adj.size();
        int[] order = new int[n];
        Arrays.fill(parent, -2);                 // -2 = not visited yet
        parent[0] = -1;
        order[0] = 0;
        for (int head = 0, tail = 1; head < tail; head++) {
            int u = order[head];
            for (int v : adj.get(u)) {
                if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
                parent[v] = u;
                order[tail++] = v;
            }
        }
        return order;
    }

    static final class FastReader {
        private final BufferedReader reader;
        private StringTokenizer tokens;

        FastReader(InputStream stream) {
            reader = new BufferedReader(new InputStreamReader(stream), 1 << 16);
        }

        /** Next whitespace-separated token, or null at end of input. */
        String next() throws IOException {
            while (tokens == null || !tokens.hasMoreTokens()) {
                String line = reader.readLine();
                if (line == null) return null;          // end of input
                tokens = new StringTokenizer(line);
            }
            return tokens.nextToken();
        }

        int nextInt() throws IOException { return Integer.parseInt(next()); }
        long nextLong() throws IOException { return Long.parseLong(next()); }
        double nextDouble() throws IOException { return Double.parseDouble(next()); }

        /** A whole raw line, spaces included. Discards any unread tokens on the current line. */
        String nextLine() throws IOException {
            tokens = null;
            return reader.readLine();
        }
    }
}
```

**Complexity:** O(n) time and space.

**Trap:** You can't subtract a max, so when c gave p's best arm, use p's **second**-best arm. With no other arm, `best2` is 0, which means "stop at p", and that is correct. Build the output in one `StringBuilder`: 2·10⁵ separate prints are too slow.

</details>

<details><summary>Solution 6 · Maximum Sum BST in Binary Tree</summary>

**Idea.** The R2-style tuple return. Each node returns four facts about its subtree: is it a BST, its smallest value, its largest value, and its sum. A node's subtree is a BST when both children are BSTs and `left.max < val < right.min`. Every BST found records its sum.

```java
// LeetCode provides TreeNode
record Info(boolean isBst, int min, int max, int sum) {}

private int best;

public int maxSumBST(TreeNode root) {
    best = 0;                                   // the empty tree is a BST with sum 0
    check(root);
    return best;
}

// Return the facts the parent needs; record the best BST sum on the way.
private Info check(TreeNode node) {
    if (node == null) return new Info(true, Integer.MAX_VALUE, Integer.MIN_VALUE, 0);
    Info left = check(node.left), right = check(node.right);
    if (left.isBst() && right.isBst() && left.max() < node.val && node.val < right.min()) {
        int sum = left.sum() + node.val + right.sum();
        best = Math.max(best, sum);
        return new Info(true, Math.min(left.min(), node.val), Math.max(right.max(), node.val), sum);
    }
    return new Info(false, 0, 0, 0);           // not a BST: the other fields don't matter
}
```

**Complexity:** O(n) time, O(height) stack.

**Trap:** An empty subtree must say "BST, min = `MAX_VALUE`, max = `MIN_VALUE`" so that any value fits between them. Start `best` at 0: if every key is negative, the empty BST wins. Equal keys break a BST (`[2, 2]` → 2, not 4). The recursion is as deep as the tree is tall, so when you test a 4·10⁴-node chain locally, run it with `java -Xss16m`.

</details>

<details><summary>Solution 7 · Count Number of Possible Root Nodes</summary>

**Idea.** R4 counting correct guesses instead of distances. Count the correct guesses for root 0 by comparing each guess with `parent[]`. Moving the root from p to its child c flips only the edge p–c: the guess "p is c's parent" stops being correct, and the guess "c is p's parent" starts being correct. Every other edge keeps its direction.

```java
public int rootCount(int[][] edges, int[][] guesses, int k) {
    int n = edges.length + 1;
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    Set<Long> guessed = new HashSet<>();     // guess "u is the parent of v" stored as u * n + v
    for (int[] g : guesses) guessed.add((long) g[0] * n + g[1]);
    int[] parent = new int[n];
    int[] order = bfsOrder(adj, parent);
    int[] correct = new int[n];              // correct[v] = correct guesses when v is the root
    for (int i = 1; i < n; i++) {            // root 0: count the guesses that match parent[]
        int v = order[i];
        if (guessed.contains((long) parent[v] * n + v)) correct[0]++;
    }
    int answer = correct[0] >= k ? 1 : 0;
    for (int i = 1; i < n; i++) {            // up pass: parents before children
        int c = order[i], p = parent[c];
        correct[c] = correct[p];
        if (guessed.contains((long) p * n + c)) correct[c]--;   // "p is c's parent" becomes wrong
        if (guessed.contains((long) c * n + p)) correct[c]++;   // "c is p's parent" becomes right
        if (correct[c] >= k) answer++;
    }
    return answer;
}

// §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
    int n = adj.size();
    int[] order = new int[n];
    Arrays.fill(parent, -2);                 // -2 = not visited yet
    parent[0] = -1;
    order[0] = 0;
    for (int head = 0, tail = 1; head < tail; head++) {
        int u = order[head];
        for (int v : adj.get(u)) {
            if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
            parent[v] = u;
            order[tail++] = v;
        }
    }
    return order;
}
```

**Complexity:** O(n + number of guesses) time and space.

**Trap:** Store a guess as one `long` key, `u * n + v`: a `HashSet<int[]>` would never find anything (arrays compare by identity). The key is ordered, so `(p, c)` and `(c, p)` are different guesses. `k = 0` means every node counts.

</details>

<details><summary>Solution Stretch 1 · Minimize the Total Price of the Trips</summary>

**Idea.** Two steps. First count how many trips pass through each node: for each trip, climb from the deeper end until the two ends meet (n ≤ 50, so this simple climb is enough). Then a node costs `uses · price`, and halving a set of non-adjacent nodes is exactly R1's include/exclude DP, minimising instead of maximising.

```java
public int minimumTotalPrice(int n, int[][] edges, int[] price, int[][] trips) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    int[] parent = new int[n];
    int[] order = bfsOrder(adj, parent);
    int[] depth = new int[n];
    for (int i = 1; i < n; i++) depth[order[i]] = depth[parent[order[i]]] + 1;
    int[] uses = new int[n];                 // how many trips pass through each node
    for (int[] t : trips) {
        int a = t[0], b = t[1];
        while (a != b) {                     // climb the deeper end until the two ends meet
            if (depth[a] < depth[b]) { int tmp = a; a = b; b = tmp; }
            uses[a]++;
            a = parent[a];
        }
        uses[a]++;                           // the meeting node
    }
    // House Robber III, minimising: a "halved" node forces its children to stay full price.
    int[] halved = new int[n], full = new int[n];
    for (int i = n - 1; i >= 0; i--) {       // children before parents
        int v = order[i];
        halved[v] += uses[v] * price[v] / 2;
        full[v] += uses[v] * price[v];
        if (parent[v] >= 0) {
            halved[parent[v]] += full[v];                        // parent halved: v must be full
            full[parent[v]] += Math.min(halved[v], full[v]);     // parent full: v is free to choose
        }
    }
    return Math.min(halved[0], full[0]);
}

// §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
    int n = adj.size();
    int[] order = new int[n];
    Arrays.fill(parent, -2);                 // -2 = not visited yet
    parent[0] = -1;
    order[0] = 0;
    for (int head = 0, tail = 1; head < tail; head++) {
        int u = order[head];
        for (int v : adj.get(u)) {
            if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
            parent[v] = u;
            order[tail++] = v;
        }
    }
    return order;
}
```

**Complexity:** O(n · number of trips) for the counting, O(n) for the DP.

**Trap:** The node where the two ends meet must be counted **once**, after the loop. A trip from a node to itself still visits that node (`[0, 0]` costs `price[0]`). In the DP, the "halved" parent forces its children to `full`, not the other way round.

</details>

<details><summary>Solution Stretch 2 · Difference Between Maximum and Minimum Price Sum</summary>

**Idea.** All prices are positive, so from any root the cheapest path is the root alone, and the cost is (the best path from the root) − `price[root]`. The best path from v either goes down into its subtree (`down[v]`) or starts by stepping up to its parent (`out[v]`). That's Tree Distances I with prices in place of edge lengths: top-two child values in the down pass, and the best arm **not** through v in the up pass.

```java
public long maxOutput(int n, int[][] edges, int[] price) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); adj.get(e[1]).add(e[0]); }
    int[] parent = new int[n];
    int[] order = bfsOrder(adj, parent);
    // Down pass: down[v] = the largest price sum of a path from v down into its subtree (v included).
    long[] down = new long[n], best1 = new long[n], best2 = new long[n];   // top two child down values
    int[] best1Child = new int[n];
    Arrays.fill(best1Child, -1);
    for (int i = n - 1; i >= 0; i--) {       // children before parents
        int v = order[i], p = parent[v];
        down[v] = price[v] + best1[v];
        if (p < 0) continue;
        if (down[v] > best1[p]) { best2[p] = best1[p]; best1[p] = down[v]; best1Child[p] = v; }
        else if (down[v] > best2[p]) best2[p] = down[v];
    }
    // Up pass: out[v] = the largest sum of a path that starts at v's parent and avoids v's subtree.
    long[] out = new long[n];
    long answer = 0;
    for (int i = 0; i < n; i++) {            // parents before children
        int v = order[i], p = parent[v];
        if (p >= 0) {
            long other = (best1Child[p] == v) ? best2[p] : best1[p];   // p's best arm NOT through v
            out[v] = price[p] + Math.max(out[p], other);
        }
        // Rooted at v, the cheapest path is v alone, so the cost is (the best path) - price[v].
        answer = Math.max(answer, Math.max(down[v] - price[v], out[v]));
    }
    return answer;
}

// §0: roots the tree at 0. Fills parent[] (parent[0] = -1) and returns the vertices in BFS order.
static int[] bfsOrder(List<List<Integer>> adj, int[] parent) {
    int n = adj.size();
    int[] order = new int[n];
    Arrays.fill(parent, -2);                 // -2 = not visited yet
    parent[0] = -1;
    order[0] = 0;
    for (int head = 0, tail = 1; head < tail; head++) {
        int u = order[head];
        for (int v : adj.get(u)) {
            if (parent[v] != -2) continue;   // the parent (or an already-seen vertex)
            parent[v] = u;
            order[tail++] = v;
        }
    }
    return order;
}
```

**Complexity:** O(n) time and space.

**Trap:** The sums reach 10⁵ × 10⁵ = 10¹⁰, so use `long`. Don't forget the case where the best path from v goes **up** (`out[v]`): a leaf's answer comes entirely from there. A single node gives 0.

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
