# Chapter 16 — Designing Data Structures

> **Part II** · Prerequisites: Ch 7 (hash maps), Ch 10 (binary search), Ch 12 (queues), Ch 13 (doubly linked lists), Ch 15 (heaps, ordered sets)
> **Problems:** 5 worked (1 ★) · 6 practice · 3 stretch

"Design a cache", "design a rate limiter", "design a leaderboard": these questions are common in FAANG and startup loops, and they sit closest to real backend work. No new algorithm is involved. What's tested is whether you can **combine structures you already know** so that *every* operation meets its required cost, and **keep those structures consistent** with each other as data changes.

This chapter teaches a method for doing that, then applies it to the five combinations that cover nearly every such question.

---

## 1. The design method

1. **List the operations and the cost each one must meet.** Write a table: operation → required complexity. "O(1) get and put" is the spec; everything else serves it.
2. **For each operation, name the structure that makes it cheap on its own.** Lookup by key → hash map. "The oldest / most recent" → a linked list or deque. "The smallest" → heap or ordered set. "Random element" → array. "The latest version at or before time t" → sorted list + binary search.
3. **Find the conflicts.** Usually no single structure serves every operation. A hash map has no order; a list has no fast lookup. **Combine them**, and decide what each one stores. Often one structure holds references *into* the other: the map points at list nodes, or at array positions.
4. **Write the invariant that ties them together.** For example: *"the map's keys are exactly the nodes in the list, and the list is ordered by recency."* This is the single most important line of the design.
5. **Write each operation as a sequence of steps that leaves the invariant true.** Then check each operation against the cost table.

In an interview, say steps 1–4 out loud before you write any code. Interviewers grade the invariant more than the syntax.

---

## 2. Attempt first ★

