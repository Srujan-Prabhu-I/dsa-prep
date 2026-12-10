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

```java
class LRUCache {
    private static final class Node {
        final int key;                 // stored so eviction can delete the key from the map
        int value;
        Node prev, next;
        Node(int key, int value) { this.key = key; this.value = value; }
    }

    private final int capacity;
    private final Map<Integer, Node> byKey = new HashMap<>();
    private final Node head = new Node(0, 0), tail = new Node(0, 0);   // sentinels; head.next is the most recent

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node node = byKey.get(key);
        if (node == null) return -1;
        moveToFront(node);                       // it has just been used
        return node.value;
    }

    public void put(int key, int value) {
        Node node = byKey.get(key);
        if (node != null) {                      // update: change the value, refresh recency
            node.value = value;
            moveToFront(node);
            return;
        }
        if (byKey.size() == capacity) {          // full: evict the least recently used, just before tail
            Node lru = tail.prev;
            unlink(lru);
            byKey.remove(lru.key);
        }
        node = new Node(key, value);
        byKey.put(key, node);
        insertAfterHead(node);
    }

    private void moveToFront(Node node) { unlink(node); insertAfterHead(node); }

    private void unlink(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void insertAfterHead(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

Every operation does O(1) map work plus O(1) pointer changes. **Why each node stores its key:** eviction finds the victim through the *list*, but must also delete it from the *map*, and only the key can do that. Forgetting this is the most common LRU bug.

Java's `LinkedHashMap` in access order (Ch 4 §7) is this exact design, built in. Mention it, but expect to be asked to write the real thing.

---

## 4. Hash map + array: O(1) removal *and* random access

### Worked D2 · [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o-1/)

> A set supporting `insert(val)`, `remove(val)` and `getRandom()` (every element equally likely), each in O(1) on average.

* `getRandom` needs **index access** to choose uniformly: an array (`ArrayList`) plus a random index.
* `remove(val)` needs to find `val` (a hash map from value → index) and delete it from the array without O(n) shifting.

**The trick: order inside the array doesn't matter.** To delete the element at position i, **move the last element into position i** and drop the last slot. That's the swap-remove you used inside hash buckets in Ch 7. Then update the moved element's index in the map.

> **Invariant:** `values` holds exactly the set's elements, and `indexOf.get(v)` is v's position in `values`, for every element v.

```java
class RandomizedSet {
    private final List<Integer> values = new ArrayList<>();          // the elements, in no particular order
    private final Map<Integer, Integer> indexOf = new HashMap<>();   // value -> its position in values
    private final Random rng = new Random();

    public boolean insert(int val) {
        if (indexOf.containsKey(val)) return false;
        indexOf.put(val, values.size());
        values.add(val);
        return true;
    }

    public boolean remove(int val) {
        Integer i = indexOf.remove(val);
        if (i == null) return false;
        int last = values.remove(values.size() - 1);    // O(1): removing from the end
        if (i < values.size()) {                         // val wasn't the last element:
            values.set(i, last);                         // move the last one into its slot
            indexOf.put(last, i);
        }
        return true;
    }

    public int getRandom() { return values.get(rng.nextInt(values.size())); }
}
```

**The edge case that breaks most first attempts:** removing the element that is *already last*. The code handles it by removing the last slot first, then moving the old last element only if a gap remains (`i < values.size()`). Trace `insert(1); remove(1)` to see why the order matters. Allowing duplicates (RandomizedCollection, stretch) changes the map to value → **set of positions**.

---

## 5. Frequency buckets: least frequently used

### Worked D3 · [LFU Cache](https://leetcode.com/problems/lfu-cache/)

> Like LRU, but evict the key with the **smallest use count**. Among ties, evict the **least recently used**. `get` and `put` in O(1).

A heap ordered by (count, last use) gives O(log n). For O(1), notice that **counts only ever increase by exactly 1**. So keep a **bucket per count**: count → the keys with that count, in recency order. A use moves a key from bucket f to bucket f + 1. To evict, take the oldest key in the **lowest non-empty bucket**. Tracking `minFreq` is easy:
* a *new* key has count 1, so `minFreq` becomes 1;
* a use empties bucket f only if f was the minimum, and then the new minimum is f + 1.

Each bucket needs O(1) add, O(1) removal of a specific key, and O(1) access to its oldest key. Java's `LinkedHashSet` gives all three: it's a hash set that also remembers insertion order, so iteration starts from the oldest element. (A hand-built doubly linked list per bucket, as in LRU, is the from-scratch version.)

> **Invariants:** each key is in exactly one bucket, the one for its current count, and buckets are ordered from oldest use to newest. `minFreq` is the smallest count with a non-empty bucket, whenever the cache isn't empty.

```java
class LFUCache {
    private final int capacity;
    private final Map<Integer, Integer> valueOf = new HashMap<>();
    private final Map<Integer, Integer> countOf = new HashMap<>();
    private final Map<Integer, LinkedHashSet<Integer>> keysWithCount = new HashMap<>();   // oldest use first
    private int minFreq = 0;

