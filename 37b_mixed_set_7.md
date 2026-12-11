# Mixed Set VII — after Chapter 37

> 22 problems, unlabeled, Hard-heavy, drawn from Ch 1–37

The last Mixed Set, and the closest to a hard OA or a FAANG final round. Same rules as before, with one addition: **before writing any code, write one line naming the bottleneck of the brute force** (Appendix C). Most of these problems are a known technique plus one twist, and the twist is almost always found by asking what the brute force does repeatedly.

Perform mode: Medium 25 minutes, Hard 45 minutes. **The target is ≥ 60% solved and ≥ 75% chosen correctly.** The bar for "chosen correctly" is higher than for "solved" on purpose: on unseen Hards, choosing the right approach is the skill that transfers to interviews, and it's graded even when the code runs out of time.

**Next:** Ch 39 and the mock OAs. The final exit is measured against the benchmarks in curriculum §1, on problems you have never seen; this set is the last full rehearsal before them.

---

## The set

1. [Smallest Range II](https://leetcode.com/problems/smallest-range-ii/)
2. [Making File Names Unique](https://leetcode.com/problems/making-file-names-unique/)
3. [Swap For Longest Repeated Character Substring](https://leetcode.com/problems/swap-for-longest-repeated-character-substring/)
4. [Sum of Distances](https://leetcode.com/problems/sum-of-distances/)
5. [Find the Kth Smallest Sum of a Matrix With Sorted Rows](https://leetcode.com/problems/find-the-kth-smallest-sum-of-a-matrix-with-sorted-rows/)
6. [Maximum Number of Robots Within Budget](https://leetcode.com/problems/maximum-number-of-robots-within-budget/)
7. [Design Graph With Shortest Path Calculator](https://leetcode.com/problems/design-graph-with-shortest-path-calculator/)
8. [Number of Atoms](https://leetcode.com/problems/number-of-atoms/)
9. [Count of Range Sum](https://leetcode.com/problems/count-of-range-sum/)
10. [Number of Pairs Satisfying Inequality](https://leetcode.com/problems/number-of-pairs-satisfying-inequality/)
11. [Kth Smallest Product of Two Sorted Arrays](https://leetcode.com/problems/kth-smallest-product-of-two-sorted-arrays/)
12. [Number of Increasing Paths in a Grid](https://leetcode.com/problems/number-of-increasing-paths-in-a-grid/)
13. [Shortest Distance After Road Addition Queries II](https://leetcode.com/problems/shortest-distance-after-road-addition-queries-ii/)
14. [Brace Expansion II](https://leetcode.com/problems/brace-expansion-ii/)
15. [Split Array With Same Average](https://leetcode.com/problems/split-array-with-same-average/)
16. [Count Pairs Of Nodes](https://leetcode.com/problems/count-pairs-of-nodes/)
17. [Count Increasing Quadruplets](https://leetcode.com/problems/count-increasing-quadruplets/)
18. [Longest Substring of One Repeating Character](https://leetcode.com/problems/longest-substring-of-one-repeating-character/)
19. [Find Building Where Alice and Bob Can Meet](https://leetcode.com/problems/find-building-where-alice-and-bob-can-meet/)
20. [Minimum Number of Visited Cells in a Grid](https://leetcode.com/problems/minimum-number-of-visited-cells-in-a-grid/)
21. [Maximum Sum of Subsequence With Non-adjacent Elements](https://leetcode.com/problems/maximum-sum-of-subsequence-with-non-adjacent-elements/)
22. [Count the Number of Good Partitions](https://leetcode.com/problems/count-the-number-of-good-partitions/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Sort + split point (exchange proof) | 9, 2 | After sorting, some prefix gets +k and the rest −k; try every split, comparing only the four end values |
| 2 | Hash map with the next suffix to try | 7 | Remember, per base name, the smallest k not yet tried, so the suffix search never restarts from 1 |
| 3 | Run lengths + letter counts | 5, 11 | Extend a run by one if the letter occurs elsewhere; join two runs split by one character, capped by the letter's total count |
| 4 | Group by value + prefix sums of indices | 7, 8 | For index i in its group: (left count · i − left sum) + (right sum − right count · i), in `long` |
| 5 | Merge row by row, keeping the k smallest | 15 | Combining the k smallest sums so far with the next row keeps only k candidates (m ≤ 40, k ≤ 200); or binary search on the answer + a counting DFS |
| 6 | Sliding window + monotonic deque | 11, 12 | Cost = window max + size · window sum; the deque gives the max, so shrink from the left while over budget |
| 7 | Dijkstra per query (design) | 23, 16 | n ≤ 100 with few calls: rerun Dijkstra; or keep Floyd–Warshall and update it in O(n²) per new edge |
| 8 | Stack of count maps + parsing | 12, 5 | `(` pushes a new map, `)k` multiplies the top map by k and merges it down; a TreeMap gives sorted output |
| 9 | Prefix sums + merge-sort counting or Fenwick | 8, 9, 34 | Count pairs i < j with lower ≤ P[j] − P[i] ≤ upper; prefix sums need `long` |
| 10 | Rewrite the inequality + Fenwick (or merge sort) | 34, 9 | With d = nums1 − nums2, it's d[i] ≤ d[j] + diff: count earlier values ≤ a threshold |
| 11 | Binary search on the answer + signed counting | 10 | Count the pairs with product ≤ x per element of one array; a negative factor reverses the order of the other array |
| 12 | DAG DP by value order | 22, 31 | Paths only go uphill, so it's a DAG: each cell's count is 1 + the sum over its smaller neighbours (memoised DFS), mod 10⁹ + 7 |
| 13 | Ordered set of surviving nodes | 15 | The roads never cross, so a road i → j deletes every node strictly between them; the answer is the set's size − 1 |
| 14 | Recursive-descent parsing with set algebra | 6, 12 | A comma means union; juxtaposition means the product of sets; braces recurse |
| 15 | Meet in the middle on (count, sum), or DP over count | 37, 28 | A subset of size k with sum k · total / n must exist; shift each value by the mean so the target sum is 0 |
| 16 | Sorted degrees + two pointers − shared-edge correction | 11, 7 | Count the pairs with deg[a] + deg[b] > q, then subtract the ones where removing their shared edges drops them to ≤ q |
| 17 | Prefix count tables, O(n²) | 8 | Fix (j, k) with nums[k] < nums[j]: (i < j with nums[i] < nums[k]) × (l > k with nums[l] > nums[j]) |
| 18 | Segment tree with prefix / suffix runs | 34 | Each node keeps its best run, its prefix run and its suffix run; merge by joining the middle runs when the boundary characters match |
| 19 | Offline + monotonic stack + binary search | 12, 10, 34 | If neither can reach the other directly, the answer is the leftmost index after max(a, b) taller than both; answer the queries sorted by position |
| 20 | BFS with "next unvisited" sets | 21, 15, 24 | Per-row and per-column ordered sets (or DSU skip pointers) of unvisited cells, so each cell enters the BFS once |
| 21 | Segment tree with 2 × 2 DP nodes | 34, 27 | House Robber per node, keyed by whether its first and last elements are taken; point updates re-merge one path |
| 22 | Interval merging → number of blocks, then a power of 2 | 14, 18 | Each value's first-to-last span must lie in one block; with m merged blocks the answer is 2^(m − 1) mod 10⁹ + 7 |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class); for the design problem the whole class is given. Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Smallest Range II</summary>

**Idea.** Sort first. In some best answer, a prefix of the sorted array gets +k and the rest gets −k: if a smaller value went down while a larger one went up, swapping their choices never widens the range. For the split after index i, only four values can be the new max or min: `nums[i] + k`, `nums[n−1] − k`, `nums[0] + k`, `nums[i+1] − k`.

```java
public int smallestRangeII(int[] nums, int k) {
    Arrays.sort(nums);
    int n = nums.length;
    int best = nums[n - 1] - nums[0];          // everyone moves the same way
    for (int i = 0; i < n - 1; i++) {          // nums[0..i] get +k, nums[i+1..] get -k
        int high = Math.max(nums[i] + k, nums[n - 1] - k);
        int low = Math.min(nums[0] + k, nums[i + 1] - k);
        best = Math.min(best, high - low);
    }
    return best;
}
```

**Complexity:** O(n log n) time, O(1) extra space.

**Trap:** Start `best` at the plain range (everyone moves the same way). That is the answer for one element and when k is large. Test `[1], 0` → 0 and `[0, 10], 2` → 6.

</details>

<details><summary>Solution 2 · Making File Names Unique</summary>

**Idea.** The brute force tries k = 1, 2, 3, … from scratch for every repeat of a name, which is O(n²) for n copies of one name. Instead, remember per name the smallest k not tried yet, and continue from there. The same map also records every name in use, including the generated ones.

```java
public String[] getFolderNames(String[] names) {
    Map<String, Integer> nextK = new HashMap<>();   // name in use -> smallest suffix k still worth trying
    String[] result = new String[names.length];
    for (int i = 0; i < names.length; i++) {
        String name = names[i];
        if (!nextK.containsKey(name)) {             // free: use it as it is
            nextK.put(name, 1);
            result[i] = name;
            continue;
        }
        int k = nextK.get(name);
        while (nextK.containsKey(name + "(" + k + ")")) k++;   // skip suffixes already taken
        String unique = name + "(" + k + ")";
        nextK.put(name, k + 1);                     // next time, carry on after k
        nextK.put(unique, 1);                       // the new name is in use too
        result[i] = unique;
    }
    return result;
}
```

**Complexity:** each suffix k is tried at most once per name, so about O(n · L) time and space (L = name length).

**Trap:** Add the generated name (like `gta(2)`) to the map too, or a later input `gta(2)` won't see the clash. Test `["a", "a", "a(1)"]` → `["a", "a(1)", "a(1)(1)"]`.

</details>

<details><summary>Solution 3 · Swap For Longest Repeated Character Substring</summary>

**Idea.** Split the text into runs of equal letters. A run can grow by one if a copy of its letter exists somewhere else (swap it in). Two runs of the same letter with exactly one other character between them can be joined by swapping that character out. Both results are capped by how many copies of the letter exist.

```java
public int maxRepOpt1(String text) {
    int[] total = new int[26];                     // how many of each letter exist anywhere
    for (char c : text.toCharArray()) total[c - 'a']++;
    List<int[]> runs = new ArrayList<>();          // runs of equal letters: {letter, length}
    for (int i = 0; i < text.length(); ) {
        int j = i;
        while (j < text.length() && text.charAt(j) == text.charAt(i)) j++;
        runs.add(new int[]{text.charAt(i) - 'a', j - i});
        i = j;
    }
    int best = 0;
    for (int r = 0; r < runs.size(); r++) {
        int letter = runs.get(r)[0], len = runs.get(r)[1];
        best = Math.max(best, Math.min(len + 1, total[letter]));   // swap one more copy in from elsewhere
        boolean gapOfOne = r + 2 < runs.size() && runs.get(r + 1)[1] == 1 && runs.get(r + 2)[0] == letter;
        if (gapOfOne) {                                            // "aaa b aa": fill the gap
            int joined = len + runs.get(r + 2)[1];
            best = Math.max(best, Math.min(joined + 1, total[letter]));   // capped by the copies that exist
        }
    }
    return best;
}
```

**Complexity:** O(n) time, O(n) space for the runs.

**Trap:** The cap `total[letter]` matters. In `"aabaa"` the join gives 4 + 1 = 5, but only four 'a's exist, so the answer is 4. In `"aaabaaa"` there is no spare 'a', so the answer is 6, not 7.

</details>

<details><summary>Solution 4 · Sum of Distances</summary>

**Idea.** Only equal values interact, so group the indices by value. For index i at position t in its sorted group, the left side contributes `t · i − leftSum` and the right side contributes `rightSum − (m − 1 − t) · i`. Keep a running left sum, so each group is a single pass.

```java
public long[] distance(int[] nums) {
    Map<Integer, List<Integer>> groups = new HashMap<>();   // value -> its indices, in increasing order
    for (int i = 0; i < nums.length; i++) {
        groups.computeIfAbsent(nums[i], v -> new ArrayList<>()).add(i);
    }
    long[] arr = new long[nums.length];
    for (List<Integer> idx : groups.values()) {
        long total = 0;
        for (int i : idx) total += i;
        long leftSum = 0;                        // sum of the indices before position t in this group
        int m = idx.size();
        for (int t = 0; t < m; t++) {
            long i = idx.get(t);
            long rightSum = total - leftSum - i;
            long leftCount = t, rightCount = m - 1 - t;
            arr[(int) i] = (leftCount * i - leftSum) + (rightSum - rightCount * i);
            leftSum += i;
        }
    }
    return arr;
}
```

**Complexity:** O(n) time and space.

**Trap:** With 10⁵ equal values, the sums reach about 5·10⁹, so everything is `long`, including the counts that multiply i. The return type is `long[]`.

</details>

<details><summary>Solution 5 · Find the Kth Smallest Sum of a Matrix With Sorted Rows</summary>

**Idea.** The brute force builds all nᵐ sums. But the k smallest sums of the full matrix only ever use the k smallest sums of the earlier rows. So go row by row: combine the current k smallest sums with every value of the next row (at most k · n candidates), sort, and keep the first k.

```java
public int kthSmallest(int[][] mat, int k) {
    List<Integer> best = new ArrayList<>(List.of(0));    // the k smallest sums using the rows so far
    for (int[] row : mat) {
        List<Integer> sums = new ArrayList<>();
        for (int s : best) {
            for (int x : row) sums.add(s + x);           // at most k * n candidates
        }
        Collections.sort(sums);
        best = new ArrayList<>(sums.subList(0, Math.min(k, sums.size())));   // anything past k can never be needed
    }
    return best.get(k - 1);
}
```

**Complexity:** O(m · k·n · log(k·n)) time, O(k · n) space (k ≤ 200, n ≤ 40).

**Trap:** Cut back to k after **every** row, or the list grows to nᵐ. When the first rows have fewer than k sums, keep them all (`Math.min`).

</details>

<details><summary>Solution 6 · Maximum Number of Robots Within Budget</summary>

**Idea.** The robots must be consecutive, and a smaller window never costs more, so use a sliding window. The cost is `max(chargeTimes) + size · sum(runningCosts)`. The sum is a running total, and a monotonic deque gives the window max in O(1). Shrink from the left while the cost is over budget.

```java
public int maximumRobots(int[] chargeTimes, int[] runningCosts, long budget) {
    ArrayDeque<Integer> maxQ = new ArrayDeque<>();   // window indices; chargeTimes decrease front to back
    long windowSum = 0;                              // running costs inside the window
    int left = 0, best = 0;
    for (int right = 0; right < chargeTimes.length; right++) {
        while (!maxQ.isEmpty() && chargeTimes[maxQ.peekLast()] <= chargeTimes[right]) maxQ.pollLast();
        maxQ.addLast(right);
        windowSum += runningCosts[right];
        // shrink from the left while the window costs too much
        while (left <= right && chargeTimes[maxQ.peekFirst()] + (right - left + 1) * windowSum > budget) {
            windowSum -= runningCosts[left];
            if (maxQ.peekFirst() == left) maxQ.pollFirst();   // the max is leaving the window
            left++;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** `size · sum` can reach 5·10⁴ × 5·10⁹, so use `long` for it. When the left index leaves, pop it from the deque front only if it is the front.

</details>

<details><summary>Solution 7 · Design Graph With Shortest Path Calculator</summary>

**Idea.** n ≤ 100 and there are at most 100 calls to each method, so running Dijkstra on every `shortestPath` call is fast enough. `addEdge` just appends to the adjacency list. Stop as soon as `node2` is popped from the heap: its distance is final then.

```java
class Graph {
    private final List<List<int[]>> adj = new ArrayList<>();   // adj.get(u) = edges {v, cost} leaving u

    public Graph(int n, int[][] edges) {
        for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
        for (int[] e : edges) addEdge(e);
    }

    public void addEdge(int[] edge) {
        adj.get(edge[0]).add(new int[]{edge[1], edge[2]});   // directed edge
    }

    public int shortestPath(int node1, int node2) {          // plain Dijkstra, run fresh each time
        int[] dist = new int[adj.size()];
        Arrays.fill(dist, Integer.MAX_VALUE);
        dist[node1] = 0;
        PriorityQueue<int[]> pq = new PriorityQueue<>((x, y) -> Integer.compare(x[1], y[1]));   // {node, dist}
        pq.add(new int[]{node1, 0});
        while (!pq.isEmpty()) {
            int[] top = pq.poll();
            int u = top[0], d = top[1];
            if (d > dist[u]) continue;                       // stale entry
            if (u == node2) return d;                        // first time node2 is popped, d is final
            for (int[] e : adj.get(u)) {
                int nd = d + e[1];
                if (nd < dist[e[0]]) {
                    dist[e[0]] = nd;
                    pq.add(new int[]{e[0], nd});
                }
            }
        }
        return -1;
    }
}
```

**Complexity:** O(E log E) per `shortestPath`, O(1) per `addEdge`.

**Trap:** The edges are **directed**. Skip stale heap entries (`d > dist[u]`). Querying a node to itself returns 0.

</details>

<details><summary>Solution 8 · Number of Atoms</summary>

**Idea.** Keep a stack of count maps, one per open bracket. `(` pushes an empty map. An atom adds its count to the top map. `)k` pops the top map, multiplies it by k and merges it into the map below. At the end, a TreeMap prints the atoms in sorted order.

```java
private String f;
private int i;     // read position in the formula

public String countOfAtoms(String formula) {
    f = formula;
    i = 0;
    Deque<Map<String, Integer>> stack = new ArrayDeque<>();
    stack.push(new HashMap<>());                         // the outermost level
    while (i < f.length()) {
        char c = f.charAt(i);
        if (c == '(') {
            i++;
            stack.push(new HashMap<>());                 // a new group starts
        } else if (c == ')') {
            i++;
            int mult = readNumber();
            Map<String, Integer> group = stack.pop();
            for (var e : group.entrySet()) {             // multiply the group and merge it one level down
                stack.peek().merge(e.getKey(), e.getValue() * mult, Integer::sum);
            }
        } else {
            int start = i++;                             // an uppercase letter, then lowercase ones
            while (i < f.length() && Character.isLowerCase(f.charAt(i))) i++;
            String atom = f.substring(start, i);
            stack.peek().merge(atom, readNumber(), Integer::sum);
        }
    }
    StringBuilder sb = new StringBuilder();
    for (var e : new TreeMap<>(stack.peek()).entrySet()) {   // TreeMap: atoms in sorted order
        sb.append(e.getKey());
        if (e.getValue() > 1) sb.append(e.getValue());
    }
    return sb.toString();
}

private int readNumber() {           // the digits at i, or 1 if there are none
    int start = i;
    while (i < f.length() && Character.isDigit(f.charAt(i))) i++;
    return i > start ? Integer.parseInt(f.substring(start, i)) : 1;
}
```

**Complexity:** O(n · depth) time in the worst case (each `)` merges its map once), O(n) space.

**Trap:** A missing number means 1, both after an atom and after `)`. Atom names are one uppercase letter plus any number of lowercase letters (`Mg`). Print the count only when it is greater than 1.

</details>

<details><summary>Solution 9 · Count of Range Sum</summary>

**Idea.** A range sum is `P[j] − P[i]` for prefix sums with i < j. Count those pairs during merge sort. When the two halves are sorted, for each left `P[i]` the right values with `lower ≤ P[j] − P[i] ≤ upper` form a window. As `P[i]` grows, the window only moves right, so two pointers count each half in linear time.

```java
public int countRangeSum(int[] nums, int lower, int upper) {
    long[] prefix = new long[nums.length + 1];       // prefix[i] = nums[0] + ... + nums[i-1]
    for (int i = 0; i < nums.length; i++) prefix[i + 1] = prefix[i] + nums[i];
    return sortAndCount(prefix, 0, prefix.length, lower, upper);
}

// Counts pairs i < j in p[from..to) with lower <= p[j] - p[i] <= upper, then sorts p[from..to).
private int sortAndCount(long[] p, int from, int to, int lower, int upper) {
    if (to - from <= 1) return 0;
    int mid = (from + to) >>> 1;
    int count = sortAndCount(p, from, mid, lower, upper) + sortAndCount(p, mid, to, lower, upper);
    int lo = mid, hi = mid;                  // window [lo, hi) in the sorted right half
    for (int i = from; i < mid; i++) {       // left half is sorted, so the window only moves right
        while (lo < to && p[lo] - p[i] < lower) lo++;
        while (hi < to && p[hi] - p[i] <= upper) hi++;
        count += hi - lo;
    }
    long[] merged = new long[to - from];     // merge the two sorted halves
    int a = from, b = mid, k = 0;
    while (a < mid || b < to) {
        if (b == to || (a < mid && p[a] <= p[b])) merged[k++] = p[a++];
        else merged[k++] = p[b++];
    }
    System.arraycopy(merged, 0, p, from, merged.length);
    return count;
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** The prefix sums overflow `int` (two values of 2³¹ − 1), so use `long`. Count **before** merging, while both halves are separate. Include the empty prefix `P[0] = 0`, or the ranges that start at index 0 are lost.

</details>

<details><summary>Solution 10 · Number of Pairs Satisfying Inequality</summary>

**Idea.** Move the i terms to one side: `nums1[i] − nums2[i] ≤ nums1[j] − nums2[j] + diff`. With `d = nums1 − nums2` this is `d[i] ≤ d[j] + diff`. Scan j left to right, ask a Fenwick tree how many earlier d values are ≤ `d[j] + diff`, then add `d[j]`.

```java
private static final int OFFSET = 30_001, SIZE = 60_002;   // d and d + diff lie in [-30000, 30000]

public long numberOfPairs(int[] nums1, int[] nums2, int diff) {
    int[] tree = new int[SIZE + 1];          // Fenwick tree: how many earlier d values sit at each value
    long pairs = 0;
    for (int j = 0; j < nums1.length; j++) {
        int d = nums1[j] - nums2[j];
        pairs += countUpTo(tree, d + diff + OFFSET);   // earlier i with d[i] <= d[j] + diff
        add(tree, d + OFFSET);
    }
    return pairs;
}

private void add(int[] tree, int x) {
    for (; x <= SIZE; x += x & -x) tree[x]++;
}

private int countUpTo(int[] tree, int x) {
    int sum = 0;
    for (; x > 0; x -= x & -x) sum += tree[x];
    return sum;
}
```

**Complexity:** O(n log V) time with V ≈ 6·10⁴, O(V) space.

**Trap:** d ranges over [−2·10⁴, 2·10⁴] and `d + diff` over [−3·10⁴, 3·10⁴]. Shift them so the smallest maps to Fenwick index 1, never 0. The answer can reach n²/2 ≈ 5·10⁹: `long`.

</details>

<details><summary>Solution 11 · Kth Smallest Product of Two Sorted Arrays</summary>

**Idea.** Binary search on the answer x: find the smallest x with at least k products ≤ x. To count, take each a in `nums1`. If a > 0, the good b are `b ≤ floor(x / a)`, a prefix of `nums2`. If a < 0, the order flips, and the good b are `b ≥ ceil(x / a)`, a suffix. If a = 0, every b works when x ≥ 0.

```java
public long kthSmallestProduct(int[] nums1, int[] nums2, long k) {
    long lo = -10_000_000_000L, hi = 10_000_000_000L;   // every product lies in [-1e10, 1e10]
    while (lo < hi) {                                   // smallest x with at least k products <= x
        long mid = Math.floorDiv(lo + hi, 2);           // floor, also for negative numbers
        if (countAtMost(nums1, nums2, mid) >= k) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}

// How many pairs (a, b) have a * b <= x?
private long countAtMost(int[] nums1, int[] nums2, long x) {
    long count = 0;
    int m = nums2.length;
    for (int a : nums1) {
        if (a > 0) {                       // a * b <= x  <=>  b <= floor(x / a)
            count += countUpTo(nums2, Math.floorDiv(x, a));
        } else if (a < 0) {                // dividing by a negative flips it: b >= ceil(x / a)
            count += m - countUpTo(nums2, Math.ceilDiv(x, a) - 1);
        } else if (x >= 0) {               // a == 0: every product is 0
            count += m;
        }
    }
    return count;
}

// How many values in the sorted array are <= limit?
private int countUpTo(int[] sorted, long limit) {
    int lo = 0, hi = sorted.length;
    while (lo < hi) {
        int mid = (lo + hi) >>> 1;
        if (sorted[mid] <= limit) lo = mid + 1;
        else hi = mid;
    }
    return lo;
}
```

**Complexity:** O(n₁ · log n₂ · log(2·10¹⁰)) time, O(1) space.

**Trap:** Negative numbers: `/` rounds toward zero, so use `Math.floorDiv` and `Math.ceilDiv`, and use `floorDiv` for `mid` too. Products reach 10¹⁰, so the search range and counts are `long`.

</details>

<details><summary>Solution 12 · Number of Increasing Paths in a Grid</summary>

**Idea.** Paths only go uphill, so the grid is a DAG. `ending[r][c]` = the number of increasing paths ending at (r, c) = 1 (the cell alone) + the sum over its smaller neighbours. Processing the cells in increasing value order means every smaller neighbour is already final.

```java
public int countPaths(int[][] grid) {
    final int MOD = 1_000_000_007;
    int m = grid.length, n = grid[0].length;
    Integer[] cells = new Integer[m * n];                // cell id = r * n + c
    for (int i = 0; i < m * n; i++) cells[i] = i;
    Arrays.sort(cells, (x, y) -> Integer.compare(grid[x / n][x % n], grid[y / n][y % n]));   // by value: a topological order
    long[][] ending = new long[m][n];                    // ending[r][c] = increasing paths that end at (r, c)
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    long total = 0;
    for (int id : cells) {
        int r = id / n, c = id % n;
        long count = 1;                                  // the path made of this cell alone
        for (int[] d : dirs) {
            int pr = r + d[0], pc = c + d[1];
            if (pr >= 0 && pr < m && pc >= 0 && pc < n && grid[pr][pc] < grid[r][c]) {
                count += ending[pr][pc];                 // a smaller neighbour is already final
            }
        }
        ending[r][c] = count % MOD;
        total = (total + ending[r][c]) % MOD;
    }
    return (int) total;
}
```

**Complexity:** O(mn log(mn)) time for the sort, O(mn) space.

**Trap:** A recursive memoised DFS is also correct, but a 1 × 10⁵ grid with increasing values recurses 10⁵ deep and can overflow Java's stack. The sorted order avoids recursion. Equal neighbours don't connect (the inequality is strict).

</details>

<details><summary>Solution 13 · Shortest Distance After Road Addition Queries II</summary>

**Idea.** The brute force reruns BFS after every query. But the roads never cross, so a road i → j simply makes every city strictly between i and j useless. Keep the cities still on the path in a TreeSet. A new road deletes the cities between its ends, and the distance is the set's size − 1.

```java
public int[] shortestDistanceAfterQueries(int n, int[][] queries) {
    TreeSet<Integer> alive = new TreeSet<>();      // the cities still on the shortest path
    for (int i = 0; i < n; i++) alive.add(i);
    int[] answer = new int[queries.length];
    for (int q = 0; q < queries.length; q++) {
        int from = queries[q][0], to = queries[q][1];
        alive.subSet(from, false, to, false).clear();  // the new road skips every city strictly between
        answer[q] = alive.size() - 1;              // roads used = cities on the path - 1
    }
    return answer;
}
```

**Complexity:** O((n + q) log n) total: each city is deleted at most once.

**Trap:** Both ends stay: delete strictly between (`false, false`). A road nested inside an earlier, longer road finds nothing to delete, which is correct. This only works because of the "no crossing roads" constraint.

</details>

<details><summary>Solution 14 · Brace Expansion II</summary>

**Idea.** Write the grammar, then one method per rule. A union is products separated by commas. A product is items written side by side (combine every pair). An item is a letter or a braced union, which recurses. TreeSets remove duplicates and keep the words sorted.

```java
private String s;
private int pos;     // read position in the expression

public List<String> braceExpansionII(String expression) {
    s = expression;
    pos = 0;
    return new ArrayList<>(parseUnion());       // TreeSet: already sorted, no duplicates
}

// union := product ("," product)*
private TreeSet<String> parseUnion() {
    TreeSet<String> result = parseProduct();
    while (pos < s.length() && s.charAt(pos) == ',') {
        pos++;                                   // skip ','
        result.addAll(parseProduct());           // a comma means union
    }
    return result;
}

// product := item item ...   (stops at ',' or '}' or the end)
private TreeSet<String> parseProduct() {
    TreeSet<String> result = new TreeSet<>(List.of(""));
    while (pos < s.length() && s.charAt(pos) != ',' && s.charAt(pos) != '}') {
        TreeSet<String> item;
        if (s.charAt(pos) == '{') {
            pos++;                               // skip '{'
            item = parseUnion();                 // braces recurse
            pos++;                               // skip '}'
        } else {
            item = new TreeSet<>(List.of(String.valueOf(s.charAt(pos++))));   // one letter
        }
        TreeSet<String> joined = new TreeSet<>();
        for (String x : result) {
            for (String y : item) joined.add(x + y);   // side by side means every pair concatenated
        }
        result = joined;
    }
    return result;
}
```

**Complexity:** Proportional to the size of the sets built: exponential in the worst case, but small under the limits (length ≤ 60).

**Trap:** A product must stop at `,` **and** at `}`, or a braced union never ends. Start the product from `{""}` (one empty word), not an empty set: a product with an empty set is empty.

</details>

<details><summary>Solution 15 · Split Array With Same Average</summary>

**Idea.** Both parts have the same average exactly when one part has the average of the whole. Replace each value by `nums[i] · n − total`. Now we need a non-empty proper subset with sum 0. Meet in the middle: list all subset sums of each half (2¹⁵ each) and look for a left sum and a right sum that add to 0.

```java
public boolean splitArraySameAverage(int[] nums) {
    int n = nums.length;
    if (n == 1) return false;
    int total = 0;
    for (int x : nums) total += x;
    int[] v = new int[n];
    for (int i = 0; i < n; i++) v[i] = nums[i] * n - total;   // shift by the mean: now we need a subset with sum 0
    int half = n / 2, rightSize = n - half;
    Set<Integer> leftSums = new HashSet<>();
    for (int mask = 1; mask < (1 << half); mask++) {          // non-empty subsets of the left half
        int sum = 0;
        for (int i = 0; i < half; i++) if ((mask >> i & 1) == 1) sum += v[i];
        if (sum == 0) return true;                            // the right half stays as the other group
        if (mask != (1 << half) - 1) leftSums.add(sum);       // never pair the WHOLE left half with the whole right half
    }
    for (int mask = 1; mask < (1 << rightSize); mask++) {     // non-empty subsets of the right half
        int sum = 0;
        for (int i = 0; i < rightSize; i++) if ((mask >> i & 1) == 1) sum += v[half + i];
        if (sum == 0 || leftSums.contains(-sum)) return true;
    }
    return false;
}
```

**Complexity:** O(2^(n/2) · n) time, O(2^(n/2)) space.

**Trap:** The whole array always sums to 0 after the shift, so it must not count as an answer. That's why the full left half is left out of the set it is paired with. n = 1 can't be split. Test `[3, 1]` → false.

</details>

<details><summary>Solution 16 · Count Pairs Of Nodes</summary>

**Idea.** `incident(a, b) = deg[a] + deg[b] − shared(a, b)`. First count the pairs with `deg[a] + deg[b] > q` using sorted degrees and two pointers. That over-counts only pairs that share edges, and those are at most the number of edges. So check each connected pair: if its sum was above q but the true value is not, remove it.

```java
public int[] countPairs(int n, int[][] edges, int[] queries) {
    int[] deg = new int[n + 1];
    Map<Long, Integer> shared = new HashMap<>();      // pair (a, b) with a < b -> edges between them
    for (int[] e : edges) {
        int a = Math.min(e[0], e[1]), b = Math.max(e[0], e[1]);
        deg[a]++;
        deg[b]++;
        shared.merge((long) a * (n + 1) + b, 1, Integer::sum);
    }
    int[] sorted = Arrays.copyOfRange(deg, 1, n + 1);
    Arrays.sort(sorted);
    int[] answer = new int[queries.length];
    for (int q = 0; q < queries.length; q++) {
        int limit = queries[q], count = 0;
        int lo = 0, hi = n - 1;
        while (lo < hi) {                             // two pointers: pairs with deg[a] + deg[b] > limit
            if (sorted[lo] + sorted[hi] > limit) {
                count += hi - lo;                     // sorted[hi] works with every lo..hi-1
                hi--;
            } else {
                lo++;
            }
        }
        for (var e : shared.entrySet()) {             // shared edges were counted twice in deg[a] + deg[b]
            int a = (int) (e.getKey() / (n + 1)), b = (int) (e.getKey() % (n + 1));
            int sum = deg[a] + deg[b];
            if (sum > limit && sum - e.getValue() <= limit) count--;   // the true count is not above limit
        }
        answer[q] = count;
    }
    return answer;
}
```

**Complexity:** O(n log n + Q · (n + E)) time, O(n + E) space.

**Trap:** There can be several edges between the same two nodes, so count them per pair with a map keyed on (min, max). Only pairs with a shared edge need the correction, so never loop over all n² pairs.

</details>

<details><summary>Solution 17 · Count Increasing Quadruplets</summary>

**Idea.** The pattern is `nums[i] < nums[k] < nums[j] < nums[l]`. Fix the middle two, j < k with `nums[k] < nums[j]`. The count is (i < j with `nums[i] < nums[k]`) × (l > k with `nums[l] > nums[j]`). For each j, build a prefix count over values of what's before j. Then, as k moves right, keep a count of the bigger values already passed.

```java
public long countQuadruplets(int[] nums) {
    int n = nums.length;
    long total = 0;
    int[] smallerBefore = new int[n + 2];   // smallerBefore[v] = indices i < j with nums[i] < v
    boolean[] seen = new boolean[n + 1];    // seen[v] = value v sits at some index < j
    for (int j = 1; j < n - 2; j++) {       // j plays the "3" in the 1-3-2-4 pattern
        seen[nums[j - 1]] = true;
        for (int v = 1; v <= n + 1; v++) smallerBefore[v] = smallerBefore[v - 1] + (seen[v - 1] ? 1 : 0);
        int biggerBefore = j - smallerBefore[nums[j]];
        int biggerAfterJ = (n - nums[j]) - biggerBefore;   // values above nums[j] that come after j
        int biggerSoFar = 0;                               // of those, how many sit in (j, k]
        for (int k = j + 1; k < n - 1; k++) {
            if (nums[k] > nums[j]) {
                biggerSoFar++;
            } else {                                       // nums[k] < nums[j]: k plays the "2"
                long left = smallerBefore[nums[k]];        // i < j with nums[i] < nums[k]
                long right = biggerAfterJ - biggerSoFar;   // l > k with nums[l] > nums[j]
                total += left * right;
            }
        }
    }
    return total;
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** A full n × n count table is 4000² ints (64 MB): too much memory. Rebuilding one prefix array per j keeps O(n) space at the same O(n²) time. The answer can exceed 2³¹, so `long`.

</details>

<details><summary>Solution 18 · Longest Substring of One Repeating Character</summary>

**Idea.** The brute force rescans the whole string after each update. A segment tree keeps, per node, the run at its left end, the run at its right end and the best run inside. Merging two children: the best is the larger of theirs, or the left's suffix run + the right's prefix run when the two middle characters match. An update re-merges one root path.

```java
private char[] s;
private int[] pre, suf, best;   // per node: run at its left end, run at its right end, best run inside

public int[] longestRepeating(String str, String queryCharacters, int[] queryIndices) {
    s = str.toCharArray();
    int n = s.length;
    pre = new int[4 * n];
    suf = new int[4 * n];
    best = new int[4 * n];
    build(1, 0, n - 1);
    int[] answer = new int[queryIndices.length];
    for (int q = 0; q < answer.length; q++) {
        s[queryIndices[q]] = queryCharacters.charAt(q);
        update(1, 0, n - 1, queryIndices[q]);
        answer[q] = best[1];                    // the root covers the whole string
    }
    return answer;
}

private void build(int node, int lo, int hi) {
    if (lo == hi) {                             // one character: a run of 1
        pre[node] = suf[node] = best[node] = 1;
        return;
    }
    int mid = (lo + hi) / 2;
    build(2 * node, lo, mid);
    build(2 * node + 1, mid + 1, hi);
    pull(node, lo, mid, hi);
}

private void update(int node, int lo, int hi, int pos) {
    if (lo == hi) return;                       // a leaf is always a run of 1
    int mid = (lo + hi) / 2;
    if (pos <= mid) update(2 * node, lo, mid, pos);
    else update(2 * node + 1, mid + 1, hi, pos);
    pull(node, lo, mid, hi);                    // re-merge on the way back up
}

private void pull(int node, int lo, int mid, int hi) {
    int l = 2 * node, r = 2 * node + 1;
    pre[node] = pre[l];
    suf[node] = suf[r];
    best[node] = Math.max(best[l], best[r]);
    if (s[mid] == s[mid + 1]) {                         // the two middle runs join
        if (pre[l] == mid - lo + 1) pre[node] += pre[r];  // the left half is one single run
        if (suf[r] == hi - mid) suf[node] += suf[l];      // the right half is one single run
        best[node] = Math.max(best[node], suf[l] + pre[r]);
    }
}
```

**Complexity:** O(n + q log n) time, O(n) space.

**Trap:** A node's prefix run reaches into the right child only when the **whole** left child is one run (`pre[l] == mid − lo + 1`). The same goes for the suffix. Forgetting this undercounts long runs.

</details>

<details><summary>Solution 19 · Find Building Where Alice and Bob Can Meet</summary>

**Idea.** Let a ≤ b. If a = b, or `heights[a] < heights[b]`, they meet at b. Otherwise the answer is the leftmost building after b that is taller than `heights[a]`. Answer those queries offline, sweeping from the right. A monotonic stack holds exactly the buildings that could be "first taller to the right", and a binary search on it finds the one for each query.

```java
public int[] leftmostBuildingQueries(int[] heights, int[][] queries) {
    int n = heights.length;
    int[] answer = new int[queries.length];
    List<List<int[]>> waiting = new ArrayList<>();   // waiting.get(b) = {query id, height to beat}, needing a building after b
    for (int i = 0; i < n; i++) waiting.add(new ArrayList<>());
    for (int q = 0; q < queries.length; q++) {
        int a = Math.min(queries[q][0], queries[q][1]), b = Math.max(queries[q][0], queries[q][1]);
        if (a == b || heights[a] < heights[b]) answer[q] = b;    // they meet at b directly
        else waiting.get(b).add(new int[]{q, heights[a]});      // heights[a] >= heights[b]: beat heights[a]
    }
    // Sweep from the right. The stack holds the candidate buildings after i: going from the
    // bottom (index 0) to the top, positions get smaller and heights strictly decrease.
    List<Integer> stack = new ArrayList<>();
    for (int i = n - 1; i >= 0; i--) {
        for (int[] w : waiting.get(i)) {             // stack now holds the candidates after i
            int lo = 0, hi = stack.size() - 1, found = -1;
            while (lo <= hi) {                       // the entry nearest the top that is taller than w[1]
                int mid = (lo + hi) >>> 1;
                if (heights[stack.get(mid)] > w[1]) {
                    found = stack.get(mid);
                    lo = mid + 1;
                } else {
                    hi = mid - 1;
                }
            }
            answer[w[0]] = found;
        }
        while (!stack.isEmpty() && heights[stack.get(stack.size() - 1)] <= heights[i]) {
            stack.remove(stack.size() - 1);          // hidden behind building i: never the leftmost answer
        }
        stack.add(i);
    }
    return answer;
}
```

**Complexity:** O((n + q) log n) time, O(n + q) space.

**Trap:** Normalise each query so a ≤ b first. Both may sit still, so a = b answers a, and `heights[a] < heights[b]` with a < b answers b. In the stack, the heights decrease from bottom to top, so the binary search looks for the **last** entry still taller.

</details>

<details><summary>Solution 20 · Minimum Number of Visited Cells in a Grid</summary>

**Idea.** A plain BFS scans up to `grid[r][c]` cells from every cell, which is O(mn(m + n)). The waste is re-scanning cells that were already visited. Keep, per row and per column, a TreeSet of the cells not yet visited. `ceiling` jumps straight to the next unvisited one, and each cell is removed once.

```java
public int minimumVisitedCells(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    List<TreeSet<Integer>> rowLeft = new ArrayList<>();   // rowLeft.get(r) = unvisited columns in row r
    List<TreeSet<Integer>> colLeft = new ArrayList<>();   // colLeft.get(c) = unvisited rows in column c
    for (int r = 0; r < m; r++) {
        TreeSet<Integer> set = new TreeSet<>();
        for (int c = 0; c < n; c++) set.add(c);
        rowLeft.add(set);
    }
    for (int c = 0; c < n; c++) {
        TreeSet<Integer> set = new TreeSet<>();
        for (int r = 0; r < m; r++) set.add(r);
        colLeft.add(set);
    }
    ArrayDeque<int[]> queue = new ArrayDeque<>();
    queue.add(new int[]{0, 0, 1});                         // {row, col, cells visited so far}
    rowLeft.get(0).remove(0);
    colLeft.get(0).remove(0);
    while (!queue.isEmpty()) {
        int[] cur = queue.poll();
        int r = cur[0], c = cur[1], dist = cur[2], reach = grid[r][c];
        if (r == m - 1 && c == n - 1) return dist;
        TreeSet<Integer> row = rowLeft.get(r);             // unvisited cells to the right, within reach
        for (Integer nc = row.ceiling(c + 1); nc != null && nc <= c + reach; nc = row.ceiling(c + 1)) {
            row.remove(nc);
            colLeft.get(nc).remove(r);                     // visited: remove it from both sets
            queue.add(new int[]{r, nc, dist + 1});
        }
        TreeSet<Integer> col = colLeft.get(c);             // unvisited cells below, within reach
        for (Integer nr = col.ceiling(r + 1); nr != null && nr <= r + reach; nr = col.ceiling(r + 1)) {
            col.remove(nr);
            rowLeft.get(nr).remove(c);
            queue.add(new int[]{nr, c, dist + 1});
        }
    }
    return -1;
}
```

**Complexity:** O(mn log(mn)) time, O(mn) space.

**Trap:** When a cell is visited, remove it from **both** its row set and its column set. Otherwise it is found again through the other direction. A 1 × 1 grid answers 1.

</details>

<details><summary>Solution 21 · Maximum Sum of Subsequence With Non-adjacent Elements</summary>

**Idea.** This is House Robber with point updates. Each segment-tree node stores 4 answers, one for each choice of whether its first and last elements may be taken. When two children merge, their middle elements are neighbours, so at least one must be skipped. An update rebuilds one leaf and re-merges its path to the root.

```java
private static final int MOD = 1_000_000_007;
private long[][] tree;   // tree[node][2 * a + b]: best sum in the segment, where a = 1 lets its first element be taken
                         // and b = 1 lets its last element be taken (a = 0 / b = 0 means that end is NOT taken)

public int maximumSumSubsequence(int[] nums, int[][] queries) {
    int n = nums.length;
    tree = new long[4 * n][4];
    build(nums, 1, 0, n - 1);
    long total = 0;
    for (int[] q : queries) {
        update(1, 0, n - 1, q[0], q[1]);
        total = (total + tree[1][3]) % MOD;         // root, both ends free
    }
    return (int) total;
}

private void setLeaf(int node, int value) {
    tree[node][0] = tree[node][1] = tree[node][2] = 0;   // an end that may not be taken: the element is skipped
    tree[node][3] = Math.max(0, value);                  // free: take it only if it helps
}

private void pull(int node) {
    long[] left = tree[2 * node], right = tree[2 * node + 1], res = tree[node];
    for (int a = 0; a < 2; a++) {
        for (int b = 0; b < 2; b++) {
            // the two middle elements are neighbours: at most one of them may be taken
            res[2 * a + b] = Math.max(left[2 * a] + right[2 + b],    // left's last element skipped
                                      left[2 * a + 1] + right[b]);   // right's first element skipped
        }
    }
}

private void build(int[] nums, int node, int lo, int hi) {
    if (lo == hi) {
        setLeaf(node, nums[lo]);
        return;
    }
    int mid = (lo + hi) / 2;
    build(nums, 2 * node, lo, mid);
    build(nums, 2 * node + 1, mid + 1, hi);
    pull(node);
}

private void update(int node, int lo, int hi, int pos, int value) {
    if (lo == hi) {
        setLeaf(node, value);
        return;
    }
    int mid = (lo + hi) / 2;
    if (pos <= mid) update(2 * node, lo, mid, pos, value);
    else update(2 * node + 1, mid + 1, hi, pos, value);
    pull(node);
}
```

**Complexity:** O(n + q log n) time, O(n) space.

**Trap:** The answers reach 5·10⁹, so store `long` and only take the modulo when adding to the total. The empty subsequence is allowed, so a leaf is `max(0, value)`. Test `[0, −1]` with the update `[0, −5]` → 0.

</details>

<details><summary>Solution 22 · Count the Number of Good Partitions</summary>

**Idea.** All copies of a value must be in the same part, so the span from each value's first to last index cannot be cut. Merging the overlapping spans gives m blocks that can never be split. Each of the m − 1 boundaries between blocks is cut or not, so the answer is 2^(m − 1).

```java
public int numberOfGoodPartitions(int[] nums) {
    final long MOD = 1_000_000_007;
    Map<Integer, Integer> last = new HashMap<>();     // value -> its last index
    for (int i = 0; i < nums.length; i++) last.put(nums[i], i);
    long ways = 1;
    int reach = 0;                                    // the current block must stretch at least to here
    for (int i = 0; i < nums.length; i++) {
        if (i > reach) ways = ways * 2 % MOD;         // a new block starts: cut here or not
        reach = Math.max(reach, last.get(nums[i]));
    }
    return (int) ways;                                // 2^(blocks - 1)
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** The answer is 2^(m − 1), not 2^m: there are only m − 1 places to cut. Double modulo 10⁹ + 7 as you go. Test `[1, 2, 1, 3]` → 2.

</details>
