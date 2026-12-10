# Chapter 15 — Heaps & Ordered Sets

> **Part II** · Prerequisites: Ch 2, Ch 4 §4–6, Ch 9, Ch 13 (for merging lists)
> **Problems:** 7 worked (1 ★) · 8 practice · 3 stretch

Many problems repeatedly ask the same question of a changing collection: *what is the smallest (or largest) right now?* Sorting answers it once, but the collection keeps changing: new tasks arrive, finished ones leave, the window slides. Re-sorting every time is O(n log n) per question. A **heap** answers "the smallest" in O(1) and absorbs each change in O(log n). An **ordered set** (`TreeMap`/`TreeSet`) does more, adding arbitrary deletion and nearest-value queries, for a larger constant.

This chapter builds a heap from scratch, then covers the five patterns where interviews use heaps: the top-k, merging sorted sources, two heaps for a median, deletions in a sliding window, and greedy scheduling.

---

## 0. From zero: the binary heap

### 0.1 The idea

We want three operations to be fast: **insert**, **look at the minimum**, and **remove the minimum**. A sorted array gives O(1) minimum access but O(n) inserts. An unsorted array gives O(1) inserts but an O(n) minimum. A heap is the compromise in between: **just enough order to find the minimum, and no more.**

Picture the elements arranged as a **tree**, like a tournament bracket. Each position has up to two *children* below it and one *parent* above, and the top position is the *root*. (Ch 19 covers trees in general; here you only need parents and children.) A **min-heap** keeps one rule:

> **Heap property:** every element is ≤ its children. So the root is the minimum.

The tree is always kept **complete**: every level is full except possibly the last, which fills from the left. That shape needs no references at all. Store the elements level by level in an array, and the relationships become arithmetic:

```text
            index 0 (root)
           /              \
       index 1           index 2
       /     \           /     \
   index 3  index 4  index 5  index 6
```

> children of `i`: `2i + 1` and `2i + 2`   ·   parent of `i`: `(i − 1) / 2`

A complete tree with n elements has about log₂ n levels. That height is the cost of every update.

### 0.2 The operations

* **Insert:** put the new element in the first free slot (the end of the array), then **sift it up**. While it's smaller than its parent, swap the two. The only place the heap property can be broken is between the new element and its parent, and each swap moves that problem one level up. **O(log n).**
* **Remove the minimum:** the root is the answer. Move the **last** element into the root, shrink the array, then **sift it down**. While it's larger than its smaller child, swap with that child. **O(log n).**
* **Peek:** the root. **O(1).**

**The same heap, two views.** The array `[1, 3, 2, 7, 4, 5]` is a valid min-heap: read level by level, it's this tree.

```text
               1                 index:  0  1  2  3  4  5
            /     \              value:  1  3  2  7  4  5
           3       2
          / \     /              Check: 1 ≤ 3, 2;   3 ≤ 7, 4;   2 ≤ 5.
         7   4   5               Not sorted (3 comes before 2), but the root is the minimum.
```

**push(0):** place it in the first free slot (index 6, the child of index 2), then sift up.

```text
[1 3 2 7 4 5 0]    0 < parent 2 (index 2): swap    →  [1 3 0 7 4 5 2]
[1 3 0 7 4 5 2]    0 < parent 1 (index 0): swap    →  [0 3 1 7 4 5 2]
                   index 0 is the root: stop              2 swaps = the tree's height
```

**pop()** on that heap: the answer is the root, 0. Move the last element (2) into the root, then sift down.

```text
[2 3 1 7 4 5]      children 3, 1: the smaller is 1, and 2 > 1: swap    →  [1 3 2 7 4 5]
[1 3 2 7 4 5]      index 2's only child is 5, and 2 ≤ 5: stop
```

Each operation walks one root-to-leaf path at most, so it costs O(log n). Sift-down swaps with the **smaller** child: swapping with the larger one would put it above the smaller one, breaking the rule.

### 0.3 Heapify in O(n), not O(n log n)

Building a heap from n elements with n inserts costs O(n log n). Faster: put everything in the array, then **sift down every position from the last parent back to the root**. It's correct because, by the time position i is processed, both of its children are already roots of valid heaps, and sifting i down merges them into one.

**Why it's O(n).** A sift-down costs at most the height *below* the node. Half the nodes are leaves (cost 0), a quarter have height 1, an eighth height 2, and so on. The total is n · (0/2 + 1/4 + 2/8 + 3/16 + …) ≤ n. Most nodes are near the bottom, where sifting is cheap.

### Worked P0 *(custom)* · Build a binary min-heap

```java
final class MinHeap {
    private int[] a = new int[16];
    private int size = 0;                      // the heap is a[0, size)

    void push(int x) {
        if (size == a.length) a = Arrays.copyOf(a, size * 2);
        a[size] = x;
        siftUp(size++);
    }

    int peek() {
        if (size == 0) throw new NoSuchElementException();
        return a[0];
    }

    int pop() {
        if (size == 0) throw new NoSuchElementException();
        int min = a[0];
        a[0] = a[--size];                      // move the last element to the root,
        siftDown(0);                           // and let it sink to its place
        return min;
    }

    int size() { return size; }

    private void siftUp(int i) {
        while (i > 0) {
            int parent = (i - 1) / 2;
            if (a[parent] <= a[i]) break;      // the heap property holds: done
            swap(i, parent);
            i = parent;
        }
    }

    private void siftDown(int i) {
        while (true) {
            int left = 2 * i + 1, right = left + 1, smallest = i;
            if (left < size && a[left] < a[smallest]) smallest = left;
            if (right < size && a[right] < a[smallest]) smallest = right;
            if (smallest == i) break;          // both children are larger: done
            swap(i, smallest);
            i = smallest;
        }
    }

    private void swap(int i, int j) { int t = a[i]; a[i] = a[j]; a[j] = t; }

    static MinHeap heapify(int[] values) {     // O(n)
        MinHeap h = new MinHeap();
        h.a = Arrays.copyOf(values, Math.max(16, values.length));
        h.size = values.length;
        for (int i = h.size / 2 - 1; i >= 0; i--) h.siftDown(i);   // every parent, bottom-up
        return h;
    }
}
```