    public LFUCache(int capacity) { this.capacity = capacity; }

    public int get(int key) {
        if (!valueOf.containsKey(key)) return -1;
        touch(key);
        return valueOf.get(key);
    }

    public void put(int key, int value) {
        if (capacity == 0) return;
        if (valueOf.containsKey(key)) {
            valueOf.put(key, value);
            touch(key);
            return;
        }
        if (valueOf.size() == capacity) {                       // evict: lowest count, then the oldest use
            LinkedHashSet<Integer> lowest = keysWithCount.get(minFreq);
            int victim = lowest.iterator().next();
            lowest.remove(victim);
            valueOf.remove(victim);
            countOf.remove(victim);
        }
        valueOf.put(key, value);
        countOf.put(key, 1);
        keysWithCount.computeIfAbsent(1, c -> new LinkedHashSet<>()).add(key);
        minFreq = 1;                                            // a new key always has the lowest count
    }

    // One more use: move the key from bucket f to bucket f + 1, keeping minFreq right.
    private void touch(int key) {
        int f = countOf.get(key);
        LinkedHashSet<Integer> bucket = keysWithCount.get(f);
        bucket.remove(key);
        if (f == minFreq && bucket.isEmpty()) minFreq = f + 1;
        countOf.put(key, f + 1);
        keysWithCount.computeIfAbsent(f + 1, c -> new LinkedHashSet<>()).add(key);   // newest in its new bucket
    }
}
```

The order of operations in `put` matters. Evict *before* inserting the new key, or the new key (count 1) would be the eviction victim. All O(1) Medium (AllOne, stretch) uses the same bucket idea, with keys moving up *or down* one count at a time.

---

## 6. Versions over time: binary search on history

### Worked D4 · [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/)

> `set(key, value, timestamp)` and `get(key, timestamp)`. `get` returns the value set at the **largest timestamp ≤ the query**, or `""`. Timestamps passed to `set` are strictly increasing.

For each key, keep its history as a list of (timestamp, value), appended in order. Because timestamps only increase, **the list is already sorted**, with no sorting needed. `get` is then "the last version with time ≤ t": Ch 10's template, returning `lo`.

```java
class TimeMap {
    private record Version(int time, String value) {}
    private final Map<String, List<Version>> history = new HashMap<>();   // each list sorted by time (appended in order)

    public void set(String key, String value, int timestamp) {
        history.computeIfAbsent(key, k -> new ArrayList<>()).add(new Version(timestamp, value));
    }

    public String get(String key, int timestamp) {
        List<Version> versions = history.get(key);
        if (versions == null) return "";
        int lo = -1, hi = versions.size();          // the last index with time <= timestamp is lo
        while (hi - lo > 1) {
            int mid = lo + (hi - lo) / 2;
            if (versions.get(mid).time() > timestamp) hi = mid; else lo = mid;
        }
        return lo < 0 ? "" : versions.get(lo).value();
    }
}
```

O(1) per `set` and O(log v) per `get`. If timestamps could arrive **out of order**, a `TreeMap<Integer, String>` per key with `floorEntry` does the same job in O(log v) for both. Snapshot Array (practice) is the same structure with "snapshot ids" in place of timestamps. This is also exactly how *multi-version* databases answer "what was the value as of time t?".

---

## 7. Time windows: a queue per client

### Worked D5 *(custom)* · Sliding-Window Rate Limiter

> Implement `allow(user, now)`: allow a request if that user has had **fewer than `limit` allowed requests in the last `windowMs` milliseconds** (the window `(now − windowMs, now]`), and record it if allowed. Timestamps are non-decreasing.

**What has to be remembered:** for each user, the times of their recent allowed requests. Old times expire from the front, and new ones join at the back. That's a **queue per user** (Ch 12). Each timestamp enters the queue once and leaves once, so `allow` is **amortised O(1)**.

```java
final class SlidingWindowRateLimiter {
    private final int limit;
    private final long windowMs;
    private final Map<String, ArrayDeque<Long>> recent = new HashMap<>();   // per user: allowed request times, oldest first

