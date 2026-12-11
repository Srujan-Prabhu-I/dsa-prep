# Chapter 28 — DP II: Grids, Knapsack & Counting

> **Part VI** · Prerequisites: Ch 27 (the six steps and the bridge), Ch 18 §5 (counting principles)
> **Problems:** 7 worked (1 ★) · 10 practice · 3 stretch

Three families make up a large share of all DP questions:
* **Grid paths:** the state is a cell, and the last move came from a neighbour.
* **Knapsack:** choose items under a capacity, one at a time.
* **Counting:** the number of ways, where the real difficulty is counting each object **exactly once**.

They share one subtle fact, which this chapter makes precise. **In a rolled-up DP, the direction and nesting of the loops *are* the recurrence.** Reverse one loop and "each item once" becomes "unlimited items". Swap the two loops and "combinations" becomes "ordered sequences". You'll be able to say *why*, not just remember which is which.

---

## 1. Attempt first ★

> **[Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) (20 minutes).** A robot moves only right or down across a grid from the top-left to the bottom-right. Some cells are obstacles (1). Count the paths.

---

## 2. Grid DP

### Worked K1a · [Unique Paths II](https://leetcode.com/problems/unique-paths-ii/) ★

**State:** `ways[r][c]` = the number of paths from the start to cell (r, c). **Last move:** into (r, c) from above or from the left, two **different** paths, so add them. Obstacles have 0 ways. **Order:** row by row, left to right, so both sources are ready.

**Rolling to one row:** `ways[r][c]` needs only the cell above (from the previous row) and the cell to the left (from the current row). A single array works. Before `ways[c]` is updated, it still holds the row above; `ways[c − 1]` already holds the current row.

```java
public int uniquePathsWithObstacles(int[][] grid) {
    int rows = grid.length, cols = grid[0].length;
    int[] ways = new int[cols];                    // before updating ways[c]: the row above; after: this row
    ways[0] = (grid[0][0] == 1) ? 0 : 1;
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] == 1) ways[c] = 0;                  // no path enters an obstacle
            else if (c > 0) ways[c] += ways[c - 1];           // from above (old ways[c]) + from the left
        }
    }
    return ways[cols - 1];
}
```

O(R · C) time, O(C) space. Without obstacles, Ch 18 §5 gives the closed form C(R + C − 2, R − 1). DP is what still works once the grid gets obstacles, costs or other constraints.

### Worked K1b · [Minimum Path Sum](https://leetcode.com/problems/minimum-path-sum/)

> Find the right/down path from the top-left to the bottom-right with the smallest sum of cell values.

The same shape, with `min` in place of `+`. **State:** the cheapest path sum to (r, c). **Last move:** the cheaper of from-above and from-the-left, plus this cell.

```java
public int minPathSum(int[][] grid) {
    int rows = grid.length, cols = grid[0].length;
    int[] best = new int[cols];                    // best[c] = the cheapest path sum to (current row, c)
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (r == 0 && c == 0) best[c] = grid[0][0];
            else if (r == 0) best[c] = best[c - 1] + grid[r][c];        // first row: only from the left
            else if (c == 0) best[c] = best[c] + grid[r][c];            // first column: only from above
            else best[c] = Math.min(best[c], best[c - 1]) + grid[r][c];
        }
    }
    return best[cols - 1];
}
```

Triangle and Maximal Square (practice) are grid DPs too. Maximal Square's transition takes the *minimum of three* neighbours, and its proof is a nice exercise.

---

## 3. When the forward direction doesn't work: go backwards

### Worked K2 · [Dungeon Game](https://leetcode.com/problems/dungeon-game/)

> A knight moves right or down from the top-left to the princess at the bottom-right. Each room changes his health (negative = damage, positive = potions), and his health must stay **≥ 1 at every moment**. Return the minimum starting health.

**Why the forward direction fails.** Suppose you try to record "the best health on arriving at (r, c)". There are *two* competing goals, high current health and a high minimum along the way. One path can arrive richer, but after dipping dangerously low earlier. A single forward number can't rank paths, so **optimal substructure fails for that state**.

**Reverse the question (Appendix C, move 5):** what's the **least health needed on *entering* (r, c)** to survive to the end? From (r, c) the knight goes right or down, and he'll choose whichever needs less. That's a clean single-criterion recurrence:

> `need[r][c] = max(1, min(need[r+1][c], need[r][c+1]) − dungeon[r][c])`.

The `max(1, …)` encodes "health never drops below 1", even when a big potion here would make the formula smaller.

```java
public int calculateMinimumHP(int[][] dungeon) {
    int rows = dungeon.length, cols = dungeon[0].length;
    int[][] need = new int[rows + 1][cols + 1];    // need[r][c] = least health on entering (r, c)
    for (int[] row : need) Arrays.fill(row, Integer.MAX_VALUE);   // off-grid: impossible
    need[rows][cols - 1] = need[rows - 1][cols] = 1;              // just past the princess, 1 health suffices
    for (int r = rows - 1; r >= 0; r--) {
        for (int c = cols - 1; c >= 0; c--) {
            int onward = Math.min(need[r + 1][c], need[r][c + 1]);     // the easier way onward
            need[r][c] = Math.max(1, onward - dungeon[r][c]);
        }
    }
    return need[0][0];
}
```

