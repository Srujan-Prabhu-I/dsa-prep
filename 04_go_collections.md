# Chapter 4 — Go Collections for DSA

> **Part 0** · Prerequisites: Ch 1 (ADTs), Ch 3 · Used by: every chapter
> **Problems:** 1 worked · 9-item predict-the-output lab · 1 practice · 1 lab exercise

Ch 1 introduced the ADTs (list, stack, queue, set, map, priority queue). This chapter is the Go side: **what to use for each one, what each operation costs, the idioms you'll write in every chapter, and the traps.** Each structure is built from scratch in its own chapter later (Ch 5, 7, 12, 13, 15); here you use them as tools.

Go gives you two containers built into the language, **slices** and **maps**, and they cover most problems. Two things are missing, so this chapter has a template for each: a **priority queue** (`Heap`, §4) and an **ordered map** (`TreeMap`, §6). Both are used by name in the rest of the book, without repeating their code.

---

## 1. What everything costs

| Structure | Fast operations | Slow operations, and traps |
| :--- | :--- | :--- |
| Slice as a list | `a[i]`: O(1) · `append(a, x)`: amortised O(1) · dropping the last element: O(1) | `slices.Insert`, `slices.Delete`: O(n − i) · `slices.Contains`, `slices.Index`: O(n) |
| Slice as a stack | push, pop, peek at the end: O(1) | Popping an empty stack **panics** |
| Slice as a queue | `append`, then `q = q[1:]`: O(1) | Adding at the **front**: O(n) |
| `Heap[T]` (§4) | push, pop: O(log n) · peek: O(1) · `heap.Init`: O(n) | Finding or removing an arbitrary element: **O(n)** · the slice inside is **not** sorted |
| `map[K]V` | read, write, `delete`: O(1) expected | Iteration order is **random** · tens of bytes per entry |
| `TreeMap[K, V]` (§6) | get, put, delete, floor, ceiling, lower, higher, min, max: O(log n) | Counting the elements below x is **O(k)**: that needs a Fenwick tree (Ch 34) |
| Sorted slice | binary search: O(log n) · min, max, k-th: O(1) | Insert and delete: O(n), though with a very small constant |
| `string` | `s[i]`, `len(s)`, `s[l:r]`: O(1) | `+`, `==`, `[]byte(s)`: O(length) |
| `[]byte`, `strings.Builder` | append: amortised O(1) | Inserting at the front: O(n) |

## 2. Slices as lists

```go
list := []int{}
list = append(list, 5) // always assign the result back
list = append(list, 6, 7)
last := list[len(list)-1]
list = list[:len(list)-1] // remove the last element: O(1)

list = slices.Insert(list, 1, 42)   // insert 42 at index 1: O(n)
list = slices.Delete(list, 1, 2)    // delete the range [1, 2): O(n)
list[0], list[1] = list[1], list[0] // swap

result := [][]int{}
result = append(result, slices.Clone(current)) // COPY when saving a slice you'll keep modifying
```

**When order doesn't matter, delete in O(1):** overwrite the element with the last one, then shrink: `a[i] = a[len(a)-1]; a = a[:len(a)-1]` (Ch 16 uses this).

**Know the size? Say so.** `make([]int, 0, n)` has length 0 and room for `n`, so `append` never has to move the data. Mixing it up with `make([]int, n)` is a classic bug: appending to that one gives you `n` zeros first.

**An empty answer.** LeetCode treats `nil` and `[]int{}` as the same empty list.

## 3. Stack, queue and deque

A slice plays all three roles.

```go
// as a STACK (LIFO): push and pop at the end
stack := []int{}
stack = append(stack, 1)     // push
top := stack[len(stack)-1]   // peek
stack = stack[:len(stack)-1] // pop

// as a QUEUE (FIFO): add at the end, remove at the front
queue := []int{}
queue = append(queue, 1) // enqueue
front := queue[0]        // peek
queue = queue[1:]        // dequeue: O(1), it only moves the start

// as a DEQUE where you add only at the back: remove from either end
dq := []int{1, 2, 3}
dq = dq[1:]         // remove the front
dq = dq[:len(dq)-1] // remove the back
```

Taking from an empty slice **panics** (`index out of range`), so check `len(q) > 0` first. The usual loop is `for len(queue) > 0 { … }`.

**What about the memory in front?** `queue = queue[1:]` leaves the old elements in the array until `append` next moves the data. Each element is still added once and copied O(1) times on average, so the total is O(n), and for a BFS that's fine.