    SlidingWindowRateLimiter(int limit, long windowMs) {
        this.limit = limit;
        this.windowMs = windowMs;
    }

    boolean allow(String user, long now) {
        ArrayDeque<Long> times = recent.computeIfAbsent(user, u -> new ArrayDeque<>());
        while (!times.isEmpty() && times.peekFirst() <= now - windowMs) times.pollFirst();   // expired
        if (times.size() >= limit) return false;
        times.offerLast(now);
        return true;
    }
}
```

**This is a backend design question in miniature.** The follow-ups an interviewer will ask:

| Follow-up | Answer |
| :--- | :--- |
| Memory per user is O(limit). Can it be O(1)? | The **sliding-window counter**: keep counts for the current and previous fixed windows, and weight the previous one by how much of it still overlaps. It's approximate, but O(1) |
| Bursts should be allowed up to a cap, with a steady refill | **Token bucket** (stretch): store `tokens` and `lastRefill`; on each request, refill lazily by `(now − lastRefill) × rate`, capped at the capacity |
| Users who stop sending requests stay in memory forever | Remove a user's entry when their queue empties, or expire idle users periodically |
| Many threads call `allow` at once | Thread-safe maps (`ConcurrentHashMap`) plus per-user locking. At scale, the state lives in a shared store (e.g. Redis) with atomic operations |

The algorithmic core stays the same; these are the trade-offs a backend interviewer is looking for.

---

## 8. Where designs break

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Correct alone, wrong in sequence | One operation leaves the cross-structure invariant broken | Write the invariant first; check every operation restores it |
| An O(n) step hiding in an "O(1)" design | `list.remove(Object)`, `pq.remove(x)`, scanning a bucket | Store a direct reference or index instead |
| "O(1)" that relies on hashing | Expected, not worst case | Say "O(1) expected" (Ch 7 §0.2) |
| Unbounded memory growth | Entries never expire (rate limiters, caches without eviction) | An eviction or expiry policy is part of the design |
| `LinkedHashMap` / library shortcut | Often not accepted as "the design" | Know both versions; lead with the explicit one |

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
| The latest version ≤ t | Sorted history + binary search, or a `TreeMap` |
| The smallest or largest under arbitrary updates | Heap with lazy deletion, or an ordered set |
| Events in a recent time window | Queue / deque per key |
| A sorted view by a changing score | `TreeSet` with a tie-breaking comparator; remove, update, re-add |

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
4. Nested Iterator: a stack of iterators. Let `hasNext()` do the work: expand nested lists until the top holds an integer.
5. Twitter: per user, a list of (globalTime, tweetId); per user, the set of followees. The feed is a k-way merge (Ch 15 §3) of the followees' latest tweets, stopping at 10.
6. Food Ratings: map food → (cuisine, rating); map cuisine → `TreeSet` ordered by (rating descending, name ascending). To change a rating: remove, update, re-add.
7. Stretch, AllOne: a doubly linked list of buckets ordered by count, each holding a set of keys, plus a map key → its bucket. inc/dec moves a key to the neighbouring bucket, creating or deleting buckets as needed.
8. Stretch, RandomizedCollection: map value → set of indices. Swap-remove still works; update the moved element's index set.
9. Stretch, Token Bucket: `tokens = min(capacity, tokens + (now − last) × rate)`; allow if `tokens ≥ 1`, then subtract 1. Use `double`, or scale to integers.
</details>

<details><summary>Key</summary>

Browser History → array + pointer · Underground → two maps · Snapshot → D4 (versions + binary search) · Nested Iterator → stack of iterators · Twitter → k-way merge (Ch 15) · Food Ratings → map → TreeSet with a tie-break · AllOne → D3 buckets · RandomizedCollection → D2 with index sets · Token Bucket → lazy refill arithmetic
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode design problems are given as the full class (paste it over LeetCode's class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Design Browser History</summary>

**Idea.** An array of pages and two pointers: `current`, the page that is open, and `last`, the end of the live history. `back` and `forward` only move `current`, clamped to `[0, last]`. `visit` writes the new page right after `current` and makes it the new `last`, which cuts off the old forward history in O(1).

```java
class BrowserHistory {
    private final List<String> pages = new ArrayList<>();
    private int current = 0;   // the page that is open now
    private int last = 0;      // pages[0..last] are reachable; anything after last is dead forward history

