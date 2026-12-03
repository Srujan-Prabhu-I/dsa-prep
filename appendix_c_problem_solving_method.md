# Appendix C — The Problem-Solving Method

> **Read after Ch 16, before Mixed Set II** · Prerequisites: Ch 1–16 · Used by: the Mixed Sets, Ch 38–40
> **Problems:** 4 worked · 6 practice · 2 stretch

Up to Ch 16, every problem came with its topic: you knew a hashing problem was about hashing. From Mixed Set II on, problems arrive **unlabeled**, as in OAs and interviews. Then the hard part is no longer the technique; it's *choosing* one. Waiting for a pattern to come to mind works only when one does.

This appendix replaces the waiting with a **procedure** you can run on any problem. §2 lays it out. §3–§6 run it on four problems: three whose techniques you've already learned (hashing with prefix sums, a monotonic stack, binary search on the answer) and one preview of dynamic programming. Watching the procedure *rediscover* techniques you know is the point: it's how you'll find the right one on a problem you've never seen.

---

## 1. A problem you've already solved

You solved **[Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)** in Ch 8:

> Given an integer array `nums` and an integer `k`, return the number of contiguous, non-empty subarrays whose sum equals `k`. Constraints: `1 ≤ n ≤ 2·10⁴`, `−1000 ≤ nums[i] ≤ 1000`, `−10⁷ ≤ k ≤ 10⁷`. Example: `nums = [1, 2, 3], k = 3` → `2`.

Before reading §3, write down in two or three sentences **how you would have found the prefix-sum idea if nobody had told you the chapter's topic.** Then compare with §3.

---

## 2. The protocol

Eleven steps in four phases. Each step is a question you answer **in writing**.

| Phase | Step | The question you answer |
| :--- | :--- | :--- |
| **Understand** | 1. Restate | What exactly is being chosen, and what is being asked about it? |
| | 2. Budget | Given the constraints, what is the slowest complexity that still passes? |
| | 3. Examples | Do I get the stated answer by hand? What tiny and tricky cases exist? |
| **Search** | 4. Brute force | What does it cost to try every candidate? |
| | 5. Bottleneck | Which part of the brute force is too slow, and what exactly does it waste? |
| | 6. Structure | Which structural question removes that waste? |
| **Justify** | 7. Prove or break | Why is the new idea correct, and can I break it? |
| | 8. Re-check budget | With real numbers, does it fit? |
| **Execute** | 9. Implement | Invariants as comments first; types chosen deliberately. |
| | 10. Test | Hand cases, edge cases, then the stress harness. |
| | 11. Reflect | What was the key insight, and what should have led me to it? |

The rest of this section explains each step.

### Step 1 · Restate

Rewrite the problem in your own words. Pin down three things.

**(a) What is being chosen.** This one fact tells you how big the brute force is:

| You choose… | Number of candidates | Example |
| :--- | :--- | :--- |
| one element | n | find the peak |
| a pair `i < j` | about n²/2 | Two Sum |
| a subarray / substring (contiguous) | about n²/2 | maximum subarray |
| a subsequence / subset | 2ⁿ | longest increasing subsequence |
| an ordering | n! | task scheduling |
| a value of the answer in `[lo, hi]` | hi − lo + 1 | minimum speed, minimum capacity |

**(b) What is being asked.** A yes/no, a count, a minimum or maximum, a construction ("return one such…"), or the k-th of something? Counting and optimising lead to very different solutions, even on the same objects.

**(c) The fine print.** Can the answer be empty? Duplicates? Negatives or zeros? Is the input sorted? May I modify it? 0- or 1-indexed? Most wrong answers in OAs come from fine print, not from the algorithm.

### Step 2 · Budget

Turn the constraints into the slowest complexity that passes, using the table in **Ch 2 §8**. Remember what constraints carry beyond n: several variables, "sum of n over all tests", the value range, tiny parameters, a modulus, and a suspiciously small n.

### Step 3 · Examples

Work three examples before you code:

1. **The given example.** Get the stated answer *by hand*. If you can't, you've misunderstood the problem.
2. **A tiny one** (n = 1 to 3) that you solve completely.
3. **A tricky one** aimed at the fine print: all equal, all negative, strictly decreasing, zeros, or "no answer".

These become your test cases in Step 10.

### Step 4 · Brute force

Write it in this form: *the answer is the best / count / existence over the candidates S, and checking one candidate costs c.* The total cost is |S| · c.

Never skip it:

* **The bottleneck you attack in Step 5 lives inside the brute force.** Without it you're guessing at techniques.
* **It's your test oracle.** Ch 5 compares a slow-but-obviously-correct brute force with your fast solution on thousands of random inputs.

Often the first speed-up is free: compute each candidate **incrementally**. The sum of `a[i..j]` is the sum of `a[i..j−1]` plus `a[j]`, which turns c from O(n) into O(1).

In an interview, state the brute force and its cost in under a minute. It shows you understood the problem and gives you a fallback.