**Adding at the front** is rare. When you need it (0-1 BFS in Ch 23), build a circular buffer (Ch 12), or use `container/list`, a doubly linked list from the standard library that adds and removes at both ends in O(1) but allocates a node per element.

## 4. The heap template

Go's `container/heap` package has the heap algorithm, but you supply the storage as a type with five short methods. Written once with a type parameter, the same type works for every problem. **Learn it cold:** no platform has it built in, and you'll need it in many tests.

```go
type Heap[T any] struct {
	items []T
	less  func(a, b T) bool // true when a must come out before b
}

func (h *Heap[T]) Len() int           { return len(h.items) }
func (h *Heap[T]) Less(i, j int) bool { return h.less(h.items[i], h.items[j]) }
func (h *Heap[T]) Swap(i, j int)      { h.items[i], h.items[j] = h.items[j], h.items[i] }
func (h *Heap[T]) Push(x any)         { h.items = append(h.items, x.(T)) }
func (h *Heap[T]) Pop() any {
	last := h.items[len(h.items)-1]
	h.items = h.items[:len(h.items)-1]
	return last
}
```

Using it:

```go
minHeap := &Heap[int]{less: func(a, b int) bool { return a < b }} // smallest first
maxHeap := &Heap[int]{less: func(a, b int) bool { return a > b }} // largest first

heap.Push(minHeap, 5) // the PACKAGE functions, not minHeap.Push(5)
heap.Push(minHeap, 2)
smallest := minHeap.items[0]     // peek: 2
taken := heap.Pop(minHeap).(int) // remove it: 2. Pop returns any, so assert the type

// structs as entries, e.g. for Dijkstra
type Item struct{ dist, node int }
pq := &Heap[Item]{less: func(a, b Item) bool { return a.dist < b.dist }}
heap.Push(pq, Item{0, source})

// build from existing data in O(n)
h := &Heap[int]{items: slices.Clone(nums), less: func(a, b int) bool { return a < b }}
heap.Init(h)
```

* **`heap.Push(h, x)`, never `h.Push(x)`.** The method only appends to the slice; the package function also moves the element to its place. Calling the method compiles and silently breaks the heap. The same goes for `Pop`.
* **The type must match exactly.** `heap.Push(h, x)` accepts anything, so pushing an `int32` or a `*Item` onto the wrong heap compiles and then panics inside `Push`.
* **Changing an element after inserting it corrupts the heap.** If its priority changes, push a new entry and skip stale ones when you pop them ("lazy deletion", Ch 15 and Ch 23).
* The slice inside is in heap order, not sorted order. To get the elements sorted, pop repeatedly.

> **On paper or on a very old Go version,** write the same five methods on a concrete type: `type IntHeap []int`, with `Less` as `h[i] < h[j]`. Interviewers know that Go needs this boilerplate. Say "I'll use a min-heap ordered by distance", write the solution first, and fill in the five methods at the end.

## 5. Maps and sets

```go
count := map[string]int{}
count[word]++                        // a missing key reads as 0, so this just works
c := count[word]                     // 0 if absent
v, ok := count[word]                 // ok tells "absent" apart from "stored 0"
delete(count, word)                  // no error if absent
if count[word]--; count[word] == 0 { // decrement; drop zeros
	delete(count, word)
}

groups := map[int][]int{}
groups[key] = append(groups[key], value) // map of lists: a missing key reads as nil, which append accepts

for key, value := range groups { // RANDOM order, different on every run
	fmt.Println(key, value)
}

seen := map[int]bool{} // a set: a missing key reads as false
if seen[x] {
	// x was already present
}
seen[x] = true
```

* **A `nil` map can be read but not written.** `var m map[string]int; m["a"] = 1` panics. Create it with `map[string]int{}` or `make(map[string]int)`.
* **Order is random on purpose.** If the output must be deterministic, collect the keys and sort them.
* **A struct stored in a map can't be changed in place.** `m[k].count++` doesn't compile when the value is a struct. Store a pointer (`map[K]*Node`), or read, change and write back.
* **Reading never inserts.** `m[k]` on a missing key returns the zero value and leaves the map unchanged.
* `map[T]struct{}` is a set that stores no value at all. `map[T]bool` reads better and is the book's default.

When keys are small integers or characters, a plain array or slice (`[26]int`, `make([]int, n+1)`, `[]bool`) beats a map by a large constant factor. Prefer it whenever the key range allows.