    public BrowserHistory(String homepage) { pages.add(homepage); }

    public void visit(String url) {
        current++;
        if (current < pages.size()) pages.set(current, url);   // reuse the slot of an old forward page
        else pages.add(url);
        last = current;                                         // the forward history is gone
    }

    public String back(int steps) {
        current = Math.max(0, current - steps);                 // can't go before the homepage
        return pages.get(current);
    }

    public String forward(int steps) {
        current = Math.min(last, current + steps);              // can't go past the last live page
        return pages.get(current);
    }
}
```

**Complexity:** O(1) per operation.

**Trap:** After a `visit`, the old forward pages may still sit in the list. `forward` must stop at `last`, not at `pages.size() − 1`. Test `back(7)` past the homepage and `forward` right after a `visit`.

</details>

<details><summary>Solution 2 · Design Underground System</summary>

**Idea.** Two maps. One holds the open trips: card id → (station, time) at check-in. The other holds the finished trips per route: `"from->to"` → (total time, number of trips). Check-out moves a trip from the first map into the second. The average is the total divided by the count.

```java
class UndergroundSystem {
    private record CheckIn(String station, int time) {}
    private final Map<Integer, CheckIn> checkedIn = new HashMap<>();   // card id -> where and when it entered
    private final Map<String, long[]> trips = new HashMap<>();         // "from->to" -> {total time, trip count}

    public UndergroundSystem() {}

    public void checkIn(int id, String stationName, int t) {
        checkedIn.put(id, new CheckIn(stationName, t));
    }

    public void checkOut(int id, String stationName, int t) {
        CheckIn in = checkedIn.remove(id);                             // the trip is finished: forget the check-in
        long[] stats = trips.computeIfAbsent(in.station() + "->" + stationName, k -> new long[2]);
        stats[0] += t - in.time();
        stats[1]++;
    }

    public double getAverageTime(String startStation, String endStation) {
        long[] stats = trips.get(startStation + "->" + endStation);
        return (double) stats[0] / stats[1];
    }
}
```

**Complexity:** O(1) per operation (plus the length of the station names for hashing).

**Trap:** Put a separator in the route key. Without it, `"A" + "BC"` and `"AB" + "C"` are the same key. Divide as `double`, not `int`. Test the same card id checking in again after a finished trip.

</details>

<details><summary>Solution 3 · Snapshot Array</summary>

**Idea.** Copying the array at every `snap` is too slow. Instead, each index keeps only its **changes**, as (snapId, value), in the order they happened, so they're already sorted by snapId. `get(index, id)` is the last change with snapId ≤ id: the D4 binary search returning `lo`.

```java
class SnapshotArray {
    private record Change(int snapId, int value) {}
    private final List<List<Change>> history = new ArrayList<>();   // per index: its changes, sorted by snapId
    private int snapId = 0;                                         // the id the next snap() will return

    public SnapshotArray(int length) {
        for (int i = 0; i < length; i++) history.add(new ArrayList<>());
    }

    public void set(int index, int val) {
        List<Change> changes = history.get(index);
        if (!changes.isEmpty() && changes.get(changes.size() - 1).snapId() == snapId) {
            changes.set(changes.size() - 1, new Change(snapId, val));   // set again before a snap: overwrite
        } else {
            changes.add(new Change(snapId, val));
        }
    }

    public int snap() { return snapId++; }

    public int get(int index, int snap_id) {
        List<Change> changes = history.get(index);
        int lo = -1, hi = changes.size();             // the last change with snapId <= snap_id is lo
        while (hi - lo > 1) {
            int mid = lo + (hi - lo) / 2;
            if (changes.get(mid).snapId() > snap_id) hi = mid; else lo = mid;
        }
        return lo < 0 ? 0 : changes.get(lo).value();  // never set by then: still 0
    }
}
```

**Complexity:** O(1) for `set` and `snap`, O(log c) for `get`, where c is that index's number of changes.

**Trap:** A value set and then changed again before the next `snap` belongs to the same snapId, so overwrite it instead of adding a second entry. An index never set by that snapshot returns 0 (`lo < 0`). `snap` returns the id **before** incrementing it.

</details>

<details><summary>Solution 4 · Flatten Nested List Iterator</summary>

**Idea.** A stack of iterators, one for each list we are inside. `hasNext` does the work: while the top iterator is used up, pop it; if its next item is a list, push that list's iterator; stop when it is an integer, and keep that integer in `pending`. `next` just hands `pending` over.

```java
// LeetCode provides the NestedInteger interface
public class NestedIterator implements Iterator<Integer> {
    private final Deque<Iterator<NestedInteger>> stack = new ArrayDeque<>();   // top = the innermost open list
    private Integer pending = null;              // the next integer, found by hasNext() but not yet returned

