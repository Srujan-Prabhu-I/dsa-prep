# Chapter 11 — Two Pointers & Sliding Windows

> **Part II** · Prerequisites: Ch 1–10 (especially Ch 2 §3 amortisation)
> **Problems:** 8 worked (1 ★) · 10 practice · 3 stretch

"Two pointers" and "sliding window" are usually taught as two separate tricks with templates to memorise. They're really **one idea**:

> Instead of examining every pair `(i, j)`, keep two indices that **only ever move in one direction**. Every move **discards a set of candidates you can prove are useless.**

The pointers together move at most 2n times, so the work drops from O(n²) to O(n) (the amortisation argument from Ch 2 §3). That half is free. The other half, *why the discarded candidates really are useless*, is the part you must be able to prove, because it's also how you notice when the technique **doesn't** apply.

---

## 1. Attempt first ★

> **[Two Sum II – Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) (15 minutes).** `numbers` is sorted ascending. Return the 1-indexed positions of the two numbers that add up to `target`, using O(1) extra space. `[2, 7, 11, 15], target = 9` → `[1, 2]`.
>
> The hash map from Ch 7 solves it, but uses O(n) space. Find something better.

---

## 2. Opposite ends: eliminate a row or a column

### Worked P1a · [Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

Picture every candidate pair `(i, j)` with `i < j` as a cell in a triangular grid. Start with the pointers at the two extremes, `l = 0` and `r = n − 1`, and compare `numbers[l] + numbers[r]` with the target:

* **Sum too big:** `numbers[r]` paired with *any* remaining partner `numbers[l′]`, `l ≤ l′ < r`, is at least as big, because the array is sorted. So **no remaining pair uses `r`**: discard it with `r--`. That's a whole column of the grid gone in one step.
* **Sum too small:** by the mirror argument, no remaining pair uses `l`, so `l++`. That's a whole row gone.

> **Invariant:** if an answer exists, both of its indices lie in `[l, r]`.

Each step keeps the invariant and shrinks `[l, r]` by one, so after at most n − 1 steps the answer is found (or proven absent). That's a *dominance* argument (Appendix D §7), discarding an index that can't take part in any future answer, applied over and over.

```java
public int[] twoSum(int[] numbers, int target) {
    int l = 0, r = numbers.length - 1;
    while (l < r) {
        int sum = numbers[l] + numbers[r];
        if (sum == target) return new int[] {l + 1, r + 1};   // 1-indexed, as the problem asks
        if (sum > target) r--;      // numbers[r] is too big even with the smallest remaining partner
        else l++;                   // numbers[l] is too small even with the largest remaining partner
    }
    return new int[0];              // unreachable: an answer is guaranteed
}
```

O(n) time, O(1) space. **The proof used "sorted" in both branches.** On unsorted input, neither discard is justified, which is exactly why the hash map exists.

### Worked P1b · [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)

> `height[i]` is a vertical line at position `i`. Choose two lines that, with the x-axis, hold the most water: area = `min(height[l], height[r]) · (r − l)`.

This array **isn't sorted**, yet two pointers still work, because the elimination argument rests on a different fact. Start at the widest pair `(0, n − 1)`. Suppose `height[l] ≤ height[r]`. Consider any other container that uses line `l` with a closer partner `r′ < r`:
* its width `r′ − l` is **smaller**, and
* its height `min(height[l], height[r′])` is **at most `height[l]`**.

So its area is at most the area we just measured. **Line `l` can never do better**, and we discard it. The symmetric argument discards `r` when it's the shorter one.

```java
public int maxArea(int[] height) {
    int l = 0, r = height.length - 1, best = 0;
    while (l < r) {
        best = Math.max(best, Math.min(height[l], height[r]) * (r - l));   // ≤ 10^4 · 10^5: fits in int
        if (height[l] < height[r]) l++;      // the shorter line can't beat this area with any closer partner
        else r--;
    }
    return best;
}
```

**What generalises:** two pointers need an *elimination argument*, and sortedness is just one way to get one. Here the argument is "the shorter side caps the height, and the width only shrinks".

---

## 3. Fix one, two-pointer the rest

### Worked P2 · [3Sum](https://leetcode.com/problems/3sum/)

> Return every distinct triple `[a, b, c]` from the array with `a + b + c = 0`.

The brute force tries all triples: O(n³). **Fix the first element.** What's left is "find pairs summing to `−a[i]`" in the rest of the array, which after sorting is Two Sum II. Total O(n²). **Distinct** triples come from the duplicate-skip idea of Ch 6: skip a value already used in the same role.