## 6. Ordered maps: sorted slices and `TreeMap`

Some problems need keys kept **sorted** while they change, with "nearest key" questions: the largest key ≤ x, the smallest key ≥ x. Java has `TreeMap` and C++ has `std::map` for this. **Go has nothing built in.** You have three options.

**Option 1: a sorted slice.** Searching is O(log n). Inserting shifts elements, which is O(n), but it's one very fast memory move. Up to roughly 5·10⁴ elements it's usually fast enough, and it's short enough to write in any test:

```go
i, found := slices.BinarySearch(keys, x) // i = first index with keys[i] >= x

// ceiling (smallest >= x): keys[i],   if i < len(keys)
// lower   (largest  <  x): keys[i-1], if i > 0

keys = slices.Insert(keys, i, x) // add x, keeping the order
if found {
	keys = slices.Delete(keys, i, i+1) // remove one copy of x
}
```

**Option 2: sort once, if you can.** When all keys are known before the questions start, collect them in a map, sort the keys and scan. Many "ordered map" problems need nothing more (Ch 14).

**Option 3: a balanced search tree.** This is the real thing, with every operation in O(log n). The book's version is a *treap*: a binary search tree in which each node also gets a random priority, and the node with the higher priority sits on top. The random priorities keep it balanced (expected depth O(log n)). Ch 20 explains the search-tree part.

```go
type Entry[K, V any] struct {
	Key         K
	Value       V
	priority    uint32
	left, right *Entry[K, V]
}

type TreeMap[K, V any] struct {
	root    *Entry[K, V]
	size    int
	compare func(a, b K) int // like the function you give slices.SortFunc
}

func NewTreeMap[K, V any](compare func(a, b K) int) *TreeMap[K, V] {
	return &TreeMap[K, V]{compare: compare}
}

func (t *TreeMap[K, V]) Len() int { return t.size }

// last returns the last entry in key order whose key is < k (or <= k with orEqual), or nil.
func (t *TreeMap[K, V]) last(k K, orEqual bool) *Entry[K, V] {
	var best *Entry[K, V]
	for n := t.root; n != nil; {
		if c := t.compare(n.Key, k); c < 0 || c == 0 && orEqual {
			best, n = n, n.right
		} else {
			n = n.left
		}
	}
	return best
}

// first returns the first entry in key order whose key is > k (or >= k with orEqual), or nil.
func (t *TreeMap[K, V]) first(k K, orEqual bool) *Entry[K, V] {
	var best *Entry[K, V]
	for n := t.root; n != nil; {
		if c := t.compare(n.Key, k); c > 0 || c == 0 && orEqual {
			best, n = n, n.left
		} else {
			n = n.right
		}
	}
	return best
}

func (t *TreeMap[K, V]) Floor(k K) *Entry[K, V]   { return t.last(k, true) }   // largest key <= k
func (t *TreeMap[K, V]) Lower(k K) *Entry[K, V]   { return t.last(k, false) }  // largest key < k
func (t *TreeMap[K, V]) Ceiling(k K) *Entry[K, V] { return t.first(k, true) }  // smallest key >= k
func (t *TreeMap[K, V]) Higher(k K) *Entry[K, V]  { return t.first(k, false) } // smallest key > k

func (t *TreeMap[K, V]) Get(k K) *Entry[K, V] {
	if e := t.Floor(k); e != nil && t.compare(e.Key, k) == 0 {
		return e
	}
	return nil
}

func (t *TreeMap[K, V]) Min() *Entry[K, V] {
	n := t.root
	for n != nil && n.left != nil {
		n = n.left
	}
	return n
}

func (t *TreeMap[K, V]) Max() *Entry[K, V] {
	n := t.root
	for n != nil && n.right != nil {
		n = n.right
	}
	return n
}

func (t *TreeMap[K, V]) Put(k K, v V) {
	if e := t.Get(k); e != nil {
		e.Value = v
		return
	}
	smaller, larger := t.split(t.root, k)
	node := &Entry[K, V]{Key: k, Value: v, priority: rand.Uint32()}
	t.root = t.merge(t.merge(smaller, node), larger)
	t.size++
}

func (t *TreeMap[K, V]) Delete(k K) bool {
	link := &t.root // the pointer that leads to the current node
	for *link != nil {
		n := *link
		switch c := t.compare(k, n.Key); {
		case c < 0:
			link = &n.left
		case c > 0:
			link = &n.right
		default:
			*link = t.merge(n.left, n.right) // the two subtrees take the node's place
			t.size--
			return true
		}
	}
	return false
}

// split cuts the tree into keys < k and keys > k (k itself isn't in the tree).
func (t *TreeMap[K, V]) split(n *Entry[K, V], k K) (smaller, larger *Entry[K, V]) {
	if n == nil {
		return nil, nil
	}
	if t.compare(n.Key, k) < 0 {
		n.right, larger = t.split(n.right, k)
		return n, larger
	}
	smaller, n.left = t.split(n.left, k)
	return smaller, n
}

// merge joins two trees, when every key in a is smaller than every key in b.
func (t *TreeMap[K, V]) merge(a, b *Entry[K, V]) *Entry[K, V] {
	switch {
	case a == nil:
		return b
	case b == nil:
		return a
	case a.priority > b.priority:
		a.right = t.merge(a.right, b)
		return a
	default:
		b.left = t.merge(a, b.left)
		return b
	}
}
```