> **[LRU Cache](https://leetcode.com/problems/lru-cache/) (30 minutes).** Implement a cache with a fixed `capacity`: `get(key)` returns the value or −1, and `put(key, value)` inserts or updates. When it's full, evict the **least recently used** key. Both operations must be **O(1)**.

---

## 3. Hash map + doubly linked list: order with fast lookup

### Worked D1 · [LRU Cache](https://leetcode.com/problems/lru-cache/)

**Steps 1–3.** `get` and `put` need lookup by key: a hash map. Eviction needs "the least recently used", and every access must make a key "most recent". That's an *ordering by recency*, updated constantly:
* An array keeps order, but moving an element to the front is O(n).
* A singly linked list can't remove a node without walking to the node before it.
* A **doubly linked list** (Ch 13 §0) can remove any node it holds a reference to in O(1), and insert at the front in O(1).

So: **the map stores key → list node, and the list orders the nodes by recency.**

**Step 4, the invariant:** *the list (between two sentinels) contains exactly the nodes in the map, most recently used first.* The sentinel `head` and `tail` nodes are Ch 13's dummy-node habit applied at both ends. With them, insertion and removal never have to handle an empty list or a missing neighbour.

```go
type node struct {
	key, value int // key is stored so eviction can delete it from the map
	prev, next *node
}

type LRUCache struct {
	capacity   int
	byKey      map[int]*node
	head, tail *node // sentinels; head.next is the most recent
}

func Constructor(capacity int) LRUCache {
	head, tail := &node{}, &node{}
	head.next, tail.prev = tail, head
	return LRUCache{capacity, map[int]*node{}, head, tail}
}

func (c *LRUCache) Get(key int) int {
	n := c.byKey[key]
	if n == nil {
		return -1
	}
	c.moveToFront(n) // it has just been used
	return n.value
}

func (c *LRUCache) Put(key int, value int) {
	if n := c.byKey[key]; n != nil { // update: change the value, refresh recency
		n.value = value
		c.moveToFront(n)
		return
	}
	if len(c.byKey) == c.capacity { // full: evict the least recently used, just before tail
		lru := c.tail.prev
		unlink(lru)
		delete(c.byKey, lru.key)
	}
	n := &node{key: key, value: value}
	c.byKey[key] = n
	c.insertAfterHead(n)
}

func (c *LRUCache) moveToFront(n *node) {
	unlink(n)
	c.insertAfterHead(n)
}

func unlink(n *node) {
	n.prev.next = n.next
	n.next.prev = n.prev
}

func (c *LRUCache) insertAfterHead(n *node) {
	n.next = c.head.next
	n.prev = c.head
	c.head.next.prev = n
	c.head.next = n
}
```

Every operation does O(1) map work plus O(1) pointer changes. **Why each node stores its key:** eviction finds the victim through the *list*, but must also delete it from the *map*, and only the key can do that. Forgetting this is the most common LRU bug.

Go's `container/list` is a ready-made doubly linked list with `MoveToFront`, so `map[int]*list.Element` plus a `list.List` gives the same cache in fewer lines (Ch 4 §7). Mention it, but expect to be asked to write the real thing.

---

## 4. Hash map + array: O(1) removal *and* random access

### Worked D2 · [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o-1/)

> A set supporting `insert(val)`, `remove(val)` and `getRandom()` (every element equally likely), each in O(1) on average.

* `getRandom` needs **index access** to choose uniformly: a slice plus a random index.
* `remove(val)` needs to find `val` (a hash map from value → index) and delete it from the array without O(n) shifting.

**The trick: order inside the array doesn't matter.** To delete the element at position i, **move the last element into position i** and drop the last slot. That's the swap-remove you used inside hash buckets in Ch 7. Then update the moved element's index in the map.

> **Invariant:** `values` holds exactly the set's elements, and `indexOf[v]` is v's position in `values`, for every element v.

```go
type RandomizedSet struct {
	values  []int       // the elements, in no particular order
	indexOf map[int]int // value -> its position in values
}

func Constructor() RandomizedSet { return RandomizedSet{indexOf: map[int]int{}} }

func (s *RandomizedSet) Insert(val int) bool {
	if _, ok := s.indexOf[val]; ok {
		return false
	}
	s.indexOf[val] = len(s.values)
	s.values = append(s.values, val)
	return true
}

func (s *RandomizedSet) Remove(val int) bool {
	i, ok := s.indexOf[val]
	if !ok {
		return false
	}
	delete(s.indexOf, val)
	last := s.values[len(s.values)-1]
	s.values = s.values[:len(s.values)-1] // O(1): removing from the end
	if i < len(s.values) {                // val wasn't the last element:
		s.values[i] = last // move the last one into its slot
		s.indexOf[last] = i
	}
	return true
}

func (s *RandomizedSet) GetRandom() int { return s.values[rand.Intn(len(s.values))] }
```

**The edge case that breaks most first attempts:** removing the element that is *already last*. The code handles it by removing the last slot first, then moving the old last element only if a gap remains (`i < len(s.values)`). Trace `insert(1); remove(1)` to see why the order matters. Allowing duplicates (RandomizedCollection, stretch) changes the map to value → **set of positions**.

---

## 5. Frequency buckets: least frequently used

### Worked D3 · [LFU Cache](https://leetcode.com/problems/lfu-cache/)

> Like LRU, but evict the key with the **smallest use count**. Among ties, evict the **least recently used**. `get` and `put` in O(1).

A heap ordered by (count, last use) gives O(log n). For O(1), notice that **counts only ever increase by exactly 1**. So keep a **bucket per count**: count → the keys with that count, in recency order. A use moves a key from bucket f to bucket f + 1. To evict, take the oldest key in the **lowest non-empty bucket**. Tracking `minFreq` is easy:
* a *new* key has count 1, so `minFreq` becomes 1;
* a use empties bucket f only if f was the minimum, and then the new minimum is f + 1.

Each bucket needs O(1) add, O(1) removal of a specific key, and O(1) access to its oldest key. A doubly linked list gives all three, as long as you hold a pointer to the key's node. LRU built one by hand; here we take Go's ready-made `container/list` (Ch 4 §7), where `PushBack` returns that pointer, an `*list.Element`.

> **Invariants:** each key is in exactly one bucket, the one for its current count, and buckets are ordered from oldest use to newest. `minFreq` is the smallest count with a non-empty bucket, whenever the cache isn't empty.

```go
type entry struct{ key, value, count int }

type LFUCache struct {
	capacity int
	at       map[int]*list.Element // key -> its node, whose Value is an *entry
	buckets  map[int]*list.List    // count -> the entries with that count, oldest use first
	minFreq  int
}

func Constructor(capacity int) LFUCache {
	return LFUCache{capacity: capacity, at: map[int]*list.Element{}, buckets: map[int]*list.List{}}
}

func (c *LFUCache) Get(key int) int {
	node := c.at[key]
	if node == nil {
		return -1
	}
	e := node.Value.(*entry)
	c.touch(e)
	return e.value
}

func (c *LFUCache) Put(key int, value int) {
	if c.capacity == 0 {
		return
	}
	if node := c.at[key]; node != nil {
		e := node.Value.(*entry)
		e.value = value
		c.touch(e)
		return
	}
	if len(c.at) == c.capacity { // evict: lowest count, then the oldest use
		lowest := c.buckets[c.minFreq]
		victim := lowest.Remove(lowest.Front()).(*entry)
		delete(c.at, victim.key)
	}
	c.addToBucket(&entry{key, value, 1})
	c.minFreq = 1 // a new key always has the lowest count
}

// One more use: move the entry from bucket f to bucket f + 1, keeping minFreq right.
func (c *LFUCache) touch(e *entry) {
	bucket := c.buckets[e.count]
	bucket.Remove(c.at[e.key])
	if e.count == c.minFreq && bucket.Len() == 0 {
		c.minFreq++
	}
	e.count++
	c.addToBucket(e)
}

func (c *LFUCache) addToBucket(e *entry) {
	if c.buckets[e.count] == nil {
		c.buckets[e.count] = list.New()
	}
	c.at[e.key] = c.buckets[e.count].PushBack(e) // newest in its new bucket
}
```

The order of operations in `put` matters. Evict *before* inserting the new key, or the new key (count 1) would be the eviction victim. All O(1) Medium (AllOne, stretch) uses the same bucket idea, with keys moving up *or down* one count at a time.

---

## 6. Versions over time: binary search on history

### Worked D4 · [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/)

> `set(key, value, timestamp)` and `get(key, timestamp)`. `get` returns the value set at the **largest timestamp ≤ the query**, or `""`. Timestamps passed to `set` are strictly increasing.

For each key, keep its history as a list of (timestamp, value), appended in order. Because timestamps only increase, **the list is already sorted**, with no sorting needed. `get` is then "the last version with time ≤ t": Ch 10's template, returning `lo`.

```go
type version struct {
	time  int
	value string
}

type TimeMap struct {
	history map[string][]version // each slice sorted by time (appended in order)
}

func Constructor() TimeMap { return TimeMap{map[string][]version{}} }

func (m *TimeMap) Set(key string, value string, timestamp int) {
	m.history[key] = append(m.history[key], version{timestamp, value})
}

func (m *TimeMap) Get(key string, timestamp int) string {
	versions := m.history[key]
	lo, hi := -1, len(versions) // the last index with time <= timestamp is lo
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if versions[mid].time > timestamp {
			hi = mid
		} else {
			lo = mid
		}
	}
	if lo < 0 { // no such key, or nothing that old
		return ""
	}
	return versions[lo].value
}
```

O(1) per `Set` and O(log v) per `Get`. If timestamps could arrive **out of order**, a `TreeMap[int, string]` per key (Ch 4 §6) with `Floor` does the same job in O(log v) for both. Snapshot Array (practice) is the same structure with "snapshot ids" in place of timestamps. This is also exactly how *multi-version* databases answer "what was the value as of time t?".

---

## 7. Time windows: a queue per client

### Worked D5 *(custom)* · Sliding-Window Rate Limiter

> Implement `allow(user, now)`: allow a request if that user has had **fewer than `limit` allowed requests in the last `windowMs` milliseconds** (the window `(now − windowMs, now]`), and record it if allowed. Timestamps are non-decreasing.

**What has to be remembered:** for each user, the times of their recent allowed requests. Old times expire from the front, and new ones join at the back. That's a **queue per user** (Ch 12). Each timestamp enters the queue once and leaves once, so `allow` is **amortised O(1)**.

```go
type RateLimiter struct {
	limit    int
	windowMs int
	recent   map[string][]int // per user: allowed request times, oldest first
}

func NewRateLimiter(limit, windowMs int) *RateLimiter {
	return &RateLimiter{limit, windowMs, map[string][]int{}}
}

func (r *RateLimiter) Allow(user string, now int) bool {
	times := r.recent[user]
	for len(times) > 0 && times[0] <= now-r.windowMs { // expired
		times = times[1:]
	}
	allowed := len(times) < r.limit
	if allowed {
		times = append(times, now)
	}
	r.recent[user] = times
	return allowed
}
```

**This is a backend design question in miniature.** The follow-ups an interviewer will ask:

| Follow-up | Answer |
| :--- | :--- |
| Memory per user is O(limit). Can it be O(1)? | The **sliding-window counter**: keep counts for the current and previous fixed windows, and weight the previous one by how much of it still overlaps. It's approximate, but O(1) |
| Bursts should be allowed up to a cap, with a steady refill | **Token bucket** (stretch): store `tokens` and `lastRefill`; on each request, refill lazily by `(now − lastRefill) × rate`, capped at the capacity |
| Users who stop sending requests stay in memory forever | Remove a user's entry when their queue empties, or expire idle users periodically |
| Many threads call `allow` at once | A Go map isn't safe for concurrent use: guard it with a `sync.Mutex`, or give each user their own lock. At scale, the state lives in a shared store (e.g. Redis) with atomic operations |

The algorithmic core stays the same; these are the trade-offs a backend interviewer is looking for.

---

## 8. Where designs break

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Correct alone, wrong in sequence | One operation leaves the cross-structure invariant broken | Write the invariant first; check every operation restores it |
| An O(n) step hiding in an "O(1)" design | `slices.Delete` in the middle, searching a heap for x, scanning a bucket | Store a direct reference or index instead |
| "O(1)" that relies on hashing | Expected, not worst case | Say "O(1) expected" (Ch 7 §0.2) |
| Unbounded memory growth | Entries never expire (rate limiters, caches without eviction) | An eviction or expiry policy is part of the design |
| `container/list` or another library shortcut | Often not accepted as "the design" | Know both versions; lead with the explicit one |

---

## 9. Recognition

**Signals:** "Design a class with operations A, B, C in O(…)"; caches; "most recent / least recent / most frequent"; "random element"; "as of time t"; "per user, in the last T seconds"; iterators over nested data.

**The structure menu:**

| Requirement | Structure |
| :--- | :--- |
| Lookup by key | Hash map |
| Order by recency, with O(1) moves | Doubly linked list (+ the map pointing at its nodes) |
| Uniform random element with O(1) removal | Array + swap-remove + a value → index map |
| Counts that change by ±1, with an O(1) min/max count | Buckets per count |
| The latest version ≤ t | Sorted history + binary search, or a `TreeMap` (Ch 4 §6) |
| The smallest or largest under arbitrary updates | Heap with lazy deletion, or an ordered set |
| Events in a recent time window | Queue / deque per key |
| A sorted view by a changing score | Heap with lazy deletion, or a `TreeMap` with a tie-breaking comparator (remove, update, re-add) |

---

## 10. Practice

1. **[Design Browser History](https://leetcode.com/problems/design-browser-history/)** *(Medium)*
2. **[Design Underground System](https://leetcode.com/problems/design-underground-system/)** *(Medium)*
3. **[Snapshot Array](https://leetcode.com/problems/snapshot-array/)** *(Medium)*
4. **[Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator/)** *(Medium)*
5. **[Design Twitter](https://leetcode.com/problems/design-twitter/)** *(Medium)*
6. **[Design a Food Rating System](https://leetcode.com/problems/design-a-food-rating-system/)** *(Medium)*

**Stretch:** **[All O\`one Data Structure](https://leetcode.com/problems/all-o-one-data-structure/)** *(Hard)* · **[Insert Delete GetRandom O(1) – Duplicates allowed](https://leetcode.com/problems/insert-delete-getrandom-o-1-duplicates-allowed/)** *(Hard)* · ***(custom)* Token-Bucket Rate Limiter**: `allow(now)` with a `capacity` and a refill `rate` per second. Verify it against a brute force that simulates the bucket one millisecond at a time.

<details><summary>Nudges</summary>

1. Browser History: an array of pages, a `current` index and a `last` index. Visiting overwrites from `current + 1` and resets `last`.
2. Underground: map id → (station, time) for check-ins; map "from→to" → (total time, trip count) for averages.
3. Snapshot Array: for each index, a list of (snapId, value) with only the changes. `get` is the last entry with snapId ≤ the query (D4).
4. Nested Iterator: a stack of the lists you're inside. Let `HasNext()` do the work: expand nested lists until the top holds an integer.
5. Twitter: per user, a list of (globalTime, tweetId); per user, the set of followees. The feed is a k-way merge (Ch 15 §3) of the followees' latest tweets, stopping at 10.
6. Food Ratings: map food → (cuisine, rating); map cuisine → heap ordered by (rating descending, name ascending). To change a rating: push a new entry, and skip stale ones at the top.
7. Stretch, AllOne: a doubly linked list of buckets ordered by count, each holding a set of keys, plus a map key → its bucket. inc/dec moves a key to the neighbouring bucket, creating or deleting buckets as needed.
8. Stretch, RandomizedCollection: map value → set of indices. Swap-remove still works; update the moved element's index set.
9. Stretch, Token Bucket: `tokens = min(capacity, tokens + (now − last) × rate)`; allow if `tokens ≥ 1`, then subtract 1. Use `double`, or scale to integers.
</details>

<details><summary>Key</summary>

Browser History → array + pointer · Underground → two maps · Snapshot → D4 (versions + binary search) · Nested Iterator → stack of lists · Twitter → k-way merge (Ch 15) · Food Ratings → heap per cuisine with lazy deletion · AllOne → D3 buckets · RandomizedCollection → D2 with index sets · Token Bucket → lazy refill arithmetic
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode design problems are given as the full class (paste it over LeetCode's class). Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Design Browser History</summary>

**Idea.** An array of pages and two pointers: `current`, the page that is open, and `last`, the end of the live history. `Back` and `Forward` only move `current`, clamped to `[0, last]`. `Visit` writes the new page right after `current` and makes it the new `last`, which cuts off the old forward history in O(1).

```go
type BrowserHistory struct {
	pages   []string
	current int // the page that is open now
	last    int // pages[0..last] are reachable; anything after last is dead forward history
}

func Constructor(homepage string) BrowserHistory {
	return BrowserHistory{pages: []string{homepage}}
}

func (b *BrowserHistory) Visit(url string) {
	b.current++
	b.pages = append(b.pages[:b.current], url) // overwrites the old forward page, if there is one
	b.last = b.current                         // the forward history is gone
}

func (b *BrowserHistory) Back(steps int) string {
	b.current = max(0, b.current-steps) // can't go before the homepage
	return b.pages[b.current]
}

func (b *BrowserHistory) Forward(steps int) string {
	b.current = min(b.last, b.current+steps) // can't go past the last live page
	return b.pages[b.current]
}
```

**Complexity:** O(1) per operation.

**Trap:** A `Visit` must cut off the old forward pages. `append(b.pages[:b.current], url)` does it in one step, so `last` is always the final index. Test `Back(7)` past the homepage and `Forward` right after a `Visit`.

</details>

<details><summary>Solution 2 · Design Underground System</summary>

**Idea.** Two maps. One holds the open trips: card id → (station, time) at check-in. The other holds the finished trips per route: `"from->to"` → (total time, number of trips). Check-out moves a trip from the first map into the second. The average is the total divided by the count.

```go
type checkIn struct {
	station string
	time    int
}

type route struct{ from, to string }

type stats struct{ total, count int }

type UndergroundSystem struct {
	checkedIn map[int]checkIn // card id -> where and when it entered
	trips     map[route]stats
}

func Constructor() UndergroundSystem {
	return UndergroundSystem{map[int]checkIn{}, map[route]stats{}}
}

func (u *UndergroundSystem) CheckIn(id int, stationName string, t int) {
	u.checkedIn[id] = checkIn{stationName, t}
}

func (u *UndergroundSystem) CheckOut(id int, stationName string, t int) {
	in := u.checkedIn[id]
	delete(u.checkedIn, id) // the trip is finished: forget the check-in
	r := route{in.station, stationName}
	s := u.trips[r]
	u.trips[r] = stats{s.total + t - in.time, s.count + 1}
}

func (u *UndergroundSystem) GetAverageTime(startStation string, endStation string) float64 {
	s := u.trips[route{startStation, endStation}]
	return float64(s.total) / float64(s.count)
}
```

**Complexity:** O(1) per operation (plus the length of the station names for hashing).

**Trap:** Use a struct as the route key. If you join the names into one string instead, put a separator between them, or `"A" + "BC"` and `"AB" + "C"` are the same key. Convert to `float64` before dividing. Test the same card id checking in again after a finished trip.

</details>

<details><summary>Solution 3 · Snapshot Array</summary>

**Idea.** Copying the array at every `snap` is too slow. Instead, each index keeps only its **changes**, as (snapId, value), in the order they happened, so they're already sorted by snapId. `get(index, id)` is the last change with snapId ≤ id: the D4 binary search returning `lo`.

```go
type change struct{ snapID, value int }

type SnapshotArray struct {
	history [][]change // per index: its changes, sorted by snapID
	snapID  int        // the id the next Snap() will return
}

func Constructor(length int) SnapshotArray {
	return SnapshotArray{history: make([][]change, length)}
}

func (a *SnapshotArray) Set(index int, val int) {
	changes := a.history[index]
	if n := len(changes); n > 0 && changes[n-1].snapID == a.snapID {
		changes[n-1].value = val // set again before a snap: overwrite
		return
	}
	a.history[index] = append(changes, change{a.snapID, val})
}

func (a *SnapshotArray) Snap() int {
	a.snapID++
	return a.snapID - 1
}

func (a *SnapshotArray) Get(index int, snap_id int) int {
	changes := a.history[index]
	lo, hi := -1, len(changes) // the last change with snapID <= snap_id is lo
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if changes[mid].snapID > snap_id {
			hi = mid
		} else {
			lo = mid
		}
	}
	if lo < 0 { // never set by then: still 0
		return 0
	}
	return changes[lo].value
}
```

**Complexity:** O(1) for `set` and `snap`, O(log c) for `get`, where c is that index's number of changes.

**Trap:** A value set and then changed again before the next `snap` belongs to the same snapId, so overwrite it instead of adding a second entry. An index never set by that snapshot returns 0 (`lo < 0`). `snap` returns the id **before** incrementing it.

</details>

<details><summary>Solution 4 · Flatten Nested List Iterator</summary>

**Idea.** A stack of the lists we are inside, each entry holding the items of that list **not visited yet** (a slice). `HasNext` does the work: while the top list is used up, pop it; if its next item is a list, push that list; stop when it is an integer, and keep that integer in `pending`. `Next` just hands `pending` over.

```go
// LeetCode provides NestedInteger
type NestedIterator struct {
	stack   [][]*NestedInteger // top = what's left of the innermost open list
	pending []int              // the next integer, found by HasNext() but not yet returned (0 or 1 values)
}

func Constructor(nestedList []*NestedInteger) *NestedIterator {
	return &NestedIterator{stack: [][]*NestedInteger{nestedList}}
}

func (it *NestedIterator) Next() int {
	it.HasNext()
	value := it.pending[0]
	it.pending = nil
	return value
}

func (it *NestedIterator) HasNext() bool {
	for len(it.pending) == 0 && len(it.stack) > 0 {
		top := len(it.stack) - 1
		if len(it.stack[top]) == 0 { // this list is used up: back to the enclosing one
			it.stack = it.stack[:top]
			continue
		}
		item := it.stack[top][0]
		it.stack[top] = it.stack[top][1:]
		if item.IsInteger() {
			it.pending = []int{item.GetInteger()}
		} else {
			it.stack = append(it.stack, item.GetList()) // go inside the nested list
		}
	}
	return len(it.pending) > 0
}
```

**Complexity:** O(1) amortised per call; O(depth) space.

**Trap:** Empty lists, like `[[]]` or `[[], [[]], 3]`, are why `HasNext` must look ahead. If it only checked whether the top list has items, it would say `true` and then find no integer. Calling `HasNext` twice in a row must not skip a value, which `pending` takes care of.

</details>

<details><summary>Solution 5 · Design Twitter</summary>

**Idea.** Each user keeps their tweets as a list, oldest first, stamped with a global clock. A news feed is a k-way merge (Ch 15 §3) of the lists of the user and everyone they follow. The frontier holds each source's newest unused tweet. Pop the newest overall, then push that user's next older tweet, and stop at 10.

```go
// uses Heap (Ch 4 §4)
type tweet struct{ time, id int }

type Twitter struct {
	tweetsOf    map[int][]tweet      // per user, oldest first
	followeesOf map[int]map[int]bool // per user: the set of users they follow
	clock       int                  // a global time for ordering tweets
}

func Constructor() Twitter {
	return Twitter{tweetsOf: map[int][]tweet{}, followeesOf: map[int]map[int]bool{}}
}

func (t *Twitter) PostTweet(userId int, tweetId int) {
	t.tweetsOf[userId] = append(t.tweetsOf[userId], tweet{t.clock, tweetId})
	t.clock++
}

func (t *Twitter) GetNewsFeed(userId int) []int {
	// The frontier holds, for each source, their tweets not used yet; the newest is the last one.
	newest := func(tweets []tweet) int { return tweets[len(tweets)-1].time }
	frontier := &Heap[[]tweet]{less: func(a, b []tweet) bool { return newest(a) > newest(b) }}
	addSource := func(tweets []tweet) {
		if len(tweets) > 0 {
			heap.Push(frontier, tweets)
		}
	}
	addSource(t.tweetsOf[userId]) // your own tweets are in your feed too
	for u := range t.followeesOf[userId] {
		if u != userId {
			addSource(t.tweetsOf[u])
		}
	}
	feed := []int{}
	for len(feed) < 10 && frontier.Len() > 0 {
		tweets := heap.Pop(frontier).([]tweet)
		last := len(tweets) - 1
		feed = append(feed, tweets[last].id)
		addSource(tweets[:last]) // that user's next older tweet joins the frontier
	}
	return feed
}

func (t *Twitter) Follow(followerId int, followeeId int) {
	if t.followeesOf[followerId] == nil {
		t.followeesOf[followerId] = map[int]bool{}
	}
	t.followeesOf[followerId][followeeId] = true
}

func (t *Twitter) Unfollow(followerId int, followeeId int) {
	delete(t.followeesOf[followerId], followeeId) // deleting from a nil map is fine
}
```

**Complexity:** `getNewsFeed` is O(f log f), where f is the number of followees (at most 10 pops). The other operations are O(1).

**Trap:** The user's own tweets belong in their feed, but they don't follow themselves. Collect the sources in a set, so a user is never merged twice. Test a feed with more than 10 tweets, and a user with no tweets.

</details>

<details><summary>Solution 6 · Design a Food Rating System</summary>

**Idea.** For each cuisine, a heap ordered by (rating descending, name ascending), so the top is the answer. Two maps give each food's cuisine and current rating. To change a rating, update the map and push a new entry. The old entry stays in the heap, and is thrown away if it ever reaches the top, because its rating no longer matches the map (lazy deletion, Ch 15 §4).

```go
// uses Heap (Ch 4 §4)
type entry struct {
	rating int
	food   string
}

type FoodRatings struct {
	ratingOf  map[string]int
	cuisineOf map[string]string
	byCuisine map[string]*Heap[entry] // best first; may hold stale entries
}

func Constructor(foods []string, cuisines []string, ratings []int) FoodRatings {
	f := FoodRatings{map[string]int{}, map[string]string{}, map[string]*Heap[entry]{}}
	for i, food := range foods {
		f.cuisineOf[food] = cuisines[i]
		if f.byCuisine[cuisines[i]] == nil {
			f.byCuisine[cuisines[i]] = &Heap[entry]{less: func(a, b entry) bool {
				if a.rating != b.rating {
					return a.rating > b.rating // rating descending,
				}
				return a.food < b.food // then name ascending
			}}
		}
		f.ChangeRating(food, ratings[i])
	}
	return f
}

func (f *FoodRatings) ChangeRating(food string, newRating int) {
	f.ratingOf[food] = newRating // from now on, the old entry is stale
	heap.Push(f.byCuisine[f.cuisineOf[food]], entry{newRating, food})
}

func (f *FoodRatings) HighestRated(cuisine string) string {
	pq := f.byCuisine[cuisine]
	for pq.items[0].rating != f.ratingOf[pq.items[0].food] { // stale: its rating has changed since
		heap.Pop(pq)
	}
	return pq.items[0].food
}
```

**Complexity:** O(log n) per change and per query.

**Trap:** Don't change a rating inside the heap: the heap wouldn't notice, and its order would break. Always push a fresh entry. Changing a rating back to an old value leaves two equal entries for the same food, which is harmless. Without the name tie-break, foods with the same rating come out in the wrong order.

</details>

<details><summary>Solution Stretch 1 · All O`one Data Structure</summary>

**Idea.** D3's buckets, but counts move **up and down**. A doubly linked list of buckets, ordered by count, each holding the keys with that count, plus a map from key to its bucket. `inc` moves a key into the next bucket, creating it if the next one doesn't have count + 1; `dec` does the same downwards. An empty bucket is unlinked at once, so the minimum key is in `head.next` and the maximum in `tail.prev`.

```go
type bucket struct {
	count      int
	keys       map[string]bool // the keys with this count
	prev, next *bucket
}

type AllOne struct {
	head, tail *bucket // sentinels; counts rise from head to tail
	bucketOf   map[string]*bucket
}

func Constructor() AllOne {
	head, tail := &bucket{}, &bucket{}
	head.next, tail.prev = tail, head
	return AllOne{head, tail, map[string]*bucket{}}
}

func (a *AllOne) Inc(key string) {
	cur := a.bucketOf[key]
	from := cur
	if cur == nil { // a new key moves up from "count 0", the head
		from = a.head
	}
	to := from.next
	if to == a.tail || to.count != from.count+1 {
		to = insertAfter(from, from.count+1)
	}
	to.keys[key] = true
	a.bucketOf[key] = to
	if cur != nil {
		removeKey(cur, key)
	}
}

func (a *AllOne) Dec(key string) {
	cur := a.bucketOf[key] // LeetCode guarantees the key exists
	if cur.count == 1 {
		delete(a.bucketOf, key) // count 0: the key leaves completely
	} else {
		to := cur.prev
		if to == a.head || to.count != cur.count-1 {
			to = insertAfter(cur.prev, cur.count-1)
		}
		to.keys[key] = true
		a.bucketOf[key] = to
	}
	removeKey(cur, key)
}

func (a *AllOne) GetMaxKey() string { return anyKey(a.tail.prev) }

func (a *AllOne) GetMinKey() string { return anyKey(a.head.next) }

func anyKey(b *bucket) string {
	for key := range b.keys {
		return key
	}
	return "" // a sentinel has no keys: the structure is empty
}

func removeKey(b *bucket, key string) {
	delete(b.keys, key)
	if len(b.keys) == 0 { // an empty bucket would break GetMinKey/GetMaxKey: unlink it
		b.prev.next = b.next
		b.next.prev = b.prev
	}
}

func insertAfter(at *bucket, count int) *bucket {
	b := &bucket{count: count, keys: map[string]bool{}, prev: at, next: at.next}
	at.next.prev = b
	at.next = b
	return b
}
```

**Complexity:** O(1) per operation (expected, through hashing).

**Trap:** Create the new bucket **before** removing the key from the old one: the old bucket is where the new one gets linked. A key whose count drops to 0 leaves the map completely. One honest caveat: taking "any key" from a Go map with `range` may skip over empty slots after many deletions. LeetCode doesn't notice; for a strict O(1), keep each bucket's keys in a slice with an index map (D2).

</details>

<details><summary>Solution Stretch 2 · Insert Delete GetRandom O(1) – Duplicates allowed</summary>

**Idea.** D2 with duplicates: the map now goes from a value to the **set of its positions** in the array. To remove a value, take any of its positions, swap-remove there, and update the moved element's set: its old last position becomes `i`. `getRandom` is still a random index, so each value comes up in proportion to its number of copies.

```go
type RandomizedCollection struct {
	values      []int                // every copy, in no particular order
	positionsOf map[int]map[int]bool // value -> all its positions in values
}

func Constructor() RandomizedCollection {
	return RandomizedCollection{positionsOf: map[int]map[int]bool{}}
}

func (c *RandomizedCollection) Insert(val int) bool {
	if c.positionsOf[val] == nil {
		c.positionsOf[val] = map[int]bool{}
	}
	c.positionsOf[val][len(c.values)] = true
	c.values = append(c.values, val)
	return len(c.positionsOf[val]) == 1 // true if this is the only copy
}

func (c *RandomizedCollection) Remove(val int) bool {
	positions := c.positionsOf[val]
	if len(positions) == 0 {
		return false
	}
	var i int
	for i = range positions { // any copy of val will do
		break
	}
	delete(positions, i)
	lastIndex := len(c.values) - 1
	last := c.values[lastIndex]
	c.values = c.values[:lastIndex] // O(1): removing from the end
	if i < lastIndex {              // a gap remains: move the old last element into it
		c.values[i] = last
		delete(c.positionsOf[last], lastIndex)
		c.positionsOf[last][i] = true
	}
	return true
}

func (c *RandomizedCollection) GetRandom() int { return c.values[rand.Intn(len(c.values))] }
```

**Complexity:** O(1) average per operation.

**Trap:** The tricky case is removing a value whose other copy is the last element. Remove `i` from the set first, then swap `lastIndex` for `i`, so the set ends up right. When the last copy goes, remove the map entry, or `remove` would later find an empty set. Test `insert(1), insert(1), remove(1)`.

</details>

<details><summary>Solution Stretch 3 · Token-Bucket Rate Limiter</summary>

**Idea.** Don't refill on a timer. Refill **lazily** when a request arrives: add `(now − lastRefill) × rate`, capped at the capacity, then allow the request if at least one whole token is left. Counting in milli-tokens keeps everything an exact integer, because r tokens per second is r milli-tokens per millisecond. It was checked against a brute force that refills one millisecond at a time.

```go
// Work in milli-tokens so everything stays an exact integer:
// `rate` tokens per second = `rate` milli-tokens per millisecond.
type TokenBucket struct {
	capacity    int // in milli-tokens
	rate        int // milli-tokens added per millisecond
	milliTokens int // the bucket's content at time lastRefill
	lastRefill  int // timestamps start at 0 and never decrease
}

func NewTokenBucket(capacity, ratePerSecond int) *TokenBucket {
	return &TokenBucket{capacity: capacity * 1000, rate: ratePerSecond, milliTokens: capacity * 1000} // starts full
}

func (b *TokenBucket) Allow(now int) bool {
	b.milliTokens = min(b.capacity, b.milliTokens+(now-b.lastRefill)*b.rate) // lazy refill, capped
	b.lastRefill = now
	if b.milliTokens < 1000 { // less than one whole token
		return false
	}
	b.milliTokens -= 1000 // spend one token
	return true
}
```

**Complexity:** O(1) time and O(1) space per limiter.

**Trap:** Cap **after** adding, so a long idle period can't save up more than `capacity` tokens. With `float64` tokens, rounding can make 0.999… tokens fail where 1 should pass; integer milli-tokens avoid that. Test a burst at time 0, a request just before a token is ready, and capacity 0.

</details>

---

## 11. Self-test

<details><summary>1. Why does the LRU list need to be doubly linked?</summary>

To unlink a node in O(1) you need its predecessor, and a singly linked list only lets you reach that by walking from the head.
</details>

<details><summary>2. Why must each LRU node store its key?</summary>

Eviction finds the victim through the list, but must also remove it from the map, and only the key can do that.
</details>

<details><summary>3. In RandomizedSet.remove, why remove the last element before moving it into the gap?</summary>

If the removed value *was* the last element, there's no gap to fill. Removing the last slot first and checking `i < len(s.values)` handles that case without writing back a deleted value.
</details>

<details><summary>4. How does the LFU cache keep minFreq correct in O(1)?</summary>

Counts only grow by 1. A new key resets `minFreq` to 1, and a use empties bucket f only if f was the minimum, in which case the new minimum is f + 1.
</details>

<details><summary>5. Why is the sliding-window rate limiter amortised O(1) even though `allow` can expire many timestamps at once?</summary>

Each timestamp is added once and removed once over its whole lifetime, so the total number of removals never exceeds the number of additions.
</details>

---

## 12. Exit gate

Move on when you can:

* run the five-step design method out loud for a new design problem, including the cross-structure invariant;
* write LRU Cache and Insert Delete GetRandom O(1) from blank files, each in under 15 minutes, passing the edge cases first time;
* explain LFU's bucket design and the `minFreq` update rule;
* discuss the rate limiter's follow-ups: memory, bursts, expiry and concurrency;
* solve 5 of the 6 practice problems.
