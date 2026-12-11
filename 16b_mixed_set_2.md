# Mixed Set II — after Chapter 16

> 30 problems, unlabeled, drawn from Ch 1–16

This set is where you find out whether you can **choose** a technique, not just apply one you've been told to use. The problems are deliberately in random order. Nothing here tells you which chapter a problem belongs to, and several look like one chapter but belong to another.

## How to work this set

For each problem, **before writing code**, spend 3–5 minutes and write down:

1. **Restate + budget:** the object being chosen, the constraint, and the target complexity (Appendix C §2, Steps 1–2).
2. **The bottleneck** of the brute force, named as one of the five kinds (Appendix C §2, Step 5).
3. **Your top two candidate techniques**, each with the **structural reason** it might apply: "monotone feasibility", "dominance", "pair of prefixes", "sort by end", and so on.
4. **The one-sentence proof** of the one you choose.

Then solve it in Perform mode: Medium 25 minutes, Hard 45 minutes, no hints. Afterwards, check the key and log it:
* the **key insight** and the **signal**;
* a failure tag if you missed it (`IDEA` / `PROOF` / `IMPL` / `EDGE` / `TIME`);
* whether your top-two candidates contained the right technique.

**Scoring.** Track two numbers: **solved** (out of 30) and **chose correctly** (the right technique was in your top two, out of 30). The checkpoint is ≥ 70% on both. If "chose correctly" is low but "solved" is fine, the gap is in recognition. Reread the Recognition sections of the chapters you missed, and redo those problems later.

---

## The set