    public NestedIterator(List<NestedInteger> nestedList) {
        stack.push(nestedList.iterator());
    }

    @Override
    public Integer next() {
        if (!hasNext()) throw new NoSuchElementException();
        Integer value = pending;
        pending = null;
        return value;
    }

    @Override
    public boolean hasNext() {
        while (pending == null && !stack.isEmpty()) {
            Iterator<NestedInteger> top = stack.peek();
            if (!top.hasNext()) {                // this list is used up: back to the enclosing one
                stack.pop();
                continue;
            }
            NestedInteger item = top.next();
            if (item.isInteger()) pending = item.getInteger();
            else stack.push(item.getList().iterator());   // go inside the nested list
        }
        return pending != null;
    }
}
```

**Complexity:** O(1) amortised per call; O(depth) space.

**Trap:** Empty lists, like `[[]]` or `[[], [[]], 3]`, are why `hasNext` must look ahead. If it only checked whether the top iterator has items, it would say `true` and then find no integer. Calling `hasNext` twice in a row must not skip a value, which `pending` takes care of.

</details>

<details><summary>Solution 5 · Design Twitter</summary>

**Idea.** Each user keeps their tweets as a list, oldest first, stamped with a global clock. A news feed is a k-way merge (Ch 15 §3) of the lists of the user and everyone they follow. The frontier holds each source's newest unused tweet. Pop the newest overall, then push that user's next older tweet, and stop at 10.

```java
class Twitter {
    private record Tweet(int time, int id) {}
    private final Map<Integer, List<Tweet>> tweetsOf = new HashMap<>();      // per user, oldest first
    private final Map<Integer, Set<Integer>> followeesOf = new HashMap<>();
    private int clock = 0;                                                   // a global time for ordering tweets

    public Twitter() {}

    public void postTweet(int userId, int tweetId) {
        tweetsOf.computeIfAbsent(userId, u -> new ArrayList<>()).add(new Tweet(clock++, tweetId));
    }

    public List<Integer> getNewsFeed(int userId) {
        Set<Integer> sources = new HashSet<>(followeesOf.getOrDefault(userId, Set.of()));
        sources.add(userId);                                  // your own tweets are in your feed too
        // The frontier holds each source's newest unused tweet: {time, user, position in their list}.
        PriorityQueue<int[]> frontier = new PriorityQueue<>((p, q) -> Integer.compare(q[0], p[0]));   // newest first
        for (int u : sources) {
            List<Tweet> list = tweetsOf.get(u);
            if (list != null) frontier.offer(new int[] {list.get(list.size() - 1).time(), u, list.size() - 1});
        }
        List<Integer> feed = new ArrayList<>();
        while (feed.size() < 10 && !frontier.isEmpty()) {
            int[] top = frontier.poll();
            List<Tweet> list = tweetsOf.get(top[1]);
            feed.add(list.get(top[2]).id());
            int pos = top[2] - 1;                             // that user's next older tweet joins the frontier
            if (pos >= 0) frontier.offer(new int[] {list.get(pos).time(), top[1], pos});
        }
        return feed;
    }

    public void follow(int followerId, int followeeId) {
        followeesOf.computeIfAbsent(followerId, u -> new HashSet<>()).add(followeeId);
    }

    public void unfollow(int followerId, int followeeId) {
        Set<Integer> followees = followeesOf.get(followerId);
        if (followees != null) followees.remove(followeeId);
    }
}
```

**Complexity:** `getNewsFeed` is O(f log f), where f is the number of followees (at most 10 pops). The other operations are O(1).

**Trap:** The user's own tweets belong in their feed, but they don't follow themselves. Collect the sources in a set, so a user is never merged twice. Test a feed with more than 10 tweets, and a user with no tweets.

</details>

<details><summary>Solution 6 · Design a Food Rating System</summary>

**Idea.** For each cuisine, a `TreeSet` ordered by (rating descending, name ascending), so `first()` is the answer. Two maps give each food's cuisine and current rating. To change a rating: remove the old entry, update the rating, and add the new entry.

```java
class FoodRatings {
    private record Entry(int rating, String food) {}
    private static final Comparator<Entry> BEST_FIRST = (x, y) ->           // rating descending, then name ascending
            x.rating() != y.rating() ? Integer.compare(y.rating(), x.rating()) : x.food().compareTo(y.food());