Using it. Every lookup returns a pointer to an entry, or `nil` when there is no such key:

```go
m := NewTreeMap[int, string](cmp.Compare[int])
m.Put(10, "ten")
m.Put(20, "twenty")
if e := m.Floor(15); e != nil { // nil when nothing is <= 15
	fmt.Println(e.Key, e.Value) // 10 ten
}
for e := m.Min(); e != nil; e = m.Higher(e.Key) { // visit in sorted order
	fmt.Println(e.Key)
}
```

> **Nil trap.** `m.Floor(x).Key` panics when nothing is ≤ x. Check for `nil` first.

**A multiset** (a sorted collection that allows duplicates) is a `TreeMap` from value to count:

```go
bag := NewTreeMap[int, int](cmp.Compare[int])

// add one copy of x
if e := bag.Get(x); e != nil {
	e.Value++
} else {
	bag.Put(x, 1)
}

// remove one copy of x, if present
if e := bag.Get(x); e != nil {
	if e.Value--; e.Value == 0 {
		bag.Delete(x)
	}
}
```

> **Comparator-equality trap.** A `TreeMap` treats two keys as *the same* whenever its compare function returns 0. Keys of type `Task` ordered only by priority silently **replace** each other when their priorities match. Break ties with a unique field, such as an index: `cmp.Or(cmp.Compare(a.priority, b.priority), cmp.Compare(a.id, b.id))`.

**Which one in a real test?**
* **LeetCode** makes the `gods` library available, with a red-black tree in `github.com/emirpasic/gods/trees/redblacktree`. You must add that import yourself.
* **HackerRank and most OA platforms have only the standard library.** Use Option 1 or 2 where the limits allow. Otherwise you need Option 3 from memory, about 100 lines, so know when a problem truly needs it. A heap with lazy deletion (Ch 15) can often replace it.
* **In an interview,** say "I'd use a balanced search tree here; Go has none in the standard library, so I'll assume one with floor and ceiling in O(log n)". Interviewers normally accept that.

## 7. The `slices`, `maps` and `container` packages

* `slices`: `Sort`, `SortFunc`, `Reverse`, `Max`, `Min`, `Contains`, `Index`, `Insert`, `Delete`, `Clone`, `Equal`, `BinarySearch`, `BinarySearchFunc`, `Compact` (removes **neighbouring** duplicates, so sort first).
* `maps`: `Clone`, `Equal`, `Copy`. There are no keys-as-a-slice helpers before Go 1.23; use the loop below.
* `container/list`: a doubly linked list. `l.PushFront(v)`, `l.MoveToFront(e)` and `l.Remove(e)` are O(1). With a map from key to element, it gives an LRU cache in a few lines. Interviews usually want you to build that list yourself (Ch 16), but it's worth knowing this exists.

```go
keys := make([]string, 0, len(count))
for k := range count {
	keys = append(keys, k)
}
slices.Sort(keys)
```

## 8. Changing a collection while iterating over it

* **Deleting from a map during `range` is safe.** A deleted key that hasn't been visited yet won't appear.
* **Adding to a map during `range` is allowed but unpredictable:** the new key may or may not be visited. Collect additions separately and apply them after the loop.
* **`range` over a slice reads the length once, at the start.** Elements appended during the loop are not visited. When the list grows while you process it (a queue), use `for i := 0; i < len(a); i++` or `for len(queue) > 0`.
* **Deleting from a slice inside a loop skips elements,** because everything after the deleted one moves left. Filter in place instead:

```go
kept := a[:0] // same memory, length 0
for _, x := range a {
	if x != 0 {
		kept = append(kept, x) // never writes past the element being read
	}
}
a = kept
```

## 9. Worked J2 · [Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/)

> Given `words` and `k`, return the `k` most frequent words, sorted by frequency (highest first). Break ties alphabetically.

This tests three things from this chapter and Ch 3: counting with a map, a **two-key comparator** written correctly, and choosing between sorting everything and keeping a bounded heap.

**Version 1: sort all distinct words.** O(n + d log d) for d distinct words.

```go
func topKFrequent(words []string, k int) []string {
	count := map[string]int{}
	for _, w := range words {
		count[w]++
	}

	distinct := make([]string, 0, len(count))
	for w := range count {
		distinct = append(distinct, w)
	}
	slices.SortFunc(distinct, func(a, b string) int {
		if count[a] != count[b] {
			return cmp.Compare(count[b], count[a]) // higher frequency first
		}
		return cmp.Compare(a, b) // then alphabetical
	})
	return distinct[:k]
}
```

**Version 2 *(a preview of Ch 15 §2: skim it now, master it there)*: a heap of size k.** O(n + d log k). This is the follow-up interviewers ask for. The heap's top must be the **worst** of the current k, so `less` is the *reverse* of the answer order: lower frequency is worse, and for equal frequency the alphabetically *later* word is worse.

```go
// uses Heap (§4)
func topKFrequentHeap(words []string, k int) []string {
	count := map[string]int{}
	for _, w := range words {
		count[w]++
	}

	worst := &Heap[string]{less: func(a, b string) bool {
		if count[a] != count[b] {
			return count[a] < count[b] // less frequent = worse = on top
		}
		return a > b // alphabetically later = worse
	}}
	for w := range count {
		heap.Push(worst, w)
		if worst.Len() > k {
			heap.Pop(worst) // evict the current worst
		}
	}
	result := make([]string, worst.Len())
	for i := len(result) - 1; i >= 0; i-- { // comes out worst-first, so fill from the back
		result[i] = heap.Pop(worst).(string)
	}
	return result
}
```

Getting the tie-break direction wrong in Version 2 is the single most common bug in this problem. **Test it with a tie:** `["a", "b", "a", "b", "c"], k = 2` must give `["a", "b"]`.

---

## 10. Predict-the-output lab

Write down the exact output (or the panic) **before** running each snippet.

```go
/* 1 */ list := []int{5, 1, 3}; list = slices.Delete(list, 1, 2); fmt.Println(list)
/* 2 */ a := make([]int, 3); a = append(a, 7); fmt.Println(a, len(a))
/* 3 */ h := &Heap[int]{items: []int{3, 1, 2}, less: func(a, b int) bool { return a < b }}
        heap.Init(h); fmt.Println(h.items[0], h.items)
/* 4 */ h.Push(0); fmt.Println(h.items[0])                 // and with heap.Push(h, 0) instead?
/* 5 */ q := []int{1}; q = q[1:]; fmt.Println(len(q))      // and then: q[0] ?
/* 6 */ var m map[string]int; fmt.Println(m["a"], len(m))  // and then: m["a"] = 1 ?
/* 7 */ t := NewTreeMap[[2]int, bool](func(a, b [2]int) int { return cmp.Compare(a[0], b[0]) })
        t.Put([2]int{1, 5}, true); t.Put([2]int{1, 9}, true); fmt.Println(t.Len())
/* 8 */ s := []int{1, 2, 3}; for _, v := range s { s = append(s, v*10) }; fmt.Println(s)
/* 9 */ cnt := map[string]int{}; cnt["a"]++; cnt["a"]++; v, ok := cnt["b"]; fmt.Println(cnt["a"], v, ok, len(cnt))
```

<details><summary>Answers</summary>