### Step 5 · Find the bottleneck

Point at the loop that's too expensive and say *exactly* what it wastes. Nearly every bottleneck is one of five kinds. Naming the kind points you at the family of fixes; the last column says where each is taught.

| Kind of waste | What it looks like | Fixed in |
| :--- | :--- | :--- |
| **Recomputation** | The inner loop recomputes something derivable from the previous step | Ch 8 |
| **Re-scanning** | For each item, scan a collection for a match, a max or a count | Ch 7, 9, 10, 15 |
| **Hopeless candidates** | Checking candidates that provably can't be the answer | Ch 10–12, 26 |
| **Overlapping subproblems** | A recursion solves the same subproblem many times | Ch 27–33 |
| **Independent exponential choices** | Choices interact only through a small summary | Ch 27–33 |

### Step 6 · Ask the structural questions

This is the heart of the protocol. Ask these in order; most problems give way by question 4.

1. **Does the order of the input matter?** If not, sort it, or reduce it to counts.
2. **If I fix one thing, does the rest become easy?** Fix the right end, the last element, the maximum, or the value of the answer.
3. **Scanning left to right, what's the *least* I must remember about the past?** That memory is your *state*: a lookup by value (hash map), a running total (prefix), the best of a changing set (heap or stack), or a small summary of choices (DP).
4. **Is something monotone?** If x works, does x + 1? Do the pointers only ever move one way?
5. **Can some candidates be thrown away forever?** Yes, when another candidate is at least as good for every future question.
6. **Can I assume the best solution has a particular shape?** For example, "some optimal answer uses the jobs sorted by deadline".
7. **Can I count what each element contributes**, instead of listing every structure it belongs to?
8. **Is it a graph in disguise?** States become nodes, moves become edges.
9. **Is the reversed or complementary problem easier?** Go backwards, start from the target, or count the bad cases.
10. **Is some parameter tiny?** n ≤ 20, k ≤ 10 or 26 letters can be a loop dimension or a bitmask.

### Step 7 · Prove it or break it

Before coding, write **one sentence** saying why the idea is correct. Then spend two minutes trying to break it with your tricky examples from Step 3. If you can't write the sentence, you have a hunch, not an algorithm.

The sentence usually takes one of three shapes ([Appendix D](appendix_d_proofs_and_counterexamples.md) teaches each):

* **invariant:** "after processing i elements, X holds"
* **exchange:** "moving any solution toward my choice never makes it worse"
* **monotonicity:** "if g works, every smaller g works"

### Step 8 · Re-check the budget with numbers

Plug in the real maximum (Ch 2 §8): n log n at 2·10⁵ ≈ 3.6·10⁶ (fine); n² at 10⁵ = 10¹⁰ (no). Check memory against Ch 2 §7.

### Step 9 · Implement

Write the invariants as comments *first*, then the code that keeps them true. Choose types on purpose: can any sum or product pass 2.1·10⁹? Then use `long`. Prefer half-open ranges `[l, r)`, and name variables for what they mean (`countOfPrefix`, not `mp`).

### Step 10 · Test

Run your Step 3 examples, then: n = 1, maximum n (fast enough?), values big enough to overflow, and the "no answer" case. When something fails, don't change code at random: find the first moment where the program's state differs from your hand trace. For anything non-trivial, use the stress harness from Ch 5.

### Step 11 · Reflect (2 minutes)

Write two lines in your log ([Appendix B](appendix_b_practice_log.md)):

* **Insight:** what property made it solvable, in one sentence.
* **Signal:** what in the statement or constraints *should* have pointed you there.

After a hundred problems, your signal lines *are* your recognition map.

> **In an interview,** Steps 1–8 happen out loud in about 10 minutes. Ch 40 turns them into natural dialogue.

---

## 3. Derivation A: [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)

*Move: **fix one end, query the past.***

**Step 1, restate.** Count pairs `(l, r)` with `0 ≤ l ≤ r < n` such that `nums[l] + … + nums[r] = k`. We're choosing a subarray (about n²/2 candidates) and counting. Fine print: values can be negative or zero; the subarray must be non-empty.

**Step 2, budget.** n = 2·10⁴, so n²/2 = 2·10⁸: borderline, and an interviewer expects better. Target O(n) or O(n log n).

**Step 3, examples.** `[1, 2, 3], k = 3` → 2. Tiny: `[5], k = 5` → 1. Tricky: `[0, 0, 0], k = 0` → 6 (all 6 subarrays), and `[1, −1], k = 0` → 1.

**Step 4, brute force.** Try every `(l, r)`, extending each sum by one element:

```java
// Brute force: O(n^2) time. Keep it as the test oracle.
int count = 0;
for (int l = 0; l < n; l++) {
    int sum = 0;
    for (int r = l; r < n; r++) {
        sum += nums[r];          // sum of nums[l..r], extended by one element
        if (sum == k) count++;
    }
}
```

