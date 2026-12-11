# Mixed Set V — after Chapter 25

> 25 problems, unlabeled, drawn from Ch 1–25

Same rules as before. For graph-flavoured problems, the first line you write must be **the model**: what the vertices are, what the edges are, and whether edges are weighted or directed. Then choose the algorithm (Ch 23 §9 for paths). Perform mode: Medium 25 minutes, Hard 45 minutes. The target is ≥ 70% solved and ≥ 70% chosen correctly.

**Checkpoint:** this set at ≥ 70%, and 3 of 4 solved in most contests.

---

## The set

1. [Number of Closed Islands](https://leetcode.com/problems/number-of-closed-islands/)
2. [Reorder Routes to Make All Paths Lead to the City Zero](https://leetcode.com/problems/reorder-routes-to-make-all-paths-lead-to-the-city-zero/)
3. [Minimize Hamming Distance After Swap Operations](https://leetcode.com/problems/minimize-hamming-distance-after-swap-operations/)
4. [Time Needed to Inform All Employees](https://leetcode.com/problems/time-needed-to-inform-all-employees/)
5. [Count Sub Islands](https://leetcode.com/problems/count-sub-islands/)
6. [Shortest Path with Alternating Colors](https://leetcode.com/problems/shortest-path-with-alternating-colors/)
7. [Maximal Network Rank](https://leetcode.com/problems/maximal-network-rank/)
8. [Find the Safest Path in a Grid](https://leetcode.com/problems/find-the-safest-path-in-a-grid/)
9. [Count Unreachable Pairs of Nodes in an Undirected Graph](https://leetcode.com/problems/count-unreachable-pairs-of-nodes-in-an-undirected-graph/)
10. [Path With Maximum Gold](https://leetcode.com/problems/path-with-maximum-gold/)
11. [Minimum Score of a Path Between Two Cities](https://leetcode.com/problems/minimum-score-of-a-path-between-two-cities/)
12. [Regions Cut By Slashes](https://leetcode.com/problems/regions-cut-by-slashes/)
13. [Number of Restricted Paths From First to Last Node](https://leetcode.com/problems/number-of-restricted-paths-from-first-to-last-node/)
14. [Coloring A Border](https://leetcode.com/problems/coloring-a-border/)
15. [Maximum Total Importance of Roads](https://leetcode.com/problems/maximum-total-importance-of-roads/)
16. [Count the Number of Complete Components](https://leetcode.com/problems/count-the-number-of-complete-components/)
17. [Escape the Spreading Fire](https://leetcode.com/problems/escape-the-spreading-fire/)
18. [Trapping Rain Water II](https://leetcode.com/problems/trapping-rain-water-ii/)
19. [Process Restricted Friend Requests](https://leetcode.com/problems/process-restricted-friend-requests/)
20. [Minimum Moves to Move a Box to Their Target Location](https://leetcode.com/problems/minimum-moves-to-move-a-box-to-their-target-location/)
21. [Divide Nodes Into the Maximum Number of Groups](https://leetcode.com/problems/divide-nodes-into-the-maximum-number-of-groups/)
22. [Cut Off Trees for Golf Event](https://leetcode.com/problems/cut-off-trees-for-golf-event/)
23. [Minimum Cost Walk in Weighted Graph](https://leetcode.com/problems/minimum-cost-walk-in-weighted-graph/)
24. [Maximum Number of Points From Grid Queries](https://leetcode.com/problems/maximum-number-of-points-from-grid-queries/)
25. [Minimum Rounds to Complete All Tasks](https://leetcode.com/problems/minimum-rounds-to-complete-all-tasks/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Flood fill from the border, then count | 21 | Sink every land component touching the border first; count what's left |
| 2 | DFS with edge-direction flags | 21 | Traverse as undirected from 0; count the edges that point away from 0 |
| 3 | DSU + multiset compare per group | 24, 7 | Positions in one swap-group can be arranged freely; match the value counts per group |
| 4 | Tree DFS, maximum path cost | 19, 21 | Time to reach a node = the parent's time + the parent's inform time; take the max |
| 5 | Flood fill with a containment check | 21 | A grid-2 island counts if none of its cells is water in grid 1 |
| 6 | BFS on (node, last colour) | 21 | Augmented state: the colour of the last edge used |
| 7 | Degrees + an adjacency check | 21 | deg[a] + deg[b] − (1 if a–b is an edge); try all pairs |
| 8 | Multi-source BFS + binary search (or max-min Dijkstra) | 21, 10, 23 | Distance from every cell to the nearest thief, then maximise the minimum along a path |
| 9 | Components + counting | 21, 24 | Σ size · (n − size) / 2, using `long` |
| 10 | Backtracking | 6 | DFS from every gold cell, undoing as you return |
| 11 | Component minimum edge | 21, 24 | You can reuse roads, so the answer is the smallest edge in 1's component |
| 12 | Upscale to 3×3, or DSU on triangles | 21, 24 | Draw the slashes on a 3× grid and count regions |
| 13 | Dijkstra + DAG DP by distance | 23, 22 | Restricted edges go strictly down in distance-to-n: count paths in that order |
| 14 | Flood fill + border rule | 21 | A component cell is on the border if a neighbour is outside or differs |
| 15 | Greedy: sort by degree | 2, 9 | The highest degree gets the highest value (exchange argument) |
| 16 | Components + edge count check | 21, 24 | A component of size k is complete iff it has k(k − 1)/2 edges |
| 17 | Binary search on the wait + BFS (or two BFS) | 10, 21 | Fire arrival times by multi-source BFS; can you stay ahead of them after waiting w? |
| 18 | Heap BFS from the boundary | 15, 23 | Process the lowest boundary cell first; water level = the max seen so far |
| 19 | DSU with tentative unions | 24 | Accept a request only if it wouldn't merge any restricted pair |
| 20 | BFS on (box, player) with an inner reachability BFS | 21 | The state is the box position + the player's side; a push costs 1 |
| 21 | Bipartite check + BFS depth per component | 21 | Not bipartite → −1; otherwise the sum over components of the max BFS depth |
| 22 | Sort trees + repeated BFS | 9, 21 | Visit the trees in height order; sum the BFS distances between them |
| 23 | DSU with component AND | 24, 17 | Within a component you can walk every edge, so the answer is the AND of all its edges |
| 24 | Offline sorted queries + heap expansion | 15, 24 | Expand from (0, 0) by increasing cell value; answer queries in sorted order |
| 25 | Counting + ⌈f / 3⌉ | 7, 18 | Impossible if some count is 1; otherwise ⌈f / 3⌉ rounds per task |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. Every problem here is on LeetCode: each solution is the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Number of Closed Islands</summary>

**Idea.** An island is closed unless some of its land touches the grid's edge. So first flood-fill every land cell on the border, turning its whole island into water. Every island that's left can't reach the edge. Count those with one more flood fill each.

```java
public int closedIsland(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    for (int r = 0; r < m; r++) { sink(grid, r, 0); sink(grid, r, n - 1); }   // land touching the border
    for (int c = 0; c < n; c++) { sink(grid, 0, c); sink(grid, m - 1, c); }   // can never be closed
    int count = 0;
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 0) {           // every island left is surrounded by water
                count++;
                sink(grid, r, c);
            }
        }
    }
    return count;
}

private void sink(int[][] grid, int r, int c) {   // flood fill: turn a whole island (0s) into water (1s)
    if (r < 0 || c < 0 || r >= grid.length || c >= grid[0].length || grid[r][c] != 0) return;
    grid[r][c] = 1;                               // mark as visited by making it water
    sink(grid, r + 1, c);
    sink(grid, r - 1, c);
    sink(grid, r, c + 1);
    sink(grid, r, c - 1);
}
```

**Complexity:** O(m·n) time, O(m·n) recursion stack in the worst case (a 100×100 grid, which fits).

**Trap:** Here **0 is land** and 1 is water, the opposite of Number of Islands. Sink the border islands **before** counting, not during. Test a grid that is all land → 0.

</details>

<details><summary>Solution 2 · Reorder Routes to Make All Paths Lead to the City Zero</summary>

**Idea.** The model: cities are vertices, roads are directed edges, and ignoring direction they form a tree. Store each road in both directions with a flag: 1 if walking that way follows the road as given. Traverse from city 0. Every edge you cross while walking outward must point back toward 0, so each flagged (outward-pointing) road you cross needs one flip.

```java
public int minReorder(int n, int[][] connections) {
    List<List<int[]>> adj = new ArrayList<>();          // {neighbour, 1 if the road points away from us}
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] c : connections) {
        adj.get(c[0]).add(new int[]{c[1], 1});          // walking a → b follows the road: away from 0
        adj.get(c[1]).add(new int[]{c[0], 0});          // walking b → a goes against it: already toward 0
    }
    boolean[] visited = new boolean[n];
    Deque<Integer> stack = new ArrayDeque<>();          // iterative DFS: a 5·10^4 chain is too deep to recurse
    stack.push(0);
    visited[0] = true;
    int flips = 0;
    while (!stack.isEmpty()) {
        int city = stack.pop();
        for (int[] e : adj.get(city)) {
            if (visited[e[0]]) continue;                // the parent: that road was handled already
            visited[e[0]] = true;
            flips += e[1];                              // the road points away from 0: flip it
            stack.push(e[0]);
        }
    }
    return flips;
}
```

**Complexity:** O(n) time and space.

**Trap:** Without the reverse entries, the traversal from 0 can't reach cities whose road points toward 0. n goes up to 5·10⁴ and the tree can be a chain, so use an explicit stack rather than recursion. Test `[[1,0],[2,0]]` → 0.

</details>

<details><summary>Solution 3 · Minimize Hamming Distance After Swap Operations</summary>

**Idea.** Swaps can be repeated and chained, so within one connected group of positions (union the swap pairs) the values can be arranged in any order. Count the source values in each group. For each position, if its target value is still available in its group, use one up; otherwise that position stays different.

```java
// DSU from Ch 24 §0
static final class DSU {
    private final int[] parent, size;
    private int components;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }

    int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) { int next = parent[x]; parent[x] = root; x = next; }
        return root;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }

    boolean connected(int a, int b) { return find(a) == find(b); }
    int sizeOf(int x) { return size[find(x)]; }
    int components() { return components; }
}

public int minimumHammingDistance(int[] source, int[] target, int[][] allowedSwaps) {
    int n = source.length;
    DSU dsu = new DSU(n);
    for (int[] s : allowedSwaps) dsu.union(s[0], s[1]);          // swaps chain: a whole group can be rearranged freely
    Map<Integer, Map<Integer, Integer>> groups = new HashMap<>(); // group root → (value → count) in source
    for (int i = 0; i < n; i++) {
        groups.computeIfAbsent(dsu.find(i), k -> new HashMap<>()).merge(source[i], 1, Integer::sum);
    }
    int distance = 0;
    for (int i = 0; i < n; i++) {
        Map<Integer, Integer> counts = groups.get(dsu.find(i));
        int have = counts.getOrDefault(target[i], 0);
        if (have > 0) counts.put(target[i], have - 1);           // a matching value in the same group: use it up
        else distance++;                                         // nothing in the group can match this position
    }
    return distance;
}
```

**Complexity:** O(n + s · α(n)) time, where s is the number of swaps; O(n) space.

**Trap:** A group is any connected set of positions, not just the pairs given directly: [0,4],[4,2] lets 0 and 2 swap. Compare the values as counts per group, not by position. Test no swaps at all → plain Hamming distance.

</details>

<details><summary>Solution 4 · Time Needed to Inform All Employees</summary>

**Idea.** The managers form a tree rooted at the head. An employee hears the news when their manager does, plus the manager's `informTime`. Walk down from the head, filling in each person's time from their manager's. The answer is the largest time, the last person to hear.

```java
public int numOfMinutes(int n, int headID, int[] manager, int[] informTime) {
    List<List<Integer>> reports = new ArrayList<>();         // the tree: manager → direct reports
    for (int i = 0; i < n; i++) reports.add(new ArrayList<>());
    for (int i = 0; i < n; i++) if (manager[i] != -1) reports.get(manager[i]).add(i);
    int[] heardAt = new int[n];                              // minute at which employee i hears the news
    Deque<Integer> stack = new ArrayDeque<>();               // iterative: a chain of 10^5 is too deep to recurse
    stack.push(headID);
    int answer = 0;
    while (!stack.isEmpty()) {
        int boss = stack.pop();
        answer = Math.max(answer, heardAt[boss]);            // everyone is informed when the last one hears
        for (int e : reports.get(boss)) {
            heardAt[e] = heardAt[boss] + informTime[boss];   // the boss's time to pass it on
            stack.push(e);
        }
    }
    return answer;
}
```

**Complexity:** O(n) time and space.

**Trap:** Add the **manager's** inform time, not the employee's own. The company can be a chain of 10⁵ people, so walk with an explicit stack rather than recursion. The total is at most 10⁵ × 1000 = 10⁸, which fits in `int`. Test a single employee → 0.

</details>

<details><summary>Solution 5 · Count Sub Islands</summary>

**Idea.** Flood-fill each island in grid 2. It's a sub-island only if every one of its cells is land in grid 1. Track that with a flag while the fill visits each cell, and count the island if the flag is still true at the end.

```java
public int countSubIslands(int[][] grid1, int[][] grid2) {
    int m = grid2.length, n = grid2[0].length, count = 0;
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (grid2[r][c] != 1) continue;
            boolean inside = true;                        // is every cell of this island land in grid1?
            Deque<int[]> queue = new ArrayDeque<>();      // BFS: an island of 2.5·10^5 cells is too deep to recurse
            queue.offer(new int[]{r, c});
            grid2[r][c] = 0;                              // visited
            while (!queue.isEmpty()) {
                int[] cell = queue.poll();
                if (grid1[cell[0]][cell[1]] == 0) inside = false;   // keep going: the whole island must be sunk
                for (int[] d : dirs) {
                    int nr = cell[0] + d[0], nc = cell[1] + d[1];
                    if (nr < 0 || nc < 0 || nr >= m || nc >= n || grid2[nr][nc] != 1) continue;
                    grid2[nr][nc] = 0;
                    queue.offer(new int[]{nr, nc});
                }
            }
            if (inside) count++;
        }
    }
    return count;
}
```

**Complexity:** O(m·n) time and space.

**Trap:** Don't stop the fill at the first cell that is water in grid 1. The rest of the island would stay unvisited and later be counted as a separate island. With a recursive fill, `ok = ok && fill(...)` short-circuits and has the same bug. The grid can be 500×500, so a single island has up to 2.5·10⁵ cells; this uses BFS with a queue instead of recursion.

</details>

<details><summary>Solution 6 · Shortest Path with Alternating Colors</summary>

**Idea.** The model: vertices are nodes and edges are directed and coloured. The rule depends on the colour of the last edge, so make that part of the state: BFS over (node, colour of the last edge). From state (u, c), you may only take edges of the other colour. Start from both (0, red) and (0, blue) at distance 0, and each node's answer is the better of its two states.

```java
public int[] shortestAlternatingPaths(int n, int[][] redEdges, int[][] blueEdges) {
    List<List<int[]>> adj = new ArrayList<>();               // {to, colour}: 0 = red, 1 = blue
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : redEdges) adj.get(e[0]).add(new int[]{e[1], 0});
    for (int[] e : blueEdges) adj.get(e[0]).add(new int[]{e[1], 1});
    int[][] dist = new int[n][2];                            // dist[node][c] = shortest path whose last edge has colour c
    for (int[] row : dist) Arrays.fill(row, -1);
    dist[0][0] = dist[0][1] = 0;                             // at the start, either colour may come next
    Deque<int[]> queue = new ArrayDeque<>();                 // state = {node, colour of the last edge}
    queue.offer(new int[]{0, 0});
    queue.offer(new int[]{0, 1});
    while (!queue.isEmpty()) {
        int[] s = queue.poll();
        for (int[] e : adj.get(s[0])) {
            if (e[1] == s[1] || dist[e[0]][e[1]] != -1) continue;   // must switch colour; skip seen states
            dist[e[0]][e[1]] = dist[s[0]][s[1]] + 1;
            queue.offer(new int[]{e[0], e[1]});
        }
    }
    int[] answer = new int[n];
    for (int i = 0; i < n; i++) {
        int red = dist[i][0], blue = dist[i][1];
        if (red == -1 || blue == -1) answer[i] = Math.max(red, blue);   // at most one is reachable
        else answer[i] = Math.min(red, blue);
    }
    return answer;
}
```

**Complexity:** O(n + e) time, where e is the number of edges; O(n + e) space.

**Trap:** Marking only nodes as visited is wrong: reaching a node by a red edge doesn't make the blue-edge arrival useless. Self-loops and parallel edges are allowed, and a self-loop can be the only way to switch colour. Test red `[[0,1],[1,2]]`, blue `[[1,1]]` → `[0,1,3]`.

</details>

<details><summary>Solution 7 · Maximal Network Rank</summary>

**Idea.** The rank of a pair is the roads touching either city: `degree[a] + degree[b]`, minus 1 if a road joins a and b directly, because that road was counted twice. With n ≤ 100, try every pair, using an adjacency matrix for the "directly joined" check.

```java
public int maximalNetworkRank(int n, int[][] roads) {
    int[] degree = new int[n];
    boolean[][] connected = new boolean[n][n];
    for (int[] r : roads) {
        degree[r[0]]++;
        degree[r[1]]++;
        connected[r[0]][r[1]] = connected[r[1]][r[0]] = true;
    }
    int best = 0;
    for (int a = 0; a < n; a++) {
        for (int b = a + 1; b < n; b++) {
            int rank = degree[a] + degree[b] - (connected[a][b] ? 1 : 0);   // a shared road counts once
            best = Math.max(best, rank);
        }
    }
    return best;
}
```

**Complexity:** O(n² + e) time, O(n²) space.

**Trap:** Subtract the shared road only when a and b are directly connected. Taking just the two largest degrees isn't safe either, because of that minus 1 and because of ties. Test no roads → 0.

</details>

<details><summary>Solution 8 · Find the Safest Path in a Grid</summary>

**Idea.** First, the distance from every cell to its nearest thief: one multi-source BFS that starts from all thieves at once. Then binary search the answer s: can you walk from corner to corner using only cells with distance ≥ s? That is a plain BFS, and it's monotonic: if s works, every smaller s works too.

```java
private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

public int maximumSafenessFactor(List<List<Integer>> grid) {
    int n = grid.size();
    int[][] dist = new int[n][n];                    // Manhattan distance to the nearest thief
    for (int[] row : dist) Arrays.fill(row, -1);
    Deque<int[]> queue = new ArrayDeque<>();
    for (int r = 0; r < n; r++) {
        for (int c = 0; c < n; c++) {
            if (grid.get(r).get(c) == 1) {           // multi-source BFS: every thief starts at distance 0
                dist[r][c] = 0;
                queue.offer(new int[]{r, c});
            }
        }
    }
    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        for (int[] d : DIRS) {
            int nr = cell[0] + d[0], nc = cell[1] + d[1];
            if (nr < 0 || nc < 0 || nr >= n || nc >= n || dist[nr][nc] != -1) continue;
            dist[nr][nc] = dist[cell[0]][cell[1]] + 1;
            queue.offer(new int[]{nr, nc});
        }
    }
    int lo = 0, hi = Math.min(dist[0][0], dist[n - 1][n - 1]);   // the path contains both corners
    while (lo < hi) {                                // the largest safeness that still lets us through
        int mid = (lo + hi + 1) / 2;
        if (canCross(dist, mid)) lo = mid;
        else hi = mid - 1;
    }
    return lo;
}

// Can we walk from (0, 0) to (n-1, n-1) using only cells at distance ≥ safe from every thief?
private boolean canCross(int[][] dist, int safe) {
    int n = dist.length;
    boolean[][] seen = new boolean[n][n];
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[]{0, 0});
    seen[0][0] = true;
    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        if (cell[0] == n - 1 && cell[1] == n - 1) return true;
        for (int[] d : DIRS) {
            int nr = cell[0] + d[0], nc = cell[1] + d[1];
            if (nr < 0 || nc < 0 || nr >= n || nc >= n || seen[nr][nc] || dist[nr][nc] < safe) continue;
            seen[nr][nc] = true;
            queue.offer(new int[]{nr, nc});
        }
    }
    return false;
}
```

**Complexity:** O(n² log n) time, O(n²) space.

**Trap:** Running a separate BFS from each thief is O(n⁴); start all the thieves in one queue. The path includes both corners, so the answer can't be more than `min(dist[0][0], dist[n−1][n−1])`. Use that as the upper bound. Test a thief in a corner → 0.

</details>

<details><summary>Solution 9 · Count Unreachable Pairs of Nodes in an Undirected Graph</summary>

**Idea.** Two nodes are unreachable exactly when they're in different components. Find the components with a DSU. A component of size s has s · (n − s) pairs with nodes outside it. Adding that over all components counts each pair twice (once from each side), so halve the total.

```java
// DSU from Ch 24 §0
static final class DSU {
    private final int[] parent, size;
    private int components;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }

    int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) { int next = parent[x]; parent[x] = root; x = next; }
        return root;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }

    boolean connected(int a, int b) { return find(a) == find(b); }
    int sizeOf(int x) { return size[find(x)]; }
    int components() { return components; }
}

public long countPairs(int n, int[][] edges) {
    DSU dsu = new DSU(n);
    for (int[] e : edges) dsu.union(e[0], e[1]);
    long pairs = 0;
    for (int i = 0; i < n; i++) {
        if (dsu.find(i) == i) {                     // one root per component
            long size = dsu.sizeOf(i);
            pairs += size * (n - size);             // each node here × each node elsewhere
        }
    }
    return pairs / 2;                               // every pair was counted from both of its sides
}
```

**Complexity:** O(n + e · α(n)) time, O(n) space.

**Trap:** The answer can reach about n²/2 = 5·10⁹ for n = 10⁵ with no edges. So `size` and the total must be `long`; `size * (n - size)` in `int` overflows. Test no edges with n = 10⁵ → 4999950000.

</details>

<details><summary>Solution 10 · Path With Maximum Gold</summary>

**Idea.** Try every gold cell as a start and backtrack: take the cell's gold, mark it as used by setting it to 0, explore the four neighbours, then put the gold back. At most 25 cells hold gold, and each cell has at most 3 new directions after the first step, so the search is small.

```java
public int getMaximumGold(int[][] grid) {
    int best = 0;
    for (int r = 0; r < grid.length; r++)
        for (int c = 0; c < grid[0].length; c++)
            if (grid[r][c] > 0) best = Math.max(best, collect(grid, r, c));   // try every starting cell
    return best;
}

// The most gold on a path that starts at (r, c) and never revisits a cell.
private int collect(int[][] grid, int r, int c) {
    if (r < 0 || c < 0 || r >= grid.length || c >= grid[0].length || grid[r][c] == 0) return 0;
    int gold = grid[r][c];
    grid[r][c] = 0;                                  // choose: mark as used on this path
    int bestNext = Math.max(Math.max(collect(grid, r + 1, c), collect(grid, r - 1, c)),
                            Math.max(collect(grid, r, c + 1), collect(grid, r, c - 1)));
    grid[r][c] = gold;                               // undo: other paths may use this cell
    return gold + bestNext;
}
```

**Complexity:** O(g · 3^g) time in the worst case, where g ≤ 25 is the number of gold cells; O(g) stack.

**Trap:** Restore the cell after exploring (the undo). Otherwise other paths can't use it and the answer comes out too small. The test checks that the grid is unchanged afterwards. Test a grid with no gold → 0.

</details>

<details><summary>Solution 11 · Minimum Score of a Path Between Two Cities</summary>

**Idea.** The model: cities are vertices and roads are undirected weighted edges. A path may repeat roads and cities, so from 1 you can detour along **any** road in 1's component and then continue to n. The score is therefore the smallest road anywhere in the component containing 1 (and n). Union all the roads, then take the minimum over the roads in 1's component.

```java
// DSU from Ch 24 §0
static final class DSU {
    private final int[] parent, size;
    private int components;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }

    int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) { int next = parent[x]; parent[x] = root; x = next; }
        return root;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }

    boolean connected(int a, int b) { return find(a) == find(b); }
    int sizeOf(int x) { return size[find(x)]; }
    int components() { return components; }
}

public int minScore(int n, int[][] roads) {
    DSU dsu = new DSU(n + 1);                        // cities are 1..n
    for (int[] r : roads) dsu.union(r[0], r[1]);
    int best = Integer.MAX_VALUE;
    for (int[] r : roads) {
        if (dsu.connected(r[0], 1)) best = Math.min(best, r[2]);   // any road in 1's component can be walked on the way
    }
    return best;
}
```

**Complexity:** O(n + e · α(n)) time, O(n) space.

**Trap:** This is not a shortest-path problem: Dijkstra answers a different question. Only look at roads whose ends are in 1's component; a smaller road in another component doesn't count. The cities are 1-indexed, so make the DSU of size n + 1.

</details>

<details><summary>Solution 12 · Regions Cut By Slashes</summary>

**Idea.** Draw the grid at 3× size: each cell becomes a 3×3 block of pixels, and a slash blocks the 3 pixels on its diagonal. Now the regions are just the connected groups of open pixels, so count them with flood fill.

```java
public int regionsBySlashes(String[] grid) {
    int n = grid.length, size = 3 * n;
    boolean[][] wall = new boolean[size][size];      // each cell becomes a 3×3 block of pixels
    for (int r = 0; r < n; r++) {
        for (int c = 0; c < n; c++) {
            char ch = grid[r].charAt(c);
            if (ch == '/') {                         // the anti-diagonal of the block
                wall[3 * r][3 * c + 2] = wall[3 * r + 1][3 * c + 1] = wall[3 * r + 2][3 * c] = true;
            } else if (ch == '\\') {                 // the main diagonal of the block
                wall[3 * r][3 * c] = wall[3 * r + 1][3 * c + 1] = wall[3 * r + 2][3 * c + 2] = true;
            }
        }
    }
    int regions = 0;
    for (int r = 0; r < size; r++) {
        for (int c = 0; c < size; c++) {
            if (!wall[r][c]) {                       // an unvisited open pixel starts a new region
                regions++;
                fill(wall, r, c);
            }
        }
    }
    return regions;
}

private void fill(boolean[][] wall, int r, int c) {  // flood fill; visited pixels become walls
    if (r < 0 || c < 0 || r >= wall.length || c >= wall.length || wall[r][c]) return;
    wall[r][c] = true;
    fill(wall, r + 1, c);
    fill(wall, r - 1, c);
    fill(wall, r, c + 1);
    fill(wall, r, c - 1);
}
```

**Complexity:** O(n²) time and space (9n² pixels).

**Trap:** A 2×2 block per cell is not enough. The diagonal walls then touch only at corners, and the regions leak through them. In Java source, the backslash character is written `'\\'`. Test `["/\\","\\/"]` → 5.

</details>

<details><summary>Solution 13 · Number of Restricted Paths From First to Last Node</summary>

**Idea.** Step 1: Dijkstra from node n, which gives `distanceToLastNode` for every node. Step 2: a restricted path only moves to a node with a strictly smaller distance, so the allowed moves form a DAG. Process the nodes in increasing distance: `ways[u]` = the sum of `ways[v]` over neighbours v that are closer to n, with `ways[n] = 1`. Each `ways[v]` is already final when it's used.

```java
public int countRestrictedPaths(int n, int[][] edges) {
    final int MOD = 1_000_000_007;
    List<List<int[]>> adj = new ArrayList<>();               // {neighbour, weight}; cities are 1..n
    for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(new int[]{e[1], e[2]});
        adj.get(e[1]).add(new int[]{e[0], e[2]});
    }
    // 1. Dijkstra from n: dist[x] = distanceToLastNode(x).
    long[] dist = new long[n + 1];
    Arrays.fill(dist, Long.MAX_VALUE);
    dist[n] = 0;
    PriorityQueue<long[]> pq = new PriorityQueue<>((a, b) -> Long.compare(a[0], b[0]));   // {distance, node}
    pq.offer(new long[]{0, n});
    while (!pq.isEmpty()) {
        long[] top = pq.poll();
        int u = (int) top[1];
        if (top[0] > dist[u]) continue;                      // a stale entry
        for (int[] e : adj.get(u)) {
            if (dist[u] + e[1] < dist[e[0]]) {
                dist[e[0]] = dist[u] + e[1];
                pq.offer(new long[]{dist[e[0]], e[0]});
            }
        }
    }
    // 2. A restricted path only steps to a strictly smaller dist: a DAG. Count paths in increasing dist order.
    Integer[] order = new Integer[n];
    for (int i = 0; i < n; i++) order[i] = i + 1;
    Arrays.sort(order, (a, b) -> Long.compare(dist[a], dist[b]));
    long[] ways = new long[n + 1];                           // ways[u] = restricted paths from u to n
    ways[n] = 1;
    for (int u : order) {
        for (int[] e : adj.get(u)) {
            if (dist[e[0]] < dist[u]) ways[u] = (ways[u] + ways[e[0]]) % MOD;   // e[0] is already final
        }
    }
    return (int) ways[1];
}
```

**Complexity:** O(e log n) for Dijkstra plus O(n log n + e) for the counting.

**Trap:** Use `long` distances: a path can have 2·10⁴ edges of weight 10⁵. Take the count modulo 10⁹ + 7 at every addition. The comparison is strict (`<`): nodes at equal distance can't follow each other. Test n = 1 → 1.

</details>

<details><summary>Solution 14 · Coloring A Border</summary>

**Idea.** Flood-fill the component of `(row, col)`. A cell of the component is on the border if any of its four neighbours is outside the grid or has a different colour. Collect those cells during the fill, and recolour them only after the fill has finished.

```java
public int[][] colorBorder(int[][] grid, int row, int col, int color) {
    int m = grid.length, n = grid[0].length, original = grid[row][col];
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    boolean[][] seen = new boolean[m][n];
    List<int[]> border = new ArrayList<>();
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[]{row, col});
    seen[row][col] = true;
    while (!queue.isEmpty()) {                             // flood fill the component
        int[] cell = queue.poll();
        boolean onBorder = false;
        for (int[] d : dirs) {
            int nr = cell[0] + d[0], nc = cell[1] + d[1];
            if (nr < 0 || nc < 0 || nr >= m || nc >= n || grid[nr][nc] != original) {
                onBorder = true;                           // edge of the grid, or a different colour next door
            } else if (!seen[nr][nc]) {
                seen[nr][nc] = true;
                queue.offer(new int[]{nr, nc});
            }
        }
        if (onBorder) border.add(cell);
    }
    for (int[] cell : border) grid[cell[0]][cell[1]] = color;   // recolour only after the fill is done
    return grid;
}
```

**Complexity:** O(m·n) time and space.

**Trap:** Recolouring during the fill changes the colours that later border checks read, and the fill may then leave the component. Collect first, then paint. A cell inside the component, surrounded by component cells, keeps its colour. Test a 3×3 grid of one colour: only the centre stays.

</details>

<details><summary>Solution 15 · Maximum Total Importance of Roads</summary>

**Idea.** Each city's value is added once for every road touching it, so the total is Σ value × degree. To make that largest, give the biggest values to the cities with the biggest degrees. Exchange argument: if a higher-degree city had a smaller value, swapping the two values can't lower the total. Sort the degrees and give value i + 1 to the i-th smallest.

```java
public long maximumImportance(int n, int[][] roads) {
    long[] degree = new long[n];
    for (int[] r : roads) {
        degree[r[0]]++;
        degree[r[1]]++;
    }
    Arrays.sort(degree);                       // ascending: the busiest city ends up last
    long total = 0;
    for (int i = 0; i < n; i++) total += degree[i] * (i + 1);   // city with the i-th smallest degree gets value i + 1
    return total;
}
```

**Complexity:** O(n log n + e) time, O(n) space.

**Trap:** The total reaches about 5·10⁴ × 5·10⁴ = 2.5·10⁹, so it must be `long`; the degrees are `long` so that `degree[i] * (i + 1)` is computed in `long`. Cities with no roads still take up values, the smallest ones.

</details>

<details><summary>Solution 16 · Count the Number of Complete Components</summary>

**Idea.** Find the components with a DSU, and count each component's edges at its root. A component with k nodes is complete exactly when it has all k(k − 1)/2 possible edges, since there are no repeated edges.

```java
// DSU from Ch 24 §0
static final class DSU {
    private final int[] parent, size;
    private int components;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }

    int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) { int next = parent[x]; parent[x] = root; x = next; }
        return root;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }

    boolean connected(int a, int b) { return find(a) == find(b); }
    int sizeOf(int x) { return size[find(x)]; }
    int components() { return components; }
}

public int countCompleteComponents(int n, int[][] edges) {
    DSU dsu = new DSU(n);
    for (int[] e : edges) dsu.union(e[0], e[1]);
    int[] edgeCount = new int[n];                    // edges per component, stored at its root
    for (int[] e : edges) edgeCount[dsu.find(e[0])]++;
    int complete = 0;
    for (int i = 0; i < n; i++) {
        if (dsu.find(i) != i) continue;              // look at each component once, at its root
        int k = dsu.sizeOf(i);
        if (edgeCount[i] == k * (k - 1) / 2) complete++;   // every pair is joined (no repeated edges)
    }
    return complete;
}
```

**Complexity:** O(n + e · α(n)) time, O(n) space.

**Trap:** Count each edge once, at the root of either endpoint; both endpoints have the same root. A single node with no edges is complete (k = 1 needs 0 edges). Test n = 1 → 1.

</details>

<details><summary>Solution 17 · Escape the Spreading Fire</summary>

**Idea.** First, the minute fire reaches each cell: a multi-source BFS from every fire cell. If you wait w minutes and can still escape, any shorter wait also works, so binary search w. To check a wait, BFS the person starting at minute w. You may enter a cell only strictly before the fire gets there, except the safehouse, where arriving at the same minute as the fire is allowed. If waiting m·n minutes still works, the fire has already spread as far as it ever will, so return 10⁹.

```java
private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
private static final int NEVER = Integer.MAX_VALUE;

public int maximumMinutes(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] fire = new int[m][n];                        // minute at which fire reaches each cell
    for (int[] row : fire) Arrays.fill(row, NEVER);
    Deque<int[]> queue = new ArrayDeque<>();
    for (int r = 0; r < m; r++)
        for (int c = 0; c < n; c++)
            if (grid[r][c] == 1) { fire[r][c] = 0; queue.offer(new int[]{r, c}); }   // multi-source BFS
    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        for (int[] d : DIRS) {
            int nr = cell[0] + d[0], nc = cell[1] + d[1];
            if (nr < 0 || nc < 0 || nr >= m || nc >= n || grid[nr][nc] == 2 || fire[nr][nc] != NEVER) continue;
            fire[nr][nc] = fire[cell[0]][cell[1]] + 1;
            queue.offer(new int[]{nr, nc});
        }
    }
    if (!canEscape(grid, fire, 0)) return -1;
    if (canEscape(grid, fire, m * n)) return 1_000_000_000;   // by then the fire has spread as far as it ever will
    int lo = 0, hi = m * n;                              // can(lo) is true, can(hi) is false
    while (hi - lo > 1) {
        int mid = (lo + hi) >>> 1;
        if (canEscape(grid, fire, mid)) lo = mid;
        else hi = mid;
    }
    return lo;
}

// BFS for the person, who leaves (0, 0) at minute `wait`.
private boolean canEscape(int[][] grid, int[][] fire, int wait) {
    int m = grid.length, n = grid[0].length;
    if (wait >= fire[0][0]) return false;                // burned while waiting
    int[][] time = new int[m][n];
    for (int[] row : time) Arrays.fill(row, -1);
    time[0][0] = wait;
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[]{0, 0});
    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        int t = time[cell[0]][cell[1]] + 1;              // arrival time at a neighbour
        for (int[] d : DIRS) {
            int nr = cell[0] + d[0], nc = cell[1] + d[1];
            if (nr < 0 || nc < 0 || nr >= m || nc >= n || grid[nr][nc] != 0 || time[nr][nc] != -1) continue;
            if (nr == m - 1 && nc == n - 1) {
                if (t <= fire[nr][nc]) return true;      // the safehouse: arriving together with the fire is fine
                continue;
            }
            if (t >= fire[nr][nc]) continue;             // any other cell: we must get there strictly first
            time[nr][nc] = t;
            queue.offer(new int[]{nr, nc});
        }
    }
    return false;
}
```

**Complexity:** O(m·n · log(m·n)) time, O(m·n) space.

**Trap:** Follow the statement exactly: the safehouse allows `t ≤ fire`, every other cell needs `t < fire`, because you burn if the fire reaches your cell the minute you arrive. You also burn if the fire reaches (0, 0) while you're waiting. Return −1 if even waiting 0 fails. Test the third sample, where the fire is walled off → 1000000000.

</details>

<details><summary>Solution 18 · Trapping Rain Water II</summary>

**Idea.** Water can only leave through the boundary, so start with all boundary cells in a min-heap; they form the wall. Always take the **lowest** wall cell. Any unvisited neighbour is surrounded by walls at least that high, so its water level is the larger of that height and its own. It holds `level − height` water and becomes part of the wall at that level.

```java
public int trapRainWater(int[][] heightMap) {
    int m = heightMap.length, n = heightMap[0].length;
    boolean[][] visited = new boolean[m][n];
    PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));   // {level, r, c}
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (r == 0 || c == 0 || r == m - 1 || c == n - 1) {   // the boundary holds no water: it's the wall
                visited[r][c] = true;
                heap.offer(new int[]{heightMap[r][c], r, c});
            }
        }
    }
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    int water = 0;
    while (!heap.isEmpty()) {
        int[] low = heap.poll();                       // the lowest point of the current wall
        for (int[] d : dirs) {
            int nr = low[1] + d[0], nc = low[2] + d[1];
            if (nr < 0 || nc < 0 || nr >= m || nc >= n || visited[nr][nc]) continue;
            visited[nr][nc] = true;
            water += Math.max(0, low[0] - heightMap[nr][nc]);          // filled up to the wall's lowest point
            heap.offer(new int[]{Math.max(low[0], heightMap[nr][nc]), nr, nc});   // its water level joins the wall
        }
    }
    return water;
}
```

**Complexity:** O(m·n log(m·n)) time, O(m·n) space.

**Trap:** Taking the minimum of the row and column maxima (as in 1D) is wrong in 2D, because water flows around corners. The neighbour joins the heap at `max(level, its height)`, not at its own height. Grids with fewer than 3 rows or columns hold nothing; test a single row → 0.

</details>

<details><summary>Solution 19 · Process Restricted Friend Requests</summary>

**Idea.** Keep the friend groups in a DSU. For a request (u, v), find the two roots. Accepting it would merge those two groups, so check every restriction (x, y): if x's root and y's root are exactly u's and v's (in either order), the merge would put a forbidden pair together. Reject it. Otherwise union and accept.

```java
// DSU from Ch 24 §0
static final class DSU {
    private final int[] parent, size;
    private int components;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }

    int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) { int next = parent[x]; parent[x] = root; x = next; }
        return root;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }

    boolean connected(int a, int b) { return find(a) == find(b); }
    int sizeOf(int x) { return size[find(x)]; }
    int components() { return components; }
}

public boolean[] friendRequests(int n, int[][] restrictions, int[][] requests) {
    DSU dsu = new DSU(n);
    boolean[] result = new boolean[requests.length];
    for (int i = 0; i < requests.length; i++) {
        int ru = dsu.find(requests[i][0]), rv = dsu.find(requests[i][1]);
        boolean allowed = true;
        for (int[] r : restrictions) {                   // would this merge put a forbidden pair together?
            int rx = dsu.find(r[0]), ry = dsu.find(r[1]);
            if ((rx == ru && ry == rv) || (rx == rv && ry == ru)) {
                allowed = false;
                break;
            }
        }
        if (allowed) dsu.union(ru, rv);                  // only accepted requests change the groups
        result[i] = allowed;
    }
    return result;
}
```

**Complexity:** O(q · r · α(n)) time for q requests and r restrictions (each ≤ 1000), O(n) space.

**Trap:** Check the restriction pairs by their **current roots**, not their raw labels, because earlier merges count. A pair already in the same group is accepted, since nothing changes. Only an accepted request is unioned. Test the third sample, where request [3,1] fails because 1 and 3 are restricted.

</details>

<details><summary>Solution 20 · Minimum Moves to Move a Box to Their Target Location</summary>

**Idea.** Only pushes count, and walking is free. So the state is (box cell, which side the player is on), and a push costs 1, which means a plain BFS over these states counts pushes. From a state, an inner BFS finds every cell the player can walk to without going through the box. A push in direction d needs the player standing behind the box and an open cell in front of it. After the push, the player stands where the box was.

```java
private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

public int minPushBox(char[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[] box = null, player = null, target = null;
    for (int r = 0; r < m; r++)
        for (int c = 0; c < n; c++) {
            if (grid[r][c] == 'B') box = new int[]{r, c};
            else if (grid[r][c] == 'S') player = new int[]{r, c};
            else if (grid[r][c] == 'T') target = new int[]{r, c};
        }
    boolean[][][] seen = new boolean[m][n][4];          // box cell + the direction of the last push
    Deque<int[]> queue = new ArrayDeque<>();            // {boxR, boxC, playerR, playerC, pushes}
    queue.offer(new int[]{box[0], box[1], player[0], player[1], 0});
    while (!queue.isEmpty()) {                          // BFS by pushes: each push costs 1, walking is free
        int[] s = queue.poll();
        if (s[0] == target[0] && s[1] == target[1]) return s[4];
        boolean[][] reach = reachable(grid, s[2], s[3], s[0], s[1]);
        for (int d = 0; d < 4; d++) {
            int standR = s[0] - DIRS[d][0], standC = s[1] - DIRS[d][1];   // the player stands behind the box
            int toR = s[0] + DIRS[d][0], toC = s[1] + DIRS[d][1];         // and the box moves forward
            if (!open(grid, standR, standC) || !open(grid, toR, toC)) continue;
            if (!reach[standR][standC] || seen[toR][toC][d]) continue;
            seen[toR][toC][d] = true;
            queue.offer(new int[]{toR, toC, s[0], s[1], s[4] + 1});      // the player ends where the box was
        }
    }
    return -1;
}

private boolean open(char[][] grid, int r, int c) {
    return r >= 0 && c >= 0 && r < grid.length && c < grid[0].length && grid[r][c] != '#';
}

// Inner BFS: every cell the player can walk to without moving the box.
private boolean[][] reachable(char[][] grid, int pr, int pc, int br, int bc) {
    boolean[][] reach = new boolean[grid.length][grid[0].length];
    reach[pr][pc] = true;
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[]{pr, pc});
    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        for (int[] d : DIRS) {
            int nr = cell[0] + d[0], nc = cell[1] + d[1];
            if (!open(grid, nr, nc) || reach[nr][nc] || (nr == br && nc == bc)) continue;   // the box blocks
            reach[nr][nc] = true;
            queue.offer(new int[]{nr, nc});
        }
    }
    return reach;
}
```

**Complexity:** O((m·n)²) time: up to 4·m·n states, each with an O(m·n) inner BFS.

**Trap:** The box blocks the player's walk; forgetting that lets the player pass through it. Marking only the box cell as seen is wrong: the same box cell with the player on a different side is a different state. Test `"BTS"` → −1 (the player can't get behind the box) and `"TBS"` → 1.

</details>

<details><summary>Solution 21 · Divide Nodes Into the Maximum Number of Groups</summary>

**Idea.** Neighbouring nodes must be in groups that differ by exactly 1, which is like BFS layers. If a component has an odd cycle, no grouping exists: return −1. Otherwise, BFS from each node of a component gives a valid grouping with as many groups as BFS layers, and the best start gives the component's maximum. Components are independent, so add their maximums.

```java
public int magnificentSets(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();             // nodes are 1..n
    for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }
    int[] comp = new int[n + 1];                             // component id of each node, from 1
    int comps = 0;
    for (int s = 1; s <= n; s++) {
        if (comp[s] != 0) continue;
        comps++;
        Deque<Integer> queue = new ArrayDeque<>();
        queue.offer(s);
        comp[s] = comps;
        while (!queue.isEmpty()) {
            int u = queue.poll();
            for (int v : adj.get(u)) if (comp[v] == 0) { comp[v] = comps; queue.offer(v); }
        }
    }
    int[] best = new int[comps + 1];                         // the most groups each component can make
    for (int s = 1; s <= n; s++) {
        int groups = layers(adj, s, n);                      // BFS layers starting from s
        if (groups == -1) return -1;                         // odd cycle: no valid grouping at all
        best[comp[s]] = Math.max(best[comp[s]], groups);
    }
    int total = 0;
    for (int c = 1; c <= comps; c++) total += best[c];       // components are independent: add them up
    return total;
}

// Number of BFS layers from start, or -1 if an edge joins two nodes in the same layer (an odd cycle).
private int layers(List<List<Integer>> adj, int start, int n) {
    int[] depth = new int[n + 1];
    Arrays.fill(depth, -1);
    depth[start] = 0;
    Deque<Integer> queue = new ArrayDeque<>();
    queue.offer(start);
    int deepest = 0;
    while (!queue.isEmpty()) {
        int u = queue.poll();
        for (int v : adj.get(u)) {
            if (depth[v] == -1) {
                depth[v] = depth[u] + 1;
                deepest = Math.max(deepest, depth[v]);
                queue.offer(v);
            } else if (depth[v] == depth[u]) {
                return -1;                                   // same layer: not bipartite
            }
        }
    }
    return deepest + 1;
}
```

**Complexity:** O(n · (n + e)) time: one BFS from every node. O(n + e) space.

**Trap:** Don't add up the best of every **node**: take the best per **component**, then add the components. In BFS, an edge between two nodes of the same layer means an odd cycle. Isolated nodes are components of 1 group each: n = 3 with no edges → 3.

</details>

<details><summary>Solution 22 · Cut Off Trees for Golf Event</summary>

**Idea.** The cutting order is forced: by height, shortest first. So the answer is the sum of shortest walks from (0, 0) to the first tree, then to the second, and so on. Each walk is a BFS on the grid, where cells with value 0 are blocked. If any tree can't be reached, return −1.

```java
private static final int[][] DIRS = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

public int cutOffTree(List<List<Integer>> forest) {
    int m = forest.size(), n = forest.get(0).size();
    int[][] grid = new int[m][n];
    List<int[]> trees = new ArrayList<>();                   // {height, r, c}
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            grid[r][c] = forest.get(r).get(c);
            if (grid[r][c] > 1) trees.add(new int[]{grid[r][c], r, c});
        }
    }
    trees.sort((a, b) -> Integer.compare(a[0], b[0]));       // the cutting order is forced: shortest first
    int total = 0, r = 0, c = 0;
    for (int[] t : trees) {
        int steps = distance(grid, r, c, t[1], t[2]);        // shortest walk to the next tree
        if (steps == -1) return -1;
        total += steps;
        r = t[1];
        c = t[2];
    }
    return total;
}

private int distance(int[][] grid, int sr, int sc, int tr, int tc) {   // plain BFS on the grid
    int m = grid.length, n = grid[0].length;
    int[][] dist = new int[m][n];
    for (int[] row : dist) Arrays.fill(row, -1);
    dist[sr][sc] = 0;
    Deque<int[]> queue = new ArrayDeque<>();
    queue.offer(new int[]{sr, sc});
    while (!queue.isEmpty()) {
        int[] cell = queue.poll();
        if (cell[0] == tr && cell[1] == tc) return dist[tr][tc];
        for (int[] d : DIRS) {
            int nr = cell[0] + d[0], nc = cell[1] + d[1];
            if (nr < 0 || nc < 0 || nr >= m || nc >= n || grid[nr][nc] == 0 || dist[nr][nc] != -1) continue;
            dist[nr][nc] = dist[cell[0]][cell[1]] + 1;
            queue.offer(new int[]{nr, nc});
        }
    }
    return -1;                                               // walled off
}
```

**Complexity:** O(T · m·n) time for T trees (at most 2500 × 2500 here), O(m·n) space.

**Trap:** Trees are walkable before they're cut; only 0 blocks. The first tree may be at (0, 0) itself, giving a distance of 0. A grid with no trees → 0.

</details>

<details><summary>Solution 23 · Minimum Cost Walk in Weighted Graph</summary>

**Idea.** A walk may repeat edges, and AND can only clear bits. So inside a connected component you can walk over every edge, and the lowest possible cost is the AND of all that component's edge weights. Union the edges, then AND each weight into its component's root. A query in two different components gets −1.

```java
// DSU from Ch 24 §0
static final class DSU {
    private final int[] parent, size;
    private int components;

    DSU(int n) {
        parent = new int[n];
        size = new int[n];
        components = n;
        for (int i = 0; i < n; i++) { parent[i] = i; size[i] = 1; }
    }

    int find(int x) {
        int root = x;
        while (parent[root] != root) root = parent[root];
        while (parent[x] != root) { int next = parent[x]; parent[x] = root; x = next; }
        return root;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;
        if (size[ra] < size[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        size[ra] += size[rb];
        components--;
        return true;
    }

    boolean connected(int a, int b) { return find(a) == find(b); }
    int sizeOf(int x) { return size[find(x)]; }
    int components() { return components; }
}

public int[] minimumCost(int n, int[][] edges, int[][] query) {
    DSU dsu = new DSU(n);
    for (int[] e : edges) dsu.union(e[0], e[1]);
    int[] and = new int[n];                       // and[root] = AND of every edge weight in that component
    Arrays.fill(and, -1);                         // -1 is all bits set: the identity for AND
    for (int[] e : edges) and[dsu.find(e[0])] &= e[2];
    int[] answer = new int[query.length];
    for (int i = 0; i < query.length; i++) {
        int s = query[i][0], t = query[i][1];
        answer[i] = dsu.connected(s, t) ? and[dsu.find(s)] : -1;   // walk every edge once: AND only shrinks
    }
    return answer;
}
```

**Complexity:** O(n + (e + q) · α(n)) time, O(n) space.

**Trap:** Start each AND at −1 (all bits set), not 0, because 0 AND anything is 0. Compute the ANDs **after** all the unions, so every edge reaches its final root. Test two nodes with no edges → −1.

</details>

<details><summary>Solution 24 · Maximum Number of Points From Grid Queries</summary>

**Idea.** Sort the queries. A larger query can reach every cell a smaller one can, and more, so one expansion from (0, 0) serves all of them. Keep the frontier in a min-heap by value. For each query in increasing order, keep taking the lowest frontier cell while its value is below the query, scoring it and adding its neighbours. The points so far are that query's answer.

```java
public int[] maxPoints(int[][] grid, int[] queries) {
    int m = grid.length, n = grid[0].length, k = queries.length;
    Integer[] order = new Integer[k];                         // answer the queries from smallest to largest
    for (int i = 0; i < k; i++) order[i] = i;
    Arrays.sort(order, (a, b) -> Integer.compare(queries[a], queries[b]));
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    boolean[][] seen = new boolean[m][n];
    PriorityQueue<int[]> heap = new PriorityQueue<>((a, b) -> Integer.compare(a[0], b[0]));   // {value, r, c}: the frontier
    heap.offer(new int[]{grid[0][0], 0, 0});
    seen[0][0] = true;
    int points = 0;                                           // cells scored so far; only ever grows
    int[] answer = new int[k];
    for (int qi : order) {
        while (!heap.isEmpty() && heap.peek()[0] < queries[qi]) {   // the cheapest frontier cell is enterable
            int[] cell = heap.poll();
            points++;
            for (int[] d : dirs) {
                int nr = cell[1] + d[0], nc = cell[2] + d[1];
                if (nr < 0 || nc < 0 || nr >= m || nc >= n || seen[nr][nc]) continue;
                seen[nr][nc] = true;
                heap.offer(new int[]{grid[nr][nc], nr, nc});
            }
        }
        answer[qi] = points;                                  // store at the query's original index
    }
    return answer;
}
```

**Complexity:** O(m·n log(m·n) + k log k) time, O(m·n + k) space.

**Trap:** Store each answer at the query's **original** index. The condition is strictly less (`<`). If `grid[0][0]` is not below the query, the answer is 0. Equal queries simply get the same count: `[[1]]` with `[2,2,1]` → `[1,1,0]`.

</details>

<details><summary>Solution 25 · Minimum Rounds to Complete All Tasks</summary>

**Idea.** Each difficulty level is handled separately: count the tasks per difficulty. A count of 1 can't be done, so return −1. Any other count f takes ⌈f / 3⌉ rounds: use rounds of 3, and fix a remainder of 1 or 2 with one or two rounds of 2 (for example 4 = 2 + 2, 7 = 3 + 2 + 2).

```java
public int minimumRounds(int[] tasks) {
    Map<Integer, Integer> count = new HashMap<>();
    for (int t : tasks) count.merge(t, 1, Integer::sum);
    int rounds = 0;
    for (int f : count.values()) {
        if (f == 1) return -1;              // a single task can't be done in a round of 2 or 3
        rounds += (f + 2) / 3;              // ⌈f / 3⌉: threes, with one or two twos to fix the remainder
    }
    return rounds;
}
```

**Complexity:** O(n) time and space.

**Trap:** `f == 1` is the only impossible count; 2, 4 and 5 all work. `(f + 2) / 3` is ⌈f / 3⌉ in integer arithmetic. Test `[1,1,1,1]` → 2.

</details>