| # | Output | Why |
| :-: | :--- | :--- |
| 1 | `[5 3]` | `slices.Delete` removes the half-open **index** range [1, 2) (§2) |
| 2 | `[0 0 0 7] 4` | `make([]int, 3)` already has three zeros; use `make([]int, 0, 3)` before appending (§2) |
| 3 | `1 [1 3 2]` | The top is the minimum; the slice is in heap order, not sorted (§4) |
| 4 | `1`; with `heap.Push`, `0` | The method only appends at the end, so the heap is now broken (§4) |
| 5 | `0`; then a panic: `index out of range [0] with length 0` | Check the length before reading (§3) |
| 6 | `0 0`; then a panic: `assignment to entry in nil map` | A nil map can be read but not written (§5) |
| 7 | `1` | The comparator says the two keys are equal (same `a[0]`), so the second replaces the first (§6) |
| 8 | `[1 2 3 10 20 30]` | `range` fixed the length at 3 before the loop started (§8) |
| 9 | `2 0 false 1` | Reading a missing key gives the zero value and inserts nothing (§5) |
</details>

---

## 11. Practice

1. **[Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/)** *(Medium)*
2. ***(custom)* TreeMap multiset lab** (spec below)

### The multiset lab

Implement this type with every operation in O(log n), except `Size()`, which must be O(1). Use a `TreeMap[int, int]` (§6) from value to count.

```go
type Multiset interface {
	Add(x int)                // add one copy of x
	RemoveOne(x int) bool     // remove one copy; return false if x isn't present
	Count(x int) int          // copies of x
	Size() int                // total copies of everything
	Min() (int, bool)         // smallest element; false if empty
	Max() (int, bool)         // largest element; false if empty
	Floor(x int) (int, bool)  // largest element <= x; false if none
	Higher(x int) (int, bool) // smallest element > x; false if none
}
```

Then check it against this obviously-correct slow version with 100 000 random operations. This is your first stress test; Ch 5 generalises it.

```go
type BruteMultiset struct{ items []int }

func (b *BruteMultiset) Add(x int) { b.items = append(b.items, x) }
func (b *BruteMultiset) RemoveOne(x int) bool {
	i := slices.Index(b.items, x)
	if i < 0 {
		return false
	}
	b.items = slices.Delete(b.items, i, i+1)
	return true
}
func (b *BruteMultiset) Count(x int) int {
	c := 0
	for _, v := range b.items {
		if v == x {
			c++
		}
	}
	return c
}
func (b *BruteMultiset) Size() int { return len(b.items) }

// best returns the winner among the items that pass ok; better(v, w) says v beats w.
func (b *BruteMultiset) best(ok func(int) bool, better func(v, w int) bool) (int, bool) {
	winner, found := 0, false
	for _, v := range b.items {
		if ok(v) && (!found || better(v, winner)) {
			winner, found = v, true
		}
	}
	return winner, found
}

func anything(int) bool     { return true }
func smaller(v, w int) bool { return v < w }
func larger(v, w int) bool  { return v > w }

func (b *BruteMultiset) Min() (int, bool) { return b.best(anything, smaller) }
func (b *BruteMultiset) Max() (int, bool) { return b.best(anything, larger) }
func (b *BruteMultiset) Floor(x int) (int, bool) {
	return b.best(func(v int) bool { return v <= x }, larger)
}
func (b *BruteMultiset) Higher(x int) (int, bool) {
	return b.best(func(v int) bool { return v > x }, smaller)
}

func main() {
	rng := rand.New(rand.NewSource(42))
	var fast, slow Multiset = NewIntMultiset(), &BruteMultiset{}
	for step := 0; step < 100_000; step++ {
		op := rng.Intn(8)
		x := rng.Intn(21) // small value range, so duplicates are common
		run := func(m Multiset) string {
			switch op {
			case 0:
				m.Add(x)
				return "ok"
			case 1:
				return fmt.Sprint(m.RemoveOne(x))
			case 2:
				return fmt.Sprint(m.Count(x))
			case 3:
				return fmt.Sprint(m.Size())
			case 4:
				return fmt.Sprint(m.Min())
			case 5:
				return fmt.Sprint(m.Max())
			case 6:
				return fmt.Sprint(m.Floor(x))
			default:
				return fmt.Sprint(m.Higher(x))
			}
		}
		if expected, actual := run(slow), run(fast); expected != actual {
			fmt.Printf("step %d, op %d, x %d: expected %s, got %s\n", step, op, x, expected, actual)
			return
		}
	}
	fmt.Println("all 100000 operations agree")
}
```

<details><summary>Nudges</summary>

1. Sort by Frequency: count, then sort the *distinct* characters by count with a correct comparator (Ch 3 §14), then build the result in a `[]byte`.
2. Multiset: the nil trap and the "remove a value that isn't present" case (§6) are exactly what the stress test is there to catch.
</details>