1. [Find Pivot Index](https://leetcode.com/problems/find-pivot-index/)
2. [Maximum Width Ramp](https://leetcode.com/problems/maximum-width-ramp/)
3. [Grumpy Bookstore Owner](https://leetcode.com/problems/grumpy-bookstore-owner/)
4. [Minimize the Maximum Difference of Pairs](https://leetcode.com/problems/minimize-the-maximum-difference-of-pairs/)
5. [K-diff Pairs in an Array](https://leetcode.com/problems/k-diff-pairs-in-an-array/)
6. [Rotate Array](https://leetcode.com/problems/rotate-array/)
7. [Partition Labels](https://leetcode.com/problems/partition-labels/)
8. [Frequency of the Most Frequent Element](https://leetcode.com/problems/frequency-of-the-most-frequent-element/)
9. [Remove All Adjacent Duplicates in String II](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string-ii/)
10. [Count Number of Teams](https://leetcode.com/problems/count-number-of-teams/)
11. [Online Election](https://leetcode.com/problems/online-election/)
12. [Longest Mountain in Array](https://leetcode.com/problems/longest-mountain-in-array/)
13. [Maximum Sum of Distinct Subarrays With Length K](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/)
14. [Find Right Interval](https://leetcode.com/problems/find-right-interval/)
15. [Majority Element II](https://leetcode.com/problems/majority-element-ii/)
16. [Number of Subsequences That Satisfy the Given Sum Condition](https://leetcode.com/problems/number-of-subsequences-that-satisfy-the-given-sum-condition/)
17. [Hand of Straights](https://leetcode.com/problems/hand-of-straights/)
18. [Maximum Value at a Given Index in a Bounded Array](https://leetcode.com/problems/maximum-value-at-a-given-index-in-a-bounded-array/)
19. [Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)
20. [Minimum Moves to Equal Array Elements II](https://leetcode.com/problems/minimum-moves-to-equal-array-elements-ii/)
21. [Maximum Frequency Stack](https://leetcode.com/problems/maximum-frequency-stack/)
22. [Minimum Swaps to Group All 1's Together II](https://leetcode.com/problems/minimum-swaps-to-group-all-1s-together-ii/)
23. [Number of Visible People in a Queue](https://leetcode.com/problems/number-of-visible-people-in-a-queue/)
24. [Range Frequency Queries](https://leetcode.com/problems/range-frequency-queries/)
25. [Longest Subarray of 1's After Deleting One Element](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/)
26. [House Robber IV](https://leetcode.com/problems/house-robber-iv/)
27. [Minimum Absolute Sum Difference](https://leetcode.com/problems/minimum-absolute-sum-difference/)
28. [Maximum Erasure Value](https://leetcode.com/problems/maximum-erasure-value/)
29. [Minimum Number of K Consecutive Bit Flips](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/)
30. [Sum of Subsequence Widths](https://leetcode.com/problems/sum-of-subsequence-widths/)

---

<details><summary>Key: open only after attempting all 30 (or after each problem's timebox)</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Prefix sums | 8 | Left sum = prefix; right sum = total − prefix − the element |
| 2 | Monotonic stack | 12 | A decreasing stack of left candidates (only new minimums can start a widest ramp); scan from the right, popping matches |
| 3 | Fixed sliding window | 11 | Maximise the *extra* customers won inside a window of length `minutes` |
| 4 | Binary search on the answer + greedy | 10 | Is a maximum difference d feasible? Sort, then greedily pair adjacent elements |
| 5 | Hashing | 7 | For each distinct x, look up x + k (special case k = 0: count values appearing ≥ 2 times) |
| 6 | Three reversals | 5 | Reverse all, then reverse the first k and the rest (k %= n) |
| 7 | Greedy with last occurrences | 7, 14 | A part can end once it reaches the furthest last occurrence of every letter inside it |
| 8 | Sort + sliding window | 9, 11 | After sorting, the window is valid when `max · len − sum ≤ k` (use `long`) |
| 9 | Stack of (char, count) | 12 | Push runs; pop when a count reaches k |
| 10 | Fix the middle, count both sides | 1 | For each middle soldier, (smaller on the left × larger on the right) + (larger on the left × smaller on the right) |
| 11 | Precompute leaders + binary search | 10 | The leader after each vote, then the last vote time ≤ t |
| 12 | One pass / up–down run counts | 5 | Track the lengths of the current ascent and descent |
| 13 | Fixed window + hash counts | 7, 11 | Slide the window with counts; it's valid when every value is distinct |
| 14 | Sort starts + binary search | 10, 14 | For each interval, the lower bound of its end among the sorted starts |
| 15 | Boyer–Moore with two candidates | 2 | At most two values exceed n/3; cancel triples, then verify |
| 16 | Sort + two pointers + powers of 2 | 9, 11 | For each min, the largest max that fits; there are 2^(r − l) subsequences with that min (mod) |
| 17 | TreeMap greedy from the smallest | 15 | The smallest card must start a group; consume consecutive values |
| 18 | Binary search on the answer + arithmetic series | 10 | Is the peak value v feasible? Sum the two arithmetic slopes, clipped at 1 (use `long`) |
| 19 | Fixed window with frequency counts | 11 | Compare 26 counts as the window slides |
| 20 | Median minimises total distance | 2 | Move everything to the median |
| 21 | Frequency → stack map | 16 | Bucket per frequency; each bucket is a stack; track the maximum frequency |
| 22 | Circular fixed window | 11 | Window size = total ones; find the window with the most ones over the doubled array |
| 23 | Monotonic stack | 12 | Scan from the right with a decreasing stack; each person sees those popped, plus one more |
| 24 | Hash value → sorted index list + binary search | 7, 10 | Count of a value in [l, r] = upper bound − lower bound in its index list |
| 25 | Window with at most one zero | 11 | Kind A window; the answer is the window length − 1 |
| 26 | Binary search on the answer + greedy check | 10 | Can we rob k houses using only houses ≤ c? Greedily take a house, then skip the next |
| 27 | Sort a copy + binary search for the best replacement | 9, 10 | For each i, the closest value to `nums2[i]` in sorted `nums1` (mod at the end) |
| 28 | Window with a set | 11 | The longest window of distinct values, maximising its sum |
| 29 | Greedy + difference array | 8 | Flip at the first 0 you meet; a difference array tracks the flips still active |
| 30 | Sort + contribution | 9, 12 | After sorting, a[i] is the max in 2^i subsequences and the min in 2^(n−1−i) |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Find Pivot Index</summary>

**Idea.** Add up the whole array once. Then walk left to right with a running left sum. At index `i`, the right sum is just `total − leftSum − nums[i]`, so each index is checked in O(1). Return the first index where the two sides match.

```java
public int pivotIndex(int[] nums) {
    int total = 0;
    for (int x : nums) total += x;
    int leftSum = 0;                                  // sum of nums[0..i-1]
    for (int i = 0; i < nums.length; i++) {
        int rightSum = total - leftSum - nums[i];     // everything after i
        if (leftSum == rightSum) return i;            // the first match is the leftmost pivot
        leftSum += nums[i];
    }
    return -1;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Don't count `nums[i]` on either side. Add it to `leftSum` only **after** the check. Index 0 is a pivot when the rest sums to 0 (`[2, 1, -1]` → 0), and negative values mean you can't stop early when a sum "gets too big".

</details>

<details><summary>Solution 2 · Maximum Width Ramp</summary>

**Idea.** A left end `i` is only worth keeping if it's smaller than everything before it. Otherwise an earlier, smaller index makes a wider ramp with the same `j`. So the candidates form a stack of strictly decreasing values. Then scan `j` from the right. While the top candidate is `≤ nums[j]`, this `j` is the furthest right end it will ever get, so record the width and pop it.

```java
public int maxWidthRamp(int[] nums) {
    int n = nums.length;
    int[] stack = new int[n];          // left-end candidates: indices whose values strictly decrease
    int size = 0;
    for (int i = 0; i < n; i++) {
        if (size == 0 || nums[i] < nums[stack[size - 1]]) stack[size++] = i;   // a new minimum
    }
    int best = 0;
    for (int j = n - 1; j >= 0; j--) {                    // right ends, from the far right
        while (size > 0 && nums[stack[size - 1]] <= nums[j]) {
            best = Math.max(best, j - stack[--size]);     // no j further right is left for this candidate
        }
    }
    return best;
}
```

**Complexity:** O(n) time: each index is pushed once and popped at most once. O(n) space.

**Trap:** Popping is safe only because `j` moves **leftwards**: any later `j` is nearer, so it can't give a popped candidate a wider ramp. Scanning `j` left to right would be wrong. Test a strictly decreasing array (answer 0) and all-equal values (answer n − 1).

</details>

<details><summary>Solution 3 · Grumpy Bookstore Owner</summary>

**Idea.** Split the answer in two. The customers in non-grumpy minutes are happy whatever you do: that's a fixed `base`. The technique only changes the grumpy minutes inside one window of length `minutes`, so slide that window and keep the largest *extra* (grumpy customers inside it). The answer is `base + bestExtra`.

```java
public int maxSatisfied(int[] customers, int[] grumpy, int minutes) {
    int n = customers.length;
    int base = 0;                                         // satisfied anyway: the owner isn't grumpy
    for (int i = 0; i < n; i++) if (grumpy[i] == 0) base += customers[i];
    int extra = 0, bestExtra = 0;                         // customers won back inside the window
    for (int r = 0; r < n; r++) {
        if (grumpy[r] == 1) extra += customers[r];        // minute r enters the window
        int l = r - minutes;                              // minute l leaves it
        if (l >= 0 && grumpy[l] == 1) extra -= customers[l];
        bestExtra = Math.max(bestExtra, extra);
    }
    return base + bestExtra;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Count only the **grumpy** customers in the window. Adding every customer in the window counts the non-grumpy ones twice (once in `base`). Test `minutes = n` (the window covers everything) and `minutes = 1`.

</details>

<details><summary>Solution 4 · Minimize the Maximum Difference of Pairs</summary>

**Idea.** Ask a yes/no question instead: "can we form `p` pairs with every difference at most `d`?" If `d` works, any bigger `d` works too, so binary search for the first `d` that works. To answer the question, sort and walk left to right. If `nums[i]` and `nums[i + 1]` are close enough, pair them and skip both. Pairing the first element with its neighbour never hurts, because any other partner further right is at least as far away.

```java
public int minimizeMax(int[] nums, int p) {
    Arrays.sort(nums);
    int lo = -1;                                  // no pair has a difference of -1: certainly false
    int hi = nums[nums.length - 1] - nums[0];     // every difference fits: certainly true
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (countPairs(nums, mid) >= p) hi = mid; else lo = mid;
    }
    return hi;                                    // the smallest d that allows p pairs
}

// Greedy: pair two sorted neighbours whenever their difference is at most maxDiff.
private int countPairs(int[] nums, int maxDiff) {
    int pairs = 0;
    for (int i = 0; i + 1 < nums.length; i++) {
        if (nums[i + 1] - nums[i] <= maxDiff) {
            pairs++;
            i++;                                  // both are used: skip the partner
        }
    }
    return pairs;
}
```

**Complexity:** O(n log n) for the sort, plus O(n log(max − min)) for the search. O(1) extra space.

**Trap:** After pairing `i` with `i + 1`, skip **both** (`i++` inside the loop, plus the loop's own `i++`). With `p = 0` the answer is 0: `hi` starts at `max − min ≥ 0`, and `lo = −1` is never tested. Test `[1, 1, 1, 1]` with `p = 2` (answer 0).

</details>

<details><summary>Solution 5 · K-diff Pairs in an Array</summary>

**Idea.** Pairs are counted by **value**, not by index, so first count each distinct value in a hash map. For `k > 0`, a pair is `(x, x + k)`: look up `x + k` for each distinct `x`. Looking only upwards counts each pair once. For `k = 0`, a pair is `(x, x)`, which exists when `x` appears at least twice.

```java
public int findPairs(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    for (int x : nums) count.merge(x, 1, Integer::sum);
    int pairs = 0;
    for (int x : count.keySet()) {                    // each distinct value once
        if (k == 0) {
            if (count.get(x) >= 2) pairs++;           // (x, x) needs two copies of x
        } else if (count.containsKey(x + k)) {
            pairs++;                                  // (x, x + k), counted from its smaller end only
        }
    }
    return pairs;
}
```

**Complexity:** O(n) expected time, O(n) space.

**Trap:** `k = 0` is the special case. Looking up `x + 0` would find `x` itself and count every distinct value. Duplicates must not create extra pairs: `[1, 1, 3, 3]` with `k = 2` has one pair, `(1, 3)`.

</details>

<details><summary>Solution 6 · Rotate Array</summary>

**Idea.** Rotating right by `k` moves the last `k` elements to the front, each block keeping its order. Reversing the whole array puts the blocks in the right places but backwards inside each block. Reversing each block again fixes that. Three reversals, all in place.

```java
public void rotate(int[] nums, int k) {
    int n = nums.length;
    k %= n;                          // rotating by n changes nothing
    reverse(nums, 0, n - 1);         // [1 2 3 4 5 6 7] -> [7 6 5 | 4 3 2 1]
    reverse(nums, 0, k - 1);         // first k back in order -> [5 6 7 | 4 3 2 1]
    reverse(nums, k, n - 1);         // the rest back in order -> [5 6 7 | 1 2 3 4]
}

private void reverse(int[] a, int i, int j) {
    while (i < j) {
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
        i++;
        j--;
    }
}
```

**Complexity:** O(n) time, O(1) extra space.

**Trap:** Do `k %= n` first: `k` can be larger than `n`, and `k = n` must leave the array unchanged. When `k` becomes 0, `reverse(nums, 0, -1)` does nothing, which is correct. Test `n = 1` and `k = n + 1`.

</details>

<details><summary>Solution 7 · Partition Labels</summary>

**Idea.** Record the last index of every letter. Walk the string and stretch the current part's `end` to the last occurrence of each letter you meet. When `i` reaches `end`, no letter inside the part appears again later, so you can cut here. Cutting as early as possible gives the most parts.

```java
public List<Integer> partitionLabels(String s) {
    int[] last = new int[26];                          // last index of each letter
    for (int i = 0; i < s.length(); i++) last[s.charAt(i) - 'a'] = i;
    List<Integer> sizes = new ArrayList<>();
    int start = 0, end = 0;                            // end = furthest last occurrence in this part
    for (int i = 0; i < s.length(); i++) {
        end = Math.max(end, last[s.charAt(i) - 'a']);
        if (i == end) {                                // every letter seen so far ends by here: cut
            sizes.add(end - start + 1);
            start = i + 1;
        }
    }
    return sizes;
}
```

**Complexity:** O(n) time, O(1) extra space (26 counters).

**Trap:** Cut when `i == end`, **after** updating `end` with the current letter. Comparing before the update cuts too early on a letter that appears again later. Test one letter repeated (`"aaaa"` → `[4]`) and all-distinct letters (`"abc"` → `[1, 1, 1]`).

</details>

<details><summary>Solution 8 · Frequency of the Most Frequent Element</summary>

**Idea.** You can only increase numbers, so the best target is some `nums[r]`, and the cheapest numbers to raise to it are the ones just below it. After sorting, those form a window ending at `r`. Raising the whole window to `nums[r]` costs `nums[r] · len − sum`. That cost only shrinks when the window shrinks, so this is a Kind A window: grow `r`, shrink `l` while the cost exceeds `k`.

```java
public int maxFrequency(int[] nums, int k) {
    Arrays.sort(nums);
    long sum = 0;                                  // sum of the window: can pass 2^31
    int best = 0;
    for (int l = 0, r = 0; r < nums.length; r++) {
        sum += nums[r];
        while ((long) nums[r] * (r - l + 1) - sum > k) {   // raising the window to nums[r] costs too much
            sum -= nums[l++];
        }
        best = Math.max(best, r - l + 1);
    }
    return best;
}
```

**Complexity:** O(n log n) for the sort, O(n) for the window. O(1) extra space.

**Trap:** Overflow, twice over. `nums[r] · len` can reach 10⁵ × 10⁵ = 10¹⁰, so cast to `long` **before** multiplying. The window `sum` also passes 2³¹, so it's `long` too. Test a single element (answer 1) and `k = 0` with duplicates.

</details>

<details><summary>Solution 9 · Remove All Adjacent Duplicates in String II</summary>

**Idea.** Keep a stack of runs, each a character with its length. A new character either extends the top run or starts a new one. When a run reaches `k`, pop it. The run below it is now on top, so if the next character matches it, it extends that run. That is exactly the chain reaction the problem describes.

```java
public String removeDuplicates(String s, int k) {
    Deque<int[]> stack = new ArrayDeque<>();           // runs that survive so far: {char, length}
    for (char c : s.toCharArray()) {
        if (!stack.isEmpty() && stack.peek()[0] == c) {
            if (++stack.peek()[1] == k) stack.pop();   // the run reached k: delete it
        } else {
            stack.push(new int[]{c, 1});               // a new run starts
        }
    }
    StringBuilder sb = new StringBuilder();
    while (!stack.isEmpty()) {
        int[] run = stack.pollLast();                  // the bottom of the stack is the start of the string
        sb.append(String.valueOf((char) run[0]).repeat(run[1]));
    }
    return sb.toString();
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** Store **counts**, not single characters. Checking the last `k` characters again after every push is O(n·k). Also, `ArrayDeque` used as a stack iterates from the **top** down, so build the result from the bottom with `pollLast`. Test `"deeedbbcccbdaa"`, `k = 3` → `"aa"`, where a deletion joins two `d` runs.

</details>

<details><summary>Solution 10 · Count Number of Teams</summary>

**Idea.** Fix the **middle** soldier `j` instead of trying all triples. A rising team is any smaller soldier on the left with any larger soldier on the right, so there are `leftLess × rightMore` of them. Falling teams are `leftMore × rightLess`. Count the four groups with two plain loops per `j`.

```java
public int numTeams(int[] rating) {
    int n = rating.length, teams = 0;
    for (int j = 0; j < n; j++) {                             // j = the middle soldier
        int leftLess = 0, leftMore = 0, rightLess = 0, rightMore = 0;
        for (int i = 0; i < j; i++) {
            if (rating[i] < rating[j]) leftLess++;
            else leftMore++;                                  // ratings are distinct
        }
        for (int k = j + 1; k < n; k++) {
            if (rating[k] < rating[j]) rightLess++;
            else rightMore++;
        }
        teams += leftLess * rightMore + leftMore * rightLess;  // rising teams + falling teams
    }
    return teams;
}
```

**Complexity:** O(n²) time (n ≤ 1000, so 10⁶ steps), O(1) space.

**Trap:** Fixing the first soldier instead of the middle one still leaves a pair to count. The middle is the soldier that splits the triple into two independent choices. The result fits in `int`: at most C(1000, 3) ≈ 1.7·10⁸. Test `[2, 1, 3]` (0 teams) and `[1, 2, 3, 4]` (4 teams).

</details>

<details><summary>Solution 11 · Online Election</summary>

**Idea.** The votes never change, so compute the leader after every vote once, in the constructor. A query at time `t` then asks "what was the last vote at or before `t`?". The times are sorted, so that's a binary search for the last index with `times[i] ≤ t`.

```java
class TopVotedCandidate {
    private final int[] times;
    private final int[] leader;                    // leader[i] = who leads right after vote i

    public TopVotedCandidate(int[] persons, int[] times) {
        this.times = times;
        int n = persons.length;
        leader = new int[n];
        int[] votes = new int[n];                  // person ids are below n
        int lead = persons[0];
        for (int i = 0; i < n; i++) {
            int p = persons[i];
            votes[p]++;
            if (votes[p] >= votes[lead]) lead = p; // >=: a tie goes to the most recent vote
            leader[i] = lead;
        }
    }

    public int q(int t) {
        int lo = 0, hi = times.length;             // times[lo] <= t is true (t >= times[0]); hi is a virtual false
        while (hi - lo > 1) {
            int mid = lo + (hi - lo) / 2;
            if (times[mid] <= t) lo = mid; else hi = mid;
        }
        return leader[lo];                         // lo = the last vote cast by time t
    }
}
```

**Complexity:** O(n) to build, O(log n) per query. O(n) space.

**Trap:** Ties go to the **most recent** vote, so use `>=` when comparing with the current leader. With `>` the old leader would keep a tie. The search is the mirror template (`ok(lo)` true, `ok(hi)` false), because we want the **last** time that is `≤ t`. Test a query exactly at a vote time and one after the last vote.

</details>

<details><summary>Solution 12 · Longest Mountain in Array</summary>

**Idea.** One pass that counts the steps of the current climb (`up`) and the current descent (`down`). A mountain needs both, and its length is `up + down + 1` elements. Two things end a mountain: a flat step, which resets both counts, and a rise after a descent, which starts a new climb from the valley.

```java
public int longestMountain(int[] arr) {
    int best = 0, up = 0, down = 0;               // steps in the current climb and descent
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] == arr[i - 1] || (down > 0 && arr[i] > arr[i - 1])) {
            up = 0;                               // a flat step, or a new climb after a descent:
            down = 0;                             // the old mountain is over
        }
        if (arr[i] > arr[i - 1]) up++;
        else if (arr[i] < arr[i - 1]) down++;
        if (up > 0 && down > 0) best = Math.max(best, up + down + 1);   // steps + 1 = elements
    }
    return best;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** A pure climb or a pure descent is **not** a mountain: record the length only when `up > 0 && down > 0`. The valley between two mountains belongs to both: `[1, 3, 1, 3, 1]` has two mountains of length 3, sharing the middle `1`. Test `[2, 2, 2]` (answer 0) and `[1, 2, 3]` (answer 0).

</details>

<details><summary>Solution 13 · Maximum Sum of Distinct Subarrays With Length K</summary>

**Idea.** Slide a window of exactly `k` elements, keeping its sum and a hash map of value counts. The window has all distinct values exactly when the map has `k` keys. Remove a key when its count drops to 0, so the map's size is always the number of distinct values in the window.

```java
public long maximumSubarraySum(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();     // value -> copies inside the window
    long sum = 0, best = 0;                            // up to 10^5 values of 10^5: needs long
    for (int r = 0; r < nums.length; r++) {
        sum += nums[r];
        count.merge(nums[r], 1, Integer::sum);
        if (r >= k) {                                  // nums[r - k] leaves the window
            int out = nums[r - k];
            sum -= out;
            if (count.merge(out, -1, Integer::sum) == 0) count.remove(out);
        }
        if (r >= k - 1 && count.size() == k) best = Math.max(best, sum);   // k keys = all distinct
    }
    return best;
}
```

**Complexity:** O(n) expected time, O(k) space.

**Trap:** `merge` with `-1` leaves a key with value 0 in the map. You must `remove` it, or `count.size()` counts values that already left. The sum can reach 10⁵ × 10⁵ = 10¹⁰, so it's `long` (the method also returns `long`). Test `[4, 4, 4]`, `k = 3` (answer 0) and `k = 1`.

</details>

<details><summary>Solution 14 · Find Right Interval</summary>

**Idea.** For each interval we want the smallest start that is `≥` its end. Sort the starts once, each one paired with its original index, and the question becomes a lower bound: the first sorted start `≥ end`. If there is none, the answer is −1.

```java
public int[] findRightInterval(int[][] intervals) {
    int n = intervals.length;
    int[][] starts = new int[n][];                     // {start, original index}, sorted by start
    for (int i = 0; i < n; i++) starts[i] = new int[]{intervals[i][0], i};
    Arrays.sort(starts, (a, b) -> Integer.compare(a[0], b[0]));
    int[] result = new int[n];
    for (int i = 0; i < n; i++) {
        int end = intervals[i][1];
        int lo = -1, hi = n;                           // virtual sentinels: false at -1, true at n
        while (hi - lo > 1) {
            int mid = lo + (hi - lo) / 2;
            if (starts[mid][0] >= end) hi = mid; else lo = mid;
        }
        result[i] = (hi == n) ? -1 : starts[hi][1];    // hi = first start >= end
    }
    return result;
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** Sorting loses the original positions, so carry each start's **index** along with it. The answer is that index, not the position in the sorted array. An interval can be its own right interval (`[[1, 1]]` → `[0]`), and the condition is `≥`, not `>`.

</details>

<details><summary>Solution 15 · Majority Element II</summary>

**Idea.** At most two values can appear more than n/3 times. Keep two candidates with counters. When a third, different value arrives and both counters are positive, throw away one copy of each of the three. Each cancellation removes three different values, so it happens fewer than n/3 times, and a value that appears more than n/3 times can't be cancelled away completely: it survives as a candidate. The survivors may still be wrong, so count them again in a second pass.

```java
public List<Integer> majorityElement(int[] nums) {
    int cand1 = 0, cand2 = 1, count1 = 0, count2 = 0;  // two different starting candidates
    for (int x : nums) {
        if (x == cand1) count1++;
        else if (x == cand2) count2++;
        else if (count1 == 0) { cand1 = x; count1 = 1; }
        else if (count2 == 0) { cand2 = x; count2 = 1; }
        else { count1--; count2--; }                    // x cancels one copy of each: three different values gone
    }
    count1 = 0;                                         // the survivors are only candidates: verify them
    count2 = 0;
    for (int x : nums) {
        if (x == cand1) count1++;
        else if (x == cand2) count2++;
    }
    List<Integer> result = new ArrayList<>();
    if (count1 > nums.length / 3) result.add(cand1);
    if (count2 > nums.length / 3) result.add(cand2);
    return result;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The second pass is required: in `[1, 2, 3]` some value survives as a candidate, but nobody appears more than once. Check `x == cand1` and `x == cand2` **before** the zero-count cases, or the two candidates can become the same value. Test `[1, 2]` (both) and `[2, 2]` (just one, not listed twice).

</details>

<details><summary>Solution 16 · Number of Subsequences That Satisfy the Given Sum Condition</summary>

**Idea.** A subsequence only cares about its min and max, not about order, so sort. Fix the minimum `nums[l]` and find the largest `r` with `nums[l] + nums[r] ≤ target`. Then every subsequence that contains `nums[l]` plus any subset of `nums[l+1..r]` works: that's `2^(r − l)` of them. As `l` grows, the matching `r` can only move left, so two pointers find every `r` in one pass.

```java
public int numSubseq(int[] nums, int target) {
    final int MOD = 1_000_000_007;
    int n = nums.length;
    Arrays.sort(nums);
    int[] pow2 = new int[n];                           // pow2[i] = 2^i mod MOD
    pow2[0] = 1;
    for (int i = 1; i < n; i++) pow2[i] = pow2[i - 1] * 2 % MOD;
    int l = 0, r = n - 1, count = 0;
    while (l <= r) {
        if (nums[l] + nums[r] > target) {
            r--;                                       // nums[r] is too big even with the smallest min
        } else {
            count = (count + pow2[r - l]) % MOD;       // min = nums[l]; any subset of nums[l+1..r] may join
            l++;
        }
    }
    return count;
}
```

**Complexity:** O(n log n) for the sort, O(n) for the scan. O(n) for the powers of 2.

**Trap:** Precompute the powers of 2 mod 10⁹ + 7. `1 << (r − l)` overflows as soon as `r − l ≥ 31`. A single element counts when `2 · nums[l] ≤ target`, and the loop includes it through `l == r` (`2^0 = 1`). `pow2[i − 1] * 2` stays below 2³¹, so `int` is enough here.

</details>

<details><summary>Solution 17 · Hand of Straights</summary>

**Idea.** The smallest card left has nothing smaller to join, so it **must** start a group: `start, start + 1, …, start + groupSize − 1`. Take those cards and repeat. A `TreeMap` of counts gives the smallest remaining card in O(log n). If any card of the group is missing, no arrangement exists.

```java
public boolean isNStraightHand(int[] hand, int groupSize) {
    if (hand.length % groupSize != 0) return false;
    TreeMap<Integer, Integer> count = new TreeMap<>();      // card value -> copies left
    for (int card : hand) count.merge(card, 1, Integer::sum);
    while (!count.isEmpty()) {
        int start = count.firstKey();                       // the smallest card must start a group
        for (int v = start; v < start + groupSize; v++) {
            Integer c = count.get(v);
            if (c == null) return false;                    // a gap: this group can't be finished
            if (c == 1) count.remove(v);
            else count.put(v, c - 1);
        }
    }
    return true;
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** Remove a key when its count reaches 0. Otherwise `firstKey()` returns a card you no longer have. Check `hand.length % groupSize` first. Test duplicates such as `[1, 1, 2, 2, 3, 3]` with `groupSize = 3` (true) and `groupSize = 1` (always true).

</details>

<details><summary>Solution 18 · Maximum Value at a Given Index in a Bounded Array</summary>

**Idea.** If a peak value `v` fits within `maxSum`, any smaller peak fits too, so binary search for the largest `v` that fits. For a fixed `v`, the cheapest array falls by 1 per step away from `index` and never goes below 1. Each side is an arithmetic series `v − 1, v − 2, …`, cut off by 1s when the side is longer than `v − 1`. That's O(1) per check.

```java
public int maxValue(int n, int index, int maxSum) {
    int lo = 1, hi = maxSum + 1;          // peak 1 always fits (n <= maxSum); peak maxSum + 1 never does
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (minSum(n, index, mid) <= maxSum) lo = mid; else hi = mid;
    }
    return lo;                            // the largest peak that fits
}

// The smallest possible array sum with nums[index] = peak: step down by 1 each way, never below 1.
private long minSum(int n, int index, long peak) {
    return peak + side(index, peak - 1) + side(n - 1 - index, peak - 1);
}

// The sum of `len` cells next to the peak: top, top - 1, ..., then 1s once it reaches 1.
private long side(long len, long top) {
    if (len <= top) return (top + (top - len + 1)) * len / 2;     // top down to top - len + 1
    return top * (top + 1) / 2 + (len - top);                     // top down to 1, then 1s
}
```

**Complexity:** O(log maxSum) time, O(1) space.

**Trap:** The sums reach about `v²/2 ≈ 5·10¹⁷` for `v = 10⁹`, so compute them in `long`. In `int` they overflow and the check says yes when it should say no. Handle both cases of each side: the slope reaching 1 before the edge (`len > top`), and the edge cutting the slope (`len ≤ top`). Test `n = 1` (answer `maxSum`) and `maxSum = n` (answer 1).

</details>

<details><summary>Solution 19 · Find All Anagrams in a String</summary>

**Idea.** An anagram of `p` is any window of length `|p|` with the same letter counts. Slide a window of exactly that length over `s`, adding the letter that enters and removing the one that leaves. Comparing two `int[26]` arrays costs 26 steps, which is a constant.

```java
public List<Integer> findAnagrams(String s, String p) {
    List<Integer> result = new ArrayList<>();
    int m = p.length();
    int[] need = new int[26], window = new int[26];
    for (int i = 0; i < m; i++) need[p.charAt(i) - 'a']++;
    for (int r = 0; r < s.length(); r++) {
        window[s.charAt(r) - 'a']++;                          // s[r] enters
        if (r >= m) window[s.charAt(r - m) - 'a']--;          // s[r - m] leaves
        if (r >= m - 1 && Arrays.equals(window, need)) result.add(r - m + 1);
    }
    return result;
}
```

**Complexity:** O(26 · n) = O(n) time, O(1) space.

**Trap:** Compare only once the window is full (`r ≥ m − 1`), and the start index is `r − m + 1`. When `p` is longer than `s` the window never fills, so the answer is empty with no special case. Test `"abab"`, `"ab"` → `[0, 1, 2]` (overlapping matches).

</details>

<details><summary>Solution 20 · Minimum Moves to Equal Array Elements II</summary>

**Idea.** Every element must walk to one common target `t`, and the cost is the total distance. The median minimises it. If more elements sit below `t` than above it, moving `t` down by 1 saves more than it costs, and the other way round. So the best `t` has equal numbers on each side, which is the median. Sort, take the middle element, and add up the distances.

```java
public int minMoves2(int[] nums) {
    Arrays.sort(nums);
    int median = nums[nums.length / 2];
    long moves = 0;
    for (int x : nums) moves += Math.abs(x - median);   // every element walks to the median
    return (int) moves;
}
```

**Complexity:** O(n log n) for the sort, O(1) extra space.

**Trap:** Not the mean: `[1, 1, 10]` has mean 4 (cost 12) but median 1 (cost 9). Each distance can be nearly 2·10⁹, so add them in a `long`; the problem promises the final answer fits in `int`. With an even count, any value between the two middle elements works, so `nums[n / 2]` is fine.

</details>

<details><summary>Solution 21 · Maximum Frequency Stack</summary>

**Idea.** Give every frequency level its own stack. When a value reaches frequency `f`, push it onto stack `f`, and leave its earlier copies in stacks `1 … f − 1`. Then `pop` is simply the top of the highest non-empty stack: it's the most frequent value, and among those the most recent. Removing it brings that value back down to `f − 1`, where its older copy is still waiting in the right place.

```java
class FreqStack {
    private final Map<Integer, Integer> freq = new HashMap<>();            // value -> how many copies are in the stack
    private final Map<Integer, Deque<Integer>> group = new HashMap<>();    // frequency -> stack of values
    private int maxFreq = 0;

    public FreqStack() {}

    public void push(int val) {
        int f = freq.merge(val, 1, Integer::sum);
        maxFreq = Math.max(maxFreq, f);
        group.computeIfAbsent(f, x -> new ArrayDeque<>()).push(val);      // val also stays in groups 1..f-1
    }

    public int pop() {
        Deque<Integer> top = group.get(maxFreq);
        int val = top.pop();                       // the most recent of the most frequent values
        freq.merge(val, -1, Integer::sum);
        if (top.isEmpty()) {
            group.remove(maxFreq);
            maxFreq--;                             // the group one level down is never empty
        }
        return val;
    }
}
```

**Complexity:** O(1) expected time per operation, O(n) space.

**Trap:** Don't move a value **out** of its old stack when its frequency rises. Keeping the old copies is what makes `pop` O(1). When the top stack empties, `maxFreq − 1` is never empty: every value that reached `maxFreq` also passed through `maxFreq − 1`. Test pushing one value several times and popping it all.

</details>

<details><summary>Solution 22 · Minimum Swaps to Group All 1's Together II</summary>

**Idea.** If there are `ones` ones in total, they end up in some circular window of exactly `ones` cells. Every 0 inside that window must swap with a 1 outside it, so the cost of a window is `ones − (1s already inside)`. Slide a window of that fixed size around the circle, using `r % n` to wrap, and keep the window with the most 1s.

```java
public int minSwaps(int[] nums) {
    int n = nums.length, ones = 0;
    for (int x : nums) ones += x;                    // window size = number of 1s
    int inWindow = 0, best = 0;                      // 1s inside the current window
    for (int r = 0; r < n + ones; r++) {             // walk the array twice over: index r % n
        inWindow += nums[r % n];
        if (r >= ones) inWindow -= nums[(r - ones) % n];
        best = Math.max(best, inWindow);
    }
    return ones - best;                              // each 0 inside the best window costs one swap
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The array is **circular**, so windows that wrap past the end count too: `[1, 1, 0, 0, 1]` → 0. Walking `n + ones` positions with `% n` covers every wrap without copying the array. All zeros gives `ones = 0` and an answer of 0; all ones gives 0 as well.

</details>

<details><summary>Solution 23 · Number of Visible People in a Queue</summary>

**Idea.** Scan from the right with a stack of the people who are still visible from the left. When person `i` arrives, everyone on the stack shorter than `i` is seen by `i`, and after that `i` hides them from everyone further left, so pop them. If someone taller is left on the stack, `i` sees that one person too, who blocks the rest. Then push `i`.

```java
public int[] canSeePersonsCount(int[] heights) {
    int n = heights.length;
    int[] seen = new int[n];
    int[] stack = new int[n];        // indices to the right; heights increase from top to bottom
    int size = 0;
    for (int i = n - 1; i >= 0; i--) {
        while (size > 0 && heights[stack[size - 1]] < heights[i]) {
            size--;                  // shorter than i: i sees them, and from now on i hides them
            seen[i]++;
        }
        if (size > 0) seen[i]++;     // the first taller person: seen, and blocks everyone behind
        stack[size++] = i;
    }
    return seen;
}
```

**Complexity:** O(n) time: each person is pushed and popped at most once. O(n) space.

**Trap:** Don't forget the **+1** for the first taller person after the pops: `i` sees them, but nobody behind them. Heights are distinct, so `<` versus `≤` doesn't matter here. Test `[5, 1, 2, 3, 10]` → `[4, 1, 1, 1, 0]`: the last person always sees 0.

</details>

<details><summary>Solution 24 · Range Frequency Queries</summary>

**Idea.** For each value, store the sorted list of indices where it appears. The lists come out sorted for free, because we add indices left to right. The number of copies of `value` in `[left, right]` is the number of list entries in that range: the first position `≥ right + 1` minus the first position `≥ left`. Two binary searches per query.

```java
class RangeFreqQuery {
    private final Map<Integer, List<Integer>> positions = new HashMap<>();   // value -> its indices, increasing

    public RangeFreqQuery(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            positions.computeIfAbsent(arr[i], x -> new ArrayList<>()).add(i);
        }
    }

    public int query(int left, int right, int value) {
        List<Integer> list = positions.get(value);
        if (list == null) return 0;                                    // value never appears
        return firstAtLeast(list, right + 1) - firstAtLeast(list, left);   // indices inside [left, right]
    }

    private int firstAtLeast(List<Integer> list, int target) {
        int lo = -1, hi = list.size();                                 // virtual sentinels
        while (hi - lo > 1) {
            int mid = lo + (hi - lo) / 2;
            if (list.get(mid) >= target) hi = mid; else lo = mid;
        }
        return hi;
    }
}
```

**Complexity:** O(n) to build, O(log n) per query. O(n) space.

**Trap:** Use `right + 1` for the upper end, so that an index equal to `right` is counted. A value that never appears has no list, so return 0 before searching. Test a range of one index and a value missing from the array.

</details>

<details><summary>Solution 25 · Longest Subarray of 1's After Deleting One Element</summary>

**Idea.** Deleting one element from a window with at most one zero leaves only 1s. "At most one zero" is Kind A: a smaller window has no more zeros. So find the longest window with at most one zero, and the answer is its length minus 1 for the deleted element.

```java
public int longestSubarray(int[] nums) {
    int zeros = 0, best = 0;                          // zeros inside the window
    for (int l = 0, r = 0; r < nums.length; r++) {
        if (nums[r] == 0) zeros++;
        while (zeros > 1) {                           // at most one zero allowed: shrink
            if (nums[l] == 0) zeros--;
            l++;
        }
        best = Math.max(best, r - l);                 // window length - 1: one element is deleted
    }
    return best;
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** You **must** delete one element, even when the array is all 1s: `[1, 1, 1]` → 2, not 3. Subtracting 1 from every window length handles this with no special case. Test `[0]` → 0 and `[1, 1, 0, 1]` → 3.

</details>

<details><summary>Solution 26 · House Robber IV</summary>

**Idea.** The capability is the largest house robbed. Ask "can we rob `k` houses using only houses worth `≤ c`?". A bigger `c` allows more houses, so the answers go F … F T … T, and we binary search for the first T. To check one `c`, take every allowed house as early as possible and skip its neighbour. Taking the leftmost allowed house never blocks more than any other choice would.

```java
public int minCapability(int[] nums, int k) {
    int lo = Integer.MAX_VALUE, hi = 0;
    for (int x : nums) {
        lo = Math.min(lo, x);
        hi = Math.max(hi, x);
    }
    lo -= 1;                         // ok(min - 1) is false: no house is allowed
                                     // ok(max) is true: every house is allowed
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (canRob(nums, k, mid)) hi = mid; else lo = mid;
    }
    return hi;                       // the smallest capability that robs k houses
}

// Greedy: rob every allowed house as early as possible, skipping its right neighbour.
private boolean canRob(int[] nums, int k, int cap) {
    int robbed = 0;
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] <= cap) {
            robbed++;
            i++;                     // the next house is adjacent: skip it
        }
    }
    return robbed >= k;
}
```

**Complexity:** O(n log(max)) time, O(1) space.

**Trap:** The check is greedy, not House Robber's DP: we only need to **count** houses, so earliest-first is optimal and runs in O(n). Searching over the values present (`min − 1` to `max`) keeps the sentinels honest: `min − 1` robs nothing, and `max` allows every house, which gives `⌈n/2⌉ ≥ k`. Test `k = 1` (the answer is the cheapest house).

</details>

<details><summary>Solution 27 · Minimum Absolute Sum Difference</summary>

**Idea.** One replacement changes one term, so the answer is `total − (the biggest saving)`. At index `i`, the best replacement is the value in `nums1` closest to `nums2[i]`. Sort a copy of `nums1` and binary search for `nums2[i]`: the closest value is either the first one `≥ nums2[i]` or the one just before it. The saving is `diff − closest`.

```java
public int minAbsoluteSumDiff(int[] nums1, int[] nums2) {
    final int MOD = 1_000_000_007;
    int n = nums1.length;
    int[] sorted = nums1.clone();                    // replacements come from the ORIGINAL nums1
    Arrays.sort(sorted);
    long total = 0;                                  // up to 10^5 * 10^5: needs long
    int bestGain = 0;                                // the biggest saving one replacement gives
    for (int i = 0; i < n; i++) {
        int diff = Math.abs(nums1[i] - nums2[i]);
        total += diff;
        int pos = firstAtLeast(sorted, nums2[i]);    // the closest values sit at pos and pos - 1
        int closest = diff;
        if (pos < n) closest = Math.min(closest, sorted[pos] - nums2[i]);
        if (pos > 0) closest = Math.min(closest, nums2[i] - sorted[pos - 1]);
        bestGain = Math.max(bestGain, diff - closest);
    }
    return (int) ((total - bestGain) % MOD);         // take the mod only at the very end
}

private int firstAtLeast(int[] a, int target) {
    int lo = -1, hi = a.length;                      // virtual sentinels
    while (hi - lo > 1) {
        int mid = lo + (hi - lo) / 2;
        if (a[mid] >= target) hi = mid; else lo = mid;
    }
    return hi;
}
```

**Complexity:** O(n log n) time, O(n) space for the sorted copy.

**Trap:** Take the mod **only at the end**. The minimum must be compared on true values: reducing `total` mod 10⁹ + 7 first and then subtracting can go negative or pick the wrong answer. The total reaches 10¹⁰, so it's `long`. Check both neighbours of `pos` (either may be missing at the ends). Test identical arrays (answer 0).

</details>

<details><summary>Solution 28 · Maximum Erasure Value</summary>

**Idea.** We need the subarray of distinct values with the largest sum. "All distinct" is Kind A: a smaller window of a distinct window is still distinct. Grow `r`; if `nums[r]` is already in the window, shrink from the left until its old copy has gone. Keep the window's sum alongside, and record the best. The values are positive, so for a fixed `r` the longest valid window is also the heaviest.

```java
public int maximumUniqueSubarray(int[] nums) {
    Set<Integer> inWindow = new HashSet<>();
    int sum = 0, best = 0;
    for (int l = 0, r = 0; r < nums.length; r++) {
        while (inWindow.contains(nums[r])) {       // a repeat: shrink until the old copy leaves
            inWindow.remove(nums[l]);
            sum -= nums[l];
            l++;
        }
        inWindow.add(nums[r]);
        sum += nums[r];
        best = Math.max(best, sum);
    }
    return best;
}
```

**Complexity:** O(n) expected time, O(n) space.

**Trap:** Shrink **before** adding `nums[r]` to the set, or the set check sees `nums[r]` itself. The sum fits in `int`: a window has distinct values ≤ 10⁴, so at most 1 + 2 + … + 10⁴ ≈ 5·10⁷. Test `[5, 2, 1, 2, 5, 2, 1, 2, 5]` → 8 and a single element.

</details>

<details><summary>Solution 29 · Minimum Number of K Consecutive Bit Flips</summary>

**Idea.** Look at the leftmost 0. Only a flip **starting** there can still fix it (flips starting further left would be ones we already decided), so that flip is forced. Doing the flips for real costs O(k) each. Instead, keep a difference array: starting a flip at `i` adds 1 to `active` now and schedules a −1 at `i + k`. A bit's current value is its original value plus `active`, mod 2.

```java
public int minKBitFlips(int[] nums, int k) {
    int n = nums.length;
    int[] diff = new int[n + 1];                 // diff[i]: change in the number of active flips at index i
    int active = 0, flips = 0;                   // active = flips covering the current index
    for (int i = 0; i < n; i++) {
        active += diff[i];
        if ((nums[i] + active) % 2 == 0) {       // after the flips so far, this bit is 0
            if (i + k > n) return -1;            // a flip starting here would run off the end
            flips++;
            active++;                            // the new flip covers i .. i + k - 1
            diff[i + k]--;                       // and stops covering at i + k
        }
    }
    return flips;
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** The bit is 0 when `nums[i] + active` is **even**: an original 1 flipped once is 0. If a forced flip doesn't fit (`i + k > n`), the answer is −1, because nothing else can fix that bit. Test `[1, 1, 0]`, `k = 2` → −1 and `k = 1` (flip every 0).

</details>

<details><summary>Solution 30 · Sum of Subsequence Widths</summary>

**Idea.** The width is `max − min`, so the total is (sum of every subsequence's max) − (sum of every subsequence's min). Count what each element contributes instead of listing subsequences. After sorting, `nums[i]` is the max of every subsequence made of it plus any subset of the `i` smaller elements: `2^i` of them. It's the min of `2^(n−1−i)` of them. So it contributes `nums[i] · (2^i − 2^(n−1−i))`.

```java
public int sumSubseqWidths(int[] nums) {
    final long MOD = 1_000_000_007L;
    int n = nums.length;
    Arrays.sort(nums);
    long[] pow2 = new long[n];                       // pow2[i] = 2^i mod MOD
    pow2[0] = 1;
    for (int i = 1; i < n; i++) pow2[i] = pow2[i - 1] * 2 % MOD;
    long total = 0;
    for (int i = 0; i < n; i++) {
        // nums[i] is the max of 2^i subsequences (added) and the min of 2^(n-1-i) (subtracted)
        total = (total + nums[i] * (pow2[i] - pow2[n - 1 - i])) % MOD;
    }
    return (int) ((total + MOD) % MOD);              // Java's % can leave total negative
}
```

**Complexity:** O(n log n) for the sort, O(n) after it. O(n) space.

**Trap:** `pow2[i] − pow2[n−1−i]` can be negative, and Java's `%` keeps the sign, so `total` may be negative inside the loop. Add `MOD` once at the end. Every product is below 10⁵ × 10⁹ + 7 ≈ 10¹⁴, so `long` is safe. Equal values are fine: sorting breaks ties by position, and each subsequence is still counted once. Test `[2]` → 0.

</details>
