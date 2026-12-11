# Chapter 22 — DAGs & Topological Order

> **Part V** · Prerequisites: Ch 21 (BFS, DFS, the three-state cycle check), Ch 9 (sorting)
> **Problems:** 6 worked (1 ★) · 6 practice · 2 stretch

Dependencies are everywhere: courses and prerequisites, build steps, tasks in a pipeline, package installs. They form a **directed graph**, and two questions come up again and again. **Is there a valid order to do everything?** And if there is, **what is it?** Both are answered by a *topological sort*. Once you have that order, a third, more powerful idea follows: **any quantity that depends only on predecessors can be computed in one pass along it**, which is your first taste of dynamic programming.

---

## 0. From zero: topological order

A **topological order** of a directed graph lists every vertex so that **every edge `u → v` goes forward**: u appears before v.

> **Theorem.** A topological order exists **if and only if** the graph has no directed cycle (it's a **DAG**, a directed acyclic graph).
>
> * *If there's a cycle,* no order works: the vertices of the cycle would each have to come before the next one, all the way round, which is impossible.
> * *If there's no cycle,* some vertex has **in-degree 0** (no incoming edges). Otherwise, start anywhere and keep stepping backwards along incoming edges. With finitely many vertices, you'd eventually revisit one, and that's a cycle. Put that vertex first, delete it, and the rest is still a DAG. Repeat.

That proof is an algorithm: **repeatedly take a vertex with no remaining prerequisites.**

```text
   0 ──▶ 1 ──▶ 3            in-degree:  0:0  1:1  2:1  3:2  4:1
   │           ▲
   └──▶ 2 ─────┘            take 0 (in-degree 0)    → 1 and 2 drop to 0        order: 0
        │                   take 1                  → 3 drops to 1             order: 0 1
        └──▶ 4              take 2                  → 3 drops to 0, 4 to 0     order: 0 1 2
                            take 3, then 4                                     order: 0 1 2 3 4
```

Every edge points left to right in the final order. `0 2 1 4 3` is also valid: a DAG usually has many topological orders. Add the edge `3 ──▶ 0` and the cycle 0 → 1 → 3 → 0 means 0, 1 and 3 never reach in-degree 0, so no order exists.

---

## 1. Attempt first ★

> **[Course Schedule](https://leetcode.com/problems/course-schedule/) (20 minutes).** There are `numCourses` courses and pairs `[a, b]` meaning "to take a, you must first take b". Can you finish all of them?

---

## 2. Kahn's algorithm

### Worked D1 · [Course Schedule I & II](https://leetcode.com/problems/course-schedule/)

Turn the proof into code. Keep each vertex's **in-degree**, the number of prerequisites it is still waiting for. Every vertex with in-degree 0 is **ready**. Take a ready vertex, output it, and decrement its successors' in-degrees. A successor whose in-degree reaches 0 becomes ready.

```java
public int[] findOrder(int numCourses, int[][] prerequisites) {
    List<List<Integer>> after = new ArrayList<>();          // after.get(u) = the courses that need u first
    for (int i = 0; i < numCourses; i++) after.add(new ArrayList<>());
    int[] indegree = new int[numCourses];                   // prerequisites still outstanding
    for (int[] p : prerequisites) {                          // p = {course, prerequisite}: edge prerequisite -> course
        after.get(p[1]).add(p[0]);
        indegree[p[0]]++;
    }
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int c = 0; c < numCourses; c++) if (indegree[c] == 0) ready.offer(c);
    int[] order = new int[numCourses];
    int taken = 0;
    while (!ready.isEmpty()) {
        int u = ready.poll();
        order[taken++] = u;
        for (int v : after.get(u)) {
            if (--indegree[v] == 0) ready.offer(v);          // v's last prerequisite is now done
        }
    }
    return taken == numCourses ? order : new int[0];         // anything left over is stuck behind a cycle
}
// Course Schedule I: return findOrder(numCourses, prerequisites).length == numCourses;
```

**Why a shortfall proves a cycle.** If some vertices are never output, each of them still has an incoming edge from another leftover vertex (otherwise its in-degree would have reached 0). Walking backwards along those edges must eventually repeat a vertex: a cycle. So **Kahn's algorithm both sorts and detects cycles**, in **O(V + E)**.

**Getting the edge direction right** is the bug in half of all attempts. `[a, b]` means *b → a*, "b before a". Write the edge's meaning in a comment, as above.

### The DFS alternative: reverse finishing order

In Ch 21's three-state DFS, a vertex **finishes** only after everything reachable from it has finished. So if `u → v`, then v finishes before u. **Listing the vertices in reverse finishing order puts every u before its successors:**

```java
// state: 0 = unvisited, 1 = on the current path, 2 = finished. Returns false if a cycle is found.
static boolean visit(int u, List<List<Integer>> adj, int[] state, List<Integer> finished) {
    state[u] = 1;
    for (int v : adj.get(u)) {
        if (state[v] == 1) return false;                        // an edge back into the current path: a cycle
        if (state[v] == 0 && !visit(v, adj, state, finished)) return false;
    }
    state[u] = 2;
    finished.add(u);                                            // everything reachable from u is already in the list
    return true;
}
// Call visit from every unvisited vertex; the topological order is `finished` reversed.
```

Both run in O(V + E). Prefer **Kahn's** when you need levels, the lexicographically smallest order (use a `PriorityQueue` in place of the queue, Ch 15), or an iterative algorithm for deep graphs. Prefer **DFS** when you're already running a DFS for other reasons, such as the strongly connected components of Ch 25.

---

## 3. Finding the order from comparisons

### Worked D2 *(custom)* · Alien Alphabet

> Words from an alien language are given **sorted** in that language's alphabetical order. The alphabet is some ordering of the lowercase letters that appear. Return any letter order consistent with the list, or `""` if none exists. (This is LeetCode's premium "Alien Dictionary". Verify your solution with the Ch 5 harness: check that your order really sorts the list, and brute-force small alphabets to confirm the `""` cases.)
>
> `["wrt", "wrf", "er", "ett", "rftt"]` → `"wertf"` (one valid answer).

**What does a sorted list actually tell you?** Compare two **adjacent** words. Lexicographic order is decided by the **first position where they differ**: if `a[j] ≠ b[j]` there, then letter `a[j]` comes before `b[j]`. That's one edge. Everything after that position tells you nothing. And if one word is a **prefix** of the other, the shorter must come first. `"abc"` before `"ab"` is a contradiction, and no alphabet can fix it.

Comparing only adjacent pairs is enough, because sortedness is transitive: if every adjacent pair is in order, the whole list is. Then a topological sort of the letters gives the alphabet, and a cycle means the comparisons contradict each other.

```java
static String alienOrder(String[] words) {
    boolean[] present = new boolean[26];
    for (String w : words) for (char ch : w.toCharArray()) present[ch - 'a'] = true;
    List<Set<Integer>> after = new ArrayList<>();
    for (int i = 0; i < 26; i++) after.add(new HashSet<>());     // sets: the same edge may be implied many times
    int[] indegree = new int[26];
    for (int i = 0; i + 1 < words.length; i++) {
        String a = words[i], b = words[i + 1];
        int j = 0;
        while (j < a.length() && j < b.length() && a.charAt(j) == b.charAt(j)) j++;
        if (j == Math.min(a.length(), b.length())) {
            if (a.length() > b.length()) return "";               // "abc" before "ab": impossible
            continue;                                             // a is a prefix of b: no information
        }
        int u = a.charAt(j) - 'a', v = b.charAt(j) - 'a';         // the first difference: u comes before v
        if (after.get(u).add(v)) indegree[v]++;
    }
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    int letters = 0;
    for (int c = 0; c < 26; c++) {
        if (!present[c]) continue;
        letters++;
        if (indegree[c] == 0) ready.offer(c);
    }
    StringBuilder order = new StringBuilder();
    while (!ready.isEmpty()) {
        int u = ready.poll();
        order.append((char) ('a' + u));
        for (int v : after.get(u)) if (--indegree[v] == 0) ready.offer(v);
    }
    return order.length() == letters ? order.toString() : "";    // a cycle: contradictory comparisons
}
```

Two details that trip people up: **store edges in a set**, so that a repeated edge doesn't increment an in-degree twice; and **include letters that never appear in any comparison**, since they still belong in the alphabet.

---

## 4. DP in topological order

**The principle:** in a topological order, **every predecessor of v comes before v**. So any value of v that depends only on its predecessors' values (a longest path, an earliest finish time, a number of paths) can be computed in **one pass**, with each value already final when it's needed. This is dynamic programming over a DAG. Ch 27 generalises it, and every DP you'll ever write evaluates its states in some topological order.

### Worked D3a · [Parallel Courses III](https://leetcode.com/problems/parallel-courses-iii/)

> Course i takes `time[i]` months. Relations `[a, b]` mean a must finish before b starts (1-indexed). Any number of courses can run in parallel. Return the minimum number of months to finish them all. The graph is a DAG.

A course can start once its **latest** prerequisite finishes:

> `finish[v] = time[v] + max(finish[u] over its prerequisites u)`, or just `time[v]` if it has none.

The answer is the maximum finish time. That's the **longest path** in the DAG, with weights on the vertices. Run the computation inside Kahn's loop:

```java
public int minimumTime(int n, int[][] relations, int[] time) {
    List<List<Integer>> after = new ArrayList<>();
    for (int i = 0; i < n; i++) after.add(new ArrayList<>());
    int[] indegree = new int[n];
    for (int[] r : relations) {
        after.get(r[0] - 1).add(r[1] - 1);              // 1-indexed input: convert once
        indegree[r[1] - 1]++;
    }
    int[] finish = new int[n];                           // earliest finish time of each course
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int c = 0; c < n; c++) {
        if (indegree[c] == 0) {
            finish[c] = time[c];
            ready.offer(c);
        }
    }
    int answer = 0;
    while (!ready.isEmpty()) {
        int u = ready.poll();                            // every prerequisite of u is done: finish[u] is final
        answer = Math.max(answer, finish[u]);
        for (int v : after.get(u)) {
            finish[v] = Math.max(finish[v], finish[u] + time[v]);
            if (--indegree[v] == 0) ready.offer(v);
        }
    }
    return answer;
}
```

O(V + E). **Longest paths are only easy on DAGs.** In a general graph, "longest simple path" is NP-hard, so getting the DAG structure first is what makes this possible.

### Worked D3b · [Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)

> Return the length of the longest path through a grid in which each step moves to an adjacent cell with a **strictly larger** value.

**Spot the DAG:** draw an edge from each cell to every strictly larger neighbour. Values strictly increase along every edge, so **no cycle is possible**. It's a DAG, and the answer is its longest path. **A topological order for free:** sorting cells by value is one, because every edge goes from smaller to larger. Process the cells from the **largest value down**, so every larger neighbour's answer is already known:

```java
public int longestIncreasingPath(int[][] matrix) {
    int rows = matrix.length, cols = matrix[0].length, n = rows * cols;
    Integer[] cells = new Integer[n];                  // cell id = r * cols + c (Ch 5 §1)
    for (int i = 0; i < n; i++) cells[i] = i;
    Arrays.sort(cells, (a, b) -> Integer.compare(matrix[b / cols][b % cols], matrix[a / cols][a % cols]));
    int[] longest = new int[n];                        // the longest increasing path starting at each cell
    int[] dr = {-1, 1, 0, 0}, dc = {0, 0, -1, 1};
    int best = 0;
    for (int id : cells) {                             // larger values first: their answers are final
        int r = id / cols, c = id % cols;
        longest[id] = 1;
        for (int d = 0; d < 4; d++) {
            int nr = r + dr[d], nc = c + dc[d];
            if (nr < 0 || nr >= rows || nc < 0 || nc >= cols || matrix[nr][nc] <= matrix[r][c]) continue;
            longest[id] = Math.max(longest[id], 1 + longest[nr * cols + nc]);
        }
        best = Math.max(best, longest[id]);
    }
    return best;
}
```

O(RC log(RC)) for the sort. The common alternative is a DFS that **remembers each cell's answer the first time it's computed** (Ch 6 §0.3), which is O(RC) but recurses up to RC deep. The sorted version is iterative, so it's safe on a 200 × 200 grid.

---

## 5. Peeling an undirected tree from its leaves

### Worked D4 · [Minimum Height Trees](https://leetcode.com/problems/minimum-height-trees/)

> An undirected tree with n vertices. Choosing a root gives a rooted tree of some height. Return every root that gives the minimum height.

Running a BFS from every vertex is O(n²). **Reverse the view (Appendix C, move 5):** the best roots are the **centre** of the tree, the middle of its longest path. Find it by **peeling leaves layer by layer**, the undirected cousin of Kahn's algorithm. Each round removes every current leaf, and the vertices that become leaves form the next layer. The tree shrinks from all of its ends at the same speed, so **the last 1 or 2 vertices are the middle of every longest path**, which are the roots of minimum height.

```java
public List<Integer> findMinHeightTrees(int n, int[][] edges) {
    if (n == 1) return List.of(0);
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    int[] degree = new int[n];
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
        degree[e[0]]++;
        degree[e[1]]++;
    }
    ArrayDeque<Integer> leaves = new ArrayDeque<>();
    for (int v = 0; v < n; v++) if (degree[v] == 1) leaves.offer(v);
    int remaining = n;
    while (remaining > 2) {                          // peel one whole layer per round
        int layer = leaves.size();
        remaining -= layer;
        for (int i = 0; i < layer; i++) {
            int leaf = leaves.poll();
            for (int v : adj.get(leaf)) {
                if (--degree[v] == 1) leaves.offer(v);   // v has just become a leaf
            }
        }
    }
    return new ArrayList<>(leaves);
}
```

O(n). Why at most two survivors: a longest path with an odd number of vertices has one middle vertex, and one with an even number has two.

---

## 6. Where topological sorting breaks

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| The graph has cycles, but you still need an order or a DP | No topological order exists | Collapse each strongly connected component into one vertex; the result is a DAG (Ch 25) |
| "Is the order unique?" | Many orders are usually valid | It's unique exactly when Kahn's queue never holds more than one vertex |
| Shortest paths with weights on a general graph | No DAG order to follow | Dijkstra / Bellman–Ford (Ch 23) |
| Longest *simple* path in a graph with cycles | NP-hard in general | Exploit special structure, or n ≤ 20 bitmask DP (Ch 32) |
| Edges given as `[course, prerequisite]` but read the wrong way | A reversed order, or wrong in-degrees | Comment each edge's meaning |

---

## 7. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| The lexicographically smallest valid order | Kahn's with a min-heap of ready vertices |
| The minimum number of semesters (with unlimited courses per semester) | Kahn's, level by level: the number of levels |
| At most k courses per semester | Bitmask DP (Ch 32, Parallel Courses II) |
| Count the paths from s to t in a DAG | `paths[v] = Σ paths[u]` in topological order (mod p) |
| Reachability between all pairs | Propagate ancestor sets in topological order (practice: All Ancestors / Course Schedule IV) |

---

## 8. Recognition

**Signals:**
* "Prerequisites", "dependencies", "must happen before", "build order", "install order" → a directed graph; **topological sort**.
* "Is it possible to finish all…?" → **cycle detection** via Kahn's count.
* "Earliest finish", "longest chain", "number of ways", along dependencies → **DP in topological order**.
* A grid or sequence where moves go strictly "upward" in some value → an **implicit DAG**; sort by that value.
* "Minimum height / centre of a tree" → **leaf peeling**.

**False friends:** undirected "dependencies" (they're just connectivity), and dependency graphs that contain cycles but need DP anyway (Ch 25).

---

## 9. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Reversed edge direction | Write "edge X → Y means X before Y" next to where the graph is built |
| A duplicate edge counted twice in an in-degree | Use a set of edges, or accept duplicates in both places consistently |
| Forgetting vertices that have no edges at all | Start the ready queue from *every* in-degree-0 vertex |
| Checking only that the queue emptied, not the output count | Compare `taken` with `numCourses` |
| Recursive DFS topological sort on 10⁵ vertices | Kahn's (iterative) |
| 1-indexed input | Convert once, at reading time |

---

## 10. Practice

1. **[Minimum Number of Vertices to Reach All Nodes](https://leetcode.com/problems/minimum-number-of-vertices-to-reach-all-nodes/)** *(Medium)*
2. **[Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/)** *(Medium)*
3. **[All Ancestors of a Node in a Directed Acyclic Graph](https://leetcode.com/problems/all-ancestors-of-a-node-in-a-directed-acyclic-graph/)** *(Medium)*
4. **[Course Schedule IV](https://leetcode.com/problems/course-schedule-iv/)** *(Medium)*
5. **[Loud and Rich](https://leetcode.com/problems/loud-and-rich/)** *(Medium)*
6. **[Build a Matrix With Conditions](https://leetcode.com/problems/build-a-matrix-with-conditions/)** *(Hard)*

**Stretch:** **[Largest Color Value in a Directed Graph](https://leetcode.com/problems/largest-color-value-in-a-directed-graph/)** *(Hard)* · **[Sort Items by Groups Respecting Dependencies](https://leetcode.com/problems/sort-items-by-groups-respecting-dependencies/)** *(Hard)*

<details><summary>Nudges</summary>

1. Minimum Vertices: every vertex with in-degree 0 must be chosen (nothing else reaches it), and those vertices together reach everything. Prove the second part.
2. Recipes: recipes and ingredients are both vertices; edge ingredient → recipe. Start Kahn's from the supplies.
3. All Ancestors: in topological order, each vertex's ancestor set = the union of (each parent + that parent's ancestors). Use sorted sets or bitsets.
4. Course Schedule IV: compute reachability for all pairs. Propagate in topological order, or use Floyd–Warshall on n ≤ 100 (Ch 23).
5. Loud and Rich: the edge "richer → poorer". In topological order, push down the quietest person found so far.
6. Build a Matrix: one topological sort for the row conditions and one for the column conditions, independently. Place number i at (rowPos[i], colPos[i]).
7. Stretch, Largest Color Value: `count[v][c]` = the most nodes of colour c on any path ending at v; propagate in Kahn's order. If not every node is processed, there's a cycle: return −1.
8. Stretch, Sort Items: two levels of topological sort. First sort the groups (give each ungrouped item its own group), then sort the items inside each group.
</details>

<details><summary>Key</summary>

Min Vertices → the in-degree-zero argument · Recipes → D1 on a mixed graph · All Ancestors → D1 propagating sets (D3 style) · Course Schedule IV → reachability via D1, or Floyd · Loud and Rich → D3 · Matrix With Conditions → two D1 runs · Largest Color Value → D3 with 26 counters + a cycle check · Sort Items → two-level D1
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Minimum Number of Vertices to Reach All Nodes</summary>

**Idea.** A vertex with in-degree 0 can't be reached from anywhere else, so it **must** be in the set. And those vertices are already enough: from any vertex v, walk backwards along incoming edges. In a DAG the walk can't repeat a vertex, so it must stop, and it can only stop at a vertex with in-degree 0. That vertex reaches v. So the answer is exactly the in-degree-0 vertices; no search is needed.

```java
public List<Integer> findSmallestSetOfVertices(int n, List<List<Integer>> edges) {
    boolean[] hasIncoming = new boolean[n];
    for (List<Integer> e : edges) hasIncoming[e.get(1)] = true;   // e = [from, to]
    List<Integer> result = new ArrayList<>();
    for (int v = 0; v < n; v++) {
        if (!hasIncoming[v]) result.add(v);              // in-degree 0: nothing else can reach v
    }
    return result;
}
```

**Complexity:** O(V + E) time, O(V) space.

**Trap:** Don't run a BFS or a topological sort: counting incoming edges is the whole solution. The "walk backwards" argument needs the graph to be acyclic, which the problem promises. Test `n = 6`, `[[0,1],[0,2],[2,5],[3,4],[4,2]]` → `[0,3]`.

</details>

<details><summary>Solution 2 · Find All Possible Recipes from Given Supplies</summary>

**Idea.** Recipes and ingredients are all vertices, with an edge from each ingredient to every recipe that uses it. A recipe's in-degree is the number of ingredients it still needs. Run Kahn's algorithm (D1), but start the ready queue with the **supplies**: they are available without being made. A recipe whose count reaches 0 can be made, and it becomes available for other recipes.

```java
public List<String> findAllRecipes(String[] recipes, List<List<String>> ingredients, String[] supplies) {
    Map<String, List<String>> usedIn = new HashMap<>();  // edge ingredient -> recipe that needs it
    Map<String, Integer> missing = new HashMap<>();      // recipe -> ingredients still missing (in-degree)
    for (int i = 0; i < recipes.length; i++) {
        missing.put(recipes[i], ingredients.get(i).size());
        for (String ing : ingredients.get(i)) {
            usedIn.computeIfAbsent(ing, k -> new ArrayList<>()).add(recipes[i]);
        }
    }
    ArrayDeque<String> ready = new ArrayDeque<>(Arrays.asList(supplies));   // available from the start
    List<String> made = new ArrayList<>();
    while (!ready.isEmpty()) {
        String item = ready.poll();
        for (String recipe : usedIn.getOrDefault(item, List.of())) {
            int left = missing.get(recipe) - 1;
            missing.put(recipe, left);
            if (left == 0) {                             // its last ingredient is now available
                made.add(recipe);
                ready.offer(recipe);                     // and it can be an ingredient itself
            }
        }
    }
    return made;
}
```

**Complexity:** O(total number of ingredients listed + number of supplies) map operations, each O(string length) for hashing.

**Trap:** Recipes that need each other in a cycle never reach 0, so they are correctly left out; no extra cycle check is needed. An ingredient that is neither a supply nor a recipe never becomes ready, so its recipes stay blocked. Test example 3: `burger` needs `sandwich`, which needs `bread`, giving `["bread","sandwich","burger"]`.

</details>

<details><summary>Solution 3 · All Ancestors of a Node in a Directed Acyclic Graph</summary>

**Idea.** A vertex's ancestors are its parents plus all of their ancestors. In topological order every parent is finished before its child, so run Kahn's algorithm (D1) and, when `u` comes out of the queue, push `u` and `u`'s whole ancestor set into each child. A `TreeSet` removes duplicates (two parents often share ancestors) and keeps each list sorted.

```java
public List<List<Integer>> getAncestors(int n, int[][] edges) {
    List<List<Integer>> after = new ArrayList<>();
    for (int i = 0; i < n; i++) after.add(new ArrayList<>());
    int[] indegree = new int[n];
    for (int[] e : edges) {                              // e = {from, to}: edge from -> to
        after.get(e[0]).add(e[1]);
        indegree[e[1]]++;
    }
    List<TreeSet<Integer>> ancestors = new ArrayList<>();   // sorted sets: the output must be sorted
    for (int i = 0; i < n; i++) ancestors.add(new TreeSet<>());
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int v = 0; v < n; v++) if (indegree[v] == 0) ready.offer(v);
    while (!ready.isEmpty()) {
        int u = ready.poll();                            // all of u's parents are done: its set is final
        for (int v : after.get(u)) {
            ancestors.get(v).add(u);                     // the parent itself
            ancestors.get(v).addAll(ancestors.get(u));   // and everything above it
            if (--indegree[v] == 0) ready.offer(v);
        }
    }
    List<List<Integer>> result = new ArrayList<>();
    for (TreeSet<Integer> set : ancestors) result.add(new ArrayList<>(set));
    return result;
}
```

**Complexity:** O(E · n log n) time in the worst case (each edge copies up to n ancestors), O(n²) space for the sets. With n ≤ 1000 and E ≤ 2000 that's fine.

**Trap:** Push the parent itself as well as its ancestors; forgetting `add(u)` loses every direct parent. A `List` instead of a set would hold the same ancestor many times. Test example 1 (`n = 8`): node 6 → `[0,1,2,3,4]`.

</details>

<details><summary>Solution 4 · Course Schedule IV</summary>

**Idea.** With up to 10⁴ queries, compute reachability for **all** pairs once, then answer each query in O(1). Propagate it in topological order (D1): when course `u` leaves the queue, its own prerequisites are complete, so each next course `v` gets `u` itself plus every prerequisite of `u`. This is All Ancestors again, stored in an n × n boolean table.

```java
public List<Boolean> checkIfPrerequisite(int numCourses, int[][] prerequisites, int[][] queries) {
    int n = numCourses;
    List<List<Integer>> after = new ArrayList<>();
    for (int i = 0; i < n; i++) after.add(new ArrayList<>());
    int[] indegree = new int[n];
    for (int[] p : prerequisites) {                      // p = {a, b}: a must come before b, edge a -> b
        after.get(p[0]).add(p[1]);
        indegree[p[1]]++;
    }
    boolean[][] isPre = new boolean[n][n];               // isPre[a][b]: a is a (direct or indirect) prerequisite of b
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int c = 0; c < n; c++) if (indegree[c] == 0) ready.offer(c);
    while (!ready.isEmpty()) {
        int u = ready.poll();                            // u's prerequisites are all known now
        for (int v : after.get(u)) {
            isPre[u][v] = true;
            for (int a = 0; a < n; a++) {
                if (isPre[a][u]) isPre[a][v] = true;     // a prerequisite of u is one of v too
            }
            if (--indegree[v] == 0) ready.offer(v);
        }
    }
    List<Boolean> answers = new ArrayList<>();
    for (int[] q : queries) answers.add(isPre[q[0]][q[1]]);
    return answers;
}
```

**Complexity:** O(n · E + Q) time, where E ≤ n²/2 prerequisites, so at most about 5·10⁵ for n = 100. O(n²) space.

**Trap:** The edge direction is the **opposite** of Course Schedule I: here `[a, b]` means a comes before b, so the edge is `a → b`. Running a BFS per query also works for n = 100, but the table is the clean version. Test `n = 2`, `[[1,0]]`, queries `[[0,1],[1,0]]` → `[false,true]`.

</details>

<details><summary>Solution 5 · Loud and Rich</summary>

**Idea.** Draw an edge from each richer person to each poorer one. The people at least as rich as `x` are `x` and everyone with a path to `x`, so `answer[x]` = the quietest of `x` and of `answer[p]` over x's richer neighbours p. That depends only on predecessors: D3's DP in topological order. Start with `answer[x] = x` and push the quietest person found so far down each edge inside Kahn's loop.

```java
public int[] loudAndRich(int[][] richer, int[] quiet) {
    int n = quiet.length;
    List<List<Integer>> poorer = new ArrayList<>();      // edge richer -> poorer
    for (int i = 0; i < n; i++) poorer.add(new ArrayList<>());
    int[] indegree = new int[n];
    for (int[] r : richer) {                             // r = {a, b}: a is richer than b
        poorer.get(r[0]).add(r[1]);
        indegree[r[1]]++;
    }
    int[] answer = new int[n];                           // the quietest person known to be at least as rich
    for (int x = 0; x < n; x++) answer[x] = x;           // x counts as "at least as rich" as x
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int x = 0; x < n; x++) if (indegree[x] == 0) ready.offer(x);
    while (!ready.isEmpty()) {
        int u = ready.poll();                            // everyone richer than u is done: answer[u] is final
        for (int v : poorer.get(u)) {
            if (quiet[answer[u]] < quiet[answer[v]]) answer[v] = answer[u];   // push the quietest down
            if (--indegree[v] == 0) ready.offer(v);
        }
    }
    return answer;
}
```

**Complexity:** O(n + E) time and space.

**Trap:** Compare `quiet[answer[u]]` with `quiet[answer[v]]`, the quietness of the best people found, not `quiet[u]` with `quiet[v]`. The answer holds a **person** (an index), not a quietness value. Test `richer = []`, `quiet = [0]` → `[0]`, and example 1 → `[5,5,2,5,4,5,6,7]`.

</details>

<details><summary>Solution 6 · Build a Matrix With Conditions</summary>

**Idea.** The row conditions only care about rows, and the column conditions only about columns, so solve them separately. A topological sort of the row conditions gives the order of the numbers from top to bottom; put the i-th number in row i. Do the same for columns. Each number then gets a unique row and a unique column, so number x goes at `(rowOf[x], colOf[x])` and no two numbers share a cell.

```java
public int[][] buildMatrix(int k, int[][] rowConditions, int[][] colConditions) {
    int[] rowOrder = topoOrder(k, rowConditions);       // the rows and the columns are independent
    int[] colOrder = topoOrder(k, colConditions);
    if (rowOrder == null || colOrder == null) return new int[0][0];   // a cycle: impossible
    int[] rowOf = new int[k + 1], colOf = new int[k + 1];
    for (int i = 0; i < k; i++) {
        rowOf[rowOrder[i]] = i;                          // the i-th number in row order goes in row i
        colOf[colOrder[i]] = i;
    }
    int[][] matrix = new int[k][k];
    for (int x = 1; x <= k; x++) matrix[rowOf[x]][colOf[x]] = x;
    return matrix;
}

// Kahn's algorithm (D1) on the numbers 1..k; {a, b} means a before b. Returns null on a cycle.
private int[] topoOrder(int k, int[][] conditions) {
    List<List<Integer>> after = new ArrayList<>();
    for (int i = 0; i <= k; i++) after.add(new ArrayList<>());
    int[] indegree = new int[k + 1];
    for (int[] c : conditions) {                         // a duplicate condition adds to both, consistently
        after.get(c[0]).add(c[1]);
        indegree[c[1]]++;
    }
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int x = 1; x <= k; x++) if (indegree[x] == 0) ready.offer(x);
    int[] order = new int[k];
    int taken = 0;
    while (!ready.isEmpty()) {
        int u = ready.poll();
        order[taken++] = u;
        for (int v : after.get(u)) if (--indegree[v] == 0) ready.offer(v);
    }
    return taken == k ? order : null;
}
```

**Complexity:** O(k² + n) time, where n is the number of conditions (filling the k × k matrix dominates). O(k²) space.

**Trap:** If either sort leaves numbers out, the conditions have a cycle and the answer is an empty matrix. Conditions can repeat (example 2 has `[2,3]` twice); a list counts a repeat in both the edge list and the in-degree, so it stays consistent. Numbers are 1-indexed, so size the arrays `k + 1`. Test example 2 → `[]`.

</details>

<details><summary>Solution Stretch 1 · Largest Color Value in a Directed Graph</summary>

**Idea.** We can't track "the best path" with one number, because the winning colour differs from path to path. So keep 26 numbers per node: `count[v][c]` = the most nodes of colour c on any path ending at v. In Kahn's order (D3), each node receives the maximum of its predecessors' counters, then adds 1 for its own colour. The answer is the largest counter anywhere. If Kahn's loop processes fewer than n nodes, there is a cycle (D1's shortfall argument), so return -1.

```java
public int largestPathValue(String colors, int[][] edges) {
    int n = colors.length();
    List<List<Integer>> after = new ArrayList<>();
    for (int i = 0; i < n; i++) after.add(new ArrayList<>());
    int[] indegree = new int[n];
    for (int[] e : edges) {                              // e = {from, to}
        after.get(e[0]).add(e[1]);
        indegree[e[1]]++;
    }
    int[][] count = new int[n][26];   // count[v][c] = most nodes of colour c on a path ending at v
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int v = 0; v < n; v++) if (indegree[v] == 0) ready.offer(v);
    int processed = 0, best = 0;
    while (!ready.isEmpty()) {
        int u = ready.poll();
        processed++;
        count[u][colors.charAt(u) - 'a']++;              // all predecessors are in: now add u itself
        for (int c = 0; c < 26; c++) best = Math.max(best, count[u][c]);
        for (int v : after.get(u)) {
            for (int c = 0; c < 26; c++) count[v][c] = Math.max(count[v][c], count[u][c]);   // extend u's paths to v
            if (--indegree[v] == 0) ready.offer(v);
        }
    }
    return processed == n ? best : -1;                   // some node never got free: a cycle
}
```

**Complexity:** O(26 · (n + E)) time, O(26 · n) space.

**Trap:** Add the node's own colour when it is **taken out** of the queue, after all predecessors have pushed into it. Adding it earlier lets a later predecessor's `max` overwrite it. A self-loop (`[[0,0]]`) is a cycle → -1. Test `"abaca"`, `[[0,1],[0,2],[2,3],[3,4]]` → 3.

</details>

<details><summary>Solution Stretch 2 · Sort Items by Groups Respecting Dependencies</summary>

**Idea.** Two topological sorts. First give every ungrouped item a new group of its own, so every item has a group. Each rule "a before b" is an edge between the items, and, if a and b are in different groups, also an edge between their groups. Sort the groups (the order of the blocks) and sort the items (the order inside each block). Then walk the groups in their order, and output each group's items in the item order. If either sort hits a cycle, there is no answer.

```java
public int[] sortItems(int n, int m, int[] group, List<List<Integer>> beforeItems) {
    int[] groupOf = group.clone();
    int groups = m;
    for (int i = 0; i < n; i++) if (groupOf[i] == -1) groupOf[i] = groups++;   // a group of its own
    List<List<Integer>> itemAfter = emptyLists(n), groupAfter = emptyLists(groups);
    int[] itemIn = new int[n], groupIn = new int[groups];
    for (int b = 0; b < n; b++) {
        for (int a : beforeItems.get(b)) {               // a must come before b
            itemAfter.get(a).add(b);
            itemIn[b]++;
            if (groupOf[a] != groupOf[b]) {              // so a's group must come before b's group
                groupAfter.get(groupOf[a]).add(groupOf[b]);
                groupIn[groupOf[b]]++;
            }
        }
    }
    List<Integer> itemOrder = topoOrder(itemAfter, itemIn);
    List<Integer> groupOrder = topoOrder(groupAfter, groupIn);
    if (itemOrder == null || groupOrder == null) return new int[0];
    List<List<Integer>> members = emptyLists(groups);
    for (int item : itemOrder) members.get(groupOf[item]).add(item);   // keeps the item order inside each group
    int[] result = new int[n];
    int k = 0;
    for (int g : groupOrder) for (int item : members.get(g)) result[k++] = item;
    return result;
}

// Kahn's algorithm (D1). Returns null if there is a cycle.
private List<Integer> topoOrder(List<List<Integer>> after, int[] indegree) {
    ArrayDeque<Integer> ready = new ArrayDeque<>();
    for (int v = 0; v < indegree.length; v++) if (indegree[v] == 0) ready.offer(v);
    List<Integer> order = new ArrayList<>();
    while (!ready.isEmpty()) {
        int u = ready.poll();
        order.add(u);
        for (int v : after.get(u)) if (--indegree[v] == 0) ready.offer(v);
    }
    return order.size() == indegree.length ? order : null;
}

private List<List<Integer>> emptyLists(int count) {
    List<List<Integer>> lists = new ArrayList<>();
    for (int i = 0; i < count; i++) lists.add(new ArrayList<>());
    return lists;
}
```

**Complexity:** O(n + m + E) time and space, where E is the total length of `beforeItems`.

**Trap:** Ungrouped items (`-1`) must each get their **own** group id; putting them all in one shared "-1 group" forces them together and wrongly creates cycles. Only edges between different groups go into the group graph, or a group gets an edge to itself. Test example 2, where items 3, 4 and 6 (all in group 0) must each come before the next in a circle → `[]`.

</details>

---

## 11. Self-test

<details><summary>1. Prove that every DAG has a vertex with in-degree 0.</summary>

If every vertex had an incoming edge, you could walk backwards along incoming edges forever. With finitely many vertices, the walk would repeat one, and that's a cycle, contradicting acyclicity.
</details>

<details><summary>2. Why does Kahn's algorithm leave vertices unprocessed exactly when there's a cycle?</summary>

Every vertex on a cycle has an incoming edge from the cycle, so its in-degree can never reach 0. Conversely, if vertices are left over, each has an incoming edge from another leftover vertex, and walking backwards finds a cycle.
</details>

<details><summary>3. Why does reverse finishing order (DFS) give a topological order?</summary>

For an edge u → v in a DAG, v finishes before u: either v is explored from u, or it had already finished. So in reverse finishing order, u comes before v.
</details>

<details><summary>4. In the alien alphabet, why compare only adjacent words, and only up to the first difference?</summary>

Lexicographic order is decided by the first differing position, and later positions don't constrain the alphabet. Adjacent pairs suffice because if every adjacent pair is in order, the whole list is.
</details>

<details><summary>5. Why can longest paths be computed efficiently on DAGs but not on general graphs?</summary>

In topological order, each vertex's predecessors are final before it, so one pass suffices. With cycles there's no such order, and longest simple path is NP-hard in general.
</details>

---

## 12. Exit gate

Move on when you can:

* prove the DAG ⟺ topological-order theorem, and explain how the proof becomes Kahn's algorithm;
* write Kahn's algorithm (with cycle detection) and the DFS reverse-finishing-order version from blank files;
* solve the alien alphabet from a blank file, including both contradiction cases;
* write a DP in topological order (Parallel Courses III) and explain why each value is final when it's used;
* solve 5 of the 6 practice problems.