```java
public List<List<Integer>> threeSum(int[] nums) {
    int[] a = nums.clone();
    Arrays.sort(a);
    List<List<Integer>> result = new ArrayList<>();
    for (int i = 0; i < a.length - 2; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;   // the same first value would produce the same triples
        if (a[i] > 0) break;                       // sorted: all three values would be positive
        int l = i + 1, r = a.length - 1;
        while (l < r) {
            int sum = a[i] + a[l] + a[r];
            if (sum < 0) l++;
            else if (sum > 0) r--;
            else {
                result.add(List.of(a[i], a[l], a[r]));
                l++;
                r--;
                while (l < r && a[l] == a[l - 1]) l++;   // skip repeats of the second value
            }
        }
    }
    return result;
}
```

After a match, skipping repeats of the *second* value is enough. If `a[r]` also repeats, the new sum is then larger than 0 (a bigger second value with the same third value), so `r` moves on without recording anything.

**k-Sum in general:** fix k − 2 elements with nested loops (or recursion, Ch 6), and two-pointer the last two. That's O(n^(k−1)). 4Sum in the stretch set is k = 4. Use `long` for the sums.

---

## 4. Same direction: the reader and the writer

When you filter an array in place, use two pointers moving the **same** way: a **reader** that visits every element, and a **writer** that marks the end of the output kept so far. You met this in Ch 5 (String Compression).

### Worked P3 · [Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)

> In a sorted array, keep each value **at most twice**, in place. Return the new length.

```java
public int removeDuplicates(int[] nums) {
    int write = 0;              // nums[0, write) is the output so far: sorted, each value at most twice
    for (int x : nums) {
        if (write < 2 || x != nums[write - 2]) nums[write++] = x;
    }
    return write;
}
```

**Why comparing with `nums[write − 2]` is enough:** the output is sorted and `x` is at least everything in it. So `x == nums[write − 2]` means the last two kept values are both `x` already, and a third copy would break the rule. Change the 2 to k to allow k copies. The writer never overtakes the reader (`write ≤` the number of elements read), so nothing unread is ever overwritten.

---

## 5. Sliding windows: the property that makes them work

A **window** is a contiguous range `[l, r]`. Many problems ask for the longest or shortest window satisfying some condition, or for how many windows satisfy it. Checking every window costs O(n²) (or O(n³) if each check is O(n)). A sliding window does it in O(n), but **only when the condition has the right monotonicity**:

> **Kind A: shrinking keeps it valid.** If `[l, r]` is valid, so is every window inside it. (Example: "no repeated characters", "at most k distinct values", "sum ≤ S with non-negative values".)
>
> Then for each right end `r`, the valid left ends form a **range `[L(r), r]`**, and **`L(r)` never decreases** as `r` grows. The reason: if `[l, r + 1]` is valid, its sub-window `[l, r]` is valid too, so `L(r) ≤ L(r + 1)`.

> **Kind B: growing keeps it valid.** If `[l, r]` is valid, so is every window containing it. (Example: "sum ≥ S with positive values", "contains every character of t".)
>
> Then for each `r`, the valid left ends form a range `[0, L(r)]`, and again `L(r)` never decreases.

In both kinds, **the left end only ever moves right**. That's the elimination argument: a left end that's been passed can never be useful for any later right end. So both pointers move forward, and the total work is O(n). This gives two templates:

```java
// Kind A: the LONGEST valid window. Grow r; shrink l until the window is valid again.
for (int l = 0, r = 0; r < n; r++) {
    add(a[r]);
    while (!valid()) remove(a[l++]);
    best = Math.max(best, r - l + 1);
}

// Kind B: the SHORTEST valid window. Grow r; while valid, record and shrink.
for (int l = 0, r = 0; r < n; r++) {
    add(a[r]);
    while (valid()) {
        best = Math.min(best, r - l + 1);
        remove(a[l++]);
    }
}
```

`add`, `remove` and `valid` must each be **O(1)**: a running sum, a count array, or a counter of how many requirements are still unmet. If the window needs its maximum or median, that's no longer O(1). See §8.

### Worked P4 · [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

> Return the length of the longest substring with no repeated character.

"No repeats" is Kind A: a sub-window of a repeat-free window is repeat-free. Keep a count per character. When adding `s[r]` creates a repeat, shrink from the left until that one character's count is back to 1:

```java
public int lengthOfLongestSubstring(String s) {
    int[] count = new int[128];               // ASCII
    int best = 0;
    for (int l = 0, r = 0; r < s.length(); r++) {
        char c = s.charAt(r);
        count[c]++;
        while (count[c] > 1) count[s.charAt(l++)]--;   // only c can be repeated, so shrink until it isn't
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

(A variant stores each character's **last index** and jumps `l` straight past the earlier occurrence. It's the same idea with a different bookkeeping.)

### Worked P5a · [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)

> Given **positive** integers and a `target`, return the length of the shortest subarray with sum ≥ target, or 0 if there is none.

With positive values, "sum ≥ target" is Kind B: growing a window only increases its sum.

```java
public int minSubArrayLen(int target, int[] nums) {
    int best = Integer.MAX_VALUE, sum = 0;
    for (int l = 0, r = 0; r < nums.length; r++) {
        sum += nums[r];
        while (sum >= target) {               // valid: record it, then try a shorter one
            best = Math.min(best, r - l + 1);
            sum -= nums[l++];
        }
    }
    return best == Integer.MAX_VALUE ? 0 : best;
}
```

**The proof used "positive"** to know that growing only raises the sum. With negatives, `[1, −1]` with target 0 breaks the window (Ch 8 §2), and you need prefix sums with a monotonic deque (Ch 12).

### Worked P5b · [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

> Return the shortest substring of `s` that contains every character of `t`, counting multiplicity. `s = "ADOBECODEBANC", t = "ABC"` → `"BANC"`.

"Contains all of `t`" is Kind B. What makes `valid()` O(1) is a single counter:

> `need[c]` = (copies of `c` in `t`) − (copies of `c` in the window). It's positive while `c` is still needed, and negative when the window has spare copies.
> `missing` = how many characters of `t` (with multiplicity) the window still lacks. The window is valid exactly when `missing == 0`.

```java
public String minWindow(String s, String t) {
    int[] need = new int[128];
    for (int i = 0; i < t.length(); i++) need[t.charAt(i)]++;
    int missing = t.length();
    int bestStart = 0, bestLen = Integer.MAX_VALUE;
    for (int l = 0, r = 0; r < s.length(); r++) {
        if (need[s.charAt(r)]-- > 0) missing--;          // s[r] filled a real need
        while (missing == 0) {                            // the window covers t: record, then shrink
            if (r - l + 1 < bestLen) { bestLen = r - l + 1; bestStart = l; }
            if (++need[s.charAt(l++)] > 0) missing++;    // dropping s[l] re-opened a need
        }
    }
    return bestLen == Integer.MAX_VALUE ? "" : s.substring(bestStart, bestStart + bestLen);
}
```

O(|s| + |t|). Each character changes `missing` only when it crosses the boundary between "needed" and "spare", and that's what keeps every step O(1).

**The trace** on `s = "ADOBECODEBANC"`, `t = "ABC"` (only the steps where something happens):

```text
r   s[r]  effect                               missing   window and action
0   A     fills a need                         2
3   B     fills a need                         1
5   C     fills a need                         0         [0,5] "ADOBEC" valid: best = ADOBEC (6)
                                                         drop A: a need reopens → missing 1, l = 1
9   B     spare copy (B is no longer needed)   1
10  A     fills the reopened need              0         [1,10] valid, shrink: drop D, O, B (spare), E, all
                                                         still valid … [5,10] "CODEBA" (6), not shorter
                                                         drop C: a need reopens → missing 1, l = 6
12  C     fills it                             0         shrink [6,12] → [9,12] "BANC" (4): new best
                                                         drop B: reopens → missing 1, l = 10
end                                                      answer "BANC"
```

Notice the B at index 9: when it arrives, the window already holds a B (from index 3), so `need[B]` goes from 0 to −1, a spare copy, and `missing` doesn't change. Later, dropping the B at index 3 only brings `need[B]` back to 0, so the window stays valid and keeps shrinking.

---

## 6. Counting windows, and "exactly k"

For Kind A conditions, once `l` is positioned for a given `r`, **every** window `[l′, r]` with `l ≤ l′ ≤ r` is valid. So `r − l + 1` valid windows end at `r`. Adding that up over all `r` counts every valid window in O(n).

"**Exactly** k" conditions are *not* Kind A. A window with exactly k distinct values can have a sub-window with fewer. The fix is a subtraction:

> windows with **exactly** k = windows with **at most** k − windows with **at most** k − 1.

Each "at most" count *is* Kind A.

### Worked P6 · [Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/)

> Count the subarrays containing exactly `k` distinct values (values in `[1, n]`).

```java
public int subarraysWithKDistinct(int[] nums, int k) {
    return atMostDistinct(nums, k) - atMostDistinct(nums, k - 1);
}

