# Chapter 15 — Heaps & Ordered Sets

> **Part II** · Prerequisites: Ch 2, Ch 4 §4–6, Ch 9, Ch 13 (for merging lists)
> **Problems:** 7 worked (1 ★) · 8 practice · 3 stretch

Many problems repeatedly ask the same question of a changing collection: *what is the smallest (or largest) right now?* Sorting answers it once, but the collection keeps changing: new tasks arrive, finished ones leave, the window slides. Re-sorting every time is O(n log n) per question. A **heap** answers "the smallest" in O(1) and absorbs each change in O(log n). An **ordered set** (the `TreeMap` of Ch 4 §6) does more, adding arbitrary deletion and nearest-value queries, for a larger constant.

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

```go
type MinHeap struct {
	a []int
}

func (h *MinHeap) Push(x int) {
	h.a = append(h.a, x)
	h.siftUp(len(h.a) - 1)
}

func (h *MinHeap) Peek() int { return h.a[0] } // panics if the heap is empty

func (h *MinHeap) Pop() int {
	smallest := h.a[0]
	last := len(h.a) - 1
	h.a[0] = h.a[last] // move the last element to the root,
	h.a = h.a[:last]
	h.siftDown(0) // and let it sink to its place
	return smallest
}

func (h *MinHeap) Size() int { return len(h.a) }

func (h *MinHeap) siftUp(i int) {
	for i > 0 {
		parent := (i - 1) / 2
		if h.a[parent] <= h.a[i] { // the heap property holds: done
			return
		}
		h.a[i], h.a[parent] = h.a[parent], h.a[i]
		i = parent
	}
}

func (h *MinHeap) siftDown(i int) {
	for {
		left, right, smallest := 2*i+1, 2*i+2, i
		if left < len(h.a) && h.a[left] < h.a[smallest] {
			smallest = left
		}
		if right < len(h.a) && h.a[right] < h.a[smallest] {
			smallest = right
		}
		if smallest == i { // both children are larger: done
			return
		}
		h.a[i], h.a[smallest] = h.a[smallest], h.a[i]
		i = smallest
	}
}

func heapify(values []int) *MinHeap { // O(n)
	h := &MinHeap{a: slices.Clone(values)}
	for i := len(h.a)/2 - 1; i >= 0; i-- { // every parent, bottom-up
		h.siftDown(i)
	}
	return h
}
```

Verify it against the `Heap[int]` of Ch 4 §4 with 100 000 random push/pop/peek operations, using the Ch 5 harness pattern.

**Heap sort** falls out for free: heapify (O(n)), then pop n times (O(n log n)). Done in place with a max-heap, it sorts in O(n log n) worst case with O(1) extra space. That's merge sort's guarantee without its buffer, at the cost of stability and cache-friendliness.

**Go's `container/heap`** is exactly this algorithm. You supply the storage and the comparison, which is what the book's `Heap[T]` template does (Ch 4 §4). Remember its limits:
* finding or removing an arbitrary element x is an O(n) scan;
* iteration order isn't sorted;
* it has no "decrease the priority of x" operation. Insert a new entry and ignore the stale one (lazy deletion, §4).

**Common misconceptions:**

| Belief | Reality |
| :--- | :--- |
| "A heap is a sorted array" | Only the root is guaranteed; siblings and cousins are in no particular order |
| "Looping over `h.items` gives the elements in order" | It gives the array order. Pop repeatedly to get sorted order |
| "A max-heap needs different code" | Only the comparison changes: `return a > b` in `less` |
| "Building a heap from n elements is O(n log n)" | n pushes are; heapify (§0.3) is O(n) |
| "Changing an element's priority in place is fine" | The heap doesn't notice, and its order breaks. Remove and re-insert, or use lazy deletion |

### 0.4 Ordered sets: what a `TreeMap` is underneath

An ordered map or set is a **balanced binary search tree**. Go's library doesn't have one, so the book uses its own `TreeMap` (Ch 4 §6); Java and C++ have theirs built in. Its elements are arranged so that walking the tree in a particular order visits them sorted, and its height is kept at O(log n) (automatic rebalancing in the libraries, random priorities in ours). Ch 20 builds binary search trees and explains why balance matters. For now, the contract is what counts:

| Need | Heap (`Heap[T]`) | Ordered set (`TreeMap`) |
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

> **[Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) (15 minutes).** Design a type that receives numbers one at a time and, after each one, returns the k-th largest number seen so far. Sorting everything after every number is too slow.