Verify it against `PriorityQueue<Integer>` with 100 000 random push/pop/peek operations, using the Ch 5 harness pattern.

**Heap sort** falls out for free: heapify (O(n)), then pop n times (O(n log n)). Done in place with a max-heap, it sorts in O(n log n) worst case with O(1) extra space. That's merge sort's guarantee without its buffer, at the cost of stability and cache-friendliness.

**Java's `PriorityQueue`** is exactly this structure, generic over a comparator (Ch 4 §4). Remember its limits:
* `remove(x)` and `contains(x)` are O(n) scans;
* iteration order isn't sorted;
* it has no "decrease the priority of x" operation. Insert a new entry and ignore the stale one (lazy deletion, §4).

**Common misconceptions:**

| Belief | Reality |
| :--- | :--- |
| "A heap is a sorted array" | Only the root is guaranteed; siblings and cousins are in no particular order |
| "Printing a `PriorityQueue` shows its elements in order" | It prints the array order. Pop repeatedly to get sorted order |
| "`new PriorityQueue<>()` gives the largest first" | It's a **min**-heap. For a max-heap, use `Collections.reverseOrder()` or a comparator |
| "Building a heap from n elements is O(n log n)" | n pushes are; heapify (§0.3) is O(n) |
| "Changing an element's priority in place is fine" | The heap doesn't notice, and its order breaks. Remove and re-insert, or use lazy deletion |

### 0.4 Ordered sets: what `TreeMap` is underneath

A `TreeMap` / `TreeSet` is a **balanced binary search tree**. Its elements are arranged so that walking the tree in a particular order visits them sorted, and its height is kept at O(log n) by automatic rebalancing. Ch 20 builds binary search trees and explains why balance matters. For now, the contract is what counts:

| Need | Heap (`PriorityQueue`) | Ordered set (`TreeMap` / `TreeSet`) |
| :--- | :--- | :--- |
| Minimum *or* maximum | O(1) peek (one end only) | O(log n), **both ends** |
| Insert, remove the min | O(log n) | O(log n) |
| Remove an **arbitrary** element | O(n) | **O(log n)** |
| Nearest value (`floor`, `ceiling`) | ✗ | O(log n) |
| Duplicates | ✓ | Need counts (multiset), or a tie-breaking comparator (Ch 4 §6) |
| Constant factor | small | larger |

**Rule of thumb:** use a heap when you only ever need the extreme value. Use an ordered set when you also delete arbitrary elements, need both ends, or ask for neighbours.

---

## 1. Attempt first ★

> **[Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) (15 minutes).** Design a class that receives numbers one at a time and, after each one, returns the k-th largest number seen so far. Sorting everything after every number is too slow.

---

## 2. A bounded heap for the top k

### Worked P1 · [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

The k-th largest of everything seen so far is the **smallest of the k largest**. So keep exactly the k largest values in a **min-heap**. Its root is the answer, and when a new value arrives, the root is the one to evict.

```java
class KthLargest {
    private final PriorityQueue<Integer> topK = new PriorityQueue<>();   // min-heap holding the k largest so far
    private final int k;

    public KthLargest(int k, int[] nums) {
        this.k = k;
        for (int x : nums) add(x);
    }

    public int add(int val) {
        topK.offer(val);
        if (topK.size() > k) topK.poll();     // the smallest of k + 1 values can never be the k-th largest again
        return topK.peek();
    }
}
```

> **Invariant:** `topK` holds the k largest values seen so far. (Once k + 1 values are present, the smallest of them is below k others, and new values only add more.)

O(log k) per value and O(k) space. That's far better than sorting when k is much smaller than n.

**The direction is counter-intuitive, so learn it as a rule:** for the k **largest**, use a **min**-heap of size k (evict the smallest); for the k **smallest**, use a **max**-heap of size k. For a *static* array, quickselect is O(n) expected (Ch 9 §3). The heap wins for **streams**, and when you need a worst-case guarantee.

---

## 3. Merging k sorted sources: the frontier

### Worked P2a · [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)

> Merge k sorted linked lists (N nodes in total) into one sorted list.

The next node of the result is **the smallest of the k current heads**. Keep those heads in a heap. Pop the smallest, append it, and push its successor:

```java
public ListNode mergeKLists(ListNode[] lists) {
    PriorityQueue<ListNode> heads = new PriorityQueue<>((x, y) -> Integer.compare(x.val, y.val));
    for (ListNode head : lists) if (head != null) heads.offer(head);
    ListNode dummy = new ListNode(0), tail = dummy;          // Ch 13's dummy-node habit
    while (!heads.isEmpty()) {
        ListNode smallest = heads.poll();                     // the smallest remaining node overall
        tail.next = smallest;
        tail = smallest;
        if (smallest.next != null) heads.offer(smallest.next);   // its successor joins the frontier
    }
    return dummy.next;
}
```