// The number of subarrays with at most k distinct values (Kind A, so count r - l + 1 per r).
private int atMostDistinct(int[] nums, int k) {
    int[] count = new int[nums.length + 1];       // values are in [1, n]
    int distinct = 0, total = 0;
    for (int l = 0, r = 0; r < nums.length; r++) {
        if (count[nums[r]]++ == 0) distinct++;
        while (distinct > k) {
            if (--count[nums[l++]] == 0) distinct--;
        }
        total += r - l + 1;                       // every window [l', r] with l <= l' <= r is valid
    }
    return total;
}
```

`total` is at most n(n+1)/2 = 2·10⁸ for n = 2·10⁴, which fits in `int`. For larger n, use `long`. The same "exactly = atMost(k) − atMost(k − 1)" trick works for any condition where "at most k" is Kind A: exactly k odd numbers, sum exactly k with non-negative values, and so on.

---

## 7. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| **Fixed** window length k | Add `a[r]` and remove `a[r − k]` each step. No validity loop (Permutation in String) |
| Window that **wraps** around a circular array | Iterate over 2n indices, or use the complement: total minus a middle window |
| "Fewest elements removed from both ends" | The complement: the *longest middle window* with sum = total − x (Minimum Operations to Reduce X to Zero) |
| Window **maximum / minimum** | A monotonic deque (Ch 12) |
| Window **median** | Two heaps or ordered sets with lazy deletion (Ch 15) |
| Negative numbers, sum = k | Prefix sums + hash map (Ch 8) |
| Negative numbers, shortest sum ≥ k | Prefix sums + monotonic deque (Ch 12) |

---

## 8. Where two pointers break

| Situation | Why | Instead |
| :--- | :--- | :--- |
| **Negative values** with a sum condition | Growing a window can *lower* its sum, so neither Kind A nor Kind B holds (`[1, −1], k = 0`, Ch 8 §2) | Prefix + hash (Ch 8), prefix + deque (Ch 12) |
| "Exactly k" | Not closed under shrinking | atMost(k) − atMost(k − 1) (§6) |
| A window statistic that isn't O(1) to update | Max, min, median, "k-th largest" | Deque (Ch 12), heaps / ordered sets (Ch 15) |
| A pair problem on **unsorted** data with no elimination argument | Discarding `l` or `r` isn't justified | Sort first (if indices don't matter), or hash (Ch 7) |
| Subsequences (not contiguous) | Windows are contiguous by definition | DP (Ch 27, 29) or greedy |

**The one-question test.** Before writing any window, ask: *"If `[l, r]` is valid, is `[l + 1, r]` valid?"* (Kind A), or *"is `[l, r + 1]` valid?"* (Kind B). If you can't answer yes to one of them with a reason, the window will be wrong on some input.

---

## 9. Recognition

**Signals:**
* **Sorted** input, and a question about pairs or triples with a sum or difference.
* "**Longest / shortest contiguous** subarray or substring such that …", where the condition is Kind A or Kind B.
* "**Count** the subarrays such that …", with a Kind A condition, or "exactly" (subtract two "at most" counts).
* In-place filtering or compaction (reader/writer).
* Two sorted sequences to merge or compare.

**False friends:**
* "Subarray sum = k" with **negatives**: prefix sums (Ch 8).
* "Longest **subsequence**": not contiguous, so DP.
* Maximum in every window: a deque (Ch 12), not a plain window.

---

## 10. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Using a window when values can be negative | Check Kind A / Kind B first (§8) |
| Recording a Kind B answer *after* shrinking | Record inside the `while (valid())` loop, before removing |
| Recounting the whole window to test validity (O(n) per step) | Maintain counts or a `missing` counter incrementally |
| Skipping duplicates in 3Sum before recording the match | Record first, then skip |
| `l` passing `r` in a fixed-pattern loop | For Kind A the window can become empty (`l = r + 1`); make sure `valid()` handles that |
| `int` counts of windows when n is large | `long` |
| `Map<Character, Integer>` for ASCII windows | `int[128]` |

---

## 11. Practice

1. **[Move Zeroes](https://leetcode.com/problems/move-zeroes/)** *(Easy)*
2. **[Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/)** *(Easy)*
3. **[3Sum Closest](https://leetcode.com/problems/3sum-closest/)** *(Medium)*
4. **[Permutation in String](https://leetcode.com/problems/permutation-in-string/)** *(Medium)*
5. **[Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/)** *(Medium)*
6. **[Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)** *(Medium)*
7. **[Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/)** *(Medium)*
8. **[Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/)** *(Medium)*
9. **[Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)** *(Hard)*
10. **[Count Subarrays Where Max Element Appears at Least K Times](https://leetcode.com/problems/count-subarrays-where-max-element-appears-at-least-k-times/)** *(Medium)*

**Stretch:** **[4Sum](https://leetcode.com/problems/4sum/)** *(Medium)* · **[Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/)** *(Hard)* · **[Count Subarrays With Fixed Bounds](https://leetcode.com/problems/count-subarrays-with-fixed-bounds/)** *(Hard)*

<details><summary>Nudges</summary>

1. Move Zeroes: reader/writer. Write the non-zeros, then fill the rest with zeros. Or swap as you go.
2. Squares: the largest square is at one of the two ends. Fill the output from the back.
3. 3Sum Closest: 3Sum without the duplicate handling; track the closest sum seen so far.
4. Permutation in String: a fixed window of length |s1|; compare 26 counts, or maintain a "matching letters" counter.
5. Max Ones III: Kind A, "at most k zeros in the window".
6. Char Replacement: valid ⟺ `length − maxCount ≤ k`. Why does it still work if `maxCount` is never decreased when the window shrinks?
7. Product < K: Kind A with positive values. Count `r − l + 1` per `r`. When k ≤ 1 the answer is 0.
8. Reduce X: removing from both ends = keeping a middle window. Find the longest window with sum = total − x. Values are positive.
9. Rain Water: the water above i is `min(maxLeft, maxRight) − height[i]`. With two pointers, the side with the smaller maximum is already decided.
10. Max ≥ k Times: let M be the global maximum. Kind B ("contains M at least k times"): for each r, every l ≤ L(r) works. Use `long`.
11. Stretch, 4Sum: fix two indices, two-pointer the rest, skip duplicates at every level, and use `long` sums.
12. Stretch, Concatenation: all the words have the same length w. Run w separate windows, one per starting offset, each stepping by whole words.
13. Stretch, Fixed Bounds: for each r, track the last positions of minK, of maxK, and of any out-of-range value. The count for r is `max(0, min(lastMin, lastMax) − lastBad)`.
</details>

<details><summary>Key</summary>

Move Zeroes → P3 · Squares → P1 (fill from both ends) · 3Sum Closest → P2 · Permutation in String → fixed window · Max Ones III → P4 · Char Replacement → P4 (a stale max is safe because the answer only grows) · Product < K → P6 counting · Reduce X → complement + P4 · Rain Water → P1 with a two-sided max invariant · Max ≥ k Times → P6 (Kind B counting) · 4Sum → P2 as k-sum · Concatenation → P4 with word-sized strides · Fixed Bounds → P6 tracking last positions
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Move Zeroes</summary>

**Idea.** Reader and writer (P3). The reader visits every element; the writer copies each non-zero to the front, keeping their order. When the reader is done, everything from the writer to the end must be zeros, so fill it in.

```java
public void moveZeroes(int[] nums) {
    int write = 0;                               // nums[0, write) holds the non-zeros so far, in order
    for (int x : nums) {
        if (x != 0) nums[write++] = x;
    }
    while (write < nums.length) nums[write++] = 0;   // everything after them is zero
}
```

**Complexity:** O(n) time, O(1) extra space.

**Trap:** The writer never overtakes the reader, so no unread value is overwritten. Don't forget the second loop: without it, the old values stay at the end. Test `[0]` and an array with no zeros.

</details>

<details><summary>Solution 2 · Squares of a Sorted Array</summary>

**Idea.** In a sorted array the biggest square is at one of the two ends: either the most negative value or the most positive one. So put pointers at both ends, take the bigger square, and fill the output from the back. Each step discards one end for good, as in P1a.

```java
public int[] sortedSquares(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    int l = 0, r = n - 1;
    for (int k = n - 1; k >= 0; k--) {           // fill from the back: biggest square first
        int left = nums[l] * nums[l], right = nums[r] * nums[r];
        if (left > right) {                      // the biggest square is at one of the two ends
            result[k] = left;
            l++;
        } else {
            result[k] = right;
            r--;
        }
    }
    return result;
}
```

**Complexity:** O(n) time, O(n) for the output.

**Trap:** Fill from the **back**: the smallest square is somewhere in the middle, so you can't know it first. Test all-negative input (`[-3, -2, -1]` → `[1, 4, 9]`) and a single element.

</details>

<details><summary>Solution 3 · 3Sum Closest</summary>

**Idea.** P2 without the duplicate handling. Sort, fix the first element, and two-pointer the other two. If the sum is too small, the only way to get closer is a bigger value, so `l++`; if it's too big, `r--`. The elimination argument is the same as in Two Sum II. Keep the closest sum seen along the way.

```java
public int threeSumClosest(int[] nums, int target) {
    int[] a = nums.clone();
    Arrays.sort(a);
    int best = a[0] + a[1] + a[2];               // a real sum to start from
    for (int i = 0; i < a.length - 2; i++) {
        int l = i + 1, r = a.length - 1;
        while (l < r) {
            int sum = a[i] + a[l] + a[r];
            if (Math.abs(sum - target) < Math.abs(best - target)) best = sum;
            if (sum == target) return sum;       // can't get closer than exact
            if (sum < target) l++;               // too small: only a bigger a[l] can help
            else r--;                            // too big: only a smaller a[r] can help
        }
    }
    return best;
}
```

**Complexity:** O(n²) time, O(n) for the sorted copy.

**Trap:** Start `best` at a real sum (the first three elements), not at `Integer.MAX_VALUE`: `best − target` would overflow. Return straight away on an exact match. Test the smallest input `[0, 0, 0]`.

</details>

<details><summary>Solution 4 · Permutation in String</summary>

**Idea.** A permutation of `s1` is a window of `s2` with exactly the same letter counts, and its length is fixed at `|s1|`. Slide a window of that length: add the new right character, remove the one that just left, and compare the two `int[26]` count arrays.

```java
public boolean checkInclusion(String s1, String s2) {
    int k = s1.length();
    if (k > s2.length()) return false;
    int[] need = new int[26], window = new int[26];
    for (int i = 0; i < k; i++) need[s1.charAt(i) - 'a']++;
    for (int r = 0; r < s2.length(); r++) {
        window[s2.charAt(r) - 'a']++;                       // the new right end comes in
        if (r >= k) window[s2.charAt(r - k) - 'a']--;       // the old left end leaves: length stays k
        if (r >= k - 1 && Arrays.equals(window, need)) return true;
    }
    return false;
}
```

**Complexity:** O(26 · |s2|) time, O(1) space. (Keeping a counter of how many of the 26 letters match makes each step O(1), but 26 is a constant.)

**Trap:** Only compare once the window is full (`r >= k − 1`). If `s1` is longer than `s2`, the answer is `false`; return it before sliding. Test `s1 == s2`.

</details>

<details><summary>Solution 5 · Max Consecutive Ones III</summary>

**Idea.** Flipping at most k zeros means: find the longest window with **at most k zeros** in it. That's Kind A, because a shorter window has no more zeros. Grow `r`, count the zeros, and shrink from the left while there are more than k.

```java
public int longestOnes(int[] nums, int k) {
    int zeros = 0, best = 0;                     // zeros = zeros inside the window [l, r]
    for (int l = 0, r = 0; r < nums.length; r++) {
        if (nums[r] == 0) zeros++;
        while (zeros > k) {                      // too many flips needed: shrink from the left
            if (nums[l++] == 0) zeros--;
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** With `k = 0` the answer is the longest run of 1s, and the window can become empty (`l = r + 1`, length 0); the code handles that. Test all zeros with `k = 0` (answer 0).

</details>

<details><summary>Solution 6 · Longest Repeating Character Replacement</summary>

**Idea.** A window can be made into one letter with at most k changes exactly when `length − (count of its most common letter) ≤ k`. That's Kind A, so P4's shape works. The twist: `maxCount` is never lowered when the window shrinks. A stale `maxCount` can only let a window that's too long survive, never record a length we haven't really reached: the recorded length only grows when `maxCount` grows, and that happens on a real, valid window.

```java
public int characterReplacement(String s, int k) {
    int[] count = new int[26];
    int maxCount = 0, best = 0;                  // maxCount: most copies of one letter in any window so far
    for (int l = 0, r = 0; r < s.length(); r++) {
        maxCount = Math.max(maxCount, ++count[s.charAt(r) - 'A']);
        while (r - l + 1 - maxCount > k) {       // more than k letters would need changing: shrink
            count[s.charAt(l++) - 'A']--;        // maxCount is not lowered on purpose (see the Idea)
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

**Complexity:** O(n) time, O(1) space (26 counters).

**Trap:** Recomputing the true maximum over 26 letters on every shrink is also correct (O(26 · n)); not lowering it is the faster trick, but you must be able to explain why it's safe. Letters are uppercase, so index with `− 'A'`, not `− 'a'`. Test `k = 0` and a string of one letter.

</details>

<details><summary>Solution 7 · Subarray Product Less Than K</summary>

**Idea.** With positive values, "product < k" is Kind A: a shorter window has a smaller or equal product. So for each `r`, shrink until the product is below k, and then every window `[l′, r]` with `l ≤ l′ ≤ r` is valid: add `r − l + 1` (P6's counting).

```java
public int numSubarrayProductLessThanK(int[] nums, int k) {
    if (k <= 1) return 0;                        // every product is >= 1, so none is < k
    int product = 1, count = 0;
    for (int l = 0, r = 0; r < nums.length; r++) {
        product *= nums[r];                      // < k · 1000 <= 10^9: fits in int
        while (product >= k) product /= nums[l++];
        count += r - l + 1;                      // every window [l', r] with l <= l' <= r is valid
    }
    return count;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** When `k ≤ 1`, no product (each at least 1) is below k. Return 0 first: otherwise the shrink loop empties the window, divides past `r`, and runs off the end. The product stays below `k · 1000` ≤ 10⁹ before shrinking, so `int` is fine here.

</details>

<details><summary>Solution 8 · Minimum Operations to Reduce X to Zero</summary>

**Idea.** Removing from both ends leaves a contiguous middle part. Removing elements that add up to `x` is the same as keeping a middle window that adds up to `total − x`. Fewest removals = **longest** such window. The values are positive, so "sum ≤ target" is Kind A: grow `r`, shrink while the sum is too big, and record the length whenever the sum is exactly the target.

```java
public int minOperations(int[] nums, int x) {
    int total = 0;
    for (int v : nums) total += v;               // <= 10^5 · 10^4 = 10^9: fits in int
    int target = total - x;                      // keep a middle window with this sum
    if (target < 0) return -1;                   // even removing everything isn't enough
    int longest = -1, sum = 0;
    for (int l = 0, r = 0; r < nums.length; r++) {
        sum += nums[r];
        while (sum > target) sum -= nums[l++];   // positive values: shrink until sum <= target
        if (sum == target) longest = Math.max(longest, r - l + 1);   // may be the empty window
    }
    return longest == -1 ? -1 : nums.length - longest;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** If `x > total`, the target is negative: return −1. If `x == total`, the target is 0 and the empty window (length 0) is the answer, so you remove everything. The shrink loop reaches the empty window by itself because the values are positive. Test `[5]` with `x = 5` → 1.

</details>

<details><summary>Solution 9 · Trapping Rain Water</summary>

**Idea.** The water above bar `i` is `min(tallest on its left, tallest on its right) − height[i]`. With pointers at both ends, keep `leftMax` and `rightMax`, the tallest bars passed on each side. If `height[l] < height[r]`, the right side already has a bar taller than `height[l]`, and (by how the pointers moved) taller than `leftMax` too. So the smaller of the two maxima for `l` is `leftMax`, which is already known: settle `l` and move on. Mirror that for `r`.

```java
public int trap(int[] height) {
    int l = 0, r = height.length - 1;
    int leftMax = 0, rightMax = 0, water = 0;    // tallest bar passed so far on each side
    while (l < r) {
        if (height[l] < height[r]) {             // the right side has a taller bar: l's level is leftMax
            leftMax = Math.max(leftMax, height[l]);
            water += leftMax - height[l];
            l++;
        } else {                                 // the left side has a bar at least as tall: r's level is rightMax
            rightMax = Math.max(rightMax, height[r]);
            water += rightMax - height[r];
            r--;
        }
    }
    return water;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Update `leftMax` **before** adding `leftMax − height[l]`, so the amount is never negative (a bar taller than everything before it holds 0 water). The total stays under 2·10⁴ × 10⁵ = 2·10⁹, just inside `int`. Test a single bar, a strictly increasing array (0) and a valley `[5, 0, 5]` (5).

</details>

<details><summary>Solution 10 · Count Subarrays Where Max Element Appears at Least K Times</summary>

**Idea.** Let `max` be the largest value in the whole array; it's the maximum of any subarray that contains it. "Contains `max` at least k times" is Kind B: a longer window has at least as many copies. For each `r`, shrink while the window is still valid. Afterwards `l` is the first left end that fails, so the left ends `0 … l − 1` all work: add `l`.

```java
public long countSubarrays(int[] nums, int k) {
    int max = 0;
    for (int x : nums) max = Math.max(max, x);
    long total = 0;                              // up to n(n + 1)/2 ≈ 5·10^9: long
    int seen = 0;                                // copies of max in the window [l, r]
    for (int l = 0, r = 0; r < nums.length; r++) {
        if (nums[r] == max) seen++;
        while (seen >= k) {                      // still valid: shrink until it isn't
            if (nums[l++] == max) seen--;
        }
        total += l;                              // left ends 0..l-1 all give a valid window ending at r
    }
    return total;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The count can reach n(n + 1)/2 ≈ 5·10⁹ for n = 10⁵, which is past `int`, so `total` is `long` (and so is the return type). Add `l`, not `r − l + 1`: in Kind B the valid left ends are the ones **before** `l`. Test `k` larger than the number of copies (answer 0).

</details>

<details><summary>Solution Stretch 1 · 4Sum</summary>

**Idea.** P2 as k-sum with k = 4. Sort, fix the first two values with two loops, and two-pointer the last two. Distinct quadruples come from skipping a value already used in the same role: the first value, the second value, and (after a match) the third value.

```java
public List<List<Integer>> fourSum(int[] nums, int target) {
    int[] a = nums.clone();
    Arrays.sort(a);
    int n = a.length;
    List<List<Integer>> result = new ArrayList<>();
    for (int i = 0; i < n - 3; i++) {
        if (i > 0 && a[i] == a[i - 1]) continue;              // same first value: same quadruples
        for (int j = i + 1; j < n - 2; j++) {
            if (j > i + 1 && a[j] == a[j - 1]) continue;      // same second value
            int l = j + 1, r = n - 1;
            while (l < r) {
                long sum = (long) a[i] + a[j] + a[l] + a[r];  // four values up to 10^9: long
                if (sum < target) l++;
                else if (sum > target) r--;
                else {
                    result.add(List.of(a[i], a[j], a[l], a[r]));
                    l++;
                    r--;
                    while (l < r && a[l] == a[l - 1]) l++;    // skip repeats of the third value
                }
            }
        }
    }
    return result;
}
```

**Complexity:** O(n³) time, O(n) for the sorted copy.

**Trap:** Four values up to 10⁹ add up past `int`: cast to `long` **before** the first `+`. `[1000000000, 1000000000, 1000000000, 1000000000]` with target −294967296 must return `[]`; with an `int` sum it wraps around and wrongly matches. Skip the second value only when `j > i + 1`, or you lose quadruples like `[2, 2, 2, 2]`.

</details>

<details><summary>Solution Stretch 2 · Substring with Concatenation of All Words</summary>

**Idea.** Every word has the same length `w`, so a match is made of whole words that start at the same offset modulo `w`. Run `w` separate windows, one per starting offset, each stepping one whole word at a time. Inside one offset it's P4: add the next word, and while some word appears more often than in `words`, drop words from the left. A word that isn't in `words` at all breaks every window through it, so restart after it. The window is a match when it holds exactly `words.length` words.

```java
public List<Integer> findSubstring(String s, String[] words) {
    int w = words[0].length(), total = words.length;
    Map<String, Integer> need = new HashMap<>();
    for (String word : words) need.merge(word, 1, Integer::sum);
    List<Integer> result = new ArrayList<>();
    for (int offset = 0; offset < w; offset++) {               // one window per starting offset
        Map<String, Integer> window = new HashMap<>();
        int used = 0;                                          // words currently in the window
        for (int l = offset, r = offset; r + w <= s.length(); r += w) {
            String word = s.substring(r, r + w);
            if (!need.containsKey(word)) {                     // can't be in any match: restart after it
                window.clear();
                used = 0;
                l = r + w;
                continue;
            }
            window.merge(word, 1, Integer::sum);
            used++;
            while (window.get(word) > need.get(word)) {        // one copy too many: drop whole words from the left
                window.merge(s.substring(l, l + w), -1, Integer::sum);
                used--;
                l += w;
            }
            if (used == total) result.add(l);                  // the window holds exactly the words
        }
    }
    return result;
}
```

**Complexity:** O(|s| · w) time: w offsets, each cutting about |s| / w words of length w. O(number of words) space for the maps.

**Trap:** `words` can contain duplicates (`["word", "good", "best", "word"]`), so compare **counts**, not a set. Stepping one character at a time instead of one word at a time is the slow O(|s| · total length) brute force. Test `s` shorter than all the words together (empty result).

</details>

<details><summary>Solution Stretch 3 · Count Subarrays With Fixed Bounds</summary>

**Idea.** P6-style counting by right end. A window ending at `r` is good when it contains a `minK`, contains a `maxK`, and contains nothing outside `[minK, maxK]`. So track three positions: the latest `minK`, the latest `maxK`, and the latest out-of-range value. The left end must come after `lastBad` and at or before both `lastMin` and `lastMax`, which gives `min(lastMin, lastMax) − lastBad` choices, or 0 if that's negative.

```java
public long countSubarrays(int[] nums, int minK, int maxK) {
    long total = 0;                                   // up to n(n + 1)/2 ≈ 5·10^9: long
    int lastMin = -1, lastMax = -1, lastBad = -1;     // latest index of minK, of maxK, of an out-of-range value
    for (int r = 0; r < nums.length; r++) {
        if (nums[r] < minK || nums[r] > maxK) lastBad = r;
        if (nums[r] == minK) lastMin = r;
        if (nums[r] == maxK) lastMax = r;
        // good left ends: after lastBad, and at or before both lastMin and lastMax
        total += Math.max(0, Math.min(lastMin, lastMax) - lastBad);
    }
    return total;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The count can reach n(n + 1)/2 ≈ 5·10⁹ for n = 10⁵, so use `long`. When `minK == maxK`, one value updates both `lastMin` and `lastMax`, and that's correct: `[1, 1, 1, 1]` with bounds 1, 1 → 10. Start all three positions at −1.

</details>

---

## 12. Self-test

<details><summary>1. In Two Sum II, why can r be discarded when the sum is too big?</summary>

Every remaining partner `numbers[l′]` (with `l ≤ l′ < r`) is at least `numbers[l]`, because the array is sorted, so every remaining pair with `r` is also too big.
</details>

<details><summary>2. State the property that makes a "longest valid window" algorithm correct.</summary>

Kind A: if `[l, r]` is valid then every sub-window is valid. So the smallest valid left end `L(r)` never decreases as `r` grows, and `l` only needs to move forward.
</details>

<details><summary>3. Why doesn't "subarray sum ≥ target" work with a window when values can be negative?</summary>

Adding an element can lower the sum, so growing a window doesn't preserve validity. Neither Kind A nor Kind B holds, and moving `l` forward can skip the answer.
</details>

<details><summary>4. Why is "exactly k distinct" computed as atMost(k) − atMost(k − 1)?</summary>

"Exactly k" isn't closed under shrinking, but "at most k" is (Kind A). The windows with exactly k distinct values are exactly those with at most k, minus those with at most k − 1.
</details>

<details><summary>5. In Container With Most Water, why move the shorter line?</summary>

Any container using the shorter line with a closer partner has a smaller width and a height capped by that shorter line, so it can't beat the area just measured.
</details>

---

## 13. Exit gate

Move on when you can:

* prove the elimination step for Two Sum II and Container With Most Water out loud;
* classify any window condition as Kind A, Kind B or neither, with a one-line reason;
* write the two window templates, Minimum Window Substring and the atMost-difference count from blank files in under 10 minutes each;
* name the replacement technique for each failure case in §8;
* solve 8 of the 10 practice problems.