**Step 5, bottleneck.** For each right end `r`, we scan every left end `l`: **re-scanning**.

**Step 6, structure.** Question 2: *fix the right end `r`.* Then question 3: *what do I need from the past?*

Define prefix sums `P[0] = 0` and `P[i] = nums[0] + … + nums[i−1]`. Then

> sum(`nums[l..r]`) = `P[r+1] − P[l]`, so the subarray works ⟺ **`P[l] = P[r+1] − k`**.

For a fixed `r`, "how many `l` work?" becomes "**how many earlier prefix values equal one specific number?**" Scanning the earlier prefixes would be O(n²) again. Instead, keep a table from *prefix value* to *how many times it has appeared so far*, with instant lookup. That table is a **hash map** (key = prefix value, value = count).

> **A tempting wrong turn.** Keep a window `[l, r]`: move `r` right, and when the sum is too big, drop elements from the left. (This *sliding window* is Ch 11.) Try it on `nums = [1, −1], k = 0`. At `r = 0` the sum is 1 > 0, so you shrink and the window empties. At `r = 1` the window `[−1]` sums to −1. You count 0, but the answer is 1.
>
> The window assumes shrinking lowers the sum and growing raises it. **Negative numbers break that.** With all values positive, the window does work (Ch 11).

**Step 7, prove it.** Every subarray has exactly one right end, so counting, for each `r`, the subarrays that end at `r` counts each subarray once. For a fixed `r`, those with sum `k` match one-to-one the `l ∈ [0, r]` with `P[l] = P[r+1] − k`. The code keeps this **invariant**: *when we process `r`, the map holds the counts of exactly `P[0], …, P[r]`.*

That invariant fixes the **order of operations**: **query first, then insert `P[r+1]`**. Insert first, and when `k = 0` you'd match `l = r + 1` (the empty subarray) and overcount by n.

**Step 8, budget.** One pass, O(1) expected work per element: **O(n) time, O(n) space**.

