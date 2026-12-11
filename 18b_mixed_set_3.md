# Mixed Set III — after Chapter 18

> 25 problems, unlabeled, drawn from Ch 1–18

Same rules as Mixed Set II. Before coding each problem, write the restatement and budget, the brute-force bottleneck, your **top two candidate techniques with their structural reasons**, and the proof sentence. Perform mode: Medium 25 minutes, Hard 45 minutes. Score **solved** and **chose correctly**; the target is ≥ 70% on both.

About a fifth of this set reviews Part II. The rest leans on recursion, bits and math, but nothing tells you which is which.

---

## The set

1. [Permutation Sequence](https://leetcode.com/problems/permutation-sequence/)
2. [Shortest Unsorted Continuous Subarray](https://leetcode.com/problems/shortest-unsorted-continuous-subarray/)
3. [Combination Sum III](https://leetcode.com/problems/combination-sum-iii/)
4. [XOR Queries of a Subarray](https://leetcode.com/problems/xor-queries-of-a-subarray/)
5. [Count Sorted Vowel Strings](https://leetcode.com/problems/count-sorted-vowel-strings/)
6. [Find Kth Bit in Nth Binary String](https://leetcode.com/problems/find-kth-bit-in-nth-binary-string/)
7. [Longest Turbulent Subarray](https://leetcode.com/problems/longest-turbulent-subarray/)
8. [Beautiful Arrangement](https://leetcode.com/problems/beautiful-arrangement/)
9. [Four Divisors](https://leetcode.com/problems/four-divisors/)
10. [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/)
11. [Find Original Array From Doubled Array](https://leetcode.com/problems/find-original-array-from-doubled-array/)
12. [Splitting a String Into Descending Consecutive Values](https://leetcode.com/problems/splitting-a-string-into-descending-consecutive-values/)
13. [Count Numbers with Unique Digits](https://leetcode.com/problems/count-numbers-with-unique-digits/)
14. [Smallest Subarrays With Maximum Bitwise OR](https://leetcode.com/problems/smallest-subarrays-with-maximum-bitwise-or/)
15. [Number of Ways to Split a String](https://leetcode.com/problems/number-of-ways-to-split-a-string/)
16. [The Number of Beautiful Subsets](https://leetcode.com/problems/the-number-of-beautiful-subsets/)
17. [Minimum Number of Operations to Make Array XOR Equal to K](https://leetcode.com/problems/minimum-number-of-operations-to-make-array-xor-equal-to-k/)
18. [Mirror Reflection](https://leetcode.com/problems/mirror-reflection/)
19. [Minimum Array End](https://leetcode.com/problems/minimum-array-end/)
20. [Maximum Score Words Formed by Letters](https://leetcode.com/problems/maximum-score-words-formed-by-letters/)
21. [Kth Smallest Instructions](https://leetcode.com/problems/kth-smallest-instructions/)
22. [Number of Sets of K Non-Overlapping Line Segments](https://leetcode.com/problems/number-of-sets-of-k-non-overlapping-line-segments/)
23. [Minimum Number of Swaps to Make the String Balanced](https://leetcode.com/problems/minimum-number-of-swaps-to-make-the-string-balanced/)
24. [Maximum Number of Removable Characters](https://leetcode.com/problems/maximum-number-of-removable-characters/)
25. [Number of Substrings Containing All Three Characters](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Factorial number system | 18 | The first digit is fixed by (k − 1) / (n − 1)!; recurse on the rest |
| 2 | Two scans with running max/min (or sort and compare) | 1, 9 | The right boundary is the last index below the running max from the left; mirror it for the left boundary |
| 3 | Backtracking with pruning | 6 | Choose from 1–9 in increasing order; prune when the sum exceeds n |
| 4 | Prefix XOR | 8 | xor(l..r) = X[r + 1] ^ X[l] |
| 5 | Stars and bars | 18 | Sorted strings of length n over 5 vowels = C(n + 4, 4) |
| 6 | Recursion on halves (the contract) | 6 | Sₙ = Sₙ₋₁ + "1" + reverse(invert(Sₙ₋₁)); recurse into the half that holds k |
| 7 | One pass with run lengths / window | 5, 11 | Extend while the comparison sign alternates; reset otherwise |
| 8 | Backtracking with pruning | 6 | Place positions from the end (fewer valid choices) using a `used` array |
| 9 | Trial division | 18 | Exactly four divisors means p·q (distinct primes) or p³ |
| 10 | Per-bit contribution | 17 | The answer is (OR of all) · 2ⁿ⁻¹ |
| 11 | Sort + hash counts | 7, 9 | Process from the smallest; each x must consume a 2x |
| 12 | Backtracking over split points | 6 | The first piece fixes the rest; parse in `long` (or `BigInteger` caution) |
| 13 | Combinatorics by length | 18 | 9 · 9 · 8 · … for each length, plus 1 for zero |
| 14 | Per-bit last positions, right to left | 17 | For each i, the reach is the furthest "next index containing bit b" over all bits b |
| 15 | Counting ones + combinatorics | 18 | With no ones, C(n − 1, 2); otherwise the product of the gap choices at the two cut points |
| 16 | Backtracking (or grouping by residue) | 6, 18 | Skip a number if x − k or x + k is already chosen; or count per residue class mod k |
| 17 | XOR + popcount | 17 | Flip the bits where (XOR of all) differs from k: `bitCount(total ^ k)` |
| 18 | LCM / unfolding the reflections | 18 | Unfold the room; the parities of the multipliers in lcm(p, q) decide the receptor |
| 19 | Bit filling | 17 | Spread the bits of n − 1 into the zero positions of x |
| 20 | Backtracking over subsets | 6 | Try every subset of the words (≤ 14) against the letter counts |
| 21 | Greedy + nCr | 18 | At each step, count the paths that start with 'H'; compare with k |
| 22 | Stars and bars (a bijection) | 18 | C(n + k − 1, 2k), by mapping segments to chosen points |
| 23 | Greedy stack counting | 12 | Unmatched `]` count m; the answer is ⌈m / 2⌉ |
| 24 | Binary search on the answer + subsequence check | 10 | If removing k characters keeps p as a subsequence, removing fewer does too |
| 25 | Window counting (Kind B) | 11 | For each r, every l ≤ the smallest valid left end works; add them up |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Permutation Sequence</summary>

**Idea.** The permutations come in blocks: the first `(n − 1)!` start with 1, the next `(n − 1)!` with 2, and so on. So with a 0-based rank `k`, the first digit is the unused digit number `k / (n − 1)!`. Remove it, keep `k % (n − 1)!` as the rank among the rest, and repeat with `(n − 2)!`. That's the factorial number system: each step reads one "digit" of `k`.

```java
public String getPermutation(int n, int k) {
    int[] fact = new int[n];                     // fact[i] = i!
    fact[0] = 1;
    for (int i = 1; i < n; i++) fact[i] = fact[i - 1] * i;
    List<Integer> digits = new ArrayList<>();    // digits not used yet, in increasing order
    for (int d = 1; d <= n; d++) digits.add(d);
    k--;                                         // 0-based rank
    StringBuilder sb = new StringBuilder();
    for (int i = n - 1; i >= 0; i--) {
        int block = k / fact[i];                 // each choice of this digit covers i! permutations
        sb.append(digits.remove(block));         // remove(int index): takes the block-th unused digit
        k %= fact[i];                            // the rank inside that block
    }
    return sb.toString();
}
```

**Complexity:** O(n²) time (removing from a list of at most 9), O(n) space. With n ≤ 9 that's tiny.

**Trap:** Convert `k` to 0-based first (`k--`). Without it, the last permutation of each block jumps into the next block. `digits.remove(block)` must call `remove(int index)`, not `remove(Object)`: `block` is an `int`, so it does. Test `k = 1` (sorted) and `k = n!` (reversed).

</details>

<details><summary>Solution 2 · Shortest Unsorted Continuous Subarray</summary>

**Idea.** An element is out of place if something bigger comes before it, or something smaller comes after it. Scan left to right with a running max: the **last** index below the running max is the right end of the part that must be sorted. Mirror it from the right with a running min to find the left end. Everything outside those two ends is already in its final position.

```java
public int findUnsortedSubarray(int[] nums) {
    int n = nums.length;
    int start = 0, end = -1;                     // end - start + 1 == 0 if already sorted
    int max = nums[0];
    for (int i = 1; i < n; i++) {                // left to right: below the running max = out of place
        max = Math.max(max, nums[i]);
        if (nums[i] < max) end = i;              // the last such index is the right boundary
    }
    int min = nums[n - 1];
    for (int i = n - 2; i >= 0; i--) {           // right to left: above the running min = out of place
        min = Math.min(min, nums[i]);
        if (nums[i] > min) start = i;            // the last such index is the left boundary
    }
    return end - start + 1;
}
```

**Complexity:** O(n) time, O(1) space. (Sorting a copy and comparing is O(n log n) and also accepted.)

**Trap:** The boundary is set by the running max, not by the neighbour: in `[1, 3, 2, 2, 2]` each later `2` is below the max `3`, so the answer is 4, not 2. Start with `start = 0, end = −1` so a sorted array gives `−1 − 0 + 1 = 0`. Test `[1]` and `[2, 1]`.

</details>

<details><summary>Solution 3 · Combination Sum III</summary>

**Idea.** Choose the digits in increasing order, so every combination is built exactly once and no digit repeats. At each level try `d` from the last digit + 1 up to 9. Stop when `k` digits are chosen, and keep the combination if the sum is exactly `n`. Because the digits increase, once `d` exceeds the remaining sum every larger `d` does too, so the loop can stop there.

```java
public List<List<Integer>> combinationSum3(int k, int n) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(1, k, n, new ArrayList<>(), result);
    return result;
}

// Choose the next digit from `next..9`; `remaining` is the sum still needed.
private void backtrack(int next, int k, int remaining, List<Integer> chosen, List<List<Integer>> result) {
    if (chosen.size() == k) {
        if (remaining == 0) result.add(new ArrayList<>(chosen));   // a copy: chosen keeps changing
        return;
    }
    for (int d = next; d <= 9 && d <= remaining; d++) {            // prune: d > remaining can't fit
        chosen.add(d);
        backtrack(d + 1, k, remaining - d, chosen, result);        // d + 1: increasing, so no repeats
        chosen.remove(chosen.size() - 1);                           // undo
    }
}
```

**Complexity:** At most C(9, k) ≤ 126 combinations, so effectively constant. O(k) recursion depth.

**Trap:** Add a **copy** of `chosen` to the result. Adding `chosen` itself stores one list that the backtracking later empties. Test `k = 4, n = 1` (no answer) and `k = 9, n = 45` (the one answer is all nine digits).

</details>

<details><summary>Solution 4 · XOR Queries of a Subarray</summary>

**Idea.** XOR works like a sum that undoes itself: `x ^ x = 0`. So build prefix XORs exactly like prefix sums. `prefix[r + 1]` covers `arr[0..r]` and `prefix[l]` covers `arr[0..l−1]`. XOR-ing them cancels the shared part and leaves `arr[l..r]`.

```java
public int[] xorQueries(int[] arr, int[][] queries) {
    int n = arr.length;
    int[] prefix = new int[n + 1];               // prefix[i] = arr[0] ^ ... ^ arr[i - 1]
    for (int i = 0; i < n; i++) prefix[i + 1] = prefix[i] ^ arr[i];
    int[] answer = new int[queries.length];
    for (int q = 0; q < queries.length; q++) {
        int l = queries[q][0], r = queries[q][1];
        answer[q] = prefix[r + 1] ^ prefix[l];   // the shared part arr[0..l-1] cancels: x ^ x = 0
    }
    return answer;
}
```

**Complexity:** O(n + q) time, O(n) space.

**Trap:** The same off-by-one as prefix sums: with `prefix` of length `n + 1`, the range `[l, r]` is `prefix[r + 1] ^ prefix[l]`. And XOR "subtracts" with `^`, not `−`. Test `l == r` (the element itself) and `l = 0`.

</details>

<details><summary>Solution 5 · Count Sorted Vowel Strings</summary>

**Idea.** A sorted string is decided entirely by **how many** of each vowel it uses: the order is forced (all a's, then e's, …). So we're putting `n` identical letters into 5 boxes, some possibly empty. Stars and bars: `n` stars and 4 bars in a row, choose where the 4 bars go among `n + 4` positions, which is C(n + 4, 4).

```java
public int countVowelStrings(int n) {
    return (n + 4) * (n + 3) * (n + 2) * (n + 1) / 24;   // C(n + 4, 4); at most 54·53·52·51 ≈ 7.6·10^6
}
```

**Complexity:** O(1) time and space.

**Trap:** Five boxes need **four** bars, so it's C(n + 4, 4), not C(n + 5, 5). Multiply all four factors before dividing by 24: the product of four consecutive integers is always divisible by 24, and it fits in `int` for n ≤ 50. Test `n = 1` → 5 and `n = 33` → 66045.

</details>

<details><summary>Solution 6 · Find Kth Bit in Nth Binary String</summary>

**Idea.** `Sₙ = Sₙ₋₁ + "1" + reverse(invert(Sₙ₋₁))`, with length `2ⁿ − 1` and the `"1"` in the middle at position `2ⁿ⁻¹`. Never build the string. Trust the recursion on the half that holds `k`: on the left it's the same bit of `Sₙ₋₁`. On the right, reversing sends position `k` to `2ⁿ − k` in `Sₙ₋₁`, and inverting flips the bit.

```java
public char findKthBit(int n, int k) {
    if (n == 1) return '0';                          // S1 = "0"
    int mid = 1 << (n - 1);                          // Sn has 2^n - 1 characters; the middle is 2^(n-1)
    if (k == mid) return '1';                        // the "1" in the middle
    if (k < mid) return findKthBit(n - 1, k);        // the left half is S(n-1) itself
    char mirrored = findKthBit(n - 1, 2 * mid - k);  // the right half is S(n-1) reversed: k mirrors to 2^n - k
    return mirrored == '0' ? '1' : '0';              // ... and inverted
}
```

**Complexity:** O(n) time and recursion depth (n ≤ 20).

**Trap:** Get the mirror position right. The length is `L = 2ⁿ − 1`, and reversing sends `k` to `L + 1 − k = 2ⁿ − k`. Building the string is 2²⁰ characters per level, which is wasteful but would pass; the recursion is the point. Test `n = 1` and `k` at the very end (`k = 2ⁿ − 1`, which is always `'1'` for n ≥ 2).

</details>

<details><summary>Solution 7 · Longest Turbulent Subarray</summary>

**Idea.** Turbulent means the comparisons between neighbours alternate: up, down, up, … Walk once and keep the length of the turbulent run ending at `i`. If the sign of `arr[i] − arr[i−1]` is the opposite of the previous sign, the run grows by one. If it's the same sign, a new run of two starts. If the two values are equal, the run drops back to the single element `arr[i]`.

```java
public int maxTurbulenceSize(int[] arr) {
    int best = 1, len = 1;                               // len = longest turbulent run ending at i
    for (int i = 1; i < arr.length; i++) {
        int sign = Integer.signum(arr[i] - arr[i - 1]);  // -1 down, 0 flat, +1 up
        if (sign == 0) {
            len = 1;                                     // equal neighbours break every run
        } else if (i >= 2 && sign == -Integer.signum(arr[i - 1] - arr[i - 2])) {
            len++;                                       // the direction flipped: extend
        } else {
            len = 2;                                     // a fresh run: just arr[i-1], arr[i]
        }
        best = Math.max(best, len);
    }
    return best;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Two different resets: an equal pair restarts at **1**, a repeated direction restarts at **2** (the last pair is still a valid run). A single element counts as length 1. The values are between 0 and 10⁹, so `arr[i] − arr[i−1]` can't overflow. Test `[100]` → 1 and `[9, 9]` → 1.

</details>

<details><summary>Solution 8 · Beautiful Arrangement</summary>

**Idea.** Backtracking: fill one position at a time with an unused value that divides it or is divisible by it, and undo after each try. The order matters for speed. Fill from position `n` down to 1. Big positions have very few valid values, so bad branches die near the top of the tree. Position 1 accepts every value, so it comes last.

```java
public int countArrangement(int n) {
    return place(n, n, new boolean[n + 1]);
}

// Fill positions pos, pos - 1, ..., 1. used[v] marks the values already placed.
private int place(int pos, int n, boolean[] used) {
    if (pos == 0) return 1;                              // every position is filled
    int count = 0;
    for (int v = 1; v <= n; v++) {
        if (!used[v] && (v % pos == 0 || pos % v == 0)) {
            used[v] = true;
            count += place(pos - 1, n, used);
            used[v] = false;                             // undo
        }
    }
    return count;
}
```

**Complexity:** Exponential in the worst case, but the pruning keeps n ≤ 15 fast (about 25,000 arrangements, a few milliseconds). O(n) space.

**Trap:** Check the condition **when placing**, not after a full permutation is built. Generating all 15! ≈ 1.3·10¹² permutations is hopeless. Undo `used[v]` after the recursive call. Test `n = 1` → 1, `n = 2` → 2 and `n = 15` → 24679.

</details>

<details><summary>Solution 9 · Four Divisors</summary>

**Idea.** Trial division up to `√x` finds every divisor of `x` in pairs `(d, x/d)`. Count them and add them up, and keep the sum only if there are exactly four. (Those numbers are exactly `p·q` for distinct primes and `p³`, but counting divisors avoids having to test which case you're in.) Stop early once the count passes 4.

```java
public int sumFourDivisors(int[] nums) {
    int total = 0;                                   // at most 10^4 numbers, each sum < 1.6·10^5: fits
    for (int x : nums) {
        int count = 0, sum = 0;
        for (int d = 1; d * d <= x; d++) {           // divisors come in pairs (d, x / d)
            if (x % d != 0) continue;
            int other = x / d;
            if (d == other) {                        // a square root counts once
                count += 1;
                sum += d;
            } else {
                count += 2;
                sum += d + other;
            }
            if (count > 4) break;                    // already too many divisors
        }
        if (count == 4) total += sum;
    }
    return total;
}
```

**Complexity:** O(n · √max) time, about 10⁴ × 316 ≈ 3·10⁶ steps. O(1) space.

**Trap:** A perfect square has a divisor that pairs with itself (`d == x / d`). Count it **once**: 4 has divisors 1, 2, 4, which is three, not four. Write the loop as `d * d <= x`, not `d <= Math.sqrt(x)`, to avoid floating-point surprises. Test `[1, 2, 3, 4, 5]` → 0 and `8` (= 2³: divisors 1, 2, 4, 8, sum 15).

</details>

<details><summary>Solution 10 · Sum of All Subset XOR Totals</summary>

**Idea.** Count each bit separately. A bit that no number has never shows up. If some number `x` has bit `b`, pair every subset without `x` with the same subset plus `x`. Adding `x` flips bit `b` of the XOR, so exactly one of each pair has bit `b` set: half of the `2ⁿ` subsets. So every bit of the OR contributes `2^b · 2ⁿ⁻¹`, and the total is `OR · 2ⁿ⁻¹`.

```java
public int subsetXORSum(int[] nums) {
    int or = 0;
    for (int x : nums) or |= x;                  // the bits that appear in at least one number
    return or << (nums.length - 1);              // each such bit is set in exactly half of the 2^n subsets
}
```

**Complexity:** O(n) time, O(1) space. (Listing all 2ⁿ subsets also passes for n ≤ 12, but this is the insight.)

**Trap:** It's the OR, not the XOR, of all numbers: a bit counts if **any** number has it. With n ≤ 12 and values ≤ 20, the answer is at most 31 · 2¹¹, so `int` is fine. Test `[1, 3]` → 6 and a single element (`[5]` → 5).

</details>

<details><summary>Solution 11 · Find Original Array From Doubled Array</summary>

**Idea.** Process values from the smallest. The smallest unused value can't be the double of anything still left (its half would be smaller), so it must be an original, and it must use up one copy of `2x`. Sort, keep counts in a hash map, and for each unused `x` take one `x` and one `2x`. If `2x` has run out, there is no answer.

```java
public int[] findOriginalArray(int[] changed) {
    int n = changed.length;
    if (n % 2 == 1) return new int[0];
    Arrays.sort(changed);
    Map<Integer, Integer> count = new HashMap<>();          // value -> copies not used yet
    for (int x : changed) count.merge(x, 1, Integer::sum);
    int[] original = new int[n / 2];
    int size = 0;
    for (int x : changed) {                                  // smallest first: x has no half left, so it's an original
        if (count.get(x) == 0) continue;                     // already used up as someone's double
        count.merge(x, -1, Integer::sum);
        int doubles = count.getOrDefault(2 * x, 0);
        if (doubles == 0) return new int[0];                 // x has no partner
        count.put(2 * x, doubles - 1);
        original[size++] = x;
    }
    return original;
}
```

**Complexity:** O(n log n) for the sort, O(n) after it. O(n) space.

**Trap:** Zeros pair with zeros: `x = 0` takes one `0`, then needs **another** `0` as its double. That works because we decrement `x` before looking up `2x`. So `[0, 0, 0]` fails (odd length) and `[0, 0]` → `[0]`. Without sorting, the order goes wrong: in `[2, 1, 4, 8]`, taking `2` first pairs it with `4`, and then `1` finds no `2`, although `[1, 4]` is an answer. Odd lengths fail straight away.

</details>

<details><summary>Solution 12 · Splitting a String Into Descending Consecutive Values</summary>

**Idea.** Try every length for the first piece. Once the first value is fixed, every later piece must be exactly one less than the piece before it. So recursively read digits until the value equals `prev − 1`, then continue from there. The piece's value only grows as you read more digits, so stop as soon as it reaches `prev`.

```java
public boolean splitString(String s) {
    long first = 0;
    for (int i = 0; i < s.length() - 1; i++) {        // the first piece is s[0..i]; at least one piece must follow
        first = first * 10 + (s.charAt(i) - '0');
        if (first >= 10_000_000_000L) break;          // first - 1 would need 10+ more digits: too long (and keeps long safe)
        if (canFinish(s, i + 1, first)) return true;  // the first piece fixes every later one
    }
    return false;
}

// Can s[start..] be split into pieces worth prev - 1, prev - 2, ... (at least one piece)?
private boolean canFinish(String s, int start, long prev) {
    if (start == s.length()) return true;
    long value = 0;
    for (int i = start; i < s.length(); i++) {
        value = value * 10 + (s.charAt(i) - '0');
        if (value >= prev) break;                     // the piece only grows from here
        if (value == prev - 1 && canFinish(s, i + 1, value)) return true;
    }
    return false;
}
```

**Complexity:** O(n²) per first piece in the worst case (leading zeros allow several piece lengths), so about O(n³) overall with n ≤ 20. That's tiny. O(n) recursion depth.

**Trap:** Twenty digits don't fit in a `long` (max ≈ 9.2·10¹⁸). The first piece can be cut off early: if it's `≥ 10¹⁰`, it has at least 11 significant digits and `first − 1` at least 10 more, more than 20 in total. Inside `canFinish`, the `value ≥ prev` break keeps every value below `prev`. Leading zeros are allowed (`"050043"` → 50, 43 → true), and there must be **at least two** pieces: the outer loop stops before the last character.

</details>

<details><summary>Solution 13 · Count Numbers with Unique Digits</summary>

**Idea.** Count by length, using the rule of product. A `len`-digit number has 9 choices for its first digit (not 0), then 9 for the second (0 is now allowed, but not the first digit), then 8, 7, and so on. So length 1 gives 9, length 2 gives 9·9, length 3 gives 9·9·8. Add these for every length up to `n`, plus 1 for the number 0.

```java
public int countNumbersWithUniqueDigits(int n) {
    int total = 1;                       // the number 0
    int ways = 9;                        // 1-digit numbers without a leading zero: 1..9
    for (int len = 1; len <= n; len++) {
        total += ways;                   // numbers with exactly len digits, all different
        ways *= 10 - len;                // the next digit has 10 - len unused choices: 9, 8, 7, ...
    }
    return total;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The first digit has 9 choices, not 10 (no leading zero), and the **second** also has 9 (zero comes back in). Don't forget the number 0 itself: `n = 0` → 1 (only 0 is below 10⁰ = 1). For `n ≥ 10` the count stops growing, because an 11-digit number must repeat a digit; the problem limits n to 8.

</details>

<details><summary>Solution 14 · Smallest Subarrays With Maximum Bitwise OR</summary>

**Idea.** The maximum OR starting at `i` is the OR of the whole suffix. It contains bit `b` exactly when some index `≥ i` has bit `b`, and the shortest subarray must reach the **nearest** such index. So the right end is the furthest of these nearest indices, over all 31 bits. Scanning from right to left, update "nearest index with bit `b`" from each new number.

```java
public int[] smallestSubarrays(int[] nums) {
    int n = nums.length;
    int[] nextWithBit = new int[31];          // nearest index >= i whose value has bit b (-1 = none)
    Arrays.fill(nextWithBit, -1);
    int[] answer = new int[n];
    for (int i = n - 1; i >= 0; i--) {        // right to left, so "nearest to the right" is easy to update
        int reach = i;                        // the subarray contains at least nums[i]
        for (int b = 0; b < 31; b++) {
            if ((nums[i] >> b & 1) == 1) nextWithBit[b] = i;
            reach = Math.max(reach, nextWithBit[b]);   // to collect bit b we must reach its nearest holder
        }
        answer[i] = reach - i + 1;
    }
    return answer;
}
```

**Complexity:** O(31 · n) time, O(31) extra space.

**Trap:** The answer is at least 1, even when `nums[i] = 0` and the suffix OR is 0. Starting `reach` at `i` handles that, and `-1` (no holder) never wins the `max`. Test `[0, 0]` → `[1, 1]` and `[1, 2]` → `[2, 1]`.

</details>

<details><summary>Solution 15 · Number of Ways to Split a String</summary>

**Idea.** Each part needs exactly a third of the ones. The first cut can go right after any position whose prefix holds exactly `ones/3` ones: after the `(ones/3)`-th one, or after any of the zeros that follow it. The second cut is the same with `2·ones/3`. The two choices are independent, so multiply them. With no ones at all, any 2 of the `n − 1` gaps work: C(n − 1, 2).

```java
public int numWays(String s) {
    final long MOD = 1_000_000_007L;
    long n = s.length();
    int ones = 0;
    for (char c : s.toCharArray()) if (c == '1') ones++;
    if (ones % 3 != 0) return 0;
    if (ones == 0) return (int) ((n - 1) * (n - 2) / 2 % MOD);   // choose 2 of the n - 1 gaps
    int target = ones / 3;
    long firstCuts = 0, secondCuts = 0;      // places where each cut can go
    int seen = 0;                            // ones in s[0..i]
    for (char c : s.toCharArray()) {
        if (c == '1') seen++;
        if (seen == target) firstCuts++;              // cutting right after here leaves `target` ones in part 1
        else if (seen == 2 * target) secondCuts++;    // ... and `target` ones in part 2
    }
    return (int) (firstCuts * secondCuts % MOD);      // the two cuts are chosen independently
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The all-zeros case is separate: the counting loop would treat `seen == 0 == target` wrongly. C(n − 1, 2) for n = 10⁵ is about 5·10⁹, so compute it in `long` before taking the mod. Test `"0000"` → 3, `"1001"` → 0 and `"10101"` → 4.

</details>

<details><summary>Solution 16 · The Number of Beautiful Subsets</summary>

**Idea.** With at most 20 numbers, backtracking over take/skip is fine. Keep a count of every value chosen so far. `nums[i]` may join only if neither `x − k` nor `x + k` has been chosen. Count every complete path, then subtract 1 for the empty subset, which the problem doesn't count.

```java
public int beautifulSubsets(int[] nums, int k) {
    return count(nums, k, 0, new int[1001]) - 1;          // minus the empty subset
}

// The number of beautiful subsets of nums[i..] that can join the values already chosen.
private int count(int[] nums, int k, int i, int[] chosen) {   // chosen[v] = copies of v taken so far
    if (i == nums.length) return 1;
    int total = count(nums, k, i + 1, chosen);             // skip nums[i]
    int x = nums[i];
    boolean clash = (x - k >= 1 && chosen[x - k] > 0) || (x + k <= 1000 && chosen[x + k] > 0);
    if (!clash) {
        chosen[x]++;                                       // take nums[i]
        total += count(nums, k, i + 1, chosen);
        chosen[x]--;                                       // undo
    }
    return total;
}
```

**Complexity:** O(2ⁿ) time in the worst case (about 10⁶ for n = 20), O(n) recursion depth plus a 1001-entry array.

**Trap:** Use **counts**, not a boolean set: with duplicates such as `[2, 2]`, undoing one `2` must not erase the other. Check both `x − k` and `x + k`, because the order of the array is arbitrary. Keep the indices inside `1..1000`. Test `[1]`, `k = 1` → 1 and `[2, 4, 6]`, `k = 2` → 4.

</details>

<details><summary>Solution 17 · Minimum Number of Operations to Make Array XOR Equal to K</summary>

**Idea.** Flipping any bit of any element flips that same bit of the array's XOR, and nothing else. So which element you flip doesn't matter: only the XOR does. Compute the XOR of everything; the bits that differ from `k` are `total ^ k`, and each needs exactly one flip. The answer is the number of set bits.

```java
public int minOperations(int[] nums, int k) {
    int total = 0;
    for (int x : nums) total ^= x;
    return Integer.bitCount(total ^ k);      // each bit where total and k differ needs exactly one flip
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Don't try to choose elements: every element works the same. Leading zeros can be flipped too, so bits of `k` above every element's highest bit still cost one each. Test `[2, 0, 2, 0]`, `k = 0` → 0 and `[0]`, `k = 7` → 3.

</details>

<details><summary>Solution 18 · Mirror Reflection</summary>

**Idea.** Instead of bouncing the ray, unfold the room: every reflection continues the ray straight into a mirrored copy of the room. The ray rises `q` for every width it crosses, so it first meets a corner at the first height that is a multiple of both `p` and `q`: `lcm(p, q)`. By then it has crossed `lcm/q` widths and climbed `lcm/p` rooms. An even number of crossings means it's on the left wall (receptor 2). Otherwise it's on the right wall, at the top (receptor 1) if it climbed an odd number of rooms, and at the bottom (receptor 0) if even.

```java
public int mirrorReflection(int p, int q) {
    int lcm = p / gcd(p, q) * q;         // the unfolded ray first hits a corner at height lcm
    int rooms = lcm / p;                 // room copies stacked upwards
    int crossings = lcm / q;             // times the ray crosses the room's width
    if (crossings % 2 == 0) return 2;    // an even number of crossings ends on the left wall
    return rooms % 2 == 1 ? 1 : 0;       // right wall: an odd stack ends at the top (1), even at the bottom (0)
}

private int gcd(int a, int b) {
    return b == 0 ? a : gcd(b, a % b);
}
```

**Complexity:** O(log min(p, q)) time for the gcd, O(1) space.

**Trap:** Divide before multiplying (`p / gcd * q`) to keep the lcm small. Both counts can't be even at once: dividing by the gcd leaves them coprime. Test `p = q` (straight to receptor 1), `p = 2, q = 1` → 2 and `p = 3, q = 1` → 1.

</details>

<details><summary>Solution 19 · Minimum Array End</summary>

**Idea.** The AND of all elements is `x`, so every element must contain all of `x`'s bits; only the 0-positions of `x` are free. The numbers with that property, in increasing order, are exactly `x` with 0, 1, 2, 3, … written into the free positions (lowest free bit = lowest bit of the counter). The array must be strictly increasing, so the smallest last element is the `(n − 1)`-th of them: spread the bits of `n − 1` into the zero positions of `x`.

```java
public long minEnd(int n, int x) {
    long result = x;                     // every element must keep all of x's bits
    long rest = n - 1;                   // the last element is the (n-1)-th number after x with x's bits
    for (long bit = 1; rest > 0; bit <<= 1) {
        if ((result & bit) == 0) {       // a free position (a 0 in x)
            if ((rest & 1) == 1) result |= bit;   // write the next bit of n - 1 here
            rest >>= 1;
        }
    }
    return result;
}
```

**Complexity:** O(log n + log x) time, O(1) space.

**Trap:** The result needs `long`: with `n` and `x` up to 10⁸, the free bits run past bit 31. Make `bit` a `long` too, or `1 << 31` goes negative. Use `n − 1`, not `n`: the first element is `x` itself (counter 0). Test `n = 1` → `x`, and `n = 2, x = 7` → 15.

</details>

<details><summary>Solution 20 · Maximum Score Words Formed by Letters</summary>

**Idea.** There are at most 14 words, so trying every subset (2¹⁴ ≈ 16,000) is cheap. Backtrack over the words: skip each one, or take it by spending its letters from the counts. A taken word is allowed only if no count went negative. Undo the spending before returning, so the caller sees the counts unchanged.

```java
public int maxScoreWords(String[] words, char[] letters, int[] score) {
    int[] left = new int[26];                                // letters still available
    for (char c : letters) left[c - 'a']++;
    return best(words, 0, left, score);
}

// The best score from words[i..] using the letters still in `left`.
private int best(String[] words, int i, int[] left, int[] score) {
    if (i == words.length) return 0;
    int result = best(words, i + 1, left, score);            // skip words[i]
    int gain = 0;
    boolean fits = true;
    for (char c : words[i].toCharArray()) {                  // take words[i]: spend its letters
        if (--left[c - 'a'] < 0) fits = false;
        gain += score[c - 'a'];
    }
    if (fits) result = Math.max(result, gain + best(words, i + 1, left, score));
    for (char c : words[i].toCharArray()) left[c - 'a']++;   // give the letters back (undo)
    return result;
}
```

**Complexity:** O(2ʷ · L) time, with w ≤ 14 words and L the total word length. O(w) recursion depth.

**Trap:** Undo the letters **even when the word didn't fit**. The counts went down while checking it, so restore them on every path. A word can use one letter several times (`"dad"` needs two `d`s), which is why we use counts and not a set. Test a case where no word fits (answer 0).

</details>

<details><summary>Solution 21 · Kth Smallest Instructions</summary>

**Idea.** Build the answer one move at a time. `'H'` comes before `'V'`, so all paths that start with `'H'` come first, and with `h` H's and `v` V's left there are C(h − 1 + v, v) of them. If `k` is within that count, the next move is `'H'`. Otherwise it's `'V'`, and we skip those paths by subtracting their count from `k`. Repeat until no moves are left.

```java
public String kthSmallestPath(int[] destination, int k) {
    int v = destination[0], h = destination[1];        // V and H moves still to place
    StringBuilder sb = new StringBuilder();
    while (h > 0 || v > 0) {
        if (h > 0) {
            int withH = choose(h - 1 + v, v);          // paths whose next move is 'H' ('H' < 'V')
            if (k <= withH) {
                sb.append('H');
                h--;
                continue;
            }
            k -= withH;                                // skip all of those
        }
        sb.append('V');
        v--;
    }
    return sb.toString();
}

private int choose(int n, int r) {
    long c = 1;
    for (int i = 1; i <= r; i++) c = c * (n - r + i) / i;   // after this step c == C(n - r + i, i): exact
    return (int) c;
}
```

**Complexity:** O((h + v) · v) time with this binomial, which is tiny for h, v ≤ 15. O(h + v) space.

**Trap:** When `h` reaches 0, only `'V'` is possible, so skip the count entirely (C(−1 + v, v) makes no sense). Build the binomial one factor at a time; the largest value, C(30, 15) ≈ 1.6·10⁸, fits in `int`, but the products in between need `long`. Test `k = 1` (all H first) and `k` = the total count (all V first).

</details>

<details><summary>Solution 22 · Number of Sets of K Non-Overlapping Line Segments</summary>

**Idea.** Write the segments' endpoints in order: `a₀ < b₀ ≤ a₁ < b₁ ≤ … ≤ aₖ₋₁ < bₖ₋₁`, all in `0 … n − 1`. Segments may share an endpoint, which is what the `≤` allows. Add `i` to both endpoints of segment `i`. Now all `2k` values are **strictly** increasing and lie in `0 … n + k − 2`, which has `n + k − 1` values. Every strictly increasing choice maps back to exactly one set of segments, so the answer is C(n + k − 1, 2k).

```java
public int numberOfSets(int n, int k) {
    final long MOD = 1_000_000_007L;
    int top = n + k - 1, pick = 2 * k;                       // the answer is C(n + k - 1, 2k)
    long[] fact = new long[top + 1];
    fact[0] = 1;
    for (int i = 1; i <= top; i++) fact[i] = fact[i - 1] * i % MOD;
    long denominator = fact[pick] * fact[top - pick] % MOD;
    return (int) (fact[top] * power(denominator, MOD - 2, MOD) % MOD);   // Fermat: dividing = multiplying by x^(p-2)
}

private long power(long base, long exp, long mod) {
    long result = 1 % mod;
    base %= mod;
    if (base < 0) base += mod;
    while (exp > 0) {
        if ((exp & 1) == 1) result = result * base % mod;
        base = base * base % mod;
        exp >>= 1;
    }
    return result;
}
```

**Complexity:** O(n + k + log MOD) time, O(n + k) space.

**Trap:** The shift is what turns "may touch" into "strictly apart". Without it, counting C(n, 2k) misses every set where two segments share a point. Divide with Fermat's inverse, not `/`: the factorials are already reduced mod 10⁹ + 7. Test `n = 4, k = 2` → 5, `n = 3, k = 1` → 3 and `n = 30, k = 7` → 796297179.

</details>

<details><summary>Solution 23 · Minimum Number of Swaps to Make the String Balanced</summary>

**Idea.** Match brackets as in Valid Parentheses, but the stack only ever holds `'['`, so a counter is enough. Count the `']'` that find nothing to match: call it `m`. Swapping the first unmatched `']'` with the last unmatched `'['` fixes two of them at once (`"]]][[["` → `"[]][]["` → balanced). So the answer is ⌈m / 2⌉.

```java
public int minSwaps(String s) {
    int open = 0, unmatched = 0;             // open = unmatched '[' so far: a stack that only needs its size
    for (char c : s.toCharArray()) {
        if (c == '[') open++;
        else if (open > 0) open--;           // this ']' matches an earlier '['
        else unmatched++;                    // a ']' with nothing to match
    }
    return (unmatched + 1) / 2;              // one swap fixes two unmatched ']'
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** It's ⌈m / 2⌉, not `m`: one swap turns two mismatches into matches. `(m + 1) / 2` rounds up in integer arithmetic. Test `"[]"` → 0, `"]["` → 1 and `"]]][[["` → 2.

</details>

<details><summary>Solution 24 · Maximum Number of Removable Characters</summary>

**Idea.** If `p` survives removing the first `k` indices, it also survives removing fewer, because fewer removals only leave more characters. So the answers go T … T F … F, and we binary search for the last T. Checking one `k` takes O(n): mark the removed positions, then run the two-pointer subsequence check.

```java
public int maximumRemovals(String s, String p, int[] removable) {
    int lo = 0;                          // removing 0 characters works: p starts as a subsequence
    int hi = removable.length + 1;       // a virtual "removing too many": certainly false
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (stillSubsequence(s, p, removable, mid)) lo = mid; else hi = mid;
    }
    return lo;                           // the largest k that still works
}

// Is p still a subsequence of s after removing the first k indices of `removable`?
private boolean stillSubsequence(String s, String p, int[] removable, int k) {
    boolean[] removed = new boolean[s.length()];
    for (int i = 0; i < k; i++) removed[removable[i]] = true;
    int j = 0;                                        // next character of p to match
    for (int i = 0; i < s.length() && j < p.length(); i++) {
        if (!removed[i] && s.charAt(i) == p.charAt(j)) j++;
    }
    return j == p.length();
}
```

**Complexity:** O((n + r) log r) time, with r = `removable.length`. O(n) space.

**Trap:** It's the mirror template: `ok(lo)` is true and `ok(hi)` false, and you return `lo`. `hi` must start at `removable.length + 1`, because removing **all** of them might still work. Rebuild `removed` from scratch for every `mid`. Test a case where nothing can be removed (answer 0) and one where everything can.

</details>

<details><summary>Solution 25 · Number of Substrings Containing All Three Characters</summary>

**Idea.** "Contains a, b and c" is Kind B: if `[l, r]` qualifies, so does every longer window containing it. For each right end `r`, shrink `l` while the window still has all three letters. When the loop stops, `l` is one past the last left end that worked, so the left ends `0, 1, …, l − 1` all give valid substrings ending at `r`. Add `l` for every `r`.

```java
public int numberOfSubstrings(String s) {
    int[] count = new int[3];                        // counts of 'a', 'b', 'c' in the window
    int total = 0;                                   // at most n(n+1)/2 ≈ 1.25·10^9: fits in int
    for (int l = 0, r = 0; r < s.length(); r++) {
        count[s.charAt(r) - 'a']++;
        while (count[0] > 0 && count[1] > 0 && count[2] > 0) {
            count[s.charAt(l++) - 'a']--;            // shrink while [l, r] still has all three
        }
        total += l;                                  // every left end 0 .. l-1 gives a valid substring ending at r
    }
    return total;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Add `l`, not `l + 1` and not `r − l + 1`. After shrinking, `[l, r]` is the first window that is **missing** a letter, so exactly `l` left ends work. If the window never had all three, `l` is still 0 and nothing is added. Test `"abc"` → 1 and `"aaacb"` → 3.

</details>