**When the answer at a state depends on the future rather than the past, define the state by what the future requires,** and fill from the end.

---

## 4. The 0/1 knapsack: each item at most once

**The general problem:** items with weights (and values); a capacity; **each item can be used at most once**. Pick a subset to maximise the value, or to hit a target exactly, or to count the ways.

> **State:** `dp[i][s]` = the answer using only the **first i items** with total weight (or sum) s.
> **Last decision:** item i − 1 is either left out (`dp[i−1][s]`) or taken (`dp[i−1][s − wᵢ]`, plus its value).

The cost is O(n · S), where S is the capacity. It's polynomial in S, so when S is up to about 10⁵–10⁶ it's fast. When S is 10⁹, it isn't (§8).

### Worked K3 · [Partition Equal Subset Sum](https://leetcode.com/problems/partition-equal-subset-sum/)

> Can the array be split into two subsets with equal sums?

Equal halves means one subset sums to **exactly total/2** (an odd total is immediately impossible). That's subset-sum, a 0/1 knapsack:

**Rolling to one array: iterate the sum *downward*.** The update `reachable[s] |= reachable[s − x]` must read the value from **before** item x was considered, which is the previous row. Going downward, `s − x` is smaller than s, so it hasn't been overwritten yet in this pass. Going upward would read an already-updated value and use x **twice**.

```java
public boolean canPartition(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    if (total % 2 != 0) return false;
    int target = total / 2;
    boolean[] reachable = new boolean[target + 1];   // reachable[s] = some subset of the items so far sums to s
    reachable[0] = true;                              // the empty subset
    for (int x : nums) {
        for (int s = target; s >= x; s--) {           // DOWNWARD: reachable[s - x] still describes the earlier items
            if (reachable[s - x]) reachable[s] = true;
        }
    }
    return reachable[target];
}
```

**See the difference** with the single item x = 1 and target 3, starting from `reachable = [T, F, F, F]`:

```text
downward (s = 3, 2, 1):   s=3 reads [2] = F;  s=2 reads [1] = F;  s=1 reads [0] = T → [T, T, F, F]   correct: {1} reaches 1 only
upward   (s = 1, 2, 3):   s=1 reads [0] = T → [1] = T;  s=2 reads [1] = T (just set!) → T;  s=3 → T
                          result [T, T, T, T]: it "reached" 2 and 3 by using the single 1 two and three times
```

Going upward is exactly the unbounded knapsack (§5), which is why both loops look the same apart from their direction.

O(n · total). Target Sum and Last Stone Weight II (practice) are subset-sum problems in disguise. Rewriting them as one is the main insight in both.

---

## 5. Unbounded knapsack: unlimited copies

### Worked K4 · [Coin Change](https://leetcode.com/problems/coin-change/)

> Return the fewest coins (each denomination unlimited) that make up `amount`, or −1.

Appendix D and Ch 26 showed that the greedy rule fails ({1, 3, 4}, amount 6). **State:** `fewest[a]` = the fewest coins making exactly a. **Last coin:** some coin c ≤ a, after which you need `fewest[a − c]`. Coins are unlimited, so there's no "item index" in the state at all.

```java
public int coinChange(int[] coins, int amount) {
    final int INF = amount + 1;                      // more than any real answer: amount coins of value 1
    int[] fewest = new int[amount + 1];
    Arrays.fill(fewest, INF);
    fewest[0] = 0;
    for (int a = 1; a <= amount; a++) {
        for (int c : coins) {
            if (c <= a && fewest[a - c] + 1 < fewest[a]) fewest[a] = fewest[a - c] + 1;   // the last coin is c
        }
    }
    return fewest[amount] >= INF ? -1 : fewest[amount];
}
```

O(amount · coins). **INF = amount + 1** is safe: no answer needs more than `amount` coins, and INF + 1 can't overflow.

---

## 6. Loop order *is* the recurrence: combinations versus sequences

### Worked P4 · [Coin Change II](https://leetcode.com/problems/coin-change-ii/) versus [Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/)

> **Coin Change II:** count the **combinations** of coins summing to `amount` (1 + 2 and 2 + 1 are the same).
> **Combination Sum IV:** count the **ordered sequences** summing to `target` (1 + 2 and 2 + 1 are different).

The code is identical except for **which loop is outside**:

```java
// Coin Change II: combinations. OUTER loop over coins.
public int change(int amount, int[] coins) {
    int[] ways = new int[amount + 1];        // after processing the coins seen so far: combinations of them making a
    ways[0] = 1;
    for (int c : coins) {
        for (int a = c; a <= amount; a++) ways[a] += ways[a - c];   // upward: coin c may be used again
    }
    return ways[amount];
}

// Combination Sum IV: ordered sequences. OUTER loop over totals.
public int combinationSum4(int[] nums, int target) {
    int[] ways = new int[target + 1];        // ways[t] = ordered sequences summing to t
    ways[0] = 1;
    for (int t = 1; t <= target; t++) {
        for (int x : nums) if (x <= t) ways[t] += ways[t - x];      // x is the LAST number in the sequence
    }
    return ways[target];
}
```

