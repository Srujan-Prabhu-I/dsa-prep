# Chapter 32 — DP VI: Bitmask & Digit DP

> **Part VI** · **S-tier** · Prerequisites: Ch 6 (backtracking over subsets), Ch 17 (masks as sets), Ch 18 (counting), Ch 27
> **Problems:** 5 worked (1 ★) + 1 revisit · 8 practice · 3 stretch

Two DP families whose states look unusual at first, but follow the same method as every other DP:
* **Bitmask DP:** when n ≤ ~20 and the brute force tries every **ordering** or **assignment** (n!), the future often depends only on **which** items have been used, not on the order they were used in. So the state is a **set**, stored as a mask: 2ⁿ states instead of n!. At n = 15 that's 3·10⁴ instead of 1.3·10¹².
* **Digit DP:** to count the integers in `[L, R]` with some property, when R is up to 10¹⁸, build the numbers **digit by digit**, keeping only the state the property needs. The answer is f(R) − f(L − 1).

---

## 1. Attempt first ★

> **[Minimum XOR Sum of Two Arrays](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/) (30 minutes).** Two arrays of length n ≤ 14. Rearrange `nums2` to minimise `Σ (nums1[i] XOR nums2[i])`. Trying all 14! ≈ 8.7·10¹⁰ arrangements is too slow.

---

## 2. dp over subsets

### Worked B1 · [Minimum XOR Sum of Two Arrays](https://leetcode.com/problems/minimum-xor-sum-of-two-arrays/) ★

**What does the future depend on?** Assign `nums1[0], nums1[1], …` to partners **in index order**. After the first k have been assigned, what's left to decide is only *which* `nums2` elements are still free. The order in which the used ones were taken doesn't matter for the future, so the state is the **set** of used `nums2` indices:

> `best[mask]` = the minimum cost of pairing `nums1[0 .. |mask|)` with exactly the `nums2` indices in mask.
> **Last decision:** `nums1[|mask| − 1]` was paired with some j in mask: `best[mask] = min over j in mask of best[mask without j] + (nums1[|mask|−1] XOR nums2[j])`.

```java
public int minimumXORSum(int[] nums1, int[] nums2) {
    int n = nums1.length;
    int[] best = new int[1 << n];
    Arrays.fill(best, Integer.MAX_VALUE);
    best[0] = 0;
    for (int mask = 1; mask < (1 << n); mask++) {          // a smaller mask is always a smaller number: valid order
        int i = Integer.bitCount(mask) - 1;                // nums1[i] is the last one placed
        for (int j = 0; j < n; j++) {
            if ((mask >> j & 1) == 0) continue;            // its partner j must be in mask
            best[mask] = Math.min(best[mask], best[mask ^ (1 << j)] + (nums1[i] ^ nums2[j]));
        }
    }
    return best[(1 << n) - 1];
}
```

**O(n · 2ⁿ) ≈ 2.3·10⁵** for n = 14. **Evaluation order:** removing a bit always gives a numerically smaller mask, so increasing numeric order is a valid topological order (Ch 27 step 4). This is the **assignment problem** for small n. Parallel Courses II and Smallest Sufficient Team (practice and stretch) use the same "set of things done so far" state.

---

## 3. Sets plus a "last" element: travelling-salesman style

When the cost of the next step depends on the **previous** item (the distance from the last city, the overlap with the last word), the set alone isn't enough. Add the last item: **`dp[mask][last]`**, giving 2ⁿ · n states and n transitions each, **O(n² · 2ⁿ)**, which is fine for n ≤ ~16–18.

### Worked B2 · [Find the Shortest Superstring](https://leetcode.com/problems/find-the-shortest-superstring/)

> Given up to 12 words (none contained in another), return the shortest string containing every word as a substring.

**Reduction.** Writing the words in some order and overlapping each with the next as much as possible, the length is (sum of the lengths) − (sum of the overlaps between consecutive words). So **maximise the total overlap** over orderings. That's a path visiting every word once, a travelling-salesman path, with `overlap[i][j]` as the edge weight.

> `best[mask][last]` = the maximum total overlap of an ordering of the words in mask that ends with `last`. Reconstruct with `prev[mask][last]`.

```java
public String shortestSuperstring(String[] words) {
    int n = words.length;
    int[][] overlap = new int[n][n];                // the longest suffix of words[i] that's a prefix of words[j]
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++) {
            if (i == j) continue;
            for (int len = Math.min(words[i].length(), words[j].length()); len > 0; len--) {
                if (words[i].endsWith(words[j].substring(0, len))) { overlap[i][j] = len; break; }
            }
        }
    int full = (1 << n) - 1;
    int[][] best = new int[1 << n][n], prev = new int[1 << n][n];
    for (int[] row : best) Arrays.fill(row, -1);                 // -1 = unreachable
    for (int i = 0; i < n; i++) best[1 << i][i] = 0;
    for (int mask = 1; mask <= full; mask++) {
        for (int last = 0; last < n; last++) {
            if (best[mask][last] < 0) continue;
            for (int next = 0; next < n; next++) {
                if ((mask >> next & 1) == 1) continue;
                int nm = mask | (1 << next), value = best[mask][last] + overlap[last][next];
                if (value > best[nm][next]) {
                    best[nm][next] = value;
                    prev[nm][next] = last;
                }
            }
        }
    }
    int last = 0;
    for (int i = 1; i < n; i++) if (best[full][i] > best[full][last]) last = i;
    int[] order = new int[n];                                    // walk the prev pointers backwards
    for (int mask = full, k = n - 1; k >= 0; k--) {
        order[k] = last;
        int p = prev[mask][last];
        mask ^= 1 << last;
        last = p;
    }
    StringBuilder sb = new StringBuilder(words[order[0]]);
    for (int k = 1; k < n; k++) sb.append(words[order[k]].substring(overlap[order[k - 1]][order[k]]));
    return sb.toString();
}
```