**Step 9, implement.**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int subarraySum(int[] nums, int k) {
        // countOfPrefix.get(p) = how many l in [0, r] have P[l] == p, where P[0] = 0 and
        // P[i] = nums[0] + ... + nums[i-1].
        Map<Integer, Integer> countOfPrefix = new HashMap<>();
        countOfPrefix.put(0, 1);              // P[0] = 0: the empty prefix
        int prefix = 0;                       // |prefix| <= 2*10^4 * 1000 = 2*10^7, fits in int
        int count = 0;
        for (int x : nums) {
            prefix += x;                                          // prefix == P[r+1]
            count += countOfPrefix.getOrDefault(prefix - k, 0);   // left ends with P[l] == P[r+1] - k
            countOfPrefix.merge(prefix, 1, Integer::sum);         // only now does P[r+1] join the past
        }
        return count;
    }
}
```

The two hash-map calls:

* `getOrDefault(key, 0)` returns the count stored under `key`, or 0 if `key` was never stored.
* `merge(key, 1, Integer::sum)` adds 1 to the count under `key`, starting at 1 if it's new. (Ch 3 §8 explains `Integer::sum`; Ch 4 §5 lists the other map idioms.)

The type check is part of the solution: the prefix stays within 2·10⁷ and `prefix − k` within 3·10⁷, so `int` is safe. With values up to 10⁹ you'd need `long` and a `Map<Long, Integer>`.

**Step 10, test.** Trace `[1, 2, 3], k = 3`:

| r | x | prefix = P[r+1] | look for P[r+1] − k | found | count | map after |
| :-: | :-: | :-: | :-: | :-: | :-: | :--- |
| 0 | 1 | 1 | −2 | 0 | 0 | {0:1, 1:1} |
| 1 | 2 | 3 | 0 | 1 | 1 | {0:1, 1:1, 3:1} |
| 2 | 3 | 6 | 3 | 1 | 2 | {0:1, 1:1, 3:1, 6:1} |

The answer is 2. ✓ Now trace `[0, 0, 0], k = 0` yourself; you should get 6.

**Step 11, reflect.**
* *Insight:* a subarray sum is the difference of two prefix sums. Fix the right end and count the matching left prefixes.
* *Signal:* counting subarrays with an additive (or XOR) property, where negatives rule out a sliding window.

<details><summary>Variations an interviewer may ask next (each solved later)</summary>

| Change | Adaptation |
| :--- | :--- |
| *Longest* subarray with sum k | Store the **first** index of each prefix value, not a count (Ch 8) |
| Sum *divisible by* k | Key the map by `P mod k`, made non-negative (Ch 8) |
| All values positive | Sliding window, O(1) space (Ch 11) |
| A 2D matrix | Fix a pair of rows, collapse the columns into one array, reuse this (Ch 8, stretch) |
</details>

### Try it now · same move

Before coding each one, write Steps 1–6 as a comment block at the top of your file. Timebox Easy at 15 minutes and Medium at 40.

1. **[Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)** *(Easy)*
2. **[Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)** *(Medium; no division)*

<details><summary>Nudges: open only after 15 minutes stuck</summary>

1. Fix the *sell* day. What do you need to know about the days before it?
2. The product of everything except `i` = (product of everything to its left) × (product of everything to its right).
</details>

<details><summary>Key</summary>

Buy/Sell → fix the sell day, keep the minimum price of the past · Product Except Self → split around i into a prefix product and a suffix product
</details>

---

## 4. Derivation B: [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)

*Move: **discard dominated candidates.***

> Given daily `temperatures` (`1 ≤ n ≤ 10⁵`, `30 ≤ t ≤ 100`), return `answer[i]` = the number of days after day `i` until a warmer temperature, or 0 if there is none.
>
> Example: `[73, 74, 75, 71, 69, 72, 76, 73]` → `[1, 1, 4, 2, 1, 1, 0, 0]`.

**Steps 1–3.** For each `i`, find the smallest `j > i` with `t[j] > t[i]`. n = 10⁵, so n² = 10¹⁰ is out. Tricky case: strictly decreasing temperatures, where nobody gets a warmer day.

**Step 4, brute force.** For each day, scan right until a warmer day. On decreasing input every scan runs to the end: about n²/2 steps.

**Step 5, bottleneck.** Re-scanning, and the scans overlap: days 3 and 4 both walk over days 5, 6, ….

**Step 6, structure.** Flip the viewpoint. Instead of each day *searching* forward, let each new day **resolve** the earlier days still waiting for an answer. Go left to right, keeping the set W of waiting days. When day `i` arrives, it answers exactly the waiting days colder than `t[i]`: they were still waiting, so nothing between them and `i` was warmer, making `i` the *first* warmer day.

What does W look like? Question 5 (throwing candidates away) gives the key fact:

> **Invariant.** The waiting days, in index order, have **non-increasing** temperatures.
>
> *Proof.* Suppose `j < j'` are both waiting and `t[j] < t[j']`. When `j'` arrived, `j` was waiting and colder, so `j'` would have resolved it. Contradiction.

So the waiting days colder than `t[i]` are always a run at the **end** of W. Remove days from the end while the last one is colder, then add `i` at the end. A list used only at its end is a **stack** (adding is a *push*, removing a *pop*); here it's an `int[]` with a `size` counter.

**Step 7, prove it.** Correctness follows from the two facts above. The stack is *non-increasing* rather than strictly decreasing because equal temperatures don't resolve each other (we need *strictly* warmer).

**Step 8, budget.** One day can pop many others, so is it O(n²)? No: **each index is pushed once and popped at most once**, so the whole run does at most 2n stack operations. That's O(n) total, **amortised O(1) per day**. That's the amortised argument of Ch 2 §3.2.

**Step 9, implement.**

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] answer = new int[n];        // 0 by default = "no warmer day"
        int[] waiting = new int[n];       // stack of indices with no warmer day found yet;
        int size = 0;                     // their temperatures are non-increasing, bottom to top
        for (int i = 0; i < n; i++) {
            while (size > 0 && temperatures[waiting[size - 1]] < temperatures[i]) {
                int j = waiting[--size];  // day i is the first day warmer than day j
                answer[j] = i - j;
            }
            waiting[size++] = i;
        }
        return answer;
    }
}
```

An `int[]` with a `size` counter is the fastest stack in Java; Ch 12 compares it with `ArrayDeque`.

**A second solution, from question 10.** Temperatures take only 71 values (30 to 100). Scan right to left, keeping `next[t]` = the nearest index to the right with temperature exactly `t`; the answer for day `i` is the minimum of `next[t]` over all `t > temperatures[i]`:

```java
int n = temperatures.length;
int[] answer = new int[n];
int[] next = new int[101];
java.util.Arrays.fill(next, Integer.MAX_VALUE);           // "never seen"
for (int i = n - 1; i >= 0; i--) {
    int nearest = Integer.MAX_VALUE;
    for (int t = temperatures[i] + 1; t <= 100; t++) nearest = Math.min(nearest, next[t]);
    answer[i] = (nearest == Integer.MAX_VALUE) ? 0 : nearest - i;
    next[temperatures[i]] = i;
}
```

That's O(71 · n) and passes too. **A tiny value range is itself a signal.** The stack solution is still the one to know: it works when temperatures go up to 10⁹.

**Step 11, reflect.**
* *Insight:* a waiting day is resolved by the first warmer day. Waiting days form a non-increasing stack, and each index is pushed and popped at most once.
* *Signal:* "for each element, the nearest element to its right (or left) that beats it."

<details><summary>Variations an interviewer may ask next (each solved later)</summary>