<details><summary>Key</summary>

Sort by Frequency → J2 comparator + `[]byte` · Multiset lab → J2 TreeMap idioms (§6)
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Sort Characters By Frequency</summary>

**Idea.** Count each character in a `[128]int`, since every character is ASCII. Put the distinct characters in a slice and sort it by count, highest first. Then write each character `count` times into one `[]byte`. Only the distinct characters are sorted, so the sort is tiny.

```go
func frequencySort(s string) string {
	var count [128]int // s holds letters and digits: all ASCII
	for i := 0; i < len(s); i++ {
		count[s[i]]++
	}
	distinct := []byte{}
	for c := range count {
		if count[c] > 0 {
			distinct = append(distinct, byte(c))
		}
	}
	slices.SortFunc(distinct, func(a, b byte) int { return cmp.Compare(count[b], count[a]) }) // higher count first
	result := make([]byte, 0, len(s))
	for _, c := range distinct {
		for k := 0; k < count[c]; k++ {
			result = append(result, c)
		}
	}
	return string(result)
}
```

**Complexity:** O(n + d log d) time for d distinct characters (d ≤ 62), so O(n). O(n) space for the output.

**Trap:** Build the result in a `[]byte`. `result += string(c)` in a loop copies the whole string every time, which is O(n²) on a long input. Ties may come out in either order: `"tree"` → `"eert"` and `"eetr"` are both accepted. Upper and lower case are different characters (`"Aabb"`).

</details>

<details><summary>Solution 2 · TreeMap multiset lab</summary>

**Idea.** A `TreeMap` from value to count, where every stored count is at least 1. Then the map's keys are exactly the distinct values present, so `Min`, `Max`, `Floor` and `Higher` on the tree answer the questions directly. A separate `size` field counts copies, because `counts.Len()` only counts distinct keys. Put it in one file with the `TreeMap` template and the chapter's stress test.

```go
type IntMultiset struct {
	counts *TreeMap[int, int] // value -> copies (always >= 1)
	size   int                // total copies, kept up to date
}

func NewIntMultiset() *IntMultiset {
	return &IntMultiset{counts: NewTreeMap[int, int](cmp.Compare[int])}
}

func (m *IntMultiset) Add(x int) {
	m.size++
	if e := m.counts.Get(x); e != nil {
		e.Value++
		return
	}
	m.counts.Put(x, 1)
}

func (m *IntMultiset) RemoveOne(x int) bool {
	e := m.counts.Get(x)
	if e == nil {
		return false
	}
	if e.Value--; e.Value == 0 {
		m.counts.Delete(x) // the last copy: drop the key, so Min/Max/Floor never see it
	}
	m.size--
	return true
}

func (m *IntMultiset) Count(x int) int {
	if e := m.counts.Get(x); e != nil {
		return e.Value
	}
	return 0
}

func (m *IntMultiset) Size() int { return m.size } // O(1): the tree's Len() counts keys, not copies

// key turns "an entry or nil" into "a value and whether it exists".
func key(e *Entry[int, int]) (int, bool) {
	if e == nil {
		return 0, false
	}
	return e.Key, true
}

func (m *IntMultiset) Min() (int, bool)         { return key(m.counts.Min()) }
func (m *IntMultiset) Max() (int, bool)         { return key(m.counts.Max()) }
func (m *IntMultiset) Floor(x int) (int, bool)  { return key(m.counts.Floor(x)) }
func (m *IntMultiset) Higher(x int) (int, bool) { return key(m.counts.Higher(x)) }
```

**Complexity:** O(log n) expected for every operation except `Size()`, which is O(1). O(d) space for d distinct values.

**Trap:** Two traps, both caught by the stress test. `RemoveOne` of a missing value must return `false` without touching the map. And a key whose count reaches 0 must be deleted, or `Floor` and `Higher` keep finding it. Test `Min()` and `RemoveOne` on an empty multiset.

</details>

---

## 12. Ready to move on when

- [ ] I score at least 8 of 9 on the lab (§10) without running anything.
- [ ] For each structure in §1, I can say its fast operations and its traps without looking.
- [ ] I can write the `Heap` template (§4) from a blank file in under 3 minutes, compiling first try.
- [ ] I can explain why `h.Push(x)`, `m.Floor(x).Key` and writing to `var m map[string]int` go wrong.
- [ ] My multiset passes 100 000 random operations against the brute force.