O(n² · 2ⁿ) ≈ 6·10⁵ for n = 12. **Reconstruction through `prev`** is what turns the optimal value into the optimal ordering (Ch 27 bridge step 6). CSES Hamiltonian Flights (practice) is the counting version of the same state: the number of paths from city 1 to city n through every city.

---

## 4. Revisiting backtracking with a mask

### Worked B3 · [Partition to K Equal Sum Subsets (↺ Ch 6)](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/)

Ch 6 solved this (stretch) with pruned backtracking, which is exponential in the worst case. **With a mask, it's a clean DP.** Fill the buckets **one after another**. Once you know *which* numbers have been used, their total is known, and therefore so is how full the current bucket is: `total(mask) mod target`. So the mask alone is the state:

> `fill[mask]` = how full the current bucket is after placing the numbers in mask (−1 if no valid placement uses exactly that set).

```java
public boolean canPartitionKSubsets(int[] nums, int k) {
    int total = 0;
    for (int x : nums) total += x;
    if (total % k != 0) return false;
    int target = total / k, n = nums.length;
    int[] fill = new int[1 << n];
    Arrays.fill(fill, -1);
    fill[0] = 0;
    for (int mask = 0; mask < (1 << n); mask++) {
        if (fill[mask] < 0) continue;                            // unreachable
        for (int i = 0; i < n; i++) {
            if ((mask >> i & 1) == 1 || fill[mask] + nums[i] > target) continue;   // already used, or overflows the bucket
            fill[mask | (1 << i)] = (fill[mask] + nums[i]) % target;               // a full bucket resets to 0
        }
    }
    return fill[(1 << n) - 1] == 0;
}
```

O(n · 2ⁿ), with no dependence on k or on the order of the numbers. **The principle:** when backtracking's sub-searches depend only on *which* items remain (Ch 6 §5's "overlapping sub-searches"), the remaining set is a DP state.

**Iterating over submasks** (Ch 17 §0.5) handles "split the remaining set into a group plus the rest" transitions in O(3ⁿ) total. Fair Distribution of Cookies and Minimum Number of Work Sessions (practice) can use it.

---

## 5. Digit DP: counting numbers by building them digit by digit

**The problem shape:** count the integers in `[0, N]` (with N up to 10¹⁸) that satisfy a property defined digit by digit: no repeated digits, digit sum in a range, no two consecutive 1-bits, and so on. Then

> **count in `[L, R]` = f(R) − f(L − 1).**

**Building a number ≤ N, digit by digit from the left,** you need to remember:
* **`tight`:** whether the prefix built so far **equals** N's prefix. If it does, the next digit can't exceed N's next digit. If it's already smaller, every later digit is free (0–9).
* **`started`:** whether a non-zero digit has been placed yet, so that leading zeros don't count as digits (they matter for "distinct digits" and the like).
* **The property's own state:** the set of digits used, the running digit sum, the previous digit, …

The number of states is (positions ≤ 19) × (property states) × 2 × 2, which is tiny. Memoise on `(pos, property)` for the free, started case, which is the only case reached many times.

### Worked D1 · [Number of Digit One](https://leetcode.com/problems/number-of-digit-one/)

> Count the total number of digit **1**s appearing in all integers from 0 to n.

The simplest digit counting needs no DP at all. **Count per position**, which is the contribution idea from Ch 12 §4. At the position worth p (1, 10, 100, …), split n into `high` (the digits above), `cur` (this digit) and `low` (the digits below):
* every complete cycle of the higher part contributes **p** ones at this position: `high · p`;
* in the final, incomplete cycle: if cur > 1, the whole block of p ones appears; if cur == 1, only `low + 1` of them (the block is cut short at n).

```java
public int countDigitOne(int n) {
    long count = 0;
    for (long p = 1; p <= n; p *= 10) {          // the position worth p
        long high = n / (p * 10), cur = (n / p) % 10, low = n % p;
        count += high * p;                       // complete cycles of the higher digits
        if (cur > 1) count += p;                 // the current cycle passes this position's whole block of ones
        else if (cur == 1) count += low + 1;     // the block is cut short at n
    }
    return (int) count;
}
```

O(number of digits). `p` is a `long`, so `p * 10` can't overflow near the top of the `int` range.

### Worked D2 · [Numbers At Most N Given Digit Set](https://leetcode.com/problems/numbers-at-most-n-given-digit-set/)

> Using only the digits in `digitSet` (any number of times), how many **positive** integers ≤ n can you write?