**Why, in terms of the six steps:**
* **Combinations.** The state is really `ways[i][a]` = combinations using only the **first i coin types**. The last decision is "use zero copies of coin i" or "use at least one (remove one copy)": `ways[i][a] = ways[i−1][a] + ways[i][a − cᵢ]`. Every combination is built in **coin order** (all of coin 1, then all of coin 2, …), so each multiset is counted exactly once. With coins outside, the array always holds the current "first i coin types".
* **Sequences.** The state is `ways[t]`, and the last decision is **the last number in the sequence**. Different last numbers are different sequences, so 1 + 2 and 2 + 1 are both counted. With totals outside, every number is tried at every total.

(In Combination Sum IV, intermediate entries for unreachable totals can overflow `int`. That's harmless: addition wraps consistently modulo 2³², and the final answer is guaranteed to fit.)

**Every rolled 1D knapsack, in one table:**

| Each item | Count | Outer loop | Inner loop | Inner direction |
| :--- | :--- | :--- | :--- | :--- |
| **at most once** (0/1) | combinations / feasibility / best value | items | capacity | **downward** |
| **unlimited** | combinations / best value | items | capacity | **upward** |
| **unlimited** | **ordered sequences** | capacity | items | (upward) |

---

## 7. Counting without double counting

A counting DP is correct only when **every object has exactly one "last decision"** in your transition. The standard ways to guarantee it:
* **Fix a canonical order.** Combinations are counted in coin order (K5); sets are built in index order (Ch 6's `start` parameter).
* **Make the last decision a property every object has exactly once:** "the last piece", "the last number", "the position of the first chosen element".
* **For objects that really are different, use a sum. For overlapping descriptions, use inclusion–exclusion (Ch 18) or switch to a disjoint description.**

**Check every counting DP on a tiny case by hand**, or against a brute force (Ch 5). Double counting doesn't crash anything. It just produces a wrong number.

---

## 8. Where knapsack DP breaks

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Capacity around 10⁹ | n · S is far too big | Swap the roles: `dp[value] = the minimum weight` if values are small; or meet in the middle for n ≤ 40 (Ch 37) |
| Iterating upward in a 0/1 knapsack | Items get reused | Downward |
| Negative weights or sums | Array indices go negative | Offset the index by the most negative possible sum (Target Sum) |
| "Each item at most kᵢ times" (bounded) | Neither 0/1 nor unbounded | Split each item into powers of two (1, 2, 4, …) and run 0/1 (binary splitting) |
| Two capacities (count *and* weight) | — | A 2D state `dp[c1][c2]` (Ones and Zeroes, practice) |

---

## 9. Recognition

**Signals:**
* **Grid** movement restricted to right/down (or another acyclic direction) → grid DP.
* An answer that depends on **future requirements** (the minimum health needed, the minimum initial resources) → **backward DP**.
* **Choose a subset** subject to a capacity, sum or budget → **0/1 knapsack**.
* **Unlimited** supply of each kind (coins, pieces, steps) → **unbounded knapsack**.
* "**Number of ways**": ask whether order matters, which decides **combinations (items outer)** versus **sequences (totals outer)**.
* Splitting into two groups with equal or closest sums → **subset sum to total/2**.

**False friends:** "minimum number of coins" with a canonical coin system can be greedy, but only with a proof, so default to DP. A grid with moves in all four directions isn't a DAG, so you need BFS/Dijkstra (Ch 21, Ch 23).

---

## 10. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Upward iteration in 0/1 knapsack | Downward (§4) |
| Loops nested the wrong way for combinations / sequences | Items outside for combinations, totals outside for sequences (§6) |
| INF + 1 overflow | INF = amount + 1, or `Integer.MAX_VALUE / 2` |
| A missing `dp[0] = 1` base case in counting | The empty selection counts once |
| A negative sum used as an index | An offset |
| Grid DP that reads a cell before it's computed | Check the loop order against the dependencies |
| Counting without the modulus, or `int` overflow | Reduce after every addition; `long` intermediate values |

---

## 11. Practice

1. **[Triangle](https://leetcode.com/problems/triangle/)** *(Medium)*
2. **[Maximal Square](https://leetcode.com/problems/maximal-square/)** *(Medium)*
3. **[Target Sum](https://leetcode.com/problems/target-sum/)** *(Medium)*
4. **[Last Stone Weight II](https://leetcode.com/problems/last-stone-weight-ii/)** *(Medium)*
5. **[Ones and Zeroes](https://leetcode.com/problems/ones-and-zeroes/)** *(Medium)*
6. **[Number of Dice Rolls With Target Sum](https://leetcode.com/problems/number-of-dice-rolls-with-target-sum/)** *(Medium)*
7. **[Domino and Tromino Tiling](https://leetcode.com/problems/domino-and-tromino-tiling/)** *(Medium)*
8. **[Knight Probability in Chessboard](https://leetcode.com/problems/knight-probability-in-chessboard/)** *(Medium)*
9. **[CSES Coin Combinations II](https://cses.fi/problemset/task/1636)** *(Medium; stdin/stdout)*
10. **[CSES Book Shop](https://cses.fi/problemset/task/1158)** *(Medium; stdin/stdout, tight time limit)*

**Stretch:** **[Cherry Pickup](https://leetcode.com/problems/cherry-pickup/)** *(Hard)* · **[Profitable Schemes](https://leetcode.com/problems/profitable-schemes/)** *(Hard)* · **[Number of Ways to Rearrange Sticks With K Sticks Visible](https://leetcode.com/problems/number-of-ways-to-rearrange-sticks-with-k-sticks-visible/)** *(Hard)*

<details><summary>Nudges</summary>

1. Triangle: bottom-up. Each cell plus the smaller of its two children; one array.
2. Maximal Square: `side[r][c]` = 1 + the min of the left, top and top-left sides, when the cell is 1. Why the minimum of all three?
3. Target Sum: with P = the "+" set and N = the "−" set, P − N = target and P + N = total, so P = (target + total) / 2. Count the subsets with sum P (0/1, downward). Check parity and range.
4. Last Stone II: the result is |S₁ − S₂| for some split of the stones into two groups. Find the subset sum closest to total/2.
5. Ones and Zeroes: a 0/1 knapsack with two capacities (zeros, ones); both loops downward.
6. Dice: `ways[i][s]`: the last die shows 1…k. A bounded sum, mod 10⁹ + 7.
7. Tromino: work out the recurrence from small n, f(n) = 2·f(n−1) + f(n−3), or track a partial-fill state per column.
8. Knight Probability: `p[step][r][c]`. Each step moves to 8 squares with probability 1/8 each; add up what stays on the board.
9. Coin Combinations II: K5 combinations, mod 10⁹ + 7, with fast I/O. (Coin Combinations I is the sequence version.)
10. Book Shop: a 0/1 knapsack, maximising pages within the budget. Roll to 1D downward; `int` arrays, fast I/O.
11. Stretch, Cherry Pickup: two walkers move together (there and back is equivalent to two forward walks); the state is (step, row₁, row₂), and a shared cell counts once.
12. Stretch, Profitable Schemes: `dp[members][profit]`, with profit capped at minProfit (anything above counts the same); 0/1 over crimes.
13. Stretch, Sticks Visible: place the **shortest** stick last. If it's at the front, it's visible (one way); otherwise it's hidden behind something (n − 1 positions). So f(n, k) = f(n−1, k−1) + (n − 1)·f(n−1, k).
</details>

<details><summary>Key</summary>

Triangle → K1 bottom-up · Maximal Square → K1 (min of three neighbours) · Target Sum → K3 counting after the algebra · Last Stone II → K3 reformulation (closest to sum/2) · Ones and Zeroes → 2D K3 · Dice → bounded counting · Tromino → a counting recurrence · Knight Probability → probability DP · Coin Combinations II → K5 · Book Shop → K3 with tight memory/time in Java · Cherry Pickup → two walkers in lockstep · Profitable Schemes → K3 with a capped dimension · Sticks Visible → insert the smallest stick last (counting)
</details>

### Solutions

Open a solution only **after** an honest attempt (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class); full programs are given where the judge reads input itself. Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Triangle</summary>

**Idea.** Go bottom-up. **State:** `best[c]` = the cheapest path from cell `(r, c)` down to the bottom row. **Transition:** a cell's value plus the cheaper of its two children, `best[c]` and `best[c + 1]` from the row below. One array is enough: going left to right, `best[c + 1]` still holds the row below when `best[c]` is overwritten. Start with zeros (an imaginary row under the bottom). **Answer:** `best[0]`, the top.

```java
public int minimumTotal(List<List<Integer>> triangle) {
    int n = triangle.size();
    int[] best = new int[n + 1];                     // best[c] = cheapest path from (row below, c) to the bottom
    for (int r = n - 1; r >= 0; r--) {
        for (int c = 0; c <= r; c++) {               // left to right: best[c + 1] is still the row below
            best[c] = triangle.get(r).get(c) + Math.min(best[c], best[c + 1]);
        }
    }
    return best[0];
}
```

**Complexity:** O(n²) time (every cell once), O(n) extra space.

**Trap:** Top-down needs special cases at both edges of every row and a final scan of the bottom row. Bottom-up has neither and ends at one cell. The array has size `n + 1` so that the bottom row can read `best[c + 1]`. Test `[[−10]]` → −10 (negative values are allowed).

</details>

<details><summary>Solution 2 · Maximal Square</summary>

**Idea.** **State:** `side[r][c]` = the side of the largest all-1 square whose bottom-right corner is `(r, c)`. **Transition:** for a `'1'` cell, `1 + min(above, left, top-left)`. Why the minimum of all three: a square of side `s` here needs squares of side `s − 1` ending at each of those three neighbours (they overlap to cover it), so the smallest of them limits `s`, and if all three reach `s − 1` the square of side `s` is complete. A padded row and column of zeros remove the edge checks.

```java
public int maximalSquare(char[][] matrix) {
    int rows = matrix.length, cols = matrix[0].length;
    int[][] side = new int[rows + 1][cols + 1];      // side[r+1][c+1] = biggest square with bottom-right corner (r, c)
    int bestSide = 0;
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (matrix[r][c] == '1') {
                side[r + 1][c + 1] = 1 + Math.min(side[r][c + 1],                  // above
                                         Math.min(side[r + 1][c], side[r][c]));     // left, top-left
                bestSide = Math.max(bestSide, side[r + 1][c + 1]);
            }
        }
    }
    return bestSide * bestSide;                      // the problem asks for the area
}
```

**Complexity:** O(rows · cols) time and space.

**Trap:** Return the **area**, `bestSide²`, not the side. The grid holds `char`s: compare with `'1'`, not `1`. Test `[["0"]]` → 0 and `[["0","1"],["1","0"]]` → 1, where the top-left neighbour blocks a 2×2 square.

</details>

<details><summary>Solution 3 · Target Sum</summary>

**Idea.** Do the algebra first. Let P be the sum of the numbers given `+` and N the sum of those given `−`. Then `P − N = target` and `P + N = total`, so `P = (total + target) / 2`. Every sign choice is exactly a choice of the `+` subset, so the answer is the number of subsets with sum P: a counting 0/1 knapsack (K3), rolled to one array with the sum going **downward**.

```java
public int findTargetSumWays(int[] nums, int target) {
    int total = 0;
    for (int x : nums) total += x;
    if (Math.abs(target) > total || (total + target) % 2 != 0) return 0;   // P out of range, or not whole
    int want = (total + target) / 2;                 // the sum the "+" numbers must reach
    int[] ways = new int[want + 1];                  // ways[s] = subsets of the numbers so far with sum s
    ways[0] = 1;                                     // the empty subset
    for (int x : nums) {
        for (int s = want; s >= x; s--) ways[s] += ways[s - x];   // downward: each number at most once
    }
    return ways[want];
}
```

**Complexity:** O(n · total) time, O(total) space (total ≤ 1000).

**Trap:** Check both guards: an odd `total + target` or `|target| > total` gives 0. Without the second, a negative `want` makes `new int[want + 1]` throw. Zeros are fine: `x = 0` doubles every count, which is right because `+0` and `−0` are different sign choices. Test `[0, 0, 1]` with target 1 → 4.

</details>

<details><summary>Solution 4 · Last Stone Weight II</summary>

**Idea.** Reformulate. Every smash subtracts one stone from another, so the final weight is always `|S₁ − S₂|` for some split of the stones into two groups, and every split can actually be played out. To make the difference small, find the subset sum `s ≤ total / 2` that is as large as possible; the answer is `total − 2s`. That's subset-sum feasibility (K3), rolled downward.

```java
public int lastStoneWeightII(int[] stones) {
    int total = 0;
    for (int x : stones) total += x;
    int half = total / 2;
    boolean[] reachable = new boolean[half + 1];     // reachable[s] = some group of stones sums to s
    reachable[0] = true;                             // the empty group
    for (int x : stones) {
        for (int s = half; s >= x; s--) {            // downward: each stone at most once
            if (reachable[s - x]) reachable[s] = true;
        }
    }
    int s = half;
    while (!reachable[s]) s--;                       // the largest group sum not above half
    return total - 2 * s;                            // the groups weigh s and total - s
}
```

**Complexity:** O(n · total) time, O(total) space (total ≤ 3000).

**Trap:** Simulating "always smash the two heaviest" is the greedy rule from Last Stone Weight I, and it fails here: `[31, 26, 33, 21, 40]` → 5. Only `s ≤ total / 2` is searched, so `total − 2s` is never negative. Test a single stone (answer: its weight).

</details>

<details><summary>Solution 5 · Ones and Zeroes</summary>

**Idea.** A 0/1 knapsack with **two** capacities: zeros and ones. **State:** `most[z][o]` = the largest number of strings (from those seen so far) using at most `z` zeros and `o` ones. **Last decision:** the current string is left out (`most[z][o]`) or taken (`most[z − zeros][o − ones] + 1`). Rolled to a 2D array, **both** loops go downward so each string is used at most once. **Answer:** `most[m][n]`.

```java
public int findMaxForm(String[] strs, int m, int n) {
    int[][] most = new int[m + 1][n + 1];            // most[z][o] = largest subset within z zeros and o ones
    for (String str : strs) {
        int zeros = 0, ones = 0;
        for (char ch : str.toCharArray()) {
            if (ch == '0') zeros++;
            else ones++;
        }
        for (int z = m; z >= zeros; z--) {           // both capacities downward: each string at most once
            for (int o = n; o >= ones; o--) {
                most[z][o] = Math.max(most[z][o], most[z - zeros][o - ones] + 1);
            }
        }
    }
    return most[m][n];
}
```

**Complexity:** O(len · m · n) time plus the character counting, O(m · n) space.

**Trap:** Going upward in either loop lets one string be counted twice. Greedy "take the shortest strings first" fails because a string's cost has two dimensions. Test `["10", "0", "1"]` with `m = n = 1` → 2 (taking `"10"` alone gives only 1).

</details>

<details><summary>Solution 6 · Number of Dice Rolls With Target Sum</summary>

**Idea.** **State:** `ways[i][s]` = the number of ways for the first `i` dice to sum to `s`. **Last decision:** the last die shows `face` = 1…k, leaving `s − face` for the first `i − 1` dice. Different faces are different rolls, so the options add up with no overlap. **Base:** `ways[0][0] = 1`. Each row depends only on the previous one, so keep two rows. **Answer:** `ways[n][target]`, mod 10⁹ + 7.

```java
public int numRollsToTarget(int n, int k, int target) {
    final int MOD = 1_000_000_007;
    int[] ways = new int[target + 1];                // ways[s] = ways for the dice so far to sum to s
    ways[0] = 1;                                     // zero dice: sum 0, one way
    for (int die = 1; die <= n; die++) {
        int[] next = new int[target + 1];            // a fresh row: every die must show a face
        for (int s = 1; s <= target; s++) {
            for (int face = 1; face <= k && face <= s; face++) {   // the last die shows `face`
                next[s] = (next[s] + ways[s - face]) % MOD;
            }
        }
        ways = next;
    }
    return ways[target];
}
```

**Complexity:** O(n · target · k) time, O(target) space.

**Trap:** Use a **fresh** row per die, not an in-place downward update. In place, the old value of `ways[s]` stays in the sum, which counts "this die shows nothing", and the dice become optional. Test `n = 1, k = 6, target = 3` → 1 and `n = 30, k = 30, target = 500` → 222616187.

</details>

<details><summary>Solution 7 · Domino and Tromino Tiling</summary>

**Idea.** Track a partial-fill state. `full[i]` = tilings of a 2 × i board; `part[i]` = tilings of a 2 × i board whose last column is missing its top cell (the bottom-missing case is the mirror image, with the same count). Look at the piece covering the right end. For `full[i]`: a vertical domino (`full[i−1]`), two flat dominoes (`full[i−2]`), or a tromino covering the last column plus one cell before it (`part[i−1]`, in 2 mirror images). For `part[i]`: the lone bottom cell is covered by a flat domino (`part[i−1]`, mirrored) or a tromino (`full[i−2]`). Each tiling has exactly one right-end piece, so nothing is counted twice.

```java
public int numTilings(int n) {
    final long MOD = 1_000_000_007;
    long[] full = new long[n + 2];                   // full[i] = tilings of a 2 x i board
    long[] part = new long[n + 2];                   // part[i] = tilings of a 2 x i board missing the top cell of its last column
    full[0] = 1;                                     // the empty board: one way (place nothing)
    full[1] = 1;                                     // one vertical domino; part[1] = 0
    for (int i = 2; i <= n; i++) {
        part[i] = (part[i - 1] + full[i - 2]) % MOD;                      // flat domino, or tromino
        full[i] = (full[i - 1] + full[i - 2] + 2 * part[i - 1]) % MOD;    // vertical, two flat, or tromino (2 mirror images)
    }
    return (int) full[n];
}
```

**Complexity:** O(n) time and space (rollable to O(1)).

**Trap:** Count the tromino case twice (`2 * part[i − 1]`): the missing cell can be on top or on the bottom. The arrays have size `n + 2` so that `full[1]` exists when `n = 1`. Check small values by drawing them: 1, 2, 5, 11, 24 for n = 1…5. The same values satisfy the closed form `f(n) = 2·f(n−1) + f(n−3)` from the Nudge.

</details>

<details><summary>Solution 8 · Knight Probability in Chessboard</summary>

**Idea.** A probability DP. **State:** `p[r][c]` = the probability that the knight is on `(r, c)` after `step` moves, still on the board. **Transition:** each square sends `1/8` of its probability to each of its 8 knight moves; moves that leave the board are simply lost. **Base:** probability 1 on the start square. **Answer:** after `k` steps, the sum of all the probabilities left on the board. Each step only needs the previous one, so two grids suffice.

```java
public double knightProbability(int n, int k, int row, int column) {
    int[][] moves = {{1, 2}, {2, 1}, {2, -1}, {1, -2}, {-1, -2}, {-2, -1}, {-2, 1}, {-1, 2}};
    double[][] p = new double[n][n];                 // p[r][c] = probability of being on (r, c) after `step` moves
    p[row][column] = 1.0;
    for (int step = 0; step < k; step++) {
        double[][] next = new double[n][n];
        for (int r = 0; r < n; r++) {
            for (int c = 0; c < n; c++) {
                if (p[r][c] == 0) continue;
                for (int[] m : moves) {
                    int nr = r + m[0], nc = c + m[1];
                    if (nr >= 0 && nr < n && nc >= 0 && nc < n) next[nr][nc] += p[r][c] / 8;   // each move: 1/8
                }                                                                              // off the board: lost
            }
        }
        p = next;
    }
    double onBoard = 0;
    for (double[] line : p) for (double x : line) onBoard += x;
    return onBoard;
}
```

**Complexity:** O(k · n² · 8) time, O(n²) space.

**Trap:** Don't count paths and divide by `8^k` at the end: with `k = 100`, `8^k` overflows even `long`. Carrying probabilities keeps every number between 0 and 1. Test `k = 0` → 1.0 and `n = 1` with `k ≥ 1` → 0.0.

</details>

<details><summary>Solution 9 · CSES Coin Combinations II</summary>

**Idea.** This is Coin Change II (K5): count **combinations**, so the coins go in the **outer** loop. After processing some coins, `ways[a]` = the number of combinations of those coins that make `a`. Adding coin `c` means "use it zero times, or at least once more": `ways[a] += ways[a − c]`, going **upward** so the coin can be reused. **Base:** `ways[0] = 1`. Every combination is built in coin order, so it is counted exactly once.

```java
import java.util.*;

public class CoinCombinationsII {
    public static void main(String[] args) {
        final int MOD = 1_000_000_007;
        Scanner in = new Scanner(System.in);         // at most 102 numbers: Scanner is fast enough
        int n = in.nextInt(), x = in.nextInt();
        int[] ways = new int[x + 1];                 // ways[a] = combinations of the coins so far making a
        ways[0] = 1;                                 // the empty combination
        for (int i = 0; i < n; i++) {
            int c = in.nextInt();
            for (int a = c; a <= x; a++) {           // coins OUTSIDE, amounts upward: coin c may repeat
                ways[a] += ways[a - c];
                if (ways[a] >= MOD) ways[a] -= MOD;  // both values are below MOD: one subtraction is enough
            }
        }
        System.out.println(ways[x]);
    }
}
```

**Complexity:** O(n · x) time: 10⁸ simple array steps at the limits (n = 100, x = 10⁶). O(x) space.

**Trap:** Swap the loops (amounts outside) and you count ordered sequences, which is Coin Combinations I: for the sample, `2+2+5`, `2+5+2` and `5+2+2` would be counted three times. A 2D `int[101][10⁶+1]` table is 400 MB, so roll it to one array. Test a coin larger than `x` (its loop never runs).

</details>

<details><summary>Solution 10 · CSES Book Shop</summary>

**Idea.** A 0/1 knapsack (K3) that maximises pages. **State:** after some books, `most[b]` = the most pages for a total price of at most `b`. **Last decision:** the current book is skipped (`most[b]`) or bought (`most[b − price] + pages`). Rolled to one array, the budget goes **downward** so each book is bought at most once. **Base:** all zeros (no books, no pages). **Answer:** `most[x]`.

```java
import java.util.*;

public class BookShop {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);         // at most 2002 numbers: Scanner is fast enough
        int n = in.nextInt(), budget = in.nextInt();
        int[] price = new int[n], pages = new int[n];
        for (int i = 0; i < n; i++) price[i] = in.nextInt();
        for (int i = 0; i < n; i++) pages[i] = in.nextInt();
        int[] most = new int[budget + 1];            // most[b] = most pages for total price <= b, books so far
        for (int i = 0; i < n; i++) {
            for (int b = budget; b >= price[i]; b--) {   // downward: each book at most once
                most[b] = Math.max(most[b], most[b - price[i]] + pages[i]);
            }
        }
        System.out.println(most[budget]);
    }
}
```

**Complexity:** O(n · x) time: 10⁸ simple array steps at the limits (n = 1000, x = 10⁵). O(x) space.

**Trap:** The tight limit is memory as much as time: a 2D `int[1001][100001]` table is 400 MB, so roll it to one array, going **downward** (upward would buy the same book twice). Keep the arrays `int`, not `Integer` or `long`. At most 1000 × 1000 = 10⁶ pages, so `int` is enough. Test a budget smaller than every price → 0.

</details>

<details><summary>Solution Stretch 1 · Cherry Pickup</summary>

**Idea.** A trip there and back is the same as **two** walkers going from the top-left to the bottom-right together. Moving them in lockstep means that after `step` moves both satisfy `row + col == step`, so the rows alone fix both cells. **State:** `best[r1][r2]` = the most cherries with walker 1 on row `r1` and walker 2 on row `r2` after `step` moves. **Transition:** each walker came from above or from the left (4 combinations); add the cherries on both cells, counting a shared cell once. Separate greedy trips fail: the best first path can ruin the second.

```java
public int cherryPickup(int[][] grid) {
    int n = grid.length;
    final int NONE = -1;                             // no valid pair of paths reaches this state
    int[][] best = new int[n][n];                    // best[r1][r2] = most cherries, walkers on rows r1 and r2
    for (int[] line : best) Arrays.fill(line, NONE);
    best[0][0] = grid[0][0];
    for (int step = 1; step <= 2 * n - 2; step++) {  // after `step` moves: row + col == step
        int[][] next = new int[n][n];
        for (int[] line : next) Arrays.fill(line, NONE);
        for (int r1 = Math.max(0, step - n + 1); r1 <= Math.min(n - 1, step); r1++) {
            for (int r2 = Math.max(0, step - n + 1); r2 <= Math.min(n - 1, step); r2++) {
                int c1 = step - r1, c2 = step - r2;
                if (grid[r1][c1] == -1 || grid[r2][c2] == -1) continue;   // a thorn blocks a walker
                int prev = NONE;
                for (int up1 = 0; up1 <= 1; up1++) {             // 1: came from above, 0: from the left
                    for (int up2 = 0; up2 <= 1; up2++) {
                        int p1 = r1 - up1, p2 = r2 - up2;
                        if (p1 >= 0 && p2 >= 0) prev = Math.max(prev, best[p1][p2]);
                    }
                }
                if (prev == NONE) continue;
                int cherries = grid[r1][c1] + (r1 != r2 ? grid[r2][c2] : 0);   // same row and step = same cell
                next[r1][r2] = prev + cherries;
            }
        }
        best = next;
    }
    return Math.max(0, best[n - 1][n - 1]);          // NONE: no path at all, so 0 cherries
}
```

**Complexity:** O(n³) time (2n steps × n² row pairs), O(n²) space.

**Trap:** A shared cell counts once: at the same step, `r1 == r2` means the same cell. When the corners aren't connected, return 0, not −1. Previous-step entries outside the grid stay `NONE`, so only `p1, p2 ≥ 0` needs checking. Test `[[1,1,−1],[1,−1,1],[−1,1,1]]` → 0.

</details>

<details><summary>Solution Stretch 2 · Profitable Schemes</summary>

**Idea.** A counting 0/1 knapsack over crimes with two dimensions: members used and profit. Profit can be huge, but every profit of `minProfit` or more counts the same, so **cap** it at `minProfit`. **State:** `ways[m][p]` = schemes using exactly `m` members with capped profit `p`. **Last decision:** the current crime is left out, or added on top of a scheme with `m − group` members. Members go **downward** so each crime is used at most once. **Answer:** the sum of `ways[m][minProfit]` over all `m ≤ n`.

```java
public int profitableSchemes(int n, int minProfit, int[] group, int[] profit) {
    final int MOD = 1_000_000_007;
    int[][] ways = new int[n + 1][minProfit + 1];    // ways[m][p] = schemes with exactly m members, profit p (capped)
    ways[0][0] = 1;                                  // the empty scheme
    for (int i = 0; i < group.length; i++) {
        int g = group[i], pr = profit[i];
        for (int m = n; m >= g; m--) {               // downward: each crime at most once
            for (int p = minProfit; p >= 0; p--) {
                int capped = Math.min(minProfit, p + pr);   // any profit >= minProfit counts the same
                ways[m][capped] = (ways[m][capped] + ways[m - g][p]) % MOD;
            }
        }
    }
    int total = 0;
    for (int m = 0; m <= n; m++) total = (total + ways[m][minProfit]) % MOD;
    return total;
}
```

**Complexity:** O(crimes · n · minProfit) time, O(n · minProfit) space.

**Trap:** The cap is what makes the state small; without it the profit index can reach 100 × 100. Downward `m` is the part that matters: row `m − g` must still describe the crimes before this one. `minProfit = 0` counts the empty scheme too. Test `n = 5, minProfit = 3, group = [2, 2], profit = [2, 3]` → 2.

</details>

<details><summary>Solution Stretch 3 · Number of Ways to Rearrange Sticks With K Sticks Visible</summary>

**Idea.** Place the **shortest** stick last, into an arrangement of the other `i − 1` sticks, which are all taller. At the front, nothing blocks it, so it is visible and the others keep their visibility: `ways[i − 1][j − 1]`. In any of the other `i − 1` positions, a taller stick stands in front of it, so it is hidden and changes nothing else: `(i − 1) · ways[i − 1][j]`. The two cases (front or not) are disjoint, so they add. **Base:** `ways[0][0] = 1`. **Answer:** `ways[n][k]`, mod 10⁹ + 7.

```java
public int rearrangeSticks(int n, int k) {
    final long MOD = 1_000_000_007;
    long[][] ways = new long[n + 1][k + 1];          // ways[i][j] = orders of i sticks with exactly j visible
    ways[0][0] = 1;                                  // no sticks: none visible, one way
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= Math.min(i, k); j++) {
            ways[i][j] = (ways[i - 1][j - 1]                 // shortest stick at the front: visible
                        + (i - 1) * ways[i - 1][j]) % MOD;   // in any of the other i - 1 places: hidden
        }
    }
    return (int) ways[n][k];
}
```

**Complexity:** O(n · k) time and space.

**Trap:** Insert the **shortest** stick, not the tallest: the tallest one changes the visibility of every stick behind it, while the shortest affects nothing but itself. `(i − 1) · ways` can reach 10³ × 10⁹ = 10¹², so use `long`. Test `(3, 2)` → 3, `(5, 5)` → 1 and `(20, 11)` → 647427950.

</details>

---

## 12. Self-test

<details><summary>1. Why must 0/1 knapsack iterate the capacity downward when rolled to 1D?</summary>

The update must read `dp[s − w]` from *before* this item was considered. Going downward, `s − w` hasn't been overwritten yet in this pass; going upward, it may already include this item, which reuses it.
</details>

<details><summary>2. Why does putting coins in the outer loop count combinations rather than sequences?</summary>

The array always describes "combinations using the first i coin types", so every combination is built in coin order exactly once. With totals outside, the last number varies at every total, which counts every ordering.
</details>

<details><summary>3. Why does Dungeon Game run backwards?</summary>

The forward state would need two criteria at once (current health and the minimum along the path) and can't rank paths. "The least health needed on entering" depends only on the future, which is a single value, so optimal substructure holds.
</details>

<details><summary>4. How does Target Sum turn into subset sum?</summary>

With P = the sum of the "+" numbers and N = the sum of the "−" numbers: P − N = target and P + N = total, so P = (target + total)/2. Count the subsets with sum P.
</details>

<details><summary>5. When is the O(n · S) knapsack too slow, and what then?</summary>

When S is huge (10⁹). Index by value instead (`dp[value] = min weight`) if the values are small, or use meet in the middle for n ≤ 40.
</details>

---

## 13. Exit gate

Move on when you can:

* write grid DP rolled to one row, and Dungeon Game backwards, from blank files;
* explain, without notes, why 0/1 knapsack iterates downward and unbounded iterates upward;
* derive why the loop nesting decides combinations versus sequences (§6), and reproduce the summary table;
* turn a "split into two groups" problem into subset sum;
* solve 8 of the 10 practice problems.