**O(N log k)**: each node passes through a heap of size at most k once. (Merging the lists in pairs, like merge sort's tree, also gives O(N log k).)

**The general idea is a frontier.** The heap holds, for each sorted source, its **next unused element**. The overall next element is always the smallest one in the frontier, because each source is sorted, so nothing behind its front can be smaller.

### Worked P2b · [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)

> Given two sorted arrays, return the k pairs `(nums1[i], nums2[j])` with the smallest sums.

There are n₁ · n₂ pairs, too many to generate. But look at them as a grid: row i holds the pairs `(i, 0), (i, 1), …`, and **each row is sorted by sum** because `nums2` is sorted. That's k-way merging again, with one source per row:
* Start the frontier with `(i, 0)` for each row. Only the first k rows matter: row k and below sit behind at least k pairs with smaller or equal sums.
* Pop the smallest pair, output it, and push the next pair in its row, `(i, j + 1)`.

```java
public List<List<Integer>> kSmallestPairs(int[] nums1, int[] nums2, int k) {
    // Entries are {i, j}. Sums are within ±2·10^9, which still fits in int.
    PriorityQueue<int[]> frontier = new PriorityQueue<>((p, q) ->
            Integer.compare(nums1[p[0]] + nums2[p[1]], nums1[q[0]] + nums2[q[1]]));
    for (int i = 0; i < Math.min(k, nums1.length); i++) frontier.offer(new int[] {i, 0});
    List<List<Integer>> result = new ArrayList<>();
    while (result.size() < k && !frontier.isEmpty()) {
        int[] p = frontier.poll();
        result.add(List.of(nums1[p[0]], nums2[p[1]]));
        if (p[1] + 1 < nums2.length) frontier.offer(new int[] {p[0], p[1] + 1});   // the next pair in this row
    }
    return result;
}
```

That's O(k log k). The same frontier idea produces the n-th Ugly Number (practice), the k-th smallest in a sorted matrix (the heap alternative to Ch 10's binary search), and Dijkstra's algorithm (Ch 23), where the frontier holds the nodes whose distance is known to be achievable.

---

## 4. Two heaps for the middle, and lazy deletion

### Worked P3 · [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

> Support `addNum(x)` and `findMedian()` over a growing stream.

The median splits the data into a **smaller half** and a **larger half**. Keep each half in a heap, oriented so its *inner* end is on top:
* `low`: a **max**-heap of the smaller half, whose top is the largest of the small values;
* `high`: a **min**-heap of the larger half, whose top is the smallest of the large values.

> **Invariants:** every value in `low` ≤ every value in `high`, and `low` has the same number of elements as `high`, or exactly one more. The median is then `low`'s top (odd count), or the average of the two tops (even count).

```java
class MedianFinder {
    private final PriorityQueue<Integer> low = new PriorityQueue<>(Collections.reverseOrder());   // max-heap
    private final PriorityQueue<Integer> high = new PriorityQueue<>();                            // min-heap

    public void addNum(int num) {
        low.offer(num);
        high.offer(low.poll());               // move low's largest up: restores "low <= high"
        if (high.size() > low.size()) low.offer(high.poll());   // restore the size rule
    }

    public double findMedian() {
        return low.size() > high.size() ? low.peek() : (low.peek() + (double) high.peek()) / 2.0;
    }
}
```

O(log n) per insert and O(1) per query. The `(double)` cast keeps the sum of two large `int`s from overflowing.

### Worked P4 · [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/)

> Return the median of every window of length k.

Now elements also **leave**, and they can leave from either half. A heap can't remove an arbitrary element efficiently. There are two standard fixes:
* **Lazy deletion.** Leave departed elements inside the heaps, record them in a "to delete" count map, and discard them only when they reach a heap's top. Keep separate counts of the *valid* sizes. It's fiddly, but it's the general pattern. Stock Price Fluctuation (practice) and Dijkstra (Ch 23) both use it.
* **Ordered sets** for the two halves, which support O(log n) arbitrary removal directly. This is simpler to get right in Java.

**Lazy deletion, written out.** A `PriorityQueue` plus a map of "copies still to discard". `remove(x)` only records the debt; `prune()` pays it when a deleted value reaches the top, which is the only place it could ever be noticed:

```java
// A min-heap with remove(x), all operations O(log n) amortised.
final class LazyHeap {
    private final PriorityQueue<Integer> heap = new PriorityQueue<>();
    private final Map<Integer, Integer> toDelete = new HashMap<>();   // value -> copies still to discard
    private int size = 0;                                             // valid elements only

    void add(int x)    { heap.offer(x); size++; }
    void remove(int x) { toDelete.merge(x, 1, Integer::sum); size--; } // x must currently be present
    int peek()         { prune(); return heap.peek(); }
    int poll()         { prune(); size--; return heap.poll(); }
    int size()         { return size; }

    private void prune() {                        // discard deleted copies sitting on top
        while (!heap.isEmpty()) {
            Integer top = heap.peek(), pending = toDelete.get(top);
            if (pending == null) return;          // the top is a valid element
            heap.poll();
            if (pending == 1) toDelete.remove(top); else toDelete.put(top, pending - 1);
        }
    }
}
```

**Why it's correct:** a deleted copy that's still buried can't affect `peek` or `poll`; only the top matters, and `prune` cleans the top before anyone reads it. **Why it's fast:** each value enters the heap once and leaves it once (either as a real `poll` or in `prune`), so the total work is O(log n) per operation, amortised. **Keep `size` yourself:** `heap.size()` still counts the buried, deleted copies. Dijkstra's "skip stale entries" (Ch 23) is the same idea without the map: a stale entry is recognised by comparing it with `dist[]`.