    private final Map<String, Integer> ratingOf = new HashMap<>();
    private final Map<String, String> cuisineOf = new HashMap<>();
    private final Map<String, TreeSet<Entry>> byCuisine = new HashMap<>();

    public FoodRatings(String[] foods, String[] cuisines, int[] ratings) {
        for (int i = 0; i < foods.length; i++) {
            ratingOf.put(foods[i], ratings[i]);
            cuisineOf.put(foods[i], cuisines[i]);
            byCuisine.computeIfAbsent(cuisines[i], c -> new TreeSet<>(BEST_FIRST)).add(new Entry(ratings[i], foods[i]));
        }
    }

    public void changeRating(String food, int newRating) {
        TreeSet<Entry> set = byCuisine.get(cuisineOf.get(food));
        set.remove(new Entry(ratingOf.get(food), food));   // remove with the OLD rating, or it isn't found
        ratingOf.put(food, newRating);
        set.add(new Entry(newRating, food));               // re-add with the new one
    }

    public String highestRated(String cuisine) {
        return byCuisine.get(cuisine).first().food();
    }
}
```

**Complexity:** O(log n) per change and per query.

**Trap:** Remove the entry **with the old rating** before changing the map. A `TreeSet` finds an element by comparing, so an entry with the new rating isn't found and the stale one stays. Without the name tie-break, two foods with the same rating would count as equal and one would vanish (Ch 4 §6).

</details>

<details><summary>Solution Stretch 1 · All O`one Data Structure</summary>

**Idea.** D3's buckets, but counts move **up and down**. A doubly linked list of buckets, ordered by count, each holding the keys with that count, plus a map from key to its bucket. `inc` moves a key into the next bucket, creating it if the next one doesn't have count + 1; `dec` does the same downwards. An empty bucket is unlinked at once, so the minimum key is in `head.next` and the maximum in `tail.prev`.

```java
class AllOne {
    private static final class Bucket {
        final int count;
        final Set<String> keys = new LinkedHashSet<>();   // the keys with this count; O(1) to reach any one
        Bucket prev, next;
        Bucket(int count) { this.count = count; }
    }

    private final Bucket head = new Bucket(0), tail = new Bucket(0);   // sentinels; counts rise from head to tail
    private final Map<String, Bucket> bucketOf = new HashMap<>();

    public AllOne() {
        head.next = tail;
        tail.prev = head;
    }

    public void inc(String key) {
        Bucket cur = bucketOf.get(key);
        Bucket from = (cur == null) ? head : cur;              // a new key moves up from "count 0", the head
        Bucket to = from.next;
        if (to == tail || to.count != from.count + 1) to = insertAfter(from, new Bucket(from.count + 1));
        to.keys.add(key);
        bucketOf.put(key, to);
        if (cur != null) removeKey(cur, key);
    }

    public void dec(String key) {
        Bucket cur = bucketOf.get(key);                       // LeetCode guarantees the key exists
        if (cur.count == 1) {
            bucketOf.remove(key);                             // count 0: the key leaves completely
        } else {
            Bucket to = cur.prev;
            if (to == head || to.count != cur.count - 1) to = insertAfter(cur.prev, new Bucket(cur.count - 1));
            to.keys.add(key);
            bucketOf.put(key, to);
        }
        removeKey(cur, key);
    }

    public String getMaxKey() { return tail.prev == head ? "" : tail.prev.keys.iterator().next(); }

    public String getMinKey() { return head.next == tail ? "" : head.next.keys.iterator().next(); }

    private void removeKey(Bucket bucket, String key) {
        bucket.keys.remove(key);
        if (bucket.keys.isEmpty()) {                          // an empty bucket would break getMin/getMax: unlink it
            bucket.prev.next = bucket.next;
            bucket.next.prev = bucket.prev;
        }
    }

    private Bucket insertAfter(Bucket at, Bucket bucket) {
        bucket.prev = at;
        bucket.next = at.next;
        at.next.prev = bucket;
        at.next = bucket;
        return bucket;
    }
}
```