This is the `tight` flag worked by hand. With k allowed digits:
* **shorter numbers** (fewer digits than n) are all smaller than n: kˡ of each length l;
* **same length:** walk along n's digits while staying tight. At each position, every allowed digit *smaller* than n's digit gives k^(remaining positions) numbers, all of them free afterwards. If n's digit itself is allowed, stay tight and continue; if not, stop. If you stay tight all the way to the end, n itself counts.

```java
public int atMostNGivenDigitSet(String[] digitSet, int n) {
    String s = String.valueOf(n);
    int len = s.length(), k = digitSet.length;
    long count = 0, power = 1;
    for (int l = 1; l < len; l++) {              // every shorter positive number
        power *= k;
        count += power;
    }
    for (int i = 0; i < len; i++) {              // same length: walk n's digits while tight
        int nd = s.charAt(i) - '0';
        long rest = 1;
        for (int j = i + 1; j < len; j++) rest *= k;     // free choices for the positions after i
        boolean canStayTight = false;
        for (String d : digitSet) {
            int dv = d.charAt(0) - '0';
            if (dv < nd) count += rest;          // smaller here: no longer tight, everything after is free
            else if (dv == nd) canStayTight = true;
        }
        if (!canStayTight) return (int) count;
    }
    return (int) (count + 1);                    // tight to the end: n itself can be written
}
```

### Worked D3 · [Count Special Integers](https://leetcode.com/problems/count-special-integers/)

> Count the integers in `[1, n]` whose digits are all **distinct**.

Now the property needs real state, **the set of digits used so far**, so write the general memoised digit DP:

```java
private char[] digits;
private int[][] memo;                            // memo[pos][mask], used only when free (not tight) and started

public int countSpecialNumbers(int n) {
    digits = String.valueOf(n).toCharArray();
    memo = new int[digits.length][1 << 10];
    for (int[] row : memo) Arrays.fill(row, -1);
    return count(0, 0, true, false);
}

// The number of ways to fill positions pos.. given: the digits used so far (mask), whether the prefix
// equals n's prefix (tight), and whether a non-zero digit has been placed yet (started).
private int count(int pos, int mask, boolean tight, boolean started) {
    if (pos == digits.length) return started ? 1 : 0;       // all leading zeros = the number 0, which doesn't count
    if (!tight && started && memo[pos][mask] != -1) return memo[pos][mask];
    int limit = tight ? digits[pos] - '0' : 9;
    int ways = 0;
    for (int d = 0; d <= limit; d++) {
        boolean nextTight = tight && d == limit;
        if (!started && d == 0) {
            ways += count(pos + 1, mask, nextTight, false);   // still a leading zero: no digit used
        } else if ((mask >> d & 1) == 0) {
            ways += count(pos + 1, mask | (1 << d), nextTight, true);
        }
    }
    if (!tight && started) memo[pos][mask] = ways;
    return ways;
}
```