With ordered sets, store **indices**, and compare them by value, breaking ties by index. Then equal values stay distinct elements (Ch 4 §6's comparator-equality trap).

```java
public double[] medianSlidingWindow(int[] nums, int k) {
    Comparator<Integer> byValue = (i, j) -> nums[i] != nums[j] ? Integer.compare(nums[i], nums[j])
                                                               : Integer.compare(i, j);
    TreeSet<Integer> low = new TreeSet<>(byValue), high = new TreeSet<>(byValue);   // indices
    double[] result = new double[nums.length - k + 1];
    for (int i = 0; i < nums.length; i++) {
        if (i >= k) {                                         // the element leaving the window
            int out = i - k;
            if (!low.remove(out)) high.remove(out);
        }
        low.add(i);
        high.add(low.pollLast());                             // keep every value in low <= every value in high
        while (high.size() > low.size()) low.add(high.pollFirst());   // low has the same size, or one more
        if (i >= k - 1) {
            result[i - k + 1] = (k % 2 == 1) ? nums[low.last()]
                    : ((double) nums[low.last()] + nums[high.first()]) / 2.0;
        }
    }
    return result;
}
```

O(n log k). Work through the four cases (k even or odd, the departing element in `low` or in `high`) to convince yourself that the single `while` always restores the size rule.

---

## 5. Greedy scheduling: counts first, then the heap

### Worked P5 · [Task Scheduler](https://leetcode.com/problems/task-scheduler/)

> Tasks (letters) must each run for one unit of time. Two runs of the same task need at least `n` idle-or-other units between them. Return the minimum total time.

A simulation with a max-heap of remaining counts works: each round, run the n + 1 most frequent remaining tasks. But the structure gives a formula, and its proof is the real lesson.

Let `f` be the highest frequency and `m` the number of tasks that have it.
* **Lower bound.** The most frequent task runs f times, with at least n units between consecutive runs. That takes at least `(f − 1)(n + 1) + 1` units. Each of the other m − 1 tasks with frequency f also needs a slot after the last "frame" begins, so the time is at least **`(f − 1)(n + 1) + m`**. It's also at least the **number of tasks**, since each takes a unit.
* **Achievable.** Lay out f frames of n + 1 slots (the last frame has only m). Put the most frequent tasks first in each frame, then fill the remaining slots *column by column* with the other tasks, most frequent first. Copies of a task in consecutive frames sit at least a frame apart, so the cooldown holds. If there are more tasks than slots, widen the frames. Then no slot is ever idle, and the time is exactly the number of tasks.

```java
public int leastInterval(char[] tasks, int n) {
    int[] count = new int[26];
    for (char t : tasks) count[t - 'A']++;
    int maxFreq = 0, tasksWithMax = 0;
    for (int c : count) {
        if (c > maxFreq) { maxFreq = c; tasksWithMax = 1; }
        else if (c == maxFreq) tasksWithMax++;
    }
    int framed = (maxFreq - 1) * (n + 1) + tasksWithMax;   // forced by the most frequent tasks
    return Math.max(framed, tasks.length);                  // overflow case: no idling needed at all
}
```

**When there's no formula, simulate with a heap.** Reorganize String (practice) is the n = 1 version that asks for the actual arrangement: repeatedly place the most frequent remaining letter that differs from the last one placed. Single-Threaded CPU and Process Tasks Using Servers (practice) are heap-driven simulations over time: one heap orders the *available* jobs, and another orders the *busy* resources by when they become free.

---

## 6. Where heaps break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Delete or update an arbitrary element | O(n) in `PriorityQueue` | Lazy deletion (§4), or an ordered set |
| Need the **k-th** element, not the top | A heap only exposes its root | Two heaps (median), an ordered set, or a Fenwick tree over values (Ch 34) |
| Need nearest values (floor / ceiling) | A heap has no order beyond the root | `TreeMap` / `TreeSet` |
| Static top-k | The heap costs O(n log k) | Quickselect O(n) (Ch 9), or buckets if the keys are small (Ch 9 §4) |
| A priority changes after insertion | Corrupts the heap silently (Ch 4 §4) | Reinsert and skip stale entries |

---

## 7. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| A k-way merge of huge files | External sort: sort chunks, then a heap of the chunk heads (Ch 9 §7) |
| The smallest range containing an element from each of k lists | A frontier heap, plus a running maximum (stretch) |
| Choose up to k projects to maximise capital | Sort by cost; a max-heap of the affordable profits (stretch, IPO) |
| Rooms that get reassigned as meetings end | Two heaps: free rooms by number, busy rooms by end time (stretch, Meeting Rooms III) |
| Shortest paths with weights | Dijkstra: the frontier heap with lazy deletion (Ch 23) |
| "Undo" a bad earlier choice | A regret heap: keep the past choices and swap out the worst (Ch 26; Furthest Building, practice) |

---

## 8. Recognition

**Signals:**
* "The **k-th** largest / smallest", "the **top k**", "the k closest", especially in a **stream**.
* **Repeatedly take** the smallest or largest remaining item, while new items keep arriving.
* **Merge** several sorted sequences, or generate items in sorted order from several "rows".
* The **median** (or another quantile) of a stream or window.
* **Simulations over time**: "process the job that finishes / arrives first", "the server that frees up first".
* An extreme value plus **arbitrary removal** or neighbours → an ordered set instead.

**False friends:** "the k-th smallest of a static array" (quickselect), and "the top k by frequency" with small counts (buckets, Ch 9).

---

## 9. Implementation traps

| Trap | Fix |
| :--- | :--- |
| A min-heap where a max-heap was needed, or vice versa | Say the eviction rule out loud: "the k largest → evict the smallest → min-heap" |
| A subtracting comparator (`(a, b) -> a - b`) | `Integer.compare` / `Long.compare` |
| Mutating an element that is already in the heap | Reinsert it; skip stale entries |
| `int x = pq.poll()` on an empty heap | Check `isEmpty()` first |
| A `TreeSet` comparator without a tie-break | Equal values vanish. Break ties by index |
| Overflowing an average of two `int`s | Cast to `double` (or `long`) before adding |
| Expecting `PriorityQueue` iteration or `toString()` to be sorted | Poll repeatedly |

---

## 10. Practice

1. **[Ugly Number II](https://leetcode.com/problems/ugly-number-ii/)** *(Medium)*
2. **[Reorganize String](https://leetcode.com/problems/reorganize-string/)** *(Medium)*
3. **[Single-Threaded CPU](https://leetcode.com/problems/single-threaded-cpu/)** *(Medium)*
4. **[Process Tasks Using Servers](https://leetcode.com/problems/process-tasks-using-servers/)** *(Medium)*
5. **[Furthest Building You Can Reach](https://leetcode.com/problems/furthest-building-you-can-reach/)** *(Medium)*
6. **[Maximum Subsequence Score](https://leetcode.com/problems/maximum-subsequence-score/)** *(Medium)*
7. **[Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/)** *(Medium)*
8. **[Design a Number Container System](https://leetcode.com/problems/design-a-number-container-system/)** *(Medium)*

**Stretch:** **[IPO](https://leetcode.com/problems/ipo/)** *(Hard)* · **[Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/)** *(Hard)* · **[Meeting Rooms III](https://leetcode.com/problems/meeting-rooms-iii/)** *(Hard)*

<details><summary>Nudges</summary>

1. Ugly II: every ugly number is 2×, 3× or 5× a smaller one. Use a min-heap of candidates plus a set to skip duplicates (or three pointers into the list built so far). Use `long`.
2. Reorganize: it's impossible if some letter appears more than ⌈n/2⌉ times. Otherwise place the most frequent letter that differs from the previous one; a max-heap of (count, letter).
3. CPU: sort the tasks by arrival time. When the CPU is free, push every task that has arrived into a heap ordered by (processing time, index). If none has arrived, jump ahead in time.
4. Servers: two heaps. Free servers ordered by (weight, index); busy servers ordered by (free time, weight, index). Use `long` time.
5. Furthest Building: use ladders on the k largest climbs, bricks on the rest. Keep a min-heap of the climbs given ladders; when there are too many, convert the smallest to bricks.
6. Subsequence Score: sort the pairs by `nums2` descending. With each `nums2` as the minimum, you want the largest k `nums1` values seen so far: a min-heap of size k plus a running sum (`long`).
7. Stock Price: a map from timestamp to price (corrections overwrite), plus max and min heaps of (price, timestamp). Discard heap tops whose price no longer matches the map (lazy deletion).
8. Number Container: a map index → number, plus a map number → `TreeSet` of indices. Changing an index removes it from the old number's set.
9. Stretch, IPO: sort the projects by capital. Push every affordable project's profit into a max-heap and take the largest k times.
10. Stretch, Smallest Range: a frontier with one element per list, plus the current maximum. The range is [heap min, max]. Advance the list the minimum came from, and stop when any list runs out.
11. Stretch, Meeting Rooms III: sort the meetings by start. Free rooms by number; busy rooms by (end time, room). A meeting that must wait is delayed until the earliest room frees up, and keeps its duration.
</details>

<details><summary>Key</summary>

Ugly II → P2 frontier · Reorganize → P5 · Single-Threaded CPU → heap-driven simulation · Servers → two heaps over time · Furthest Building → a regret heap (keep ladders for the largest climbs) · Subsequence Score → sort + P1 · Stock Price → P4 lazy deletion · Number Container → map of TreeSets (§0.4) · IPO → sort + a heap of the affordable projects · Smallest Range → P2 with max tracking · Meeting Rooms III → two-heap simulation
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class); design problems are the full class. Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Ugly Number II</summary>

**Idea.** Every ugly number except 1 is 2×, 3× or 5× a smaller ugly number. So run a frontier (P2): a min-heap of ugly numbers found but not yet taken. Pop the smallest, which is the next ugly number in order, and push its three multiples. A `HashSet` stops the same number from entering twice.

```java
public int nthUglyNumber(int n) {
    PriorityQueue<Long> frontier = new PriorityQueue<>();   // ugly numbers found but not yet taken
    Set<Long> seen = new HashSet<>();                       // everything ever put in the frontier
    frontier.offer(1L);
    seen.add(1L);
    long ugly = 1;
    for (int i = 0; i < n; i++) {
        ugly = frontier.poll();                             // the (i + 1)-th smallest ugly number
        for (long factor : new long[] {2, 3, 5}) {
            long next = ugly * factor;
            if (seen.add(next)) frontier.offer(next);       // add() is false for a repeat like 6 = 2·3 = 3·2
        }
    }
    return (int) ugly;
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** Without the set, 6 enters as 2·3 and again as 3·2, and you count it twice. The values pushed run past `int` (the 1690th ugly number is 2 123 366 400, and the frontier holds 5× that), so the heap holds `long`. Test `n = 1` → 1 and `n = 1690`.

</details>

<details><summary>Solution 2 · Reorganize String</summary>

**Idea.** First the impossible case: a letter with more than ⌈n/2⌉ copies can't be spread out. Otherwise place letters one at a time, always the most frequent remaining one that differs from the letter just placed. The just-placed letter is **held out of the heap** for one step, so the heap's top is automatically a different letter.

```java
public String reorganizeString(String s) {
    int[] count = new int[26];
    for (char c : s.toCharArray()) count[c - 'a']++;
    PriorityQueue<int[]> heap = new PriorityQueue<>((p, q) ->      // {count, letter}, most frequent first
            p[0] != q[0] ? Integer.compare(q[0], p[0]) : Integer.compare(p[1], q[1]));
    for (int letter = 0; letter < 26; letter++) {
        if (count[letter] > (s.length() + 1) / 2) return "";       // more than ⌈n/2⌉ copies: impossible
        if (count[letter] > 0) heap.offer(new int[] {count[letter], letter});
    }
    StringBuilder sb = new StringBuilder();
    int[] held = null;                       // the letter just placed: kept out of the heap for one step
    while (!heap.isEmpty()) {
        int[] top = heap.poll();             // the most frequent letter that differs from the last one
        sb.append((char) ('a' + top[1]));
        top[0]--;
        if (held != null && held[0] > 0) heap.offer(held);   // the previous letter may be used again
        held = top;
    }
    return sb.length() == s.length() ? sb.toString() : "";
}
```

**Complexity:** O(n log 26) = O(n) time.

**Trap:** Never change a count while its entry sits inside the heap (§9). Here the count is decreased only while the entry is held out, and it goes back in afterwards. Test `"aab"` → `"aba"`, `"aaab"` → `""` and a single letter.

</details>

<details><summary>Solution 3 · Single-Threaded CPU</summary>

**Idea.** A heap-driven simulation. Sort the task indices by arrival time. Whenever the CPU is free, push every task that has arrived into a heap ordered by (processing time, index), and run the top one to completion. If nothing has arrived yet, jump the clock to the next arrival instead of ticking one second at a time.

```java
public int[] getOrder(int[][] tasks) {
    int n = tasks.length;
    Integer[] byArrival = new Integer[n];                  // task indices, sorted by enqueue time
    for (int i = 0; i < n; i++) byArrival[i] = i;
    Arrays.sort(byArrival, (x, y) -> Integer.compare(tasks[x][0], tasks[y][0]));
    PriorityQueue<Integer> ready = new PriorityQueue<>((x, y) ->   // shortest processing time, then smallest index
            tasks[x][1] != tasks[y][1] ? Integer.compare(tasks[x][1], tasks[y][1]) : Integer.compare(x, y));
    int[] order = new int[n];
    long time = 0;                                         // can reach ~10^5 · 10^9: long
    int next = 0, done = 0;
    while (done < n) {
        if (ready.isEmpty() && time < tasks[byArrival[next]][0]) {
            time = tasks[byArrival[next]][0];              // CPU idle: jump ahead to the next arrival
        }
        while (next < n && tasks[byArrival[next]][0] <= time) ready.offer(byArrival[next++]);
        int task = ready.poll();
        order[done++] = task;
        time += tasks[task][1];                            // run it to completion
    }
    return order;
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** `time` must be `long`: up to 10⁵ tasks of 10⁹ each. The idle jump is needed: without it, `ready.poll()` returns `null` when the CPU is waiting for the next task. Test all tasks arriving at once (example 2) and a gap between arrivals.

</details>

<details><summary>Solution 4 · Process Tasks Using Servers</summary>

**Idea.** Two heaps over time. `free` holds the idle servers by (weight, index). `busy` holds the working servers by the time they finish. Task j can't start before second j, nor before the previous task started. If no server is free, the clock jumps to the first finish time. Then every server finished by now moves back to `free`, and the task takes the top one.

```java
public int[] assignTasks(int[] servers, int[] tasks) {
    PriorityQueue<Integer> free = new PriorityQueue<>((x, y) ->        // smallest weight, then smallest index
            servers[x] != servers[y] ? Integer.compare(servers[x], servers[y]) : Integer.compare(x, y));
    PriorityQueue<long[]> busy = new PriorityQueue<>((p, q) -> Long.compare(p[0], q[0]));   // {free time, server}
    for (int i = 0; i < servers.length; i++) free.offer(i);
    int[] assigned = new int[tasks.length];
    long time = 0;                                     // delays pile up past 2·10^9: long
    for (int j = 0; j < tasks.length; j++) {
        time = Math.max(time, j);                      // task j arrives at second j
        if (free.isEmpty()) time = Math.max(time, busy.peek()[0]);   // nobody free: wait for the first to finish
        while (!busy.isEmpty() && busy.peek()[0] <= time) free.offer((int) busy.poll()[1]);
        int server = free.poll();
        assigned[j] = server;
        busy.offer(new long[] {time + tasks[j], server});
    }
    return assigned;
}
```

**Complexity:** O((n + m) log n) time.

**Trap:** `time` and the finish times must be `long`: with one server, 2·10⁵ tasks of 2·10⁵ seconds end near 4·10¹⁰. Release **all** servers that are done before picking, so that the free heap (not the busy heap) breaks ties by weight and index.

</details>

<details><summary>Solution 5 · Furthest Building You Can Reach</summary>

**Idea.** A regret heap. Ladders are best spent on the largest climbs, but you don't know them in advance. So give every climb a ladder at first, keeping those climbs in a min-heap. When there are more climbs than ladders, take the smallest one back and pay for it in bricks. Stop as soon as the bricks run out.

```java
public int furthestBuilding(int[] heights, int bricks, int ladders) {
    PriorityQueue<Integer> laddered = new PriorityQueue<>();   // min-heap: the climbs that currently get a ladder
    for (int i = 0; i + 1 < heights.length; i++) {
        int climb = heights[i + 1] - heights[i];
        if (climb <= 0) continue;                              // going down or level is free
        laddered.offer(climb);                                 // give it a ladder for now
        if (laddered.size() > ladders) bricks -= laddered.poll();   // too many: the smallest climb pays in bricks
        if (bricks < 0) return i;                              // can't make the step from i to i + 1
    }
    return heights.length - 1;
}
```

**Complexity:** O(n log L) time, where L is the number of ladders.

**Trap:** Return `i`, the building you are standing on, not `i + 1`. Going down or staying level costs nothing, so skip it. Test `ladders = 0`, and an array of one building.

</details>

<details><summary>Solution 6 · Maximum Subsequence Score</summary>

**Idea.** Sort the indices by `nums2`, largest first. When you reach index i, every index seen so far has `nums2 ≥ nums2[i]`, so if i is the minimum, the best choice is the k largest `nums1` values seen so far. That's P1: a min-heap of size k plus a running sum.

```java
public long maxScore(int[] nums1, int[] nums2, int k) {
    int n = nums1.length;
    Integer[] order = new Integer[n];
    for (int i = 0; i < n; i++) order[i] = i;
    Arrays.sort(order, (x, y) -> Integer.compare(nums2[y], nums2[x]));   // nums2 descending
    PriorityQueue<Integer> topK = new PriorityQueue<>();   // min-heap: the k largest nums1 values so far
    long sum = 0, best = 0;                                // sum up to 10^10, score up to 10^15: long
    for (int i : order) {
        topK.offer(nums1[i]);
        sum += nums1[i];
        if (topK.size() > k) sum -= topK.poll();           // drop the smallest: keep the k largest
        if (topK.size() == k) best = Math.max(best, sum * nums2[i]);   // nums2[i] is the smallest nums2 so far
    }
    return best;
}
```

**Complexity:** O(n log n) time.

**Trap:** The sum reaches 10¹⁰ and the score 10¹⁵, so both are `long`. Only score once the heap holds exactly k values. If index i itself is evicted, the score `sum · nums2[i]` is too low, never too high, so it does no harm.

</details>

<details><summary>Solution 7 · Stock Price Fluctuation</summary>

**Idea.** A map from timestamp to its latest price answers `current`. For `maximum` and `minimum`, push every update into a max-heap and a min-heap of (price, timestamp). A correction leaves the old entry in the heaps; it's stale, and we discard it only when it reaches a top (lazy deletion, P4). An entry is stale when its price no longer matches the map.

```java
class StockPrice {
    private final Map<Integer, Integer> priceAt = new HashMap<>();   // timestamp -> its latest (corrected) price
    private final PriorityQueue<int[]> maxHeap = new PriorityQueue<>((p, q) -> Integer.compare(q[0], p[0]));
    private final PriorityQueue<int[]> minHeap = new PriorityQueue<>((p, q) -> Integer.compare(p[0], q[0]));
    private int latest = 0;                                          // the largest timestamp seen

    public StockPrice() {}

    public void update(int timestamp, int price) {
        priceAt.put(timestamp, price);                    // a correction overwrites the old price
        latest = Math.max(latest, timestamp);
        maxHeap.offer(new int[] {price, timestamp});      // the old entry stays in the heaps, now stale
        minHeap.offer(new int[] {price, timestamp});
    }

    public int current() { return priceAt.get(latest); }

    public int maximum() { return validTop(maxHeap); }

    public int minimum() { return validTop(minHeap); }

    // Lazy deletion: throw away tops whose price was corrected later.
    private int validTop(PriorityQueue<int[]> heap) {
        while (heap.peek()[0] != priceAt.get(heap.peek()[1])) heap.poll();
        return heap.peek()[0];
    }
}
```

**Complexity:** O(log n) amortised per operation.

**Trap:** `current` is the price at the **largest timestamp**, not the most recent call. Updates can arrive out of order. Test correcting the current maximum (example: timestamp 1 goes from 10 to 3, and the maximum becomes 5).

</details>

<details><summary>Solution 8 · Design a Number Container System</summary>

**Idea.** A map from index to number, and a map from number to a `TreeSet` of its indices. `find` is the smallest index in the set. `change` must first take the index out of its old number's set, which is why the first map exists.

```java
class NumberContainers {
    private final Map<Integer, Integer> numberAt = new HashMap<>();            // index -> number
    private final Map<Integer, TreeSet<Integer>> indicesOf = new HashMap<>();  // number -> its indices, sorted

    public NumberContainers() {}

    public void change(int index, int number) {
        Integer old = numberAt.put(index, number);         // put() returns the previous number, or null
        if (old != null) indicesOf.get(old).remove(index); // the index no longer holds the old number
        indicesOf.computeIfAbsent(number, x -> new TreeSet<>()).add(index);
    }

    public int find(int number) {
        TreeSet<Integer> indices = indicesOf.get(number);
        return (indices == null || indices.isEmpty()) ? -1 : indices.first();
    }
}
```

**Complexity:** O(log n) per operation.

**Trap:** Forgetting to remove the index from the old number's set makes `find(old)` return an index that now holds a different number. A number whose set became empty must return −1. Test `change` to the same number twice.

</details>

<details><summary>Solution Stretch 1 · IPO</summary>

**Idea.** Sort the projects by the capital they need. Each round, move every project you can now afford into a max-heap of profits, then take the largest. Capital never goes down, so a project that became affordable stays affordable, and each project enters the heap once.

```java
public int findMaximizedCapital(int k, int w, int[] profits, int[] capital) {
    int n = profits.length;
    Integer[] byCapital = new Integer[n];
    for (int i = 0; i < n; i++) byCapital[i] = i;
    Arrays.sort(byCapital, (x, y) -> Integer.compare(capital[x], capital[y]));
    PriorityQueue<Integer> affordable = new PriorityQueue<>(Collections.reverseOrder());   // profits, largest first
    int next = 0;
    for (int round = 0; round < k; round++) {
        while (next < n && capital[byCapital[next]] <= w) {
            affordable.offer(profits[byCapital[next++]]);  // newly affordable: it stays affordable forever
        }
        if (affordable.isEmpty()) break;                   // nothing we can start
        w += affordable.poll();                            // take the most profitable affordable project
    }
    return w;
}
```

**Complexity:** O(n log n + k log n) time.

**Trap:** Stop early when the heap is empty: no project is affordable, and none will become affordable. LeetCode guarantees the answer fits in `int`. Test k larger than the number of projects.

</details>

<details><summary>Solution Stretch 2 · Smallest Range Covering Elements from K Lists</summary>

**Idea.** A frontier (P2) with one element from each list, plus the largest value in it. The frontier covers every list, so `[heap min, max]` is a valid range. To find a smaller one, the minimum must move up, so advance the list it came from. When that list runs out, no later range can cover it, so stop.

```java
public int[] smallestRange(List<List<Integer>> nums) {
    PriorityQueue<int[]> frontier = new PriorityQueue<>((p, q) -> Integer.compare(p[0], q[0]));   // {value, list, position}
    int max = Integer.MIN_VALUE;                       // the largest value in the frontier
    for (int i = 0; i < nums.size(); i++) {
        int v = nums.get(i).get(0);
        frontier.offer(new int[] {v, i, 0});
        max = Math.max(max, v);
    }
    int bestLo = 0, bestHi = Integer.MAX_VALUE;
    while (true) {
        int[] top = frontier.poll();                   // the frontier covers every list: [top[0], max]
        if (max - top[0] < bestHi - bestLo) { bestLo = top[0]; bestHi = max; }   // strict <: ties keep the smaller start
        int list = top[1], pos = top[2] + 1;
        if (pos == nums.get(list).size()) break;       // this list ran out: no later range can cover it
        int v = nums.get(list).get(pos);
        frontier.offer(new int[] {v, list, pos});      // advance the list the minimum came from
        max = Math.max(max, v);
    }
    return new int[] {bestLo, bestHi};
}
```

**Complexity:** O(N log k) time, where N is the total number of values.

**Trap:** Use a strict `<` when comparing widths: the minimum only grows, so the first range of a given width has the smaller start, which is the tie rule. The loop ends the first time the list it must advance has nothing left. Test one list, and lists with the same values.

</details>

<details><summary>Solution Stretch 3 · Meeting Rooms III</summary>

**Idea.** A two-heap simulation. Sort the meetings by start. `free` holds idle rooms by number; `busy` holds (end time, room). For each meeting, first release every room that has ended by its start. If a room is free, take the lowest one. If not, the meeting waits for the room that frees up first, and starts there with its original duration.

```java
public int mostBooked(int n, int[][] meetings) {
    Arrays.sort(meetings, (x, y) -> Integer.compare(x[0], y[0]));   // by start time
    PriorityQueue<Integer> free = new PriorityQueue<>();            // free rooms, lowest number first
    for (int room = 0; room < n; room++) free.offer(room);
    PriorityQueue<long[]> busy = new PriorityQueue<>((p, q) ->      // {end time, room}: earliest end, then lowest room
            p[0] != q[0] ? Long.compare(p[0], q[0]) : Long.compare(p[1], q[1]));
    int[] booked = new int[n];
    for (int[] m : meetings) {
        long start = m[0], duration = m[1] - m[0];
        while (!busy.isEmpty() && busy.peek()[0] <= start) free.offer((int) busy.poll()[1]);   // rooms done by now
        int room;
        if (!free.isEmpty()) {
            room = free.poll();
            busy.offer(new long[] {start + duration, room});
        } else {
            long[] first = busy.poll();                // wait for the room that frees up first
            room = (int) first[1];
            busy.offer(new long[] {first[0] + duration, room});   // delayed, but keeps its duration
        }
        booked[room]++;
    }
    int best = 0;
    for (int room = 1; room < n; room++) if (booked[room] > booked[best]) best = room;   // ties: lowest room
    return best;
}
```

**Complexity:** O(m log m + m log n) time.

**Trap:** End times must be `long`: delays add up to about 10⁵ × 5·10⁵. The busy heap must break ties by room number, because two rooms can finish at the same time. Test one room, and the examples where meetings get delayed.

</details>

---

## 11. Self-test

<details><summary>1. In an array-based heap, where are the children and the parent of index i?</summary>

The children are at 2i + 1 and 2i + 2; the parent is at (i − 1) / 2.
</details>

<details><summary>2. Why is bottom-up heapify O(n) rather than O(n log n)?</summary>

The cost of a sift-down is the node's height, and most nodes are near the bottom. Summing n/2^(h+1) nodes × h over all heights h gives at most n.
</details>

<details><summary>3. To track the k largest values in a stream, which heap do you use, and why?</summary>

A min-heap of size k. Its root is the smallest of the k largest, which is both the k-th largest and the one to evict when a bigger value arrives.
</details>

<details><summary>4. State the two invariants of the two-heap median.</summary>

Every value in the smaller-half max-heap is ≤ every value in the larger-half min-heap, and the max-heap has the same number of elements as the min-heap, or one more.
</details>

<details><summary>5. Why does the sliding-window median use TreeSets of indices rather than PriorityQueues of values?</summary>

Elements must be removed when they leave the window, and that's O(n) in a `PriorityQueue` but O(log k) in a `TreeSet`. Indices with a value-then-index comparator keep equal values as separate elements.
</details>

---

## 12. Exit gate

Move on when you can:

* build `MinHeap` (push, pop, peek, heapify) from a blank file, match `PriorityQueue` on random operations, and prove that heapify is O(n);
* choose between a heap and an ordered set for a given need, with a reason (§0.4);
* write Kth Largest in a Stream, Merge k Sorted Lists, Find Median from Data Stream and Sliding Window Median from blank files, each in under 12 minutes;
* prove the Task Scheduler formula's lower bound and explain how it's achieved;
* solve 7 of the 8 practice problems.