---

## 2. A bounded heap for the top k

### Worked P1 · [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

The k-th largest of everything seen so far is the **smallest of the k largest**. So keep exactly the k largest values in a **min-heap**. Its root is the answer, and when a new value arrives, the root is the one to evict.

```go
// uses Heap (Ch 4 §4)
type KthLargest struct {
	k    int
	topK *Heap[int] // min-heap holding the k largest so far
}

func Constructor(k int, nums []int) KthLargest {
	h := KthLargest{k, &Heap[int]{less: func(a, b int) bool { return a < b }}}
	for _, x := range nums {
		h.Add(x)
	}
	return h
}

func (h *KthLargest) Add(val int) int {
	heap.Push(h.topK, val)
	if h.topK.Len() > h.k {
		heap.Pop(h.topK) // the smallest of k + 1 values can never be the k-th largest again
	}
	return h.topK.items[0]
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

```go
// uses Heap (Ch 4 §4)
func mergeKLists(lists []*ListNode) *ListNode {
	heads := &Heap[*ListNode]{less: func(a, b *ListNode) bool { return a.Val < b.Val }}
	for _, head := range lists {
		if head != nil {
			heap.Push(heads, head)
		}
	}
	dummy := &ListNode{} // Ch 13's dummy-node habit
	tail := dummy
	for heads.Len() > 0 {
		smallest := heap.Pop(heads).(*ListNode) // the smallest remaining node overall
		tail.Next = smallest
		tail = smallest
		if smallest.Next != nil {
			heap.Push(heads, smallest.Next) // its successor joins the frontier
		}
	}
	return dummy.Next
}
```

**O(N log k)**: each node passes through a heap of size at most k once. (Merging the lists in pairs, like merge sort's tree, also gives O(N log k).)

**The general idea is a frontier.** The heap holds, for each sorted source, its **next unused element**. The overall next element is always the smallest one in the frontier, because each source is sorted, so nothing behind its front can be smaller.

### Worked P2b · [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)

> Given two sorted arrays, return the k pairs `(nums1[i], nums2[j])` with the smallest sums.

There are n₁ · n₂ pairs, too many to generate. But look at them as a grid: row i holds the pairs `(i, 0), (i, 1), …`, and **each row is sorted by sum** because `nums2` is sorted. That's k-way merging again, with one source per row:
* Start the frontier with `(i, 0)` for each row. Only the first k rows matter: row k and below sit behind at least k pairs with smaller or equal sums.
* Pop the smallest pair, output it, and push the next pair in its row, `(i, j + 1)`.

```go
// uses Heap (Ch 4 §4)
func kSmallestPairs(nums1 []int, nums2 []int, k int) [][]int {
	type pair struct{ i, j int }
	sum := func(p pair) int { return nums1[p.i] + nums2[p.j] }
	frontier := &Heap[pair]{less: func(p, q pair) bool { return sum(p) < sum(q) }}
	for i := 0; i < min(k, len(nums1)); i++ {
		heap.Push(frontier, pair{i, 0})
	}
	result := [][]int{}
	for len(result) < k && frontier.Len() > 0 {
		p := heap.Pop(frontier).(pair)
		result = append(result, []int{nums1[p.i], nums2[p.j]})
		if p.j+1 < len(nums2) {
			heap.Push(frontier, pair{p.i, p.j + 1}) // the next pair in this row
		}
	}
	return result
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

```go
// uses Heap (Ch 4 §4)
type MedianFinder struct {
	low  *Heap[int] // max-heap
	high *Heap[int] // min-heap
}

func Constructor() MedianFinder {
	return MedianFinder{
		low:  &Heap[int]{less: func(a, b int) bool { return a > b }},
		high: &Heap[int]{less: func(a, b int) bool { return a < b }},
	}
}

func (m *MedianFinder) AddNum(num int) {
	heap.Push(m.low, num)
	heap.Push(m.high, heap.Pop(m.low)) // move low's largest up: restores "low <= high"
	if m.high.Len() > m.low.Len() {    // restore the size rule
		heap.Push(m.low, heap.Pop(m.high))
	}
}

func (m *MedianFinder) FindMedian() float64 {
	if m.low.Len() > m.high.Len() {
		return float64(m.low.items[0])
	}
	return float64(m.low.items[0]+m.high.items[0]) / 2
}
```

O(log n) per insert and O(1) per query. Convert to `float64` **before** dividing, or integer division drops the `.5`.

### Worked P4 · [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/)

> Return the median of every window of length k.

Now elements also **leave**, and they can leave from either half. A heap can't remove an arbitrary element efficiently. There are two standard fixes:
* **Lazy deletion.** Leave departed elements inside the heaps, record them in a "to delete" count map, and discard them only when they reach a heap's top. Keep separate counts of the *valid* sizes. It's fiddly, but it's the general pattern. Stock Price Fluctuation (practice) and Dijkstra (Ch 23) both use it.
* **Ordered sets** for the two halves, which support O(log n) arbitrary removal directly. This is simpler to get right once you have the `TreeMap` of Ch 4 §6.

**Lazy deletion, written out.** A heap plus a map of "copies still to discard". `Remove(x)` only records the debt; `prune()` pays it when a deleted value reaches the top, which is the only place it could ever be noticed:

```go
// uses Heap (Ch 4 §4)
// A min-heap with Remove(x), all operations O(log n) amortised.
type LazyHeap struct {
	heap     *Heap[int]
	toDelete map[int]int // value -> copies still to discard
	size     int         // valid elements only
}

func NewLazyHeap() *LazyHeap {
	return &LazyHeap{heap: &Heap[int]{less: func(a, b int) bool { return a < b }}, toDelete: map[int]int{}}
}

func (h *LazyHeap) Add(x int) {
	heap.Push(h.heap, x)
	h.size++
}

func (h *LazyHeap) Remove(x int) { // x must currently be present
	h.toDelete[x]++
	h.size--
}

func (h *LazyHeap) Peek() int {
	h.prune()
	return h.heap.items[0]
}

func (h *LazyHeap) Poll() int {
	h.prune()
	h.size--
	return heap.Pop(h.heap).(int)
}

func (h *LazyHeap) Size() int { return h.size }

func (h *LazyHeap) prune() { // discard deleted copies sitting on top
	for h.heap.Len() > 0 && h.toDelete[h.heap.items[0]] > 0 {
		h.toDelete[h.heap.items[0]]--
		heap.Pop(h.heap)
	}
}
```

**Why it's correct:** a deleted copy that's still buried can't affect `Peek` or `Poll`; only the top matters, and `prune` cleans the top before anyone reads it. **Why it's fast:** each value enters the heap once and leaves it once (either as a real `Poll` or in `prune`), so the total work is O(log n) per operation, amortised. **Keep `size` yourself:** the inner heap's `Len()` still counts the buried, deleted copies. Dijkstra's "skip stale entries" (Ch 23) is the same idea without the map: a stale entry is recognised by comparing it with `dist[]`.

With ordered sets, store **indices**, and compare them by value, breaking ties by index. Then equal values stay distinct elements (Ch 4 §6's comparator-equality trap).

```go
// uses TreeMap (Ch 4 §6)
func medianSlidingWindow(nums []int, k int) []float64 {
	byValue := func(i, j int) int { return cmp.Or(cmp.Compare(nums[i], nums[j]), cmp.Compare(i, j)) }
	low, high := NewTreeMap[int, bool](byValue), NewTreeMap[int, bool](byValue) // used as sets of indices
	move := func(i int, from, to *TreeMap[int, bool]) {
		from.Delete(i)
		to.Put(i, true)
	}
	result := []float64{}
	for i := range nums {
		if i >= k && !low.Delete(i-k) { // the element leaving the window
			high.Delete(i - k)
		}
		low.Put(i, true)
		move(low.Max().Key, low, high) // keep every value in low <= every value in high
		for high.Len() > low.Len() {   // low has the same size, or one more
			move(high.Min().Key, high, low)
		}
		if i < k-1 {
			continue
		}
		median := float64(nums[low.Max().Key])
		if k%2 == 0 {
			median = (median + float64(nums[high.Min().Key])) / 2
		}
		result = append(result, median)
	}
	return result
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

```go
func leastInterval(tasks []byte, n int) int {
	var count [26]int
	for _, t := range tasks {
		count[t-'A']++
	}
	maxFreq, tasksWithMax := 0, 0
	for _, c := range count {
		if c > maxFreq {
			maxFreq, tasksWithMax = c, 1
		} else if c == maxFreq {
			tasksWithMax++
		}
	}
	framed := (maxFreq-1)*(n+1) + tasksWithMax // forced by the most frequent tasks
	return max(framed, len(tasks))             // overflow case: no idling needed at all
}
```

**When there's no formula, simulate with a heap.** Reorganize String (practice) is the n = 1 version that asks for the actual arrangement: repeatedly place the most frequent remaining letter that differs from the last one placed. Single-Threaded CPU and Process Tasks Using Servers (practice) are heap-driven simulations over time: one heap orders the *available* jobs, and another orders the *busy* resources by when they become free.

---

## 6. Where heaps break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Delete or update an arbitrary element | O(n) in a heap | Lazy deletion (§4), or an ordered set |
| Need the **k-th** element, not the top | A heap only exposes its root | Two heaps (median), an ordered set, or a Fenwick tree over values (Ch 34) |
| Need nearest values (floor / ceiling) | A heap has no order beyond the root | A `TreeMap`, or a sorted slice (Ch 4 §6) |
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
| Calling `h.Push(x)` / `h.Pop()` directly | `heap.Push(h, x)` / `heap.Pop(h)`: the package functions keep the order (Ch 4 §4) |
| Mutating an element that is already in the heap | Reinsert it; skip stale entries |
| `heap.Pop(pq)` or `pq.items[0]` on an empty heap | Both panic; check `pq.Len() > 0` first |
| A `TreeMap` comparator without a tie-break | Equal values vanish. Break ties by index |
| `(a + b) / 2` for a median | Integer division drops the `.5`; convert to `float64` before dividing |
| Expecting `pq.items` to be sorted | Pop repeatedly |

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

1. Ugly II: every ugly number is 2×, 3× or 5× a smaller one. Use a min-heap of candidates plus a set to skip duplicates (or three pointers into the list built so far).
2. Reorganize: it's impossible if some letter appears more than ⌈n/2⌉ times. Otherwise place the most frequent letter that differs from the previous one; a max-heap of (count, letter).
3. CPU: sort the tasks by arrival time. When the CPU is free, push every task that has arrived into a heap ordered by (processing time, index). If none has arrived, jump ahead in time.
4. Servers: two heaps. Free servers ordered by (weight, index); busy servers ordered by (free time, weight, index).
5. Furthest Building: use ladders on the k largest climbs, bricks on the rest. Keep a min-heap of the climbs given ladders; when there are too many, convert the smallest to bricks.
6. Subsequence Score: sort the pairs by `nums2` descending. With each `nums2` as the minimum, you want the largest k `nums1` values seen so far: a min-heap of size k plus a running sum.
7. Stock Price: a map from timestamp to price (corrections overwrite), plus max and min heaps of (price, timestamp). Discard heap tops whose price no longer matches the map (lazy deletion).
8. Number Container: a map index → number, plus a map number → min-heap of indices. Skip an index at the top if it no longer holds that number.
9. Stretch, IPO: sort the projects by capital. Push every affordable project's profit into a max-heap and take the largest k times.
10. Stretch, Smallest Range: a frontier with one element per list, plus the current maximum. The range is [heap min, max]. Advance the list the minimum came from, and stop when any list runs out.
11. Stretch, Meeting Rooms III: sort the meetings by start. Free rooms by number; busy rooms by (end time, room). A meeting that must wait is delayed until the earliest room frees up, and keeps its duration.
</details>

<details><summary>Key</summary>

Ugly II → P2 frontier · Reorganize → P5 · Single-Threaded CPU → heap-driven simulation · Servers → two heaps over time · Furthest Building → a regret heap (keep ladders for the largest climbs) · Subsequence Score → sort + P1 · Stock Price → P4 lazy deletion · Number Container → map of heaps with lazy deletion (§4) · IPO → sort + a heap of the affordable projects · Smallest Range → P2 with max tracking · Meeting Rooms III → two-heap simulation
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode; design problems are the full type. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Ugly Number II</summary>

**Idea.** Every ugly number except 1 is 2×, 3× or 5× a smaller ugly number. So run a frontier (P2): a min-heap of ugly numbers found but not yet taken. Pop the smallest, which is the next ugly number in order, and push its three multiples. A set stops the same number from entering twice.

```go
// uses Heap (Ch 4 §4)
func nthUglyNumber(n int) int {
	frontier := &Heap[int]{less: func(a, b int) bool { return a < b }} // ugly numbers found but not yet taken
	seen := map[int]bool{1: true}                                      // everything ever put in the frontier
	heap.Push(frontier, 1)
	ugly := 1
	for range n {
		ugly = heap.Pop(frontier).(int) // the next smallest ugly number
		for _, factor := range []int{2, 3, 5} {
			if next := ugly * factor; !seen[next] { // a repeat like 6 = 2·3 = 3·2 is skipped
				seen[next] = true
				heap.Push(frontier, next)
			}
		}
	}
	return ugly
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** Without the set, 6 enters as 2·3 and again as 3·2, and you count it twice. The values pushed run past 32 bits (the 1690th ugly number is 2 123 366 400, and the frontier holds 5× that); Go's `int` is fine. Test `n = 1` → 1 and `n = 1690`.

</details>

<details><summary>Solution 2 · Reorganize String</summary>

**Idea.** First the impossible case: a letter with more than ⌈n/2⌉ copies can't be spread out. Otherwise place letters one at a time, always the most frequent remaining one that differs from the letter just placed. The just-placed letter is **held out of the heap** for one step, so the heap's top is automatically a different letter.

```go
// uses Heap (Ch 4 §4)
func reorganizeString(s string) string {
	var count [26]int
	for i := 0; i < len(s); i++ {
		count[s[i]-'a']++
	}
	type entry struct{ count, letter int }
	pq := &Heap[entry]{less: func(a, b entry) bool { return a.count > b.count }} // most frequent first
	for letter, c := range count {
		if c > (len(s)+1)/2 { // more than ⌈n/2⌉ copies: impossible
			return ""
		}
		if c > 0 {
			heap.Push(pq, entry{c, letter})
		}
	}
	result := []byte{}
	held := entry{} // the letter just placed: kept out of the heap for one step
	for pq.Len() > 0 {
		top := heap.Pop(pq).(entry) // the most frequent letter that differs from the last one
		result = append(result, byte('a'+top.letter))
		top.count--
		if held.count > 0 { // the previous letter may be used again
			heap.Push(pq, held)
		}
		held = top
	}
	return string(result)
}
```

**Complexity:** O(n log 26) = O(n) time.

**Trap:** Never change a count while its entry sits inside the heap (§9). Here the count is decreased only while the entry is held out, and it goes back in afterwards. Test `"aab"` → `"aba"`, `"aaab"` → `""` and a single letter.

</details>

<details><summary>Solution 3 · Single-Threaded CPU</summary>

**Idea.** A heap-driven simulation. Sort the task indices by arrival time. Whenever the CPU is free, push every task that has arrived into a heap ordered by (processing time, index), and run the top one to completion. If nothing has arrived yet, jump the clock to the next arrival instead of ticking one second at a time.

```go
// uses Heap (Ch 4 §4)
func getOrder(tasks [][]int) []int {
	n := len(tasks)
	byArrival := make([]int, n) // task indices, sorted by enqueue time
	for i := range byArrival {
		byArrival[i] = i
	}
	slices.SortFunc(byArrival, func(x, y int) int { return cmp.Compare(tasks[x][0], tasks[y][0]) })
	ready := &Heap[int]{less: func(x, y int) bool { // shortest processing time, then smallest index
		if tasks[x][1] != tasks[y][1] {
			return tasks[x][1] < tasks[y][1]
		}
		return x < y
	}}
	order := []int{}
	time, next := 0, 0
	for len(order) < n {
		if ready.Len() == 0 { // CPU idle: jump ahead to the next arrival, if it's still to come
			time = max(time, tasks[byArrival[next]][0])
		}
		for next < n && tasks[byArrival[next]][0] <= time {
			heap.Push(ready, byArrival[next])
			next++
		}
		task := heap.Pop(ready).(int)
		order = append(order, task)
		time += tasks[task][1] // run it to completion
	}
	return order
}
```

**Complexity:** O(n log n) time, O(n) space.

**Trap:** The idle jump is needed: without it, `heap.Pop(ready)` panics on an empty heap when the CPU is waiting for the next task. Test all tasks arriving at once (example 2) and a gap between arrivals.

</details>

<details><summary>Solution 4 · Process Tasks Using Servers</summary>

**Idea.** Two heaps over time. `free` holds the idle servers by (weight, index). `busy` holds the working servers by the time they finish. Task j can't start before second j, nor before the previous task started. If no server is free, the clock jumps to the first finish time. Then every server finished by now moves back to `free`, and the task takes the top one.

```go
// uses Heap (Ch 4 §4)
func assignTasks(servers []int, tasks []int) []int {
	free := &Heap[int]{less: func(x, y int) bool { // smallest weight, then smallest index
		if servers[x] != servers[y] {
			return servers[x] < servers[y]
		}
		return x < y
	}}
	type job struct{ end, server int }
	busy := &Heap[job]{less: func(p, q job) bool { return p.end < q.end }}
	for i := range servers {
		heap.Push(free, i)
	}
	assigned := make([]int, len(tasks))
	time := 0
	for j, duration := range tasks {
		time = max(time, j)  // task j arrives at second j
		if free.Len() == 0 { // nobody free: wait for the first to finish
			time = max(time, busy.items[0].end)
		}
		for busy.Len() > 0 && busy.items[0].end <= time {
			heap.Push(free, heap.Pop(busy).(job).server)
		}
		server := heap.Pop(free).(int)
		assigned[j] = server
		heap.Push(busy, job{time + duration, server})
	}
	return assigned
}
```

**Complexity:** O((n + m) log n) time.

**Trap:** Release **all** servers that are done before picking, so that the free heap (not the busy heap) breaks ties by weight and index.

</details>

<details><summary>Solution 5 · Furthest Building You Can Reach</summary>

**Idea.** A regret heap. Ladders are best spent on the largest climbs, but you don't know them in advance. So give every climb a ladder at first, keeping those climbs in a min-heap. When there are more climbs than ladders, take the smallest one back and pay for it in bricks. Stop as soon as the bricks run out.

```go
// uses Heap (Ch 4 §4)
func furthestBuilding(heights []int, bricks int, ladders int) int {
	laddered := &Heap[int]{less: func(a, b int) bool { return a < b }} // min-heap: the climbs that currently get a ladder
	for i := 0; i+1 < len(heights); i++ {
		climb := heights[i+1] - heights[i]
		if climb <= 0 { // going down or level is free
			continue
		}
		heap.Push(laddered, climb) // give it a ladder for now
		if laddered.Len() > ladders {
			bricks -= heap.Pop(laddered).(int) // too many: the smallest climb pays in bricks
		}
		if bricks < 0 { // can't make the step from i to i + 1
			return i
		}
	}
	return len(heights) - 1
}
```

**Complexity:** O(n log L) time, where L is the number of ladders.

**Trap:** Return `i`, the building you are standing on, not `i + 1`. Going down or staying level costs nothing, so skip it. Test `ladders = 0`, and an array of one building.

</details>

<details><summary>Solution 6 · Maximum Subsequence Score</summary>

**Idea.** Sort the indices by `nums2`, largest first. When you reach index i, every index seen so far has `nums2 ≥ nums2[i]`, so if i is the minimum, the best choice is the k largest `nums1` values seen so far. That's P1: a min-heap of size k plus a running sum.

```go
// uses Heap (Ch 4 §4)
func maxScore(nums1 []int, nums2 []int, k int) int64 {
	order := make([]int, len(nums1))
	for i := range order {
		order[i] = i
	}
	slices.SortFunc(order, func(x, y int) int { return cmp.Compare(nums2[y], nums2[x]) }) // nums2 descending
	topK := &Heap[int]{less: func(a, b int) bool { return a < b }}                        // min-heap: the k largest nums1 values so far
	sum, best := 0, 0                                                                     // sum up to 10^10, score up to 10^15
	for _, i := range order {
		heap.Push(topK, nums1[i])
		sum += nums1[i]
		if topK.Len() > k { // drop the smallest: keep the k largest
			sum -= heap.Pop(topK).(int)
		}
		if topK.Len() == k { // nums2[i] is the smallest nums2 so far
			best = max(best, sum*nums2[i])
		}
	}
	return int64(best)
}
```

**Complexity:** O(n log n) time.

**Trap:** Only score once the heap holds exactly k values. If index i itself is evicted, the score `sum · nums2[i]` is too low, never too high, so it does no harm.

</details>

<details><summary>Solution 7 · Stock Price Fluctuation</summary>

**Idea.** A map from timestamp to its latest price answers `current`. For `maximum` and `minimum`, push every update into a max-heap and a min-heap of (price, timestamp). A correction leaves the old entry in the heaps; it's stale, and we discard it only when it reaches a top (lazy deletion, P4). An entry is stale when its price no longer matches the map.

```go
// uses Heap (Ch 4 §4)
type entry struct{ price, timestamp int }

type StockPrice struct {
	priceAt map[int]int // timestamp -> its latest (corrected) price
	maxHeap *Heap[entry]
	minHeap *Heap[entry]
	latest  int // the largest timestamp seen
}

func Constructor() StockPrice {
	return StockPrice{
		priceAt: map[int]int{},
		maxHeap: &Heap[entry]{less: func(a, b entry) bool { return a.price > b.price }},
		minHeap: &Heap[entry]{less: func(a, b entry) bool { return a.price < b.price }},
	}
}

func (s *StockPrice) Update(timestamp int, price int) {
	s.priceAt[timestamp] = price // a correction overwrites the old price
	s.latest = max(s.latest, timestamp)
	heap.Push(s.maxHeap, entry{price, timestamp}) // the old entry stays in the heaps, now stale
	heap.Push(s.minHeap, entry{price, timestamp})
}

func (s *StockPrice) Current() int { return s.priceAt[s.latest] }

func (s *StockPrice) Maximum() int { return s.validTop(s.maxHeap) }

func (s *StockPrice) Minimum() int { return s.validTop(s.minHeap) }

// Lazy deletion: throw away tops whose price was corrected later.
func (s *StockPrice) validTop(h *Heap[entry]) int {
	for h.items[0].price != s.priceAt[h.items[0].timestamp] {
		heap.Pop(h)
	}
	return h.items[0].price
}
```

**Complexity:** O(log n) amortised per operation.

**Trap:** `current` is the price at the **largest timestamp**, not the most recent call. Updates can arrive out of order. Test correcting the current maximum (example: timestamp 1 goes from 10 to 3, and the maximum becomes 5).

</details>

<details><summary>Solution 8 · Design a Number Container System</summary>

**Idea.** A map from index to number, and a map from number to a min-heap of the indices it was ever written to. `Find` wants the smallest index in the heap that **still** holds the number. `Change` doesn't clean up the old number's heap; instead `Find` throws away stale tops, which it recognises with the first map (lazy deletion, §4).

```go
// uses Heap (Ch 4 §4)
type NumberContainers struct {
	numberAt  map[int]int        // index -> number
	indicesOf map[int]*Heap[int] // number -> min-heap of indices, some of them stale
}

func Constructor() NumberContainers {
	return NumberContainers{map[int]int{}, map[int]*Heap[int]{}}
}

func (c *NumberContainers) Change(index int, number int) {
	c.numberAt[index] = number
	if c.indicesOf[number] == nil {
		c.indicesOf[number] = &Heap[int]{less: func(a, b int) bool { return a < b }}
	}
	heap.Push(c.indicesOf[number], index)
}

func (c *NumberContainers) Find(number int) int {
	indices := c.indicesOf[number]
	if indices == nil { // never written
		return -1
	}
	for indices.Len() > 0 && c.numberAt[indices.items[0]] != number {
		heap.Pop(indices) // this index was changed to another number since
	}
	if indices.Len() == 0 {
		return -1
	}
	return indices.items[0]
}
```

**Complexity:** O(log n) per operation.

**Trap:** Forgetting to remove the index from the old number's set makes `find(old)` return an index that now holds a different number. A number whose set became empty must return −1. Test `change` to the same number twice.

</details>

<details><summary>Solution Stretch 1 · IPO</summary>

**Idea.** Sort the projects by the capital they need. Each round, move every project you can now afford into a max-heap of profits, then take the largest. Capital never goes down, so a project that became affordable stays affordable, and each project enters the heap once.

```go
// uses Heap (Ch 4 §4)
func findMaximizedCapital(k int, w int, profits []int, capital []int) int {
	n := len(profits)
	byCapital := make([]int, n)
	for i := range byCapital {
		byCapital[i] = i
	}
	slices.SortFunc(byCapital, func(x, y int) int { return cmp.Compare(capital[x], capital[y]) })
	affordable := &Heap[int]{less: func(a, b int) bool { return a > b }} // profits, largest first
	next := 0
	for range k {
		for next < n && capital[byCapital[next]] <= w {
			heap.Push(affordable, profits[byCapital[next]]) // newly affordable: it stays affordable forever
			next++
		}
		if affordable.Len() == 0 { // nothing we can start
			break
		}
		w += heap.Pop(affordable).(int) // take the most profitable affordable project
	}
	return w
}
```

**Complexity:** O(n log n + k log n) time.

**Trap:** Stop early when the heap is empty: no project is affordable, and none will become affordable. Test k larger than the number of projects.

</details>

<details><summary>Solution Stretch 2 · Smallest Range Covering Elements from K Lists</summary>

**Idea.** A frontier (P2) with one element from each list, plus the largest value in it. The frontier covers every list, so `[heap min, max]` is a valid range. To find a smaller one, the minimum must move up, so advance the list it came from. When that list runs out, no later range can cover it, so stop.

```go
// uses Heap (Ch 4 §4)
func smallestRange(nums [][]int) []int {
	type entry struct{ value, list, pos int }
	frontier := &Heap[entry]{less: func(a, b entry) bool { return a.value < b.value }}
	largest := math.MinInt // the largest value in the frontier
	for i, list := range nums {
		heap.Push(frontier, entry{list[0], i, 0})
		largest = max(largest, list[0])
	}
	bestLo, bestHi := 0, math.MaxInt
	for {
		top := heap.Pop(frontier).(entry)      // the frontier covers every list: [top.value, largest]
		if largest-top.value < bestHi-bestLo { // strict <: ties keep the smaller start
			bestLo, bestHi = top.value, largest
		}
		pos := top.pos + 1
		if pos == len(nums[top.list]) { // this list ran out: no later range can cover it
			return []int{bestLo, bestHi}
		}
		v := nums[top.list][pos]
		heap.Push(frontier, entry{v, top.list, pos}) // advance the list the minimum came from
		largest = max(largest, v)
	}
}
```

**Complexity:** O(N log k) time, where N is the total number of values.

**Trap:** Use a strict `<` when comparing widths: the minimum only grows, so the first range of a given width has the smaller start, which is the tie rule. The loop ends the first time the list it must advance has nothing left. Test one list, and lists with the same values.

</details>

<details><summary>Solution Stretch 3 · Meeting Rooms III</summary>

**Idea.** A two-heap simulation. Sort the meetings by start. `free` holds idle rooms by number; `busy` holds (end time, room). For each meeting, first release every room that has ended by its start. If a room is free, take the lowest one. If not, the meeting waits for the room that frees up first, and starts there with its original duration.

```go
// uses Heap (Ch 4 §4)
func mostBooked(n int, meetings [][]int) int {
	sorted := slices.Clone(meetings)
	slices.SortFunc(sorted, func(x, y []int) int { return cmp.Compare(x[0], y[0]) }) // by start time
	free := &Heap[int]{less: func(a, b int) bool { return a < b }}                   // free rooms, lowest number first
	for room := range n {
		heap.Push(free, room)
	}
	type booking struct{ end, room int }
	busy := &Heap[booking]{less: func(p, q booking) bool { // earliest end, then lowest room
		if p.end != q.end {
			return p.end < q.end
		}
		return p.room < q.room
	}}
	booked := make([]int, n)
	for _, m := range sorted {
		start, duration := m[0], m[1]-m[0]
		for busy.Len() > 0 && busy.items[0].end <= start { // rooms done by now
			heap.Push(free, heap.Pop(busy).(booking).room)
		}
		var room int
		if free.Len() > 0 {
			room = heap.Pop(free).(int)
			heap.Push(busy, booking{start + duration, room})
		} else {
			first := heap.Pop(busy).(booking) // wait for the room that frees up first
			room = first.room
			heap.Push(busy, booking{first.end + duration, room}) // delayed, but keeps its duration
		}
		booked[room]++
	}
	best := 0
	for room, times := range booked { // ties: lowest room
		if times > booked[best] {
			best = room
		}
	}
	return best
}
```

**Complexity:** O(m log m + m log n) time.

**Trap:** The busy heap must break ties by room number, because two rooms can finish at the same time. Test one room, and the examples where meetings get delayed.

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

<details><summary>5. Why does the sliding-window median use ordered sets of indices rather than heaps of values?</summary>

Elements must be removed when they leave the window, and that's O(k) in a heap but O(log k) in an ordered set. Indices with a value-then-index comparator keep equal values as separate elements.
</details>

---

## 12. Exit gate

Move on when you can:

* build `MinHeap` (push, pop, peek, heapify) from a blank file, match the `Heap[int]` template on random operations, and prove that heapify is O(n);
* choose between a heap and an ordered set for a given need, with a reason (§0.4);
* write Kth Largest in a Stream, Merge k Sorted Lists, Find Median from Data Stream and Sliding Window Median from blank files, each in under 12 minutes;
* prove the Task Scheduler formula's lower bound and explain how it's achieved;
* solve 7 of the 8 practice problems.
