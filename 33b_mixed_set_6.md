# Mixed Set VI — after Chapter 33

> 30 problems, unlabeled, drawn from Ch 1–33

Same rules as before. This set leans on DP, but **not every problem in it is DP**: deciding that a problem is greedy, sliding-window or plain counting is part of the test. For any DP you choose, the first thing you write is **the state in English** (Ch 27 step 1), then the transition, before any code. If the transition loops over many earlier states, look up its shape in Ch 33 §6. Perform mode: Medium 25 minutes, Hard 45 minutes. The target is ≥ 70% solved and ≥ 70% chosen correctly.

**After the set:** log every miss with its failure tag. IDEA misses on DP almost always mean the state was missing information (Ch 27 §1): write down what the state forgot.

---

## The set

1. [Unique Binary Search Trees](https://leetcode.com/problems/unique-binary-search-trees/)
2. [Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/)
3. [Longest Arithmetic Subsequence](https://leetcode.com/problems/longest-arithmetic-subsequence/)
4. [Knight Dialer](https://leetcode.com/problems/knight-dialer/)
5. [Minimum Falling Path Sum](https://leetcode.com/problems/minimum-falling-path-sum/)
6. [Best Team With No Conflicts](https://leetcode.com/problems/best-team-with-no-conflicts/)
7. [Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/)
8. [Champagne Tower](https://leetcode.com/problems/champagne-tower/)
9. [Number of Ways to Paint N × 3 Grid](https://leetcode.com/problems/number-of-ways-to-paint-n-3-grid/)
10. [Out of Boundary Paths](https://leetcode.com/problems/out-of-boundary-paths/)
11. [Minimum Cost Tree From Leaf Values](https://leetcode.com/problems/minimum-cost-tree-from-leaf-values/)
12. [Maximum Alternating Subsequence Sum](https://leetcode.com/problems/maximum-alternating-subsequence-sum/)
13. [Count Vowels Permutation](https://leetcode.com/problems/count-vowels-permutation/)
14. [Jump Game V](https://leetcode.com/problems/jump-game-v/)
15. [Last Day Where You Can Still Cross](https://leetcode.com/problems/last-day-where-you-can-still-cross/)
16. [Maximum Earnings From Taxi](https://leetcode.com/problems/maximum-earnings-from-taxi/)
17. [Count All Valid Pickup and Delivery Options](https://leetcode.com/problems/count-all-valid-pickup-and-delivery-options/)
18. [Stone Game II](https://leetcode.com/problems/stone-game-ii/)
19. [Frog Jump](https://leetcode.com/problems/frog-jump/)
20. [Painting the Walls](https://leetcode.com/problems/painting-the-walls/)
21. [Count Palindromic Subsequences](https://leetcode.com/problems/count-palindromic-subsequences/)
22. [Arithmetic Slices II – Subsequence](https://leetcode.com/problems/arithmetic-slices-ii-subsequence/)
23. [Tallest Billboard](https://leetcode.com/problems/tallest-billboard/)
24. [Allocate Mailboxes](https://leetcode.com/problems/allocate-mailboxes/)
25. [Paint House III](https://leetcode.com/problems/paint-house-iii/)
26. [Number of Ways to Stay in the Same Place After Some Steps](https://leetcode.com/problems/number-of-ways-to-stay-in-the-same-place-after-some-steps/)
27. [Freedom Trail](https://leetcode.com/problems/freedom-trail/)
28. [Maximum Value of K Coins From Piles](https://leetcode.com/problems/maximum-value-of-k-coins-from-piles/)
29. [Minimum Total Distance Traveled](https://leetcode.com/problems/minimum-total-distance-traveled/)
30. [Minimum Number of Operations to Make Array Continuous](https://leetcode.com/problems/minimum-number-of-operations-to-make-array-continuous/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Split DP (Catalan numbers) | 20, 28 | Choose the root: `count[n] = Σ count[left size] · count[right size]` |
| 2 | Complement fixed window | 11 | Taking k from the ends leaves a window of n − k in the middle; minimise its sum |
| 3 | `len[i][diff]` | 29 | The longest arithmetic run ending at i with difference diff extends the one ending at some j < i; offset diff into an array |
| 4 | DP over keys × moves | 28 | `ways[step][key]` from the keys a knight can jump from; mod 10⁹ + 7 |
| 5 | Grid DP | 28 | Each cell adds the min of the three cells above it |
| 6 | Sort + LIS-style DP | 9, 29 | Sort by (age, score); then the best sum of a non-decreasing score subsequence |
| 7 | Longest common substring | 29 | `run[i][j] = run[i−1][j−1] + 1` when the elements match, else 0 |
| 8 | Row-by-row simulation DP | 28 | A glass with x > 1 passes (x − 1) / 2 to each glass below; cap the answer at 1 |
| 9 | Pattern-state counting | 28 | Rows are ABA-type or ABC-type; ABA → 3 ABA + 2 ABC, ABC → 2 ABA + 2 ABC |
| 10 | DP over moves | 28 | `ways[move][r][c]`; a step that leaves the grid adds to the answer |
| 11 | Interval DP (or monotonic-stack greedy) | 30, 12 | Split [i, j] at k: cost + max(left) · max(right); the stack version removes each local minimum with its smaller neighbour |
| 12 | Two-state DP | 30 | Best sum whose last taken element was added vs subtracted |
| 13 | Automaton counting | 28 | Five states, one per last vowel; each rule is an edge |
| 14 | DP in sorted order (a DAG) | 22, 31 | Jumps only go to lower bars: process bars by height, or memoised DFS |
| 15 | Binary search + BFS, or reverse-time DSU | 10, 21, 24 | Crossability is monotone in the day; or add land backwards until top joins bottom |
| 16 | Weighted interval DP | 33 | Ch 33 F1 with profit end − start + tip; or a DP over positions 1..n grouped by end |
| 17 | Counting recurrence | 18 | Insert the n-th pair into a valid order of n − 1 pairs: `ans[n] = ans[n−1] · n · (2n − 1)` |
| 18 | Game DP with suffix sums | 30 | `best[i][M]` = the most the mover gets from piles i..; it's the suffix sum minus the opponent's best |
| 19 | Memo on (stone, last jump) | 27, 7 | Map each stone position to its index; try jumps of last − 1, last, last + 1 |
| 20 | 0/1 knapsack on "walls covered" | 28 | A paid wall i covers 1 + time[i] walls (the free painter works meanwhile); min cost to cover ≥ n |
| 21 | Fix the middle + prefix/suffix pair counts | 8, 29 | For each middle, count pairs (a, b) before and (b, a) after: 100 digit pairs per side (Hard) |
| 22 | `count[i][diff]` with `long` diffs | 29 | Count subsequences of length ≥ 2 ending at i; adding one more element makes them length ≥ 3, which is when they count |
| 23 | DP on height difference | 28 | `tallest[diff]` = the largest taller side when the sides differ by diff; each rod is skipped, added to the taller, or added to the shorter |
| 24 | Partition DP + median cost | 9, 29 | Sort the houses; one mailbox at the median of each group; `best[k][i]` over the last group |
| 25 | `cost[i][colour][groups]` | 28, 30 | Track the last colour and the neighbourhoods so far; painted houses have a fixed colour |
| 26 | DP over (step, position) with a cap | 28 | You can never usefully go further than steps / 2 from the start, so cap the positions |
| 27 | DP over (key index, ring position) | 29 | For each key character, try every ring position holding it; the rotation cost is the circular distance |
| 28 | Group knapsack | 28 | Each pile is a group: take 0..t coins from its top, with the prefix sum as the value |
| 29 | Sort both + DP over (robot, factory) | 9, 29 | After sorting, each factory repairs a contiguous block of robots (exchange argument) |
| 30 | Sort + dedupe + sliding window | 9, 11 | **Not DP.** Keep the most values that fit in some range [v, v + n − 1]; the answer is n − that count |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Unique Binary Search Trees</summary>

**Idea.** State: `count[k]` = the number of BST shapes on k keys (which keys they are doesn't matter, only how many). Pick the root: if it leaves `left` keys on its left, the right side gets `k − 1 − left`, and the two sides are chosen independently, so multiply. Sum over every root.

```java
public int numTrees(int n) {
    int[] count = new int[n + 1];      // count[k] = number of BST shapes on k keys
    count[0] = 1;                      // the empty tree: one shape
    for (int k = 1; k <= n; k++) {
        for (int left = 0; left < k; left++) {          // the root leaves `left` keys on its left
            count[k] += count[left] * count[k - 1 - left];
        }
    }
    return count[n];
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** `count[0]` must be 1, not 0: an empty subtree is one shape. With 0, every tree with an empty side counts as zero. `int` is enough because n ≤ 19 gives 1,767,263,190.

</details>

<details><summary>Solution 2 · Maximum Points You Can Obtain from Cards</summary>

**Idea.** Taking k cards from the two ends always leaves one block of `n − k` cards in the middle. So instead of trying every split of k, slide a window of size `n − k` and find the smallest sum it can have. The answer is the total minus that.

```java
public int maxScore(int[] cardPoints, int k) {
    int n = cardPoints.length, w = n - k;     // the cards left behind form one window of n - k
    int total = 0;
    for (int p : cardPoints) total += p;
    int window = 0;
    for (int i = 0; i < w; i++) window += cardPoints[i];
    int minWindow = window;
    for (int i = w; i < n; i++) {
        window += cardPoints[i] - cardPoints[i - w];   // slide the window one step right
        minWindow = Math.min(minWindow, window);
    }
    return total - minWindow;                  // take everything outside the cheapest window
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** `k == n` makes the window empty: the answer is the whole sum. The loop handles it because the window stays 0. Test `[9,7,7,9,7,7,9], k = 7` → 55.

</details>

<details><summary>Solution 3 · Longest Arithmetic Subsequence</summary>

**Idea.** State: `steps[i][d]` = the longest arithmetic run that ends at index i with difference d, counted in steps. For every earlier j, the pair (j, i) extends the run that ended at j with the same difference. Values are 0..500, so d is −500..500; adding 500 turns it into an array index.

```java
public int longestArithSeqLength(int[] nums) {
    int n = nums.length, bestSteps = 0;
    int[][] steps = new int[n][1001];   // steps[i][diff + 500] = longest run ending at i, counted in steps
    for (int i = 1; i < n; i++) {
        for (int j = 0; j < i; j++) {
            int d = nums[i] - nums[j] + 500;               // shift -500..500 into 0..1000
            steps[i][d] = Math.max(steps[i][d], steps[j][d] + 1);   // extend the run ending at j
            bestSteps = Math.max(bestSteps, steps[i][d]);
        }
    }
    return bestSteps + 1;               // a run of s steps has s + 1 elements
}
```

**Complexity:** O(n²) time, O(n · 1001) space.

**Trap:** Negative differences can't be array indices, so shift by 500. Counting in steps (not elements) lets an untouched 0 mean "only nums[j] so far", and the final `+ 1` turns steps into length. Test a decreasing pair like `[500, 0]` → 2.

</details>

<details><summary>Solution 4 · Knight Dialer</summary>

**Idea.** State: `ways[key]` = how many numbers of the current length end on that key. A number of length L ending on `key` is a number of length L − 1 ending on any key a knight can jump from. Knight moves go both ways, so "jump from" and "jump to" are the same list.

```java
public int knightDialer(int n) {
    final int MOD = 1_000_000_007;
    int[][] jumps = {{4,6},{6,8},{7,9},{4,8},{0,3,9},{},{0,1,7},{2,6},{1,3},{2,4}}; // knight moves from each key
    long[] ways = new long[10];          // ways[key] = numbers of the current length ending on key
    Arrays.fill(ways, 1);                // length 1: start on any key
    for (int step = 2; step <= n; step++) {
        long[] next = new long[10];
        for (int key = 0; key < 10; key++) {
            for (int prev : jumps[key]) next[key] = (next[key] + ways[prev]) % MOD;  // moves are symmetric
        }
        ways = next;
    }
    long total = 0;
    for (long w : ways) total = (total + w) % MOD;
    return (int) total;
}
```

**Complexity:** O(n) time (10 keys × at most 3 moves per step), O(1) space.

**Trap:** For n = 1 the answer is 10, including key 5, even though 5 has no moves. Take `% MOD` on every addition, not just at the end.

</details>

<details><summary>Solution 5 · Minimum Falling Path Sum</summary>

**Idea.** State: the cheapest falling path that ends at each cell of the current row. A cell can be reached only from the three cells above it, so it adds its own value to the smallest of those three. The answer is the minimum of the last row.

```java
public int minFallingPathSum(int[][] matrix) {
    int n = matrix.length;
    int[] above = matrix[0].clone();      // best path sums ending at each cell of the row above
    for (int r = 1; r < n; r++) {
        int[] cur = new int[n];
        for (int c = 0; c < n; c++) {
            int best = above[c];                                   // straight down
            if (c > 0) best = Math.min(best, above[c - 1]);        // from the upper left
            if (c < n - 1) best = Math.min(best, above[c + 1]);    // from the upper right
            cur[c] = matrix[r][c] + best;
        }
        above = cur;
    }
    int answer = Integer.MAX_VALUE;
    for (int v : above) answer = Math.min(answer, v);
    return answer;
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** The edge columns have only two parents: check `c > 0` and `c < n − 1`. Values can be negative, so start the final minimum at `Integer.MAX_VALUE`, not 0. Test `[[-19,57],[-40,-5]]` → −59.

</details>

<details><summary>Solution 6 · Best Team With No Conflicts</summary>

**Idea.** Sort the players by age, and by score when ages tie. Now a team has no conflict exactly when its scores never go down in this order. So the answer is the largest sum of a non-decreasing subsequence of scores: `best[i]` = the best team that ends with player i.

```java
public int bestTeamScore(int[] scores, int[] ages) {
    int n = scores.length;
    Integer[] order = new Integer[n];
    for (int i = 0; i < n; i++) order[i] = i;
    Arrays.sort(order, (a, b) -> ages[a] != ages[b] ? ages[a] - ages[b] : scores[a] - scores[b]);
    int[] best = new int[n];     // best[i] = top team score whose last player in sorted order is order[i]
    int answer = 0;
    for (int i = 0; i < n; i++) {
        int s = scores[order[i]];
        best[i] = s;                                  // a team of one
        for (int j = 0; j < i; j++) {
            if (scores[order[j]] <= s) best[i] = Math.max(best[i], best[j] + s);   // no conflict
        }
        answer = Math.max(answer, best[i]);
    }
    return answer;
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** Break age ties by score. Players of the same age never conflict, but if they are sorted with the higher score first, the DP would refuse to put them together. Test `scores = [4,5,6,5], ages = [2,1,2,1]` → 16.

</details>

<details><summary>Solution 7 · Maximum Length of Repeated Subarray</summary>

**Idea.** State: `run[i][j]` = the length of the common block that ends exactly at `nums1[i−1]` and `nums2[j−1]`. If those two elements match, the block one step back grows by 1. If not, no block ends here, so it is 0. The answer is the largest value anywhere in the table.

```java
public int findLength(int[] nums1, int[] nums2) {
    int m = nums1.length, n = nums2.length, best = 0;
    int[][] run = new int[m + 1][n + 1];   // run[i][j] = common run ending at nums1[i-1] and nums2[j-1]
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (nums1[i - 1] == nums2[j - 1]) {
                run[i][j] = run[i - 1][j - 1] + 1;   // extend the run that ended one step earlier
                best = Math.max(best, run[i][j]);
            }                                        // else the run breaks: stays 0
        }
    }
    return best;
}
```

**Complexity:** O(m·n) time and space.

**Trap:** This is a sub**array** (contiguous), so a mismatch resets to 0. Don't take the max of the left and upper cells as the subsequence version (LCS) does.

</details>

<details><summary>Solution 8 · Champagne Tower</summary>

**Idea.** Track how much champagne flows **into** each glass, row by row. A glass that receives x > 1 keeps 1 and passes `(x − 1) / 2` to each of the two glasses below. After reaching the query row, the glass holds `min(1, what flowed in)`.

```java
public double champagneTower(int poured, int query_row, int query_glass) {
    double[] row = {poured};                  // how much flows INTO each glass of the current row
    for (int r = 0; r < query_row; r++) {
        double[] next = new double[r + 2];
        for (int g = 0; g <= r; g++) {
            double extra = (row[g] - 1) / 2;   // a full glass keeps 1 and splits the rest
            if (extra > 0) {
                next[g] += extra;
                next[g + 1] += extra;
            }
        }
        row = next;
    }
    return Math.min(1.0, row[query_glass]);   // a glass holds at most 1
}
```

**Complexity:** O(query_row²) time, O(query_row) space.

**Trap:** Store what flows in, not what the glass holds, or the overflow is lost. Then cap the answer at 1: with a huge `poured`, the inflow is far above 1. Test `(2, 1, 1)` → 0.5 and `(100000009, 33, 17)` → 1.0.

</details>

<details><summary>Solution 9 · Number of Ways to Paint N × 3 Grid</summary>

**Idea.** Every valid row is one of two types: ABA (two colours, 6 rows) or ABC (three colours, 6 rows). What can go below a row depends only on its type: below ABA fit 3 ABA rows and 2 ABC rows; below ABC fit 2 of each. So two counters are enough.

```java
public int numOfWays(int n) {
    final int MOD = 1_000_000_007;
    long aba = 6, abc = 6;            // row 1: 6 two-colour rows (ABA) and 6 three-colour rows (ABC)
    for (int i = 2; i <= n; i++) {
        long nextAba = (3 * aba + 2 * abc) % MOD;   // ABA fits below 3 ABA rows and 2 ABC rows
        long nextAbc = (2 * aba + 2 * abc) % MOD;   // ABC fits below 2 of each
        aba = nextAba;
        abc = nextAbc;
    }
    return (int) ((aba + abc) % MOD);
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The coefficients 3, 2, 2, 2 are easy to misremember: check n = 2 by hand (6·5 + 6·4 = 54). Keep the counters `long`, because `3 * aba` can pass the `int` range before the `% MOD`.

</details>

<details><summary>Solution 10 · Out of Boundary Paths</summary>

**Idea.** State: `ways[r][c]` = how many paths stand on (r, c) after the moves so far. On each move, every path tries the four directions. A step inside the grid moves it to `next`, and a step off the grid adds it to the answer.

```java
public int findPaths(int m, int n, int maxMove, int startRow, int startColumn) {
    final int MOD = 1_000_000_007;
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    long[][] ways = new long[m][n];      // ways[r][c] = paths standing on (r, c) after the moves so far
    ways[startRow][startColumn] = 1;
    long out = 0;
    for (int move = 1; move <= maxMove; move++) {
        long[][] next = new long[m][n];
        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (ways[r][c] == 0) continue;
                for (int[] d : dirs) {
                    int nr = r + d[0], nc = c + d[1];
                    if (nr < 0 || nr >= m || nc < 0 || nc >= n) out = (out + ways[r][c]) % MOD; // left the grid
                    else next[nr][nc] = (next[nr][nc] + ways[r][c]) % MOD;
                }
            }
        }
        ways = next;
    }
    return (int) out;
}
```

**Complexity:** O(maxMove · m · n) time, O(m · n) space.

**Trap:** Count a path at the moment it steps off, not at the end: it stops there and must not be counted again. `maxMove = 0` gives 0. Apply `% MOD` to both the answer and the grid counts.

</details>

<details><summary>Solution 11 · Minimum Cost Tree From Leaf Values</summary>

**Idea.** State: `cost[i][j]` = the cheapest tree whose leaves are `arr[i..j]`. Its root splits the leaves into `i..k` and `k+1..j`. The root's value is (largest leaf on the left) × (largest leaf on the right), plus the cost of each side. Try every split point k. Fill the table by interval length, shortest first.

```java
public int mctFromLeafValues(int[] arr) {
    int n = arr.length;
    int[][] maxOf = new int[n][n];        // maxOf[i][j] = largest leaf in arr[i..j]
    for (int i = 0; i < n; i++) {
        maxOf[i][i] = arr[i];
        for (int j = i + 1; j < n; j++) maxOf[i][j] = Math.max(maxOf[i][j - 1], arr[j]);
    }
    int[][] cost = new int[n][n];         // cost[i][j] = cheapest tree on leaves i..j (0 for one leaf)
    for (int len = 2; len <= n; len++) {
        for (int i = 0; i + len - 1 < n; i++) {
            int j = i + len - 1;
            cost[i][j] = Integer.MAX_VALUE;
            for (int k = i; k < j; k++) {     // left subtree i..k, right subtree k+1..j
                int c = cost[i][k] + cost[k + 1][j] + maxOf[i][k] * maxOf[k + 1][j];
                cost[i][j] = Math.min(cost[i][j], c);
            }
        }
    }
    return cost[0][n - 1];
}
```

**Complexity:** O(n³) time, O(n²) space.

**Trap:** Precompute `maxOf[i][j]` so the inner loop doesn't rescan the leaves. A single leaf costs 0 (it has no non-leaf node). There is also an O(n) monotonic-stack greedy; it was used here as the checker.

</details>

<details><summary>Solution 12 · Maximum Alternating Subsequence Sum</summary>

**Idea.** Two states as you scan: `added` = the best sum whose last taken element was added, and `subtracted` = the best sum whose last taken element was subtracted. Each new x is either skipped, or taken with the sign that state needs next.

```java
public long maxAlternatingSum(int[] nums) {
    long added = 0;        // best sum whose last taken element was added (0 = nothing taken yet)
    long subtracted = 0;   // best sum whose last taken element was subtracted
    for (int x : nums) {
        long newAdded = Math.max(added, subtracted + x);       // skip x, or take x with a + sign
        long newSubtracted = Math.max(subtracted, added - x);  // skip x, or take x with a - sign
        added = newAdded;
        subtracted = newSubtracted;
    }
    return added;          // ending on a subtraction never helps
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Compute both new values from the **old** ones (hence the temporaries). Use `long`: with 10⁵ elements up to 10⁵, the sum reaches about 5·10⁹.

</details>

<details><summary>Solution 13 · Count Vowels Permutation</summary>

**Idea.** Five states, one per last vowel. Each rule "x may be followed by y" is an edge x → y. To get strings ending in y, add up the counts of every x that may come before y. The rules are written forwards ("a is followed only by e"), so turn them around carefully.

```java
public int countVowelPermutation(int n) {
    final int MOD = 1_000_000_007;
    long a = 1, e = 1, i = 1, o = 1, u = 1;   // strings of the current length ending in each vowel
    for (int len = 2; len <= n; len++) {
        long na = (e + i + u) % MOD;   // 'a' may come after e, i, u
        long ne = (a + i) % MOD;       // 'e' may come after a, i
        long ni = (e + o) % MOD;       // 'i' may come after e, o
        long no = i;                   // 'o' may come after i
        long nu = (i + o) % MOD;       // 'u' may come after i, o
        a = na; e = ne; i = ni; o = no; u = nu;
    }
    return (int) ((a + e + i + o + u) % MOD);
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Reversing the rules is where the bugs are. Check n = 2 → 10 and n = 5 → 68. Update all five from the old values at once.

</details>

<details><summary>Solution 14 · Jump Game V</summary>

**Idea.** A jump always goes to a lower bar, so there are no cycles: the jumps form a DAG. `memo[i]` = the most bars you can visit starting at i = 1 + the best over the bars i can jump to. Walk left and right up to d steps, and stop at the first bar that is not lower than i.

```java
public int maxJumps(int[] arr, int d) {
    int[] memo = new int[arr.length];     // memo[i] = most bars visited starting at i (0 = not known yet)
    int best = 0;
    for (int i = 0; i < arr.length; i++) best = Math.max(best, visit(arr, d, i, memo));
    return best;
}

private int visit(int[] arr, int d, int i, int[] memo) {
    if (memo[i] != 0) return memo[i];
    int most = 1;                                         // just bar i
    for (int dir = -1; dir <= 1; dir += 2) {              // look left, then right
        for (int j = i + dir; j >= 0 && j < arr.length && Math.abs(j - i) <= d; j += dir) {
            if (arr[j] >= arr[i]) break;                  // a bar this tall blocks everything behind it
            most = Math.max(most, 1 + visit(arr, d, j, memo));   // j is lower: an edge of the DAG
        }
    }
    memo[i] = most;
    return most;
}
```

**Complexity:** O(n · d) time, O(n) space.

**Trap:** Stop at the first bar with `arr[j] >= arr[i]`. Equal bars also block, and the bars behind a blocker are unreachable even if they are lower. Test `[3,3,3,3,3]` → 1.

</details>

<details><summary>Solution 15 · Last Day Where You Can Still Cross</summary>

**Idea.** More water never opens a path, so "can I cross on day d" is true up to some day and false after it. Binary search for the last true day. To check a day, flood the first d cells and run a BFS from every land cell of the top row.

```java
public int latestDayToCross(int row, int col, int[][] cells) {
    int lo = 1, hi = cells.length, answer = 0;
    while (lo <= hi) {                       // crossable on day d => crossable on every earlier day
        int mid = (lo + hi) >>> 1;
        if (canCross(row, col, cells, mid)) {
            answer = mid;
            lo = mid + 1;
        } else {
            hi = mid - 1;
        }
    }
    return answer;
}

private boolean canCross(int row, int col, int[][] cells, int day) {
    boolean[][] blocked = new boolean[row][col];          // water, or already visited
    for (int i = 0; i < day; i++) blocked[cells[i][0] - 1][cells[i][1] - 1] = true;  // input is 1-based
    ArrayDeque<int[]> queue = new ArrayDeque<>();
    for (int c = 0; c < col; c++) {
        if (!blocked[0][c]) {                             // every land cell of the top row is a start
            blocked[0][c] = true;
            queue.add(new int[]{0, c});
        }
    }
    int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    while (!queue.isEmpty()) {
        int[] cur = queue.poll();
        if (cur[0] == row - 1) return true;               // reached the bottom row
        for (int[] d : dirs) {
            int r = cur[0] + d[0], c = cur[1] + d[1];
            if (r >= 0 && r < row && c >= 0 && c < col && !blocked[r][c]) {
                blocked[r][c] = true;
                queue.add(new int[]{r, c});
            }
        }
    }
    return false;
}
```

**Complexity:** O(row · col · log(row · col)) time, O(row · col) space.

**Trap:** The cells are **1-based**: subtract 1 from both coordinates. Start the BFS from the whole top row, not just one cell.

</details>

<details><summary>Solution 16 · Maximum Earnings From Taxi</summary>

**Idea.** State: `best[p]` = the most money you can have earned by the time the taxi reaches point p. Either no ride ends at p (`best[p − 1]`), or some ride ends exactly at p, and before it you had `best[start]`. Group the rides by their end point so each one is looked at once.

```java
public long maxTaxiEarnings(int n, int[][] rides) {
    List<List<int[]>> endingAt = new ArrayList<>();      // endingAt.get(p) = rides that drop off at p
    for (int p = 0; p <= n; p++) endingAt.add(new ArrayList<>());
    for (int[] ride : rides) endingAt.get(ride[1]).add(ride);
    long[] best = new long[n + 1];                       // best[p] = most money earned by point p
    for (int p = 1; p <= n; p++) {
        best[p] = best[p - 1];                           // no ride ends here
        for (int[] ride : endingAt.get(p)) {             // or the last ride ends exactly at p
            long earn = ride[1] - ride[0] + ride[2];
            best[p] = Math.max(best[p], best[ride[0]] + earn);
        }
    }
    return best[n];
}
```

**Complexity:** O(n + number of rides) time, O(n + rides) space.

**Trap:** A ride's earning is `end − start + tip`, and it can reach 2·10⁵ per ride over up to 3·10⁴ rides, so use `long`. A ride may start exactly where the last one ended: that's why it reads `best[start]`.

</details>

<details><summary>Solution 17 · Count All Valid Pickup and Delivery Options</summary>

**Idea.** Build the orders one pair at a time. A valid order of k − 1 pairs has 2k − 2 items, so 2k − 1 gaps. Pair k needs P before D: choose two of the 2k slots, `2k(2k − 1)/2 = k(2k − 1)` ways. So `ans[k] = ans[k − 1] · k · (2k − 1)`.

```java
public int countOrders(int n) {
    final long MOD = 1_000_000_007;
    long ans = 1;                             // one pair: only "P1 D1"
    for (long k = 2; k <= n; k++) {
        ans = ans * (k * (2 * k - 1) % MOD) % MOD;   // ways to slot pair k into an order of 2k - 2 items
    }
    return (int) ans;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Take `% MOD` after each multiplication, all in `long`. `k * (2k − 1)` is up to 5·10⁷, and the running answer is up to 10⁹, so their product needs `long`. Check n = 2 → 6 and n = 3 → 90.

</details>

<details><summary>Solution 18 · Stone Game II</summary>

**Idea.** State: `best[i][m]` = the most stones the player to move can get from piles `i..` when M = m. If they take x piles, the opponent then gets `best[i + x][max(m, x)]` from what's left, and the mover gets everything else: `suffix[i] − best[i + x][…]`. Maximise over x. If `i + 2m ≥ n`, take everything.

```java
public int stoneGameII(int[] piles) {
    int n = piles.length;
    int[] suffix = new int[n + 1];               // suffix[i] = stones in piles i..n-1
    for (int i = n - 1; i >= 0; i--) suffix[i] = suffix[i + 1] + piles[i];
    int[][] best = new int[n + 1][n + 1];        // best[i][m] = most the player to move gets from piles i.. with M = m
    for (int i = n - 1; i >= 0; i--) {
        for (int m = 1; m <= n; m++) {
            if (i + 2 * m >= n) {                // can take everything that is left
                best[i][m] = suffix[i];
                continue;
            }
            for (int x = 1; x <= 2 * m; x++) {   // take x piles; the opponent then plays from i + x
                int nextM = Math.max(m, x);
                best[i][m] = Math.max(best[i][m], suffix[i] - best[i + x][nextM]);
            }
        }
    }
    return best[0][1];
}
```

**Complexity:** O(n³) time, O(n²) space.

**Trap:** The "take everything" case must come first. Otherwise `i + x` can run past the end. M only grows, and it never needs to go above n, so the table is `(n + 1) × (n + 1)`.

</details>

<details><summary>Solution 19 · Frog Jump</summary>

**Idea.** State: (which stone, size of the last jump). From there, try jumps of last − 1, last and last + 1. A hash map from position to stone index makes "is there a stone there?" O(1). Memoise each state so it is solved once.

```java
private int[] stones;
private Map<Integer, Integer> indexOf;   // stone position -> its index
private Boolean[][] memo;                // memo[i][last] = can the frog finish from stone i after a jump of last?

public boolean canCross(int[] stones) {
    int n = stones.length;
    this.stones = stones;
    indexOf = new HashMap<>();
    for (int i = 0; i < n; i++) indexOf.put(stones[i], i);
    memo = new Boolean[n][n + 1];        // a jump onto stone i is at most i units long
    return jump(0, 0);
}

private boolean jump(int i, int last) {
    if (i == stones.length - 1) return true;
    if (memo[i][last] != null) return memo[i][last];
    boolean ok = false;
    for (int k = last - 1; k <= last + 1 && !ok; k++) {
        if (k <= 0) continue;                            // the frog only moves forward
        Integer next = indexOf.get(stones[i] + k);       // is there a stone k units ahead?
        if (next != null) ok = jump(next, k);
    }
    memo[i][last] = ok;
    return ok;
}
```

**Complexity:** O(n²) states, each O(1), so O(n²) time and space.

**Trap:** The first jump must be exactly 1: starting from `last = 0` gives that, because k ≤ 0 is skipped. A jump onto stone i is at most i units long, so `last` fits in `n + 1` columns. Test `[0, 2]` → false.

</details>

<details><summary>Solution 20 · Painting the Walls</summary>

**Idea.** While the paid painter spends `time[i]` on wall i, the free painter paints `time[i]` other walls. So paying for wall i "covers" `1 + time[i]` walls. Pick a set of paid walls whose cover adds up to at least n, at the least total cost: a 0/1 knapsack where `best[w]` = the cheapest way to cover at least w walls.

```java
public int paintWalls(int[] cost, int[] time) {
    int n = cost.length;
    int[] best = new int[n + 1];             // best[w] = least money to get at least w walls covered
    Arrays.fill(best, Integer.MAX_VALUE / 2);
    best[0] = 0;
    for (int i = 0; i < n; i++) {
        for (int w = n; w >= 1; w--) {       // downwards: each wall is paid for at most once (0/1)
            int before = Math.max(0, w - 1 - time[i]);   // paid wall i covers itself + time[i] free walls
            best[w] = Math.min(best[w], best[before] + cost[i]);
        }
    }
    return best[n];
}
```

**Complexity:** O(n²) time, O(n) space.

**Trap:** Clamp the index with `max(0, w − 1 − time[i])`: covering more than needed is allowed. Loop w **downwards** so each wall is paid for at most once.

</details>

<details><summary>Solution 21 · Count Palindromic Subsequences</summary>

**Idea.** A length-5 palindrome is `a b x b a`. Fix the middle index. Then count the pairs `(a, b)` at two earlier positions and the pairs `(b, a)` at two later positions, and multiply. Keep 10 × 10 pair counts on each side. When the middle moves one step right, take one digit out of the right side and add one to the left side.

```java
public int countPalindromes(String s) {
    final long MOD = 1_000_000_007;
    int n = s.length();
    long[] leftCount = new long[10], rightCount = new long[10];
    long[][] leftPairs = new long[10][10];   // leftPairs[a][b]  = pairs i < j before the middle with s[i]=a, s[j]=b
    long[][] rightPairs = new long[10][10];  // rightPairs[b][a] = pairs k < l after the middle with s[k]=b, s[l]=a
    for (int p = n - 1; p >= 0; p--) {       // start with every pair in the string on the right side
        int d = s.charAt(p) - '0';
        for (int y = 0; y < 10; y++) rightPairs[d][y] += rightCount[y];
        rightCount[d]++;
    }
    long total = 0;
    for (int mid = 0; mid < n; mid++) {
        int d = s.charAt(mid) - '0';
        rightCount[d]--;                                          // the middle leaves the right side
        for (int y = 0; y < 10; y++) rightPairs[d][y] -= rightCount[y];
        for (int a = 0; a < 10; a++) {
            for (int b = 0; b < 10; b++) {
                total = (total + leftPairs[a][b] * rightPairs[b][a]) % MOD;   // a b [mid] b a
            }
        }
        for (int x = 0; x < 10; x++) leftPairs[x][d] += leftCount[x];   // the middle joins the left side
        leftCount[d]++;
    }
    return (int) total;
}
```

**Complexity:** O(n · 100) time, O(100) space.

**Trap:** The right pairs are `(b, a)`, the mirror of the left `(a, b)`. When a digit d leaves the right side, it was the **first** element of the pairs `(d, y)`, so subtract `rightCount[y]` after decrementing d's own count. One product is at most about 5·10⁷ × 5·10⁷, which fits in `long`.

</details>

<details><summary>Solution 22 · Arithmetic Slices II - Subsequence</summary>

**Idea.** State: `count[i][d]` = the number of subsequences of length ≥ 2 ending at i with difference d. For each j < i, every such subsequence ending at j, extended by nums[i], has length ≥ 3, so it is counted in the answer. Then (j, i) itself starts a new length-2 one.

```java
public int numberOfArithmeticSlices(int[] nums) {
    int n = nums.length, total = 0;
    List<Map<Long, Integer>> count = new ArrayList<>();   // count.get(i).get(d) = subsequences of length >= 2 ending at i with difference d
    for (int i = 0; i < n; i++) {
        Map<Long, Integer> here = new HashMap<>();
        for (int j = 0; j < i; j++) {
            long d = (long) nums[i] - nums[j];            // can overflow int
            int endingAtJ = count.get(j).getOrDefault(d, 0);
            total += endingAtJ;                           // each one + nums[i] now has length >= 3
            here.merge(d, endingAtJ + 1, Integer::sum);   // + 1 for the new pair (j, i)
        }
        count.add(here);
    }
    return total;
}
```

**Complexity:** O(n²) time and space (hash maps).

**Trap:** `nums[i] − nums[j]` can overflow `int` (values go up to ±2³¹), so compute the difference as `long`. Only add the subsequences that **already** ended at j to the total, never the new pair. Test `[7,7,7,7,7]` → 16.

</details>

<details><summary>Solution 23 · Tallest Billboard</summary>

**Idea.** State: `tallest[diff]` = the tallest the taller side can be when the two sides differ by diff. Each rod is skipped, added to the taller side (diff grows), or added to the shorter side (diff shrinks, or the sides swap). The answer is `tallest[0]`.

```java
public int tallestBillboard(int[] rods) {
    int sum = 0;
    for (int r : rods) sum += r;
    int[] tallest = new int[sum + 1];    // tallest[diff] = biggest taller side when the sides differ by diff (-1 = impossible)
    Arrays.fill(tallest, -1);
    tallest[0] = 0;                      // no rods used: both sides 0
    for (int r : rods) {
        int[] next = tallest.clone();    // choice 1: skip the rod
        for (int diff = 0; diff <= sum; diff++) {
            if (tallest[diff] < 0) continue;
            int taller = tallest[diff], shorter = taller - diff;
            if (diff + r <= sum) {       // choice 2: add it to the taller side
                next[diff + r] = Math.max(next[diff + r], taller + r);
            }
            int grown = shorter + r;     // choice 3: add it to the shorter side
            int newDiff = Math.abs(grown - taller);
            next[newDiff] = Math.max(next[newDiff], Math.max(grown, taller));
        }
        tallest = next;
    }
    return tallest[0];                   // equal sides
}
```

**Complexity:** O(n · sum) time, O(sum) space (sum ≤ 5000).

**Trap:** Read from the old array and write to a copy, or one rod gets used twice. Adding to the shorter side can flip which side is taller: take `abs` and keep the larger side. Test `[1, 2]` → 0.

</details>

<details><summary>Solution 24 · Allocate Mailboxes</summary>

**Idea.** After sorting, each mailbox serves a contiguous group of houses, and the best spot for one mailbox is the group's median. Precompute `groupCost[i][j]`. Then `best[g][i]` = the cheapest way to serve the first i houses with g mailboxes: try every start of the last group.

```java
public int minDistance(int[] houses, int k) {
    int n = houses.length;
    Arrays.sort(houses);
    int[][] groupCost = new int[n][n];   // groupCost[i][j] = one mailbox at the median of houses i..j
    for (int i = 0; i < n; i++) {
        for (int j = i; j < n; j++) {
            int median = houses[(i + j) / 2];
            for (int t = i; t <= j; t++) groupCost[i][j] += Math.abs(houses[t] - median);
        }
    }
    final int INF = Integer.MAX_VALUE / 2;
    int[][] best = new int[k + 1][n + 1];   // best[g][i] = least cost for the first i houses with g mailboxes
    for (int[] row : best) Arrays.fill(row, INF);
    best[0][0] = 0;
    for (int g = 1; g <= k; g++) {
        for (int i = 1; i <= n; i++) {
            for (int start = g - 1; start < i; start++) {     // the last group is houses start..i-1
                if (best[g - 1][start] == INF) continue;
                best[g][i] = Math.min(best[g][i], best[g - 1][start] + groupCost[start][i - 1]);
            }
        }
    }
    return best[k][n];
}
```

**Complexity:** O(n³ + k · n²) time, O(n²) space.

**Trap:** Sort first: the houses come unsorted, and "contiguous group" means nothing otherwise. The median, not the mean, minimises the total distance. With an even group, either middle house works.

</details>

<details><summary>Solution 25 · Paint House III</summary>

**Idea.** State: (house, last colour, neighbourhoods so far). For house i with colour c, the earlier houses had some colour prev. If prev = c, the group count stays the same; otherwise it is one more. Painted houses only allow their own colour, at cost 0.

```java
public int minCost(int[] houses, int[][] cost, int m, int n, int target) {
    final int INF = Integer.MAX_VALUE / 2;
    int[][] best = new int[n + 1][target + 1];   // best[c][g] = least cost so far, last house colour c, g neighbourhoods
    for (int[] row : best) Arrays.fill(row, INF);
    for (int c = 1; c <= n; c++) {               // the first house
        if (houses[0] != 0 && houses[0] != c) continue;      // a painted house keeps its colour
        best[c][1] = houses[0] == 0 ? cost[0][c - 1] : 0;
    }
    for (int i = 1; i < m; i++) {
        int[][] next = new int[n + 1][target + 1];
        for (int[] row : next) Arrays.fill(row, INF);
        for (int c = 1; c <= n; c++) {
            if (houses[i] != 0 && houses[i] != c) continue;
            int paint = houses[i] == 0 ? cost[i][c - 1] : 0;
            for (int g = 1; g <= target; g++) {
                for (int prev = 1; prev <= n; prev++) {
                    int prevGroups = prev == c ? g : g - 1;   // a colour change starts a new neighbourhood
                    if (prevGroups < 1 || best[prev][prevGroups] == INF) continue;
                    next[c][g] = Math.min(next[c][g], best[prev][prevGroups] + paint);
                }
            }
        }
        best = next;
    }
    int answer = INF;
    for (int c = 1; c <= n; c++) answer = Math.min(answer, best[c][target]);
    return answer == INF ? -1 : answer;
}
```

**Complexity:** O(m · n² · target) time, O(n · target) space.

**Trap:** The colours are 1-based but `cost[i]` is 0-based: use `cost[i][c − 1]`. Already painted houses cost nothing and can't change. Return −1 when nothing reaches exactly `target` groups.

</details>

<details><summary>Solution 26 · Number of Ways to Stay in the Same Place After Some Steps</summary>

**Idea.** State: `ways[p]` = ways to be at position p after the steps so far. Each step comes from staying, from p − 1, or from p + 1. A position further than `steps / 2` can't get back to 0 in time, so cap the array there. Without the cap it would be 10⁶ wide.

```java
public int numWays(int steps, int arrLen) {
    final int MOD = 1_000_000_007;
    int maxPos = Math.min(arrLen - 1, steps / 2);   // past steps / 2 you can't walk back to 0 in time
    long[] ways = new long[maxPos + 1];             // ways[p] = ways to stand at p after the steps so far
    ways[0] = 1;
    for (int s = 1; s <= steps; s++) {
        long[] next = new long[maxPos + 1];
        for (int p = 0; p <= maxPos; p++) {
            long w = ways[p];                       // stayed
            if (p > 0) w += ways[p - 1];            // stepped right from p - 1
            if (p < maxPos) w += ways[p + 1];       // stepped left from p + 1
            next[p] = w % MOD;
        }
        ways = next;
    }
    return (int) ways[0];
}
```

**Complexity:** O(steps · min(steps, arrLen)) time, O(min(steps, arrLen)) space.

**Trap:** The cap is `min(arrLen − 1, steps / 2)`. Forgetting `arrLen − 1` lets the pointer leave a short array, and forgetting `steps / 2` makes 500 × 10⁶ work. Sum three counts in `long` before `% MOD`.

</details>

<details><summary>Solution 27 · Freedom Trail</summary>

**Idea.** State: `best[p]` = the fewest rotations so far, with ring position p at 12:00 after spelling the key's prefix. For the next key character, try every ring position holding it and every previous position, paying the circular distance `min(|p − q|, n − |p − q|)`. Add one press per character at the end.

```java
public int findRotateSteps(String ring, String key) {
    int n = ring.length();
    final int INF = Integer.MAX_VALUE / 2;
    int[] best = new int[n];          // best[p] = fewest rotations so far, with ring position p at 12:00
    Arrays.fill(best, INF);
    best[0] = 0;                      // we start at position 0
    for (char ch : key.toCharArray()) {
        int[] next = new int[n];
        Arrays.fill(next, INF);
        for (int p = 0; p < n; p++) {
            if (ring.charAt(p) != ch) continue;           // only positions holding ch can be pressed
            for (int q = 0; q < n; q++) {
                if (best[q] == INF) continue;
                int dist = Math.abs(p - q);
                int rotate = Math.min(dist, n - dist);    // turn the shorter way round
                next[p] = Math.min(next[p], best[q] + rotate);
            }
        }
        best = next;
    }
    int answer = INF;
    for (int b : best) answer = Math.min(answer, b);
    return answer + key.length();     // plus one button press per character
}
```

**Complexity:** O(key · ring²) time, O(ring) space.

**Trap:** A greedy "nearest copy" choice fails: a farther copy can make the next letters cheaper, which is why every copy is a state. Rotation is circular, so take the shorter way round. Don't forget the `+ key.length()` presses.

</details>

<details><summary>Solution 28 · Maximum Value of K Coins From Piles</summary>

**Idea.** Each pile is a group: you take its top t coins for some t, worth the prefix sum of the pile. `best[c]` = the most value with c coins from the piles seen so far. For each pile, try every t and combine it with `best[c − t]` from before this pile.

```java
public int maxValueOfCoins(List<List<Integer>> piles, int k) {
    int[] best = new int[k + 1];          // best[c] = most value with c coins from the piles seen so far
    for (List<Integer> pile : piles) {
        int[] next = best.clone();        // take 0 coins from this pile
        int top = 0;                      // value of the top t coins of this pile (prefix sum)
        for (int t = 1; t <= Math.min(k, pile.size()); t++) {
            top += pile.get(t - 1);
            for (int c = t; c <= k; c++) {
                next[c] = Math.max(next[c], best[c - t] + top);   // take exactly t from this pile
            }
        }
        best = next;
    }
    return best[k];
}
```

**Complexity:** O(total coins · k) time, O(k) space.

**Trap:** Read from `best` (before this pile) and write to `next`. Updating in place would take coins from the same pile twice. From a pile you can only take its **top** coins, so the value is a prefix sum, not the best t coins.

</details>

<details><summary>Solution 29 · Minimum Total Distance Traveled</summary>

**Idea.** Sort the robots and the factories by position. Then some optimal plan has each factory repairing a contiguous block of robots, because crossing assignments can be swapped without getting longer. `best[j][i]` = the least distance to repair the first i robots with the first j factories: factory j repairs the last t robots, for t up to its limit.

```java
public long minimumTotalDistance(List<Integer> robot, int[][] factory) {
    List<Integer> robots = new ArrayList<>(robot);
    Collections.sort(robots);
    Arrays.sort(factory, (a, b) -> Integer.compare(a[0], b[0]));
    int r = robots.size(), f = factory.length;
    final long INF = Long.MAX_VALUE / 4;
    long[][] best = new long[f + 1][r + 1];   // best[j][i] = least distance to repair the first i robots with the first j factories
    for (long[] row : best) Arrays.fill(row, INF);
    for (int j = 0; j <= f; j++) best[j][0] = 0;
    for (int j = 1; j <= f; j++) {
        int pos = factory[j - 1][0], limit = factory[j - 1][1];
        for (int i = 1; i <= r; i++) {
            best[j][i] = best[j - 1][i];                  // factory j repairs nobody
            long walk = 0;
            for (int t = 1; t <= Math.min(limit, i); t++) {   // factory j repairs the last t robots
                walk += Math.abs(robots.get(i - t) - pos);
                if (best[j - 1][i - t] < INF) {
                    best[j][i] = Math.min(best[j][i], best[j - 1][i - t] + walk);
                }
            }
        }
    }
    return best[f][r];
}
```

**Complexity:** O(factories · robots · limit) time, O(factories · robots) space.

**Trap:** Distances reach 2·10⁹ per robot, so everything is `long`. Sort **both** lists. Keep an "unreachable" value and skip it, so INF plus a walk never overflows.

</details>

<details><summary>Solution 30 · Minimum Number of Operations to Make Array Continuous</summary>

**Idea.** This one is not DP. The final array is `v, v + 1, …, v + n − 1` for some v. Keep as many existing values as possible and change the rest. Sort, remove duplicates, and for each left end `vals[left]` slide a pointer to count the distinct values inside `[vals[left], vals[left] + n − 1]`.

```java
public int minOperations(int[] nums) {
    int n = nums.length;
    int[] vals = Arrays.stream(nums).sorted().distinct().toArray();   // sorted, no duplicates
    int keep = 0, right = 0;
    for (int left = 0; left < vals.length; left++) {     // the final range starts at vals[left]
        while (right < vals.length && vals[right] <= vals[left] + n - 1) right++;
        keep = Math.max(keep, right - left);             // values already inside [vals[left], vals[left] + n - 1]
    }
    return n - keep;                                     // change everything else
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** The range width uses the **original** n, not the count after removing duplicates. Duplicates always need changing, so removing them before counting is right. Test `[5, 5, 5]` → 2.

</details>