**Complexity:** O(1) per operation (expected, through hashing).

**Trap:** Create the new bucket **before** removing the key from the old one: the old bucket is where the new one gets linked. A key whose count drops to 0 leaves the map completely. The sets are `LinkedHashSet`s because a plain `HashSet`'s `iterator().next()` may scan many empty slots.

</details>

<details><summary>Solution Stretch 2 · Insert Delete GetRandom O(1) – Duplicates allowed</summary>

**Idea.** D2 with duplicates: the map now goes from a value to the **set of its positions** in the array. To remove a value, take any of its positions, swap-remove there, and update the moved element's set: its old last position becomes `i`. `getRandom` is still a random index, so each value comes up in proportion to its number of copies.

```java
class RandomizedCollection {
    private final List<Integer> values = new ArrayList<>();                 // every copy, in no particular order
    private final Map<Integer, Set<Integer>> positionsOf = new HashMap<>(); // value -> all its positions in values
    private final Random rng = new Random();

    public RandomizedCollection() {}

    public boolean insert(int val) {
        Set<Integer> positions = positionsOf.computeIfAbsent(val, v -> new LinkedHashSet<>());   // O(1) to reach any one
        positions.add(values.size());
        values.add(val);
        return positions.size() == 1;                      // true if this is the only copy
    }

    public boolean remove(int val) {
        Set<Integer> positions = positionsOf.get(val);
        if (positions == null) return false;
        int i = positions.iterator().next();               // any copy of val will do
        positions.remove(i);
        int lastIndex = values.size() - 1;
        int last = values.remove(lastIndex);               // O(1): removing from the end
        if (i < lastIndex) {                               // a gap remains: move the old last element into it
            values.set(i, last);
            Set<Integer> lastPositions = positionsOf.get(last);
            lastPositions.remove(lastIndex);
            lastPositions.add(i);
        }
        if (positions.isEmpty()) positionsOf.remove(val);  // no copies left
        return true;
    }

    public int getRandom() { return values.get(rng.nextInt(values.size())); }
}
```

**Complexity:** O(1) average per operation.

**Trap:** The tricky case is removing a value whose other copy is the last element. Remove `i` from the set first, then swap `lastIndex` for `i`, so the set ends up right. When the last copy goes, remove the map entry, or `remove` would later find an empty set. Test `insert(1), insert(1), remove(1)`.

</details>

<details><summary>Solution Stretch 3 · Token-Bucket Rate Limiter</summary>

**Idea.** Don't refill on a timer. Refill **lazily** when a request arrives: add `(now − lastRefill) × rate`, capped at the capacity, then allow the request if at least one whole token is left. Counting in milli-tokens keeps everything an exact integer, because r tokens per second is r milli-tokens per millisecond. It was checked against a brute force that refills one millisecond at a time.

```java
// Work in milli-tokens so everything stays an exact integer:
// `rate` tokens per second = `rate` milli-tokens per millisecond.
final class TokenBucketRateLimiter {
    private final long capacity;     // in milli-tokens
    private final long rate;         // milli-tokens added per millisecond
    private long milliTokens;        // the bucket's content at time lastRefill
    private long lastRefill = 0;     // timestamps start at 0 and never decrease

    TokenBucketRateLimiter(int capacity, int ratePerSecond) {
        this.capacity = capacity * 1000L;
        this.rate = ratePerSecond;
        this.milliTokens = this.capacity;                     // the bucket starts full
    }

    boolean allow(long now) {
        milliTokens = Math.min(capacity, milliTokens + (now - lastRefill) * rate);   // lazy refill, capped
        lastRefill = now;
        if (milliTokens < 1000) return false;                 // less than one whole token
        milliTokens -= 1000;                                  // spend one token
        return true;
    }
}
```

**Complexity:** O(1) time and O(1) space per limiter.

**Trap:** Cap **after** adding, so a long idle period can't save up more than `capacity` tokens. With `double` tokens, rounding can make 0.999… tokens fail where 1 should pass; integer milli-tokens avoid that. Use `long`: a long idle gap times the rate can pass 2·10⁹. Test a burst at time 0, a request just before a token is ready, and capacity 0.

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

If the removed value *was* the last element, there's no gap to fill. Removing the last slot first and checking `i < values.size()` handles that case without writing back a deleted value.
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