**Why memoise only the free, started case:** the tight states lie on a single path (they track N's own prefix), and the not-yet-started states are just as few. In the free, started case, the count depends only on `(pos, mask)`. That's 10 positions × 1024 masks × 10 digits ≈ 10⁵ steps. **Change the property state to change the problem:** the digit sum gives Count of Integers (practice); the previous digit gives "no two adjacent equal digits"; a remainder gives "divisible by k".

---

## 6. Where these break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| n ≈ 25+ for 2ⁿ · n | 8·10⁸+ | Meet in the middle (Ch 37), or exploit structure |
| `dp[mask][last]` at n = 20 | 2²⁰ · 20 · 20 ≈ 4·10⁸ | Usually OK in C++, tight in Java: use `int[]` arrays and a cache-friendly loop order |
| Digit DP that forgets the `started` flag | Leading zeros counted as digits (e.g. "distinct digits" rejects 7 as 007) | Track `started` |
| Memoising tight states together with free ones | Wrong counts | Memoise only when not tight (or include `tight` in the key) |
| f(L − 1) when L = 0 | Calling with −1 | Handle L = 0 separately, or count from 1 |

---

## 7. Recognition

**Bitmask DP signals:** n ≤ 20 (sometimes ≤ 16 when there's a `last` dimension); "assign each … to exactly one …"; "visit every …"; "order everything / choose a permutation"; "split into groups"; a brute force over **permutations** whose future depends only on the **set** used.

**Digit DP signals:** "count the integers in `[L, R]`" with **R up to 10⁹–10¹⁸**, and a property of the **digits** (distinct, sum, adjacent constraints, how many times a digit appears, the binary representation).

**False friends:** n ≤ 20 with a simple sum objective is often just backtracking or meet in the middle. Counting numbers with an *arithmetic* property, like "multiple of 3 or 5", is usually inclusion–exclusion (Ch 18).

---

## 8. Implementation traps

| Trap | Fix |
| :--- | :--- |
| `1 << n` in loops when n = 31+ | It won't arise for n ≤ 20; use `1L << n` beyond 30 |
| Iterating masks in an order that reads unfinished states | Increasing numeric order, when transitions only *add* bits |
| `Integer.MAX_VALUE` + cost overflowing | Skip unreachable states, or use INF = 10⁹ |
| `Math.pow` for exact counts | Multiply in a loop with `long` |
| Reconstruction pointers not stored | Keep `prev[mask][last]` alongside the values |

---

## 9. Practice

1. **[Fair Distribution of Cookies](https://leetcode.com/problems/fair-distribution-of-cookies/)** *(Medium)*
2. **[CSES Hamiltonian Flights](https://cses.fi/problemset/task/1690)** *(Hard; stdin/stdout)*
3. **[Minimum Number of Work Sessions to Finish the Tasks](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/)** *(Medium)*
4. **[CSES Elevator Rides](https://cses.fi/problemset/task/1653)** *(Hard; stdin/stdout)*
5. **[Smallest Sufficient Team](https://leetcode.com/problems/smallest-sufficient-team/)** *(Hard)*
6. **[Non-negative Integers without Consecutive Ones](https://leetcode.com/problems/non-negative-integers-without-consecutive-ones/)** *(Hard)*
7. **[CSES Counting Numbers](https://cses.fi/problemset/task/2220)** *(Hard; stdin/stdout)*
8. **[Count of Integers](https://leetcode.com/problems/count-of-integers/)** *(Hard)*

**Stretch:** **[Maximum Students Taking Exam](https://leetcode.com/problems/maximum-students-taking-exam/)** *(Hard)* · **[Parallel Courses II](https://leetcode.com/problems/parallel-courses-ii/)** *(Hard)* · **[Number of Ways to Wear Different Hats to Each Other](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/)** *(Hard)*

<details><summary>Nudges</summary>

1. Cookies: `dp[k][mask]` = the best unfairness distributing the cookies in mask to k children; the last child gets some submask. Backtracking with pruning also passes (n ≤ 8).
2. Hamiltonian Flights: `ways[mask][last]` for paths starting at city 1, mod 10⁹ + 7. Only extend masks that contain city 1; n = 20 is tight in Java, so use int arrays and the bit loops of Ch 17.
3. Work Sessions: like Elevator Rides, with `best[mask] = (sessions, time used in the last session)`, compared lexicographically.
4. Elevator Rides: `best[mask] = (rides, weight in the current ride)`; add a person to the current ride if they fit, otherwise start a new one.
5. Sufficient Team: the state is the *skill* mask (≤ 16 skills); for each person, update `best[skills | personSkills]`. Reconstruct the team.
6. No Consecutive Ones: a digit DP over the binary digits, with the previous bit as state (the count follows the Fibonacci numbers).
7. Counting Numbers: a digit DP with state (previous digit, started); f(b) − f(a − 1); a = 0 needs care.
8. Count of Integers: a digit DP on strings with the digit sum as state (capped at max_sum); f(num2) − f(num1) + (num1 itself valid ? 1 : 0), mod 10⁹ + 7.
9. Stretch, Exam: a row-by-row DP over seat masks; a mask is valid if it has no adjacent seats and no broken seats; it conflicts with the previous row's mask on diagonals.
10. Stretch, Parallel Courses II: `dp[mask]` = the minimum semesters to finish mask; next semester, take a submask of size ≤ k of the courses whose prerequisites are all in mask.
11. Stretch, Hats: there are 40 hats but only ≤ 10 people. Iterate over hats, with a mask over **people**: `dp[hat][peopleMask]`.
</details>

<details><summary>Key</summary>

Cookies → submask DP or backtracking · Hamiltonian Flights → B2 counting · Work Sessions → B3-style (sessions, remaining time) · Elevator Rides → B3 (rides, last load) · Sufficient Team → a DP over skill masks + reconstruction · No Consecutive Ones → D2-style on binary digits · Counting Numbers → D3 (previous digit, started) · Count of Integers → D3 (digit sum), f(R) − f(L − 1) · Exam → row-mask DP · Parallel Courses II → B1 over the courses taken · Hats → iterate hats, mask over people
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class); full programs are given where the judge reads input itself. Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Fair Distribution of Cookies</summary>

**Idea.** Hand out the children one at a time. `best[mask]` = the smallest possible unfairness when the bags in mask are shared among the children handed out so far. A new child takes some submask `sub` of mask; the unfairness is then the larger of `sum[sub]` and the old best for the rest. Walking all submasks of all masks costs O(3ⁿ) per child.

```java
public int distributeCookies(int[] cookies, int k) {
    int n = cookies.length, full = (1 << n) - 1;
    int[] sum = new int[1 << n];                         // sum[mask] = cookies in the bags of mask
    for (int mask = 1; mask <= full; mask++) {
        int low = Integer.numberOfTrailingZeros(mask);   // the lowest bag in mask
        sum[mask] = sum[mask & (mask - 1)] + cookies[low];
    }
    int[] best = sum.clone();                            // 1 child: that child gets all of mask
    for (int child = 2; child <= k; child++) {
        int[] next = new int[1 << n];
        for (int mask = 0; mask <= full; mask++) {
            next[mask] = best[mask];                     // the new child gets nothing
            for (int sub = mask; sub > 0; sub = (sub - 1) & mask) {   // the new child gets sub
                next[mask] = Math.min(next[mask], Math.max(best[mask ^ sub], sum[sub]));
            }
        }
        best = next;
    }
    return best[full];
}
```

**Complexity:** O(k · 3ⁿ) time (8 · 6561 for n = 8), O(2ⁿ) space.

**Trap:** The submask loop `sub = (sub - 1) & mask` never reaches 0, so the "new child gets nothing" case must be set before the loop (`next[mask] = best[mask]`). `sum[mask]` is built from the mask without its lowest bit, which was computed earlier. Backtracking with pruning also passes for n ≤ 8.

</details>

<details><summary>Solution 2 · CSES Hamiltonian Flights</summary>

**Idea.** Worked B2's state, counting instead of maximising: `ways[mask][v]` = the number of routes that start at city 1, visit exactly the cities in mask, and stand at v. Extend each route by one flight to an unvisited city. The answer is `ways[all cities][n]`.

```java
import java.util.*;

public class HamiltonianFlights {
    public static void main(String[] args) {
        final int MOD = 1_000_000_007;
        Scanner in = new Scanner(System.in);
        int n = in.nextInt(), m = in.nextInt();
        int[][] flights = new int[n][n];                 // flights[a][b] = number of flights a -> b
        for (int i = 0; i < m; i++) flights[in.nextInt() - 1][in.nextInt() - 1]++;
        int full = (1 << n) - 1, last = n - 1;
        int[] ways = new int[(1 << n) * n];              // ways[mask * n + v]: routes from city 0 through mask, ending at v
        ways[1 * n + 0] = 1;                             // only city 0 visited, standing there
        for (int mask = 1; mask <= full; mask++) {
            if ((mask & 1) == 0) continue;                           // every route starts at city 0
            if ((mask >> last & 1) == 1 && mask != full) continue;   // city n-1 must be the very last
            for (int v = 0; v < n; v++) {
                int w = ways[mask * n + v];
                if (w == 0) continue;                                // no route ends here
                for (int next = 0; next < n; next++) {
                    if (flights[v][next] == 0 || (mask >> next & 1) == 1) continue;
                    int idx = (mask | (1 << next)) * n + next;
                    ways[idx] = (int) ((ways[idx] + (long) w * flights[v][next]) % MOD);
                }
            }
        }
        System.out.println(ways[full * n + last]);
    }
}
```

**Complexity:** O(2ⁿ · n²) time in the worst case, about 2·10⁸ simple steps for n = 20, but the two `continue` checks skip half of the masks and every zero entry. Space: 2²⁰ · 20 ints = 80 MB, inside CSES's 512 MB.

**Trap:** Skip any mask that contains city n but isn't full: a route that reaches city n early can never finish, and skipping those masks is what keeps Java fast enough. Flights can repeat between the same two cities, so store a **count** per pair and multiply by it, with `(long) w * count` before the `% MOD`. One flat `int[]` is far lighter than a million small `int[]` rows.

</details>

<details><summary>Solution 3 · Minimum Number of Work Sessions to Finish the Tasks</summary>

**Idea.** Fill the sessions one after another, like Elevator Rides. For a set of finished tasks, the best state is the pair (sessions used, time used in the last session), smallest sessions first, then smallest time. To build `best[mask]`, try every task i in mask as the last one added: it fits into the current session, or it opens a new one.

```java
public int minSessions(int[] tasks, int sessionTime) {
    int n = tasks.length;
    int[] sessions = new int[1 << n], used = new int[1 << n];   // best[mask] = (sessions, time used in the last one)
    sessions[0] = 1;                                            // one open, empty session
    for (int mask = 1; mask < (1 << n); mask++) {
        sessions[mask] = Integer.MAX_VALUE;
        for (int i = 0; i < n; i++) {
            if ((mask >> i & 1) == 0) continue;                 // task i is the last one added
            int prev = mask ^ (1 << i);
            int s = sessions[prev], u = used[prev] + tasks[i];
            if (u > sessionTime) { s++; u = tasks[i]; }         // doesn't fit: open a new session
            if (s < sessions[mask] || (s == sessions[mask] && u < used[mask])) {
                sessions[mask] = s;                             // fewer sessions, then less time used
                used[mask] = u;
            }
        }
    }
    return sessions[(1 << n) - 1];
}
```

**Complexity:** O(n · 2ⁿ) time, O(2ⁿ) space.

**Trap:** Compare the pairs **lexicographically**: fewer sessions always wins, and only on a tie does less time used win. Comparing only the session count loses the information about how much room is left. Start from `(1, 0)`, one empty session, not `(0, 0)`.

</details>

<details><summary>Solution 4 · CSES Elevator Rides</summary>

**Idea.** Worked B3's idea with a pair as the value: `best[mask]` = (rides, weight in the current ride), the smallest pair over every order of boarding the people in mask. The last person to board either joins the current ride, if the weight allows, or starts a new one. Fewer rides is always better, and with equal rides a lighter current ride leaves more room.

```java
import java.util.*;

public class ElevatorRides {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        long x = in.nextLong();
        long[] w = new long[n];
        for (int i = 0; i < n; i++) w[i] = in.nextLong();
        int[] rides = new int[1 << n];                  // best[mask] = (rides, weight in the current ride)
        long[] load = new long[1 << n];
        rides[0] = 1;                                   // one empty ride
        for (int mask = 1; mask < (1 << n); mask++) {
            rides[mask] = Integer.MAX_VALUE;
            for (int i = 0; i < n; i++) {
                if ((mask >> i & 1) == 0) continue;     // person i boards last
                int prev = mask ^ (1 << i);
                int r = rides[prev];
                long l = load[prev] + w[i];
                if (l > x) { r++; l = w[i]; }           // too heavy: start a new ride
                if (r < rides[mask] || (r == rides[mask] && l < load[mask])) {
                    rides[mask] = r;
                    load[mask] = l;
                }
            }
        }
        System.out.println(rides[(1 << n) - 1]);
    }
}
```

**Complexity:** O(n · 2ⁿ) time, about 2·10⁷ steps for n = 20. O(2ⁿ) space.

**Trap:** The load plus one more person can reach 2·10⁹, which overflows `int`, so `load` and the weights are `long`. Start from one empty ride, `rides[0] = 1`. With only 20 weights to read, `Scanner` is fine.

</details>

<details><summary>Solution 5 · Smallest Sufficient Team</summary>

**Idea.** There are up to 60 people but only 16 skills, so the state is the set of **skills covered**, not the set of people. `size[mask]` = the smallest team covering mask. From each reachable mask, try adding each person. Store which mask and which person each state came from, and walk back from the full mask to rebuild the team.

```java
public int[] smallestSufficientTeam(String[] req_skills, List<List<String>> people) {
    int s = req_skills.length, full = (1 << s) - 1;
    Map<String, Integer> bit = new HashMap<>();
    for (int i = 0; i < s; i++) bit.put(req_skills[i], i);
    int[] has = new int[people.size()];                    // has[p] = person p's skills as a mask
    for (int p = 0; p < people.size(); p++)
        for (String skill : people.get(p)) has[p] |= 1 << bit.get(skill);

    int[] size = new int[1 << s], fromMask = new int[1 << s], person = new int[1 << s];
    Arrays.fill(size, Integer.MAX_VALUE);
    size[0] = 0;
    for (int mask = 0; mask <= full; mask++) {             // adding a person only adds bits: increasing order works
        if (size[mask] == Integer.MAX_VALUE) continue;     // unreachable
        for (int p = 0; p < has.length; p++) {
            int next = mask | has[p];
            if (size[mask] + 1 < size[next]) {
                size[next] = size[mask] + 1;
                fromMask[next] = mask;                     // remember how we got here
                person[next] = p;
            }
        }
    }
    int[] team = new int[size[full]];
    for (int mask = full, k = 0; mask != 0; mask = fromMask[mask]) team[k++] = person[mask];   // walk back
    return team;
}
```

**Complexity:** O(2ˢ · p) time (65 536 · 60 ≈ 4·10⁶), O(2ˢ) space.

**Trap:** Without `fromMask` and `person`, you know the size of the best team but not who is in it. Increasing mask order is safe because `mask | has[p]` is never smaller than mask. Any optimal team is accepted, so your indices may differ from the example's.

</details>

<details><summary>Solution 6 · Non-negative Integers without Consecutive Ones</summary>

**Idea.** Worked D2 on binary digits. `free[k]` counts the k-bit strings with no `11`; it follows the Fibonacci numbers (start with 0 then any `k − 1` bits, or with `10` then any `k − 2` bits). Walk n's bits from the top while staying tight: at every 1-bit, putting a 0 there instead makes all lower bits free, which adds `free[bit]`. If n itself has `11`, stop there; otherwise n counts too.

```java
public int findIntegers(int n) {
    int[] free = new int[32];          // free[k] = k-bit strings (leading zeros allowed) with no "11"
    free[0] = 1;
    free[1] = 2;
    for (int k = 2; k < 32; k++) free[k] = free[k - 1] + free[k - 2];   // start with 0, or with "10"
    int count = 0;
    boolean prevOne = false;
    for (int bit = 30; bit >= 0; bit--) {               // walk n's bits from the top while tight
        if ((n >> bit & 1) == 0) { prevOne = false; continue; }
        count += free[bit];                             // put 0 here: the lower `bit` bits are free
        if (prevOne) return count;                      // n has "11": can't stay tight any longer
        prevOne = true;
    }
    return count + 1;                                   // tight to the end: n itself is valid
}
```

**Complexity:** O(31) time and space.

**Trap:** When n contains `11`, return right after adding `free[bit]` for the second 1: staying tight would build a number with `11`. The count includes 0, so n = 1 gives 2 (0 and 1). Forgetting the final `+ 1` for n itself is the other common slip.

</details>

<details><summary>Solution 7 · CSES Counting Numbers</summary>

**Idea.** Worked D3 with a different property state: the **previous digit** instead of the set of digits used. `upTo(n)` counts the valid numbers in `[0, n]`, and the answer is `upTo(b) − upTo(a − 1)`. The `started` flag keeps leading zeros from acting as a previous digit, so 101 is valid but 100 is not.

```java
import java.util.*;

public class CountingNumbers {
    static char[] digits;
    static long[][] memo;                        // memo[pos][prev], used only when free and started

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        long a = in.nextLong(), b = in.nextLong();
        long answer = upTo(b) - (a == 0 ? 0 : upTo(a - 1));      // a = 0: nothing to subtract
        System.out.println(answer);
    }

    // How many x in [0, n] have no two equal adjacent digits.
    static long upTo(long n) {
        digits = String.valueOf(n).toCharArray();
        memo = new long[digits.length][10];
        for (long[] row : memo) Arrays.fill(row, -1);
        return count(0, 0, true, false);
    }

    static long count(int pos, int prev, boolean tight, boolean started) {
        if (pos == digits.length) return 1;      // a complete number (all zeros = the number 0, also valid)
        if (!tight && started && memo[pos][prev] != -1) return memo[pos][prev];
        int limit = tight ? digits[pos] - '0' : 9;
        long ways = 0;
        for (int d = 0; d <= limit; d++) {
            boolean nextTight = tight && d == limit;
            if (!started && d == 0) ways += count(pos + 1, 0, nextTight, false);   // leading zero: no previous digit
            else if (!started || d != prev) ways += count(pos + 1, d, nextTight, true);
        }
        if (!tight && started) memo[pos][prev] = ways;
        return ways;
    }
}
```

**Complexity:** O(19 · 10 · 10) states and steps per call, effectively instant.

**Trap:** When a = 0 there is no `upTo(-1)`: subtract nothing. The number 0 itself is valid (one digit), so the base case returns 1 even when nothing was started. Counts reach about 10¹⁸, so everything is `long`. Rebuild `memo` in each `upTo` call, because its positions refer to a different number.

</details>

<details><summary>Solution 8 · Count of Integers</summary>

**Idea.** Worked D3 with the **digit sum** as the state, capped at `max_sum` (a bigger sum can only grow). The numbers are strings of up to 22 digits, so subtracting 1 from num1 is awkward. Instead take `upTo(num2) − upTo(num1)`, which counts `(num1, num2]`, and add num1 back if its own digit sum is in range.

```java
private static final int MOD = 1_000_000_007;
private char[] digits;
private int minSum, maxSum;
private long[][] memo;                         // memo[pos][sum], used only when not tight

public int count(String num1, String num2, int min_sum, int max_sum) {
    minSum = min_sum;
    maxSum = max_sum;
    long answer = upTo(num2) - upTo(num1);     // the numbers in (num1, num2]
    int s = 0;
    for (char c : num1.toCharArray()) s += c - '0';
    if (min_sum <= s && s <= max_sum) answer++; // add num1 itself back
    return (int) ((answer % MOD + MOD) % MOD);
}

// How many x in [0, n] have a digit sum in [minSum, maxSum], mod MOD.
private long upTo(String n) {
    digits = n.toCharArray();
    memo = new long[digits.length][maxSum + 1];
    for (long[] row : memo) Arrays.fill(row, -1);
    return countFrom(0, 0, true);
}

private long countFrom(int pos, int sum, boolean tight) {
    if (sum > maxSum) return 0;                // the sum only grows: give up early
    if (pos == digits.length) return sum >= minSum ? 1 : 0;
    if (!tight && memo[pos][sum] != -1) return memo[pos][sum];
    int limit = tight ? digits[pos] - '0' : 9;
    long ways = 0;
    for (int d = 0; d <= limit; d++) ways += countFrom(pos + 1, sum + d, tight && d == limit);
    ways %= MOD;
    if (!tight) memo[pos][sum] = ways;
    return ways;
}
```

**Complexity:** O(22 · 400 · 10) time per call, O(22 · 400) space.

**Trap:** Both `upTo` values are reduced mod 10⁹ + 7, so their difference can be negative: finish with `(answer % MOD + MOD) % MOD`. Leading zeros add nothing to a digit sum and `min_sum ≥ 1` keeps 0 out, so no `started` flag is needed here. The method is called `count` by LeetCode, so the helper needs another name.

</details>

<details><summary>Solution Stretch 1 · Maximum Students Taking Exam</summary>

**Idea.** Go row by row. A row's seating is a mask of at most 8 bits. It's valid if it uses no broken seat and has no two students side by side (`mask & (mask >> 1)`). A student can see the two diagonal seats in the row in front, so the row's mask conflicts with the previous row's mask when `mask & (prev >> 1)` or `mask & (prev << 1)` is non-zero. `best[mask]` carries the most students so far with the last row seated as mask.

```java
public int maxStudents(char[][] seats) {
    int rows = seats.length, cols = seats[0].length, all = 1 << cols;
    int[] best = new int[all];                    // best[mask] = most students so far, last row seated as mask
    Arrays.fill(best, -1);                        // -1 = impossible
    best[0] = 0;                                  // before row 0: an "empty row above"
    for (int r = 0; r < rows; r++) {
        int broken = 0;
        for (int c = 0; c < cols; c++) if (seats[r][c] == '#') broken |= 1 << c;
        int[] next = new int[all];
        Arrays.fill(next, -1);
        for (int mask = 0; mask < all; mask++) {
            if ((mask & broken) != 0 || (mask & (mask >> 1)) != 0) continue;   // broken seat, or side by side
            for (int prev = 0; prev < all; prev++) {
                if (best[prev] < 0) continue;
                if ((mask & (prev >> 1)) != 0 || (mask & (prev << 1)) != 0) continue;   // diagonal conflict
                next[mask] = Math.max(next[mask], best[prev] + Integer.bitCount(mask));
            }
        }
        best = next;
    }
    int answer = 0;
    for (int b : best) answer = Math.max(answer, b);
    return answer;
}
```

**Complexity:** O(m · 4ⁿ) time (8 · 65 536 for an 8 × 8 room), O(2ⁿ) space.

**Trap:** Mark impossible states with −1 and skip them, otherwise an invalid previous row can pass a 0 forward. Students in the row behind don't matter here: the check "this row vs the row in front" already covers every pair once.

</details>

<details><summary>Solution Stretch 2 · Parallel Courses II</summary>

**Idea.** Worked B1's "set of things done so far": `semesters[mask]` = the fewest semesters to finish exactly the courses in mask. The courses you may take next are the ones not yet taken whose prerequisites are all in mask. If at most k are ready, take them all. Otherwise try every submask of exactly k of them.

```java
public int minNumberOfSemesters(int n, int[][] relations, int k) {
    int[] needs = new int[n];                         // needs[c] = prerequisites of course c, as a mask
    for (int[] r : relations) needs[r[1] - 1] |= 1 << (r[0] - 1);
    int full = (1 << n) - 1;
    int[] semesters = new int[1 << n];
    Arrays.fill(semesters, Integer.MAX_VALUE);
    semesters[0] = 0;
    for (int mask = 0; mask < full; mask++) {
        if (semesters[mask] == Integer.MAX_VALUE) continue;
        int ready = 0;                                // courses not taken whose prerequisites are all in mask
        for (int c = 0; c < n; c++)
            if ((mask >> c & 1) == 0 && (needs[c] & mask) == needs[c]) ready |= 1 << c;
        if (Integer.bitCount(ready) <= k) {           // take them all
            semesters[mask | ready] = Math.min(semesters[mask | ready], semesters[mask] + 1);
            continue;
        }
        for (int sub = ready; sub > 0; sub = (sub - 1) & ready) {   // otherwise: every choice of exactly k
            if (Integer.bitCount(sub) != k) continue;
            semesters[mask | sub] = Math.min(semesters[mask | sub], semesters[mask] + 1);
        }
    }
    return semesters[full];
}
```

**Complexity:** O(3ⁿ) for the submask loops plus O(n · 2ⁿ) for the ready sets; fast for n ≤ 15.

**Trap:** Don't pick k courses greedily (for example, the ones with the most dependants): simple rules like that fail on small hand-made inputs, which is why every submask is tried. Taking **fewer** than you're allowed never helps, so only submasks of size exactly k need trying when more than k are ready.

</details>

<details><summary>Solution Stretch 3 · Number of Ways to Wear Different Hats to Each Other</summary>

**Idea.** A mask over 40 hats is far too big, but a mask over at most 10 people is only 1024 states. So loop over the **hats** one by one, and let `ways[mask]` count the ways the people in mask got their hats from the hats seen so far. Each hat goes to nobody, or to one person who likes it and has no hat yet.

```java
public int numberWays(List<List<Integer>> hats) {
    final int MOD = 1_000_000_007;
    int n = hats.size(), full = (1 << n) - 1;
    List<List<Integer>> likedBy = new ArrayList<>();     // likedBy[h] = the people who like hat h
    for (int h = 0; h <= 40; h++) likedBy.add(new ArrayList<>());
    for (int p = 0; p < n; p++) for (int h : hats.get(p)) likedBy.get(h).add(p);

    long[] ways = new long[1 << n];                      // ways[mask] = the people in mask have hats, from the hats so far
    ways[0] = 1;
    for (int h = 1; h <= 40; h++) {
        long[] next = ways.clone();                      // hat h goes to nobody
        for (int mask = 0; mask <= full; mask++) {
            if (ways[mask] == 0) continue;
            for (int p : likedBy.get(h)) {
                if ((mask >> p & 1) == 1) continue;      // p already wears a hat
                int nm = mask | (1 << p);
                next[nm] = (next[nm] + ways[mask]) % MOD;
            }
        }
        ways = next;
    }
    return (int) ways[full];
}
```

**Complexity:** O(40 · 2ⁿ · n) time, O(2ⁿ) space.

**Trap:** Write into a **copy** (`next`), not into `ways` itself. Otherwise the same hat can be handed to two people in one round. Hats are numbered 1 to 40, so `likedBy` needs 41 slots.

</details>

---

## 10. Self-test

<details><summary>1. Why can Minimum XOR Sum use a mask instead of a permutation as its state?</summary>

`nums1` is assigned in index order, so after k assignments, only *which* `nums2` elements are used affects the future, not the order in which they were taken.
</details>

<details><summary>2. When do you need dp[mask][last] instead of dp[mask]?</summary>

When the cost of the next step depends on the previous item (a distance, or an overlap from the last element), not just on which items have been used.
</details>

<details><summary>3. In Partition to K Equal Sum Subsets, why does the mask alone determine the current bucket's fill?</summary>

Buckets are filled one after another, so the used numbers' total is known from the mask, and the current bucket's fill is that total mod target.
</details>

<details><summary>4. What do the tight and started flags mean in digit DP?</summary>

`tight`: the prefix equals N's prefix, so the next digit is bounded by N's digit. `started`: a non-zero digit has been placed, so leading zeros don't count as digits.
</details>

<details><summary>5. Why are only the non-tight, started states memoised?</summary>

Those are the states reached many times, and their counts depend only on `(pos, property)`. Tight and unstarted states occur along very few paths.
</details>

---

## 11. Exit gate

Move on when you can:

* justify a mask state ("the future depends only on which items are used") and write `dp[mask]` and `dp[mask][last]` from blank files;
* reconstruct an optimal ordering from `prev` pointers;
* write the general digit DP with `tight` and `started`, and use f(R) − f(L − 1);
* derive the per-position digit-one formula;
* solve 6 of the 8 practice problems.