| Change | Adaptation |
| :--- | :--- |
| Circular array | Iterate over `2n` indices using `i % n` (Ch 12) |
| *Previous* warmer day | Scan from the right, or read the stack top before pushing |
| Warmer *or equal* | Change `<` to `<=` |
| Sum of minimums over all subarrays | Each element's previous/next smaller boundaries give its contribution (Ch 12) |
</details>

### Try it now · same move

3. **[Gas Station](https://leetcode.com/problems/gas-station/)** *(Medium)*. Write Steps 1–6 first; timebox 40 minutes.

<details><summary>Nudge: open only after 15 minutes stuck</summary>

If the total gas is at least the total cost, a valid start exists. Suppose starting at `s` runs out of gas at station `j`. Can any start between `s` and `j` do better? (That's discarding hopeless candidates.) Where does the running tank balance hit its minimum?
</details>

<details><summary>Key</summary>

Gas Station → total ≥ 0, plus "start right after the point where the running balance is lowest": every start before a failure point is hopeless
</details>

---

## 5. Derivation C: [Longest Arithmetic Subsequence of Given Difference](https://leetcode.com/problems/longest-arithmetic-subsequence-of-given-difference/)

*Move: **define the answer by its last element.***

> Given `arr` (`1 ≤ n ≤ 10⁵`) and an integer `difference` (all values in `[−10⁴, 10⁴]`), return the length of the longest subsequence in which every pair of adjacent elements differs by exactly `difference`.
>
> Example: `arr = [1, 5, 7, 8, 5, 3, 4, 2, 1], difference = −2` → `4` (`7, 5, 3, 1`).

**Steps 1–4.** We're choosing a subsequence: 2ⁿ candidates. The brute force is hopeless at n = 10⁵.

**Step 6, structure.** Question 2: *fix the last element.* Define

> `best(i)` = the length of the longest valid subsequence that **ends exactly at index `i`**.

Ask about the **last decision**: what comes just before `arr[i]`? Either nothing (length 1), or some `j < i` with `arr[j] = arr[i] − difference`, whose own subsequence should be as long as possible:

> `best(i) = 1 + max{ best(j) : j < i, arr[j] = arr[i] − difference }` (the max of nothing is 0). The answer is the largest `best(i)`.

Why must the part ending at `j` be the longest one? If a longer valid subsequence also ended at `j`, swap it in: it still ends with the value `arr[i] − difference`, so appending `arr[i]` stays valid and the result is longer. This "cut and paste" argument is called *optimal substructure*; Ch 27 builds dynamic programming on it.

Evaluating the recurrence directly is O(n²) = 10¹⁰. The new **bottleneck** is re-scanning: for each `i`, we search earlier indices *with one specific value*.

Question 3: *what's the least I need from the past?* Only this: for each value `v`, the best length so far of a subsequence ending with `v`. That's a lookup by value: a hash map.

**Step 7, the one subtle point.** When a value appears again, we **overwrite** its entry. Could we lose a better older value? No, because entries never decrease. The only write to key `x` stores `1 + entry(x − difference)` as it is *now*, and by induction `entry(x − difference)` now is at least what it was at any earlier time. (When `difference = 0`, the new value is exactly the old one plus one.)

**Step 9, implement.**

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int longestSubsequence(int[] arr, int difference) {
        // bestEndingWith.get(v) = longest valid subsequence among the elements seen so far
        // whose last element equals v. Entries never decrease, so overwriting is safe.
        Map<Integer, Integer> bestEndingWith = new HashMap<>();
        int best = 0;
        for (int x : arr) {
            int length = bestEndingWith.getOrDefault(x - difference, 0) + 1;
            bestEndingWith.put(x, length);
            best = Math.max(best, length);
        }
        return best;
    }
}
```

**O(n) expected time, O(n) space.** Question 10 applies too: values lie in `[−10⁴, 10⁴]`, so `x − difference` lies in `[−2·10⁴, 2·10⁴]`, and an `int[40_001]` with an offset of 20 000 can replace the map. That's several times faster in Java, because it avoids hashing and boxing.

**Step 11, reflect.**
* *Insight:* define the best answer ending at each element. The previous element must have value `x − d`, so the past only has to answer "best length ending with value v": a hash lookup.
* *Signal:* optimising over a subsequence where each element constrains the one before it.

<details><summary>Variations an interviewer may ask next (each solved later)</summary>

| Change | Adaptation |
| :--- | :--- |
| Any common difference (not given) | `dp[i][d]`, O(n²), Mixed Set VI |
| *Count* such subsequences | Sum instead of max; watch for overflow, usually mod 10⁹ + 7 |
| Return the subsequence itself | Store each element's predecessor, then walk back |
</details>

### Try it now · same move

4. **[Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)** *(Medium)*
5. **[Jump Game](https://leetcode.com/problems/jump-game/)** *(Medium)*

Write Steps 1–6 first; timebox 40 minutes each.

<details><summary>Nudges: open only after 15 minutes stuck</summary>

4. Fix the right end. What is the best subarray *ending here*, in terms of the best one ending one step earlier?
5. Scan left to right and remember only the furthest index you can reach so far (question 3). When does the scan fail?
</details>

<details><summary>Key</summary>

Max Subarray → best ending here (this section's move) · Jump Game → keep the furthest reachable index; fail when the scan passes it
</details>

---

## 6. Derivation D: [Magnetic Force Between Two Balls](https://leetcode.com/problems/magnetic-force-between-two-balls/)

*Move: **turn "optimise" into "decide".***

> There are `n` distinct `position`s on a line (`2 ≤ n ≤ 10⁵`, `1 ≤ position[i] ≤ 10⁹`) and `m` balls (`2 ≤ m ≤ n`). Place the balls so that the **minimum** distance between any two balls is as **large** as possible. Return that distance.
>
> Example: `position = [1, 2, 3, 4, 7], m = 3` → `3` (balls at 1, 4 and 7).

**Steps 1–4.** We're choosing m of n positions: an astronomical number of candidates. We're asked for the maximum of a minimum.

**Step 6, structure.** Optimising is hard, but *checking* a proposed answer is easy. Question 9 changes the question to

> `feasible(g)`: can I place all `m` balls so that every gap is at least `g`?

Question 4: *is it monotone?* Yes. If `feasible(g)` holds and `g' < g`, the same placement has every gap ≥ g'. Listing `g = 1, 2, 3, …`, the answers look like **T T T … T F F F**, and the answer is the **last T**.

**Finding the last T without trying every g.** Trying 1, 2, 3, … could take 10⁹ checks. Instead keep `lo`, a gap you *know* works, and `hi`, a gap you *know* fails. Check `mid`, halfway between:
* if `mid` works, the last T is at `mid` or later: move `lo` up to `mid`;
* otherwise it's before `mid`: move `hi` down to `mid`.

Each check halves the distance between them. After about 30 checks (2³⁰ ≈ 10⁹) they're adjacent, and `lo` is the answer. This is **binary search**; Ch 10 makes it a general tool.

**Deciding `feasible(g)`.** Sort the positions. Put the first ball at the smallest position, then each next ball at the **first position at least `g` beyond the previous ball**. Feasible means you placed at least `m` balls.

**Step 7, prove the greedy check ("stays ahead").** Let greedy's positions be `x₁ < x₂ < …` and take *any* valid placement `y₁ < … < y_m` with all gaps ≥ g. We claim `xₜ ≤ yₜ` for every `t` greedy reaches:

* `t = 1`: `x₁` is the smallest position, so `x₁ ≤ y₁`.
* If `xₜ ≤ yₜ`, then `y_{t+1} ≥ yₜ + g ≥ xₜ + g`, so `y_{t+1}` is a candidate for greedy's next ball. Greedy takes the *first* candidate, so `x_{t+1} ≤ y_{t+1}`.

So whenever some valid placement of m balls exists, greedy places at least m. Appendix D §6 names this argument: *greedy stays ahead*.

**Step 9, implement.** The binary search keeps an **invariant**: `lo` always works, `hi` always fails. Ch 10 shows why this one template replaces every off-by-one variant.

```java
import java.util.Arrays;

class Solution {
    public int maxDistance(int[] position, int m) {
        int[] p = position.clone();          // don't silently reorder the caller's array
        Arrays.sort(p);
        // Invariant: canPlace(lo) is true, canPlace(hi) is false.
        int lo = 1;                          // positions are distinct and m <= n, so gap 1 always works
        int hi = p[p.length - 1] - p[0] + 1; // with m >= 2, a gap wider than the whole span is impossible
        while (hi - lo > 1) {
            int mid = lo + (hi - lo) / 2;    // strictly between lo and hi
            if (canPlace(p, m, mid)) lo = mid; else hi = mid;
        }
        return lo;                           // the largest feasible gap
    }

    // Greedy: each ball goes at the leftmost position at least `gap` past the previous ball.
    private boolean canPlace(int[] p, int m, int gap) {
        int placed = 1;
        int last = p[0];
        for (int i = 1; i < p.length && placed < m; i++) {
            if (p[i] - last >= gap) {
                placed++;
                last = p[i];
            }
        }
        return placed >= m;
    }
}
```

**Step 10, test.** Sorted `[1, 2, 3, 4, 7]`, `m = 3`, starting with `lo = 1`, `hi = 7`:

| lo | hi | mid | greedy placement | feasible? |
| :-: | :-: | :-: | :--- | :-: |
| 1 | 7 | 4 | 1, then the first ≥ 5 is 7: only 2 balls | F → `hi = 4` |
| 1 | 4 | 2 | 1, 3, 7 | T → `lo = 2` |
| 2 | 4 | 3 | 1, 4, 7 | T → `lo = 3` |
| 3 | 4 | — | `hi − lo = 1`, stop | answer **3** ✓ |

**Step 8, budget.** Sorting is O(n log n), plus about 30 greedy passes of O(n): **O(n log n + n log(span))**. Everything stays below 10⁹, so `int` is safe.

**Step 11, reflect.**
* *Insight:* "maximise the minimum" becomes "is gap g achievable?". Feasibility is monotone in g, and a leftmost greedy decides it.
* *Signal:* maximise a minimum or minimise a maximum, where *checking* a candidate answer is easy.

<details><summary>Variations an interviewer may ask next (each solved later)</summary>

| Change | Adaptation |
| :--- | :--- |
| *Minimise the maximum* (ship packages in D days, split an array into k parts) | The mirror image: F…F T…T, find the first T (Ch 10) |
| Real-valued positions | Binary search on `double` with a fixed number of steps (Ch 10) |
| Return the placement | Rerun the greedy at the final answer |
</details>

### Try it now · same move

You practised this move in Ch 10. Here, prove you can rebuild it:

* Close the book and **rebuild Derivation D from a blank file**: the feasibility check, the `lo`/`hi` invariant and the loop.
* Trace your code by hand on `position = [1, 5, 9, 10], m = 3`, in a table like the one above. (You should get 4: balls at 1, 5 and 9.)

---

## 7. When you're stuck: 13 unstuck moves

When 10 minutes pass with no idea, don't stare. Work through these **in writing**, one at a time:

| # | Move | Example of it working |
| :-: | :--- | :--- |
| 1 | **Shrink.** Solve n = 1, 2, 3 by hand and tabulate the answers | The answers form a pattern or a recurrence |
| 2 | **Brute-force and print.** Run a brute force on small inputs and look at the *optimal solutions*, not just the numbers | You notice the optimum is always sorted, or always uses the maximum |
| 3 | **Fix something.** The right end, the last element, the maximum, the answer value | Derivations A, C and D |
| 4 | **Sort, or process in a better order.** By value, end time, deadline | Interval scheduling sorted by end time (Ch 14) |
| 5 | **Reverse.** Time, direction, or roles (from target to source) | "Remove edges one by one" becomes "add them in reverse" (Ch 24) |
| 6 | **Complement.** Count the bad ones; "fewest removed" = n − "most kept" | Minimum Operations to Reduce X to Zero becomes the longest middle window (Ch 11) |
| 7 | **Change what you iterate over.** Values instead of indices, answers instead of decisions, each element's contribution | Sum of subarray minimums (Ch 12) |
| 8 | **Relax a constraint.** No negatives, distinct values, k = 1. Solve that, then see what breaks when the constraint returns | Positives-only subarray sum → window; then negatives → prefix map (Derivation A) |
| 9 | **Look for an invariant.** What never changes under the allowed operations? Parity, sum, the multiset of values | Many "can you reach this state?" problems are parity checks |
| 10 | **Look for monotonicity.** If x works, does x + 1? | Derivation D |
| 11 | **Make it a graph.** States as nodes, moves as edges; fewest moves → BFS | Open the Lock (Ch 21) |
| 12 | **Massage an optimal solution.** "Any optimal answer can be changed into one with property P without getting worse" | Exchange arguments (Ch 2, Ch 26) |
| 13 | **Bound the answer.** Is it always ≤ 2? ≤ 26? Small answers can be tried one by one | Minimum Number of Days to Disconnect Island: the answer is 0, 1 or 2 (Ch 25) |

If all 13 fail, take a hint, but first write two sentences: what you tried, and why each attempt failed. That often unsticks you by itself, and when it doesn't, it turns the hint into a lesson instead of a spoiler.

### Try it now · unstuck moves

6. **[Majority Element](https://leetcode.com/problems/majority-element/)** *(Easy; follow-up: O(1) extra space)*. The easy version needs only a hash map; for the follow-up, use move 9.

**Stretch (optional):** **[Next Permutation](https://leetcode.com/problems/next-permutation/)** *(Medium)* · **[Candy](https://leetcode.com/problems/candy/)** *(Hard)*

<details><summary>Nudges: open only after 15 minutes stuck</summary>

6. Pair up and cancel two *different* elements. What survives at the end? Why must the majority element survive?
7. Next Permutation (move 1, shrink): what's the smallest change you can make near the *right* end of the array?
8. Candy (move 8, relax): there are two one-sided rules (left neighbour, right neighbour). Can you satisfy each in its own pass?
</details>

<details><summary>Key</summary>

Majority → cancellation invariant (Boyer–Moore; Appendix D §3 proves it) · Next Permutation → find the rightmost ascent, swap with the next larger element to its right, reverse the suffix · Candy → one pass from each side, then take the max
</details>

---

## 8. Where the protocol fails

It fails in predictable ways, each with a fix:

* **Pattern-guessing.** You jump to "is this a heap problem?" without Steps 4–6. *Fix:* write the brute force and its bottleneck before naming any technique.
* **An unproven greedy.** You skip Step 7, code a plausible rule, and debug something that was never correct. *Fix:* the one-sentence justification plus two minutes of trying to break it. Appendix D §8.4 has a gallery of rules that look right and aren't.
* **Over-optimising.** n ≤ 2000 and O(n²) is intended, but you spend the interview on O(n log n). *Fix:* Step 2 comes before Step 5 for a reason.
* **Working in your head.** You go in circles and forget which ideas you've rejected. *Fix:* paper.
* **Never reflecting.** The same mistake repeats. *Fix:* the two log lines, every time.

---

## 9. Recognition: the four moves

| Move | Signal in the problem | Becomes |
| :--- | :--- | :--- |
| Fix one end, query the past | Count or find the longest subarrays with an additive or XOR property | Prefix-state hashing (Ch 8) |
| Discard dominated candidates | "For each element, the nearest one to the left/right that is bigger/smaller" | Monotonic stack / deque (Ch 12) |
| Define the answer by its last element | Optimise over subsequences or sequences of choices, each depending on a few earlier ones | Dynamic programming (Ch 27–33) |
| Turn optimise into decide | "Maximise the minimum", "minimise the maximum", "the smallest x such that…", with an easy check | Binary search on the answer (Ch 10) |

**False friends:**
* "Subarray" + negative numbers looks like a sliding window, but isn't (Derivation A).
* "Maximise the minimum" where feasibility *isn't* monotone is rare, but check the monotonicity argument every time instead of assuming it.

---

## 10. Practice tracker

The practice problems are placed after the move they use. Tick them off here as you finish (edit `[ ]` to `[x]`), and log each one's insight and signal (Step 11).

| Done | Problem | Level | Where | Move |
| :-: | :--- | :-: | :-: | :--- |
| [ ] | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | §3 | Fix one end, query the past |
| [ ] | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Medium | §3 | Fix one end, query the past |
| [ ] | [Gas Station](https://leetcode.com/problems/gas-station/) | Medium | §4 | Discard hopeless candidates |
| [ ] | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | §5 | Define by the last element |
| [ ] | [Jump Game](https://leetcode.com/problems/jump-game/) | Medium | §5 | Least memory of the past |
| [ ] | [Majority Element](https://leetcode.com/problems/majority-element/) | Easy | §7 | Look for an invariant |
| [ ] | *Stretch:* [Next Permutation](https://leetcode.com/problems/next-permutation/) | Medium | §7 | Shrink |
| [ ] | *Stretch:* [Candy](https://leetcode.com/problems/candy/) | Hard | §7 | Relax a constraint |

---

## 11. Self-test

Commit to an answer before opening each one.

<details><summary>1. n ≤ 3000. Which of O(n³), O(n² log n), O(n²) fit?</summary>

n² = 9·10⁶: yes. n² log n ≈ 1.1·10⁸: borderline, probably fine with primitive arrays. n³ = 2.7·10¹⁰: no.
</details>

<details><summary>2. n, q ≤ 10⁵, and each query scans the whole array. OK?</summary>

No: 10¹⁰ operations. You need preprocessing plus O(log n) or O(1) per query.
</details>

<details><summary>3. In Derivation A, what goes wrong if you insert the current prefix before querying?</summary>

When k = 0, every r matches l = r + 1, the empty subarray, so the answer is inflated by n. For other k it happens to work, which makes it a bug your examples might never catch.
</details>

<details><summary>4. In Derivation B, why is the stack non-increasing rather than strictly decreasing?</summary>

Equal temperatures don't resolve each other, since the answer needs a strictly warmer day. So equal days sit side by side on the stack.
</details>

<details><summary>5. In Derivation D, state the monotonicity in one sentence and say why it's true.</summary>

If gap g is achievable then every smaller gap is too, because the same placement has all gaps ≥ g > g'.
</details>

<details><summary>6. A problem says "return the number of valid sequences modulo 10⁹ + 7", with n ≤ 1000. What does the modulus tell you?</summary>

You're counting something astronomically large, so you can't list it. Expect a DP (or combinatorics), probably O(n²) given n ≤ 1000.
</details>

<details><summary>7. Classify the bottleneck: "for each i, compute the maximum of a[i..i+k−1] by scanning the window".</summary>

Re-scanning. Consecutive windows share k − 1 elements, and most of them can never be a future maximum (dominance). That leads to the monotonic deque (Ch 12).
</details>

---

## 12. Exit gate: done when

Tick these off. When all are ticked, you're ready for Mixed Set II.

- [ ] I wrote my own account of how to find the idea in §1 before reading §3.
- [ ] I can rebuild Derivations A, B and D from a blank file, in under 10 minutes each, compiling first try.
- [ ] I can explain each of the four moves and its proof out loud in under 2 minutes, including the `[1, −1], k = 0` counterexample that kills the sliding window in Derivation A.
- [ ] I solved at least 5 of the 6 practice problems without opening the nudges.
- [ ] I answered the self-test (§11) before opening the answers.
- [ ] Every practice problem has an insight line and a signal line in my log.
