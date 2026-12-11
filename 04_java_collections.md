# Chapter 4 — Java Collections for DSA

> **Part 0** · Prerequisites: Ch 1 (ADTs), Ch 3 · Used by: every chapter
> **Problems:** 1 worked · 9-item predict-the-output lab · 1 practice · 1 lab exercise

Ch 1 introduced the ADTs (list, stack, queue, set, map, priority queue). This chapter is the Java side: **which class to use, what each operation costs, the idioms you'll write in every chapter, and the traps.** Each structure is built from scratch in its own chapter later (Ch 5, 7, 12, 13, 15); here you use them as tools.

---

## 1. What everything costs

| Structure | Fast operations | Slow operations, and traps |
| :--- | :--- | :--- |
| `ArrayList<E>` | `get(i)`, `set(i, x)`: O(1) · `add(x)` at the end: amortised O(1) | `add(i, x)`, `remove(i)`: O(n − i) · `contains`, `indexOf`, `remove(Object)`: O(n) |
| `ArrayDeque<E>` | add/remove/peek at **both** ends: O(1) | No index access · `contains`: O(n) · **rejects `null`** |
| `PriorityQueue<E>` | `offer`, `poll`: O(log n) · `peek`: O(1) · building from a collection: O(n) | `remove(Object)`, `contains`: **O(n)** · iteration order is **not** sorted |
| `HashMap<K,V>` / `HashSet<E>` | `get`, `put`, `remove`, `containsKey`: O(1) expected | Iteration order is unspecified · each entry costs ~40–50 bytes |
| `LinkedHashMap<K,V>` | Same as `HashMap` | Iterates in insertion (or access) order |
| `TreeMap<K,V>` / `TreeSet<E>` | `get`, `put`, `remove`, `floor`/`ceiling`/`lower`/`higher`, `first`/`last`, `pollFirst`/`pollLast`: O(log n) · iteration is sorted | `headMap(x).size()` is **O(k), not O(log n)**: counting elements below x needs a Fenwick tree (Ch 34) |
| `String` | `charAt`, `length`: O(1) | `substring`, `+`, `equals`, `hashCode` (first call): O(length) |
| `StringBuilder` | `append`, `setCharAt`, delete at the end: O(1) amortised | `insert`, `deleteCharAt(i)` in the middle: O(n) |

**What *not* to use:** `Stack` (a legacy synchronized `Vector`; use `ArrayDeque`), `LinkedList` as a list or queue (one heap node per element, slow; use `ArrayList`/`ArrayDeque`), `Vector`, `Hashtable`.

## 2. Lists

```java
List<Integer> list = new ArrayList<>();
list.add(5);                     // append
list.get(0); list.set(0, 7);
list.remove(list.size() - 1);    // remove the last element: O(1)
list.remove(Integer.valueOf(7)); // remove by VALUE; list.remove(7) removes INDEX 7
Collections.sort(list);          // or list.sort(null) for natural order
Collections.reverse(list);
List<List<Integer>> result = new ArrayList<>();
result.add(new ArrayList<>(current));    // COPY when saving a list you'll keep modifying (backtracking!)
```

`List.of(1, 2, 3)` is **immutable**: `add` throws `UnsupportedOperationException`. `Arrays.asList(...)` is fixed-size: `set` works, `add` throws. Wrap either in `new ArrayList<>(...)` if you need to modify it.

## 3. `ArrayDeque`: stack, queue and deque

```java
// as a STACK (LIFO): all operations at the head
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1); stack.push(2);
int top = stack.peek();          // 2
int popped = stack.pop();        // 2

// as a QUEUE (FIFO): add at the tail, remove at the head
Deque<Integer> queue = new ArrayDeque<>();
queue.offer(1); queue.offer(2);
int front = queue.peek();        // 1
int served = queue.poll();       // 1

// as a DEQUE: explicit ends
Deque<Integer> dq = new ArrayDeque<>();
dq.offerFirst(1); dq.offerLast(2);
dq.peekFirst(); dq.peekLast(); dq.pollFirst(); dq.pollLast();
```

`peek()` and `poll()` return `null` when the deque is empty; `pop()` throws. `int x = queue.poll();` on an empty queue therefore throws `NullPointerException`. Check `isEmpty()` first.

## 4. `PriorityQueue`

```java
PriorityQueue<Integer> minHeap = new PriorityQueue<>();                          // smallest first
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());  // largest first

// arrays as entries, e.g. {distance, node} for Dijkstra (distances can be long)
PriorityQueue<long[]> pq = new PriorityQueue<>((x, y) -> Long.compare(x[0], y[0]));
pq.offer(new long[] {0, source});
long[] best = pq.poll();
```

* **Changing an element after inserting it corrupts the heap.** If its priority changes, insert a new entry and skip stale ones when you poll them ("lazy deletion", Ch 15 and Ch 23).
* `remove(x)` and `contains(x)` are linear scans, so don't use them in a loop.
* Printing or iterating a heap shows its internal array order, not sorted order. To get the elements sorted, `poll` repeatedly.

## 5. `HashMap` and `HashSet` idioms

```java
Map<String, Integer> count = new HashMap<>();
count.merge(word, 1, Integer::sum);                      // count[word]++  (inserts 1 if absent)
int c = count.getOrDefault(word, 0);                     // read with a default
if (count.merge(word, -1, Integer::sum) == 0) count.remove(word);   // decrement; drop zeros

Map<Integer, List<Integer>> groups = new HashMap<>();
groups.computeIfAbsent(key, k -> new ArrayList<>()).add(value);     // map of lists

for (Map.Entry<String, Integer> e : count.entrySet()) {  // iterate keys and values together
    String key = e.getKey();
    int value = e.getValue();
}
count.entrySet().removeIf(e -> e.getValue() == 0);       // remove while iterating, safely

Set<Integer> seen = new HashSet<>();
if (!seen.add(x)) { /* x was already present: add() returns false */ }
```

When keys are small integers or characters, a plain array (`int[26]`, `int[n + 1]`, `boolean[]`) beats a map by a large constant factor. Prefer it whenever the key range allows.

## 6. `TreeMap` and `TreeSet`: ordered maps and sets

These keep keys **sorted** and answer "nearest key" questions in O(log n). They're the most underused tool in interview Java.

| `TreeMap` method | Returns | `TreeSet` equivalent |
| :--- | :--- | :--- |
| `firstKey()`, `lastKey()` | Smallest / largest key (throws if empty) | `first()`, `last()` |
| `floorKey(x)` | Largest key **≤ x**, or `null` | `floor(x)` |
| `ceilingKey(x)` | Smallest key **≥ x**, or `null` | `ceiling(x)` |
| `lowerKey(x)` | Largest key **< x**, or `null` | `lower(x)` |
| `higherKey(x)` | Smallest key **> x**, or `null` | `higher(x)` |
| `floorEntry(x)` etc. | The same, as a key–value entry | — |
| `pollFirstEntry()`, `pollLastEntry()` | Remove and return the min / max entry (`null` if empty) | `pollFirst()`, `pollLast()` |
| `headMap(x)`, `tailMap(x)`, `subMap(a, b)` | Live views of keys `< x`, `≥ x`, `[a, b)` | `headSet`, `tailSet`, `subSet` |
| `descendingMap()` | Reverse-order view | `descendingSet()` |

> **Null trap.** The navigation methods return `Integer`, which can be `null`. `int k = map.floorKey(x);` throws `NullPointerException` when nothing is ≤ x. Assign to `Integer` and check for `null`.

**A multiset** (a sorted collection that allows duplicates) is a `TreeMap` from value to count:

```java
TreeMap<Integer, Integer> bag = new TreeMap<>();
bag.merge(x, 1, Integer::sum);                              // add one copy of x
if (bag.merge(x, -1, Integer::sum) == 0) bag.remove(x);    // remove one copy (x MUST be present,
                                                           //  or this inserts a count of -1)
int smallest = bag.firstKey(), largest = bag.lastKey();
```

> **Comparator-equality trap.** A `TreeSet` treats two elements as *the same* whenever its comparator returns 0. A `TreeSet<int[]>` ordered only by `a[0]` silently **drops** every element whose `a[0]` is already present. Break ties with a unique field, such as an index: `(p, q) -> p[0] != q[0] ? Integer.compare(p[0], q[0]) : Integer.compare(p[1], q[1])`.

## 7. `LinkedHashMap`, `Collections` and immutable collections

* `new LinkedHashMap<>()` iterates in insertion order. `new LinkedHashMap<>(16, 0.75f, true)` iterates in *access* order, and overriding `removeEldestEntry` turns it into a ten-line LRU cache. Interviews usually want you to build that cache yourself (Ch 16), but it's worth knowing this exists.
* `Collections`: `sort`, `reverse`, `swap(list, i, j)`, `max`, `min`, `frequency(list, x)`, `nCopies(k, x)`, `emptyList()`.
* `List.of`, `Set.of`, `Map.of` (up to 10 pairs) create immutable collections, handy for constants and tests.

## 8. Changing a collection while iterating over it

Adding or removing elements inside a for-each loop over the same collection throws `ConcurrentModificationException`. Instead:

* use `iterator.remove()`, or `collection.removeIf(...)`; or
* collect the changes in a separate list and apply them after the loop.

Calling `map.put(k, newValue)` for a key that **already exists** during iteration is fine, because it isn't a structural change. Adding a *new* key isn't.

## 9. Worked J2 · [Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/)

> Given `words` and `k`, return the `k` most frequent words, sorted by frequency (highest first). Break ties alphabetically.

This tests three things from this chapter and Ch 3: counting with `merge`, a **two-key comparator** written correctly, and choosing between sorting everything and keeping a bounded heap.

**Version 1: sort all distinct words.** O(n + d log d) for d distinct words.

```java
public List<String> topKFrequent(String[] words, int k) {
    Map<String, Integer> count = new HashMap<>();
    for (String w : words) count.merge(w, 1, Integer::sum);

    List<String> distinct = new ArrayList<>(count.keySet());
    distinct.sort((a, b) -> {
        int byFrequency = Integer.compare(count.get(b), count.get(a));   // higher frequency first
        return byFrequency != 0 ? byFrequency : a.compareTo(b);          // then alphabetical
    });
    return new ArrayList<>(distinct.subList(0, k));   // subList is a view; copy it
}
```

**Version 2 *(a preview of Ch 15 §2: skim it now, master it there)*: a heap of size k.** O(n + d log k). This is the follow-up interviewers ask for. The heap's top must be the **worst** of the current k, so the comparator is the *reverse* of the answer order: lower frequency is worse, and for equal frequency the alphabetically *later* word is worse.

```java
public List<String> topKFrequent(String[] words, int k) {
    Map<String, Integer> count = new HashMap<>();
    for (String w : words) count.merge(w, 1, Integer::sum);

    PriorityQueue<String> heap = new PriorityQueue<>((a, b) -> {
        int byFrequency = Integer.compare(count.get(a), count.get(b));  // less frequent = worse = on top
        return byFrequency != 0 ? byFrequency : b.compareTo(a);         // alphabetically later = worse
    });
    for (String w : count.keySet()) {
        heap.offer(w);
        if (heap.size() > k) heap.poll();      // evict the current worst
    }
    List<String> result = new ArrayList<>();
    while (!heap.isEmpty()) result.add(heap.poll());   // comes out worst-first
    Collections.reverse(result);
    return result;
}
```

Getting the tie-break direction wrong in Version 2 is the single most common bug in this problem. **Test it with a tie:** `["a", "b", "a", "b", "c"], k = 2` must give `["a", "b"]`.

---

---

## 10. Predict-the-output lab

Write down the exact output (or the exception) **before** running each snippet. Assume `import java.util.*;`.

```java
/* 1 */ List<Integer> list = new ArrayList<>(List.of(5, 1, 3)); list.remove(1); System.out.println(list);
/* 2 */ Deque<Integer> d = new ArrayDeque<>(); d.push(1); d.push(2); d.offer(3); System.out.println(d);
/* 3 */ PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(3, 1, 2)); System.out.println(pq.peek() + " " + pq);
/* 4 */ TreeMap<Integer, String> tm = new TreeMap<>(Map.of(10, "x", 20, "y"));
        System.out.println(tm.floorKey(15) + " " + tm.ceilingKey(25));   // and: int k = tm.floorKey(5); ?
/* 5 */ Deque<Integer> q = new ArrayDeque<>(); q.offer(1); q.poll(); System.out.println(q.poll());   // and: int z = q.poll(); ?
/* 6 */ List<Integer> fixed = List.of(1, 2); fixed.add(3);
/* 7 */ TreeSet<int[]> set = new TreeSet<>((p1, p2) -> Integer.compare(p1[0], p2[0]));
        set.add(new int[] {1, 5}); set.add(new int[] {1, 9}); System.out.println(set.size());
/* 8 */ List<Integer> l = new ArrayList<>(List.of(1, 2, 3)); for (int v : l) if (v == 1) l.remove(Integer.valueOf(v));
/* 9 */ Map<String, Integer> cnt = new HashMap<>(); cnt.merge("a", 1, Integer::sum); cnt.merge("a", 1, Integer::sum);
        System.out.println(cnt.get("a") + " " + cnt.get("b"));
```

<details><summary>Answers</summary>

| # | Output | Why |
| :-: | :--- | :--- |
| 1 | `[5, 3]` | `remove(int)` removes by **index**; use `remove(Integer.valueOf(1))` to remove by value (§2) |
| 2 | `[2, 1, 3]` | `push` adds at the **head**, `offer` at the **tail**: don't mix stack and queue calls on one deque (§3) |
| 3 | `1 [1, 3, 2]` | `peek` gives the minimum; printing shows heap order, not sorted order (§4) |
| 4 | `10 null`; then `NullPointerException` | `ceilingKey(25)` has no answer; unboxing `null` into an `int` throws (§6) |
| 5 | `null`; then `NullPointerException` | `poll` on an empty deque returns `null`; unboxing it throws (§3) |
| 6 | `UnsupportedOperationException` | `List.of` is immutable (§2) |
| 7 | `1` | The comparator says the two arrays are equal (same `a[0]`), so the set drops the second (§6) |
| 8 | `ConcurrentModificationException` | Removing from a list inside a for-each over it (§8) |
| 9 | `2 null` | `merge` counts; `get` on a missing key returns `null`, not 0 (§5) |
</details>

---

## 11. Practice

1. **[Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/)** *(Medium)*
2. ***(custom)* TreeMap multiset lab** (spec below)

### The multiset lab

Implement this class with every operation in O(log n), except `size()`, which must be O(1). Use a `TreeMap<Integer, Integer>` from value to count.

```java
final class IntMultiset {
    void add(int x)              // add one copy of x
    boolean removeOne(int x)     // remove one copy; return false if x isn't present
    int count(int x)             // copies of x
    int size()                   // total copies of everything
    Integer min()                // smallest element, or null if empty
    Integer max()                // largest element, or null if empty
    Integer floor(int x)         // largest element <= x, or null
    Integer higher(int x)        // smallest element > x, or null
}
```

Then check it against this obviously-correct slow version with 100 000 random operations. This is your first stress test; Ch 5 generalises it.

```java
final class BruteMultiset {
    private final List<Integer> items = new ArrayList<>();
    void add(int x) { items.add(x); }
    boolean removeOne(int x) { return items.remove(Integer.valueOf(x)); }
    int count(int x) { int c = 0; for (int v : items) if (v == x) c++; return c; }
    int size() { return items.size(); }
    Integer min() { return items.isEmpty() ? null : Collections.min(items); }
    Integer max() { return items.isEmpty() ? null : Collections.max(items); }
    Integer floor(int x) {
        Integer best = null;
        for (int v : items) if (v <= x && (best == null || v > best)) best = v;
        return best;
    }
    Integer higher(int x) {
        Integer best = null;
        for (int v : items) if (v > x && (best == null || v < best)) best = v;
        return best;
    }
}

// in main:
Random rng = new Random(42);
IntMultiset fast = new IntMultiset();
BruteMultiset slow = new BruteMultiset();
for (int step = 0; step < 100_000; step++) {
    int op = rng.nextInt(8);
    int x = rng.nextInt(21);                   // small value range, so duplicates are common
    Object expected;
    Object actual;
    switch (op) {
        case 0: fast.add(x); slow.add(x); expected = actual = "ok"; break;
        case 1: expected = slow.removeOne(x); actual = fast.removeOne(x); break;
        case 2: expected = slow.count(x); actual = fast.count(x); break;
        case 3: expected = slow.size(); actual = fast.size(); break;
        case 4: expected = slow.min(); actual = fast.min(); break;
        case 5: expected = slow.max(); actual = fast.max(); break;
        case 6: expected = slow.floor(x); actual = fast.floor(x); break;
        default: expected = slow.higher(x); actual = fast.higher(x); break;
    }
    if (!Objects.equals(expected, actual)) {
        System.out.println("step " + step + ", op " + op + ", x " + x
                + ": expected " + expected + ", got " + actual);
        return;
    }
}
System.out.println("all 100000 operations agree");
```

<details><summary>Nudges</summary>

1. Sort by Frequency: count, then sort the *distinct* characters by count with a correct comparator (Ch 3 §14), then build the result with `StringBuilder`.
2. Multiset: the null trap and the "remove a value that isn't present" trap (§6) are exactly what the stress test is there to catch.
</details>

<details><summary>Key</summary>

Sort by Frequency → J2 comparator + `StringBuilder` · Multiset lab → J2 TreeMap idioms (§6)
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only (paste it into LeetCode's `Solution` class). Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Sort Characters By Frequency</summary>

**Idea.** Count each character in an `int[128]`, since every character is ASCII. Put the distinct characters in a list and sort it by count, highest first, with `Integer.compare`. Then write each character `count` times into one `StringBuilder`. Only the distinct characters are sorted, so the sort is tiny.

```java
public String frequencySort(String s) {
    int[] count = new int[128];                       // s holds letters and digits: all ASCII
    for (char c : s.toCharArray()) count[c]++;
    List<Character> distinct = new ArrayList<>();
    for (char c = 0; c < 128; c++) {
        if (count[c] > 0) distinct.add(c);
    }
    distinct.sort((a, b) -> Integer.compare(count[b], count[a]));   // higher count first
    StringBuilder sb = new StringBuilder(s.length());
    for (char c : distinct) {
        for (int k = 0; k < count[c]; k++) sb.append(c);
    }
    return sb.toString();
}
```

**Complexity:** O(n + d log d) time for d distinct characters (d ≤ 62), so O(n). O(n) space for the output.

**Trap:** Build the result with a `StringBuilder`. `result += c` in a loop copies the whole string every time, which is O(n²) on a long input. Ties may come out in either order: `"tree"` → `"eert"` and `"eetr"` are both accepted. Upper and lower case are different characters (`"Aabb"`).

</details>

<details><summary>Solution 2 · TreeMap multiset lab</summary>

**Idea.** A `TreeMap` from value to count, where every stored count is at least 1. Then the map's keys are exactly the distinct values present, so `firstKey`, `lastKey`, `floorKey` and `higherKey` answer `min`, `max`, `floor` and `higher` directly. A separate `size` field counts copies, because `counts.size()` only counts distinct keys. Put it in a file with `import java.util.*;` and run the chapter's stress test against it.

```java
final class IntMultiset {
    private final TreeMap<Integer, Integer> counts = new TreeMap<>();   // value -> copies (always >= 1)
    private int size = 0;                                               // total copies, kept up to date

    void add(int x) {
        counts.merge(x, 1, Integer::sum);
        size++;
    }

    boolean removeOne(int x) {
        Integer c = counts.get(x);
        if (c == null) return false;          // check FIRST: merge(x, -1, ...) would insert a count of -1
        if (c == 1) counts.remove(x);         // the last copy: drop the key, so min/max/floor never see it
        else counts.put(x, c - 1);
        size--;
        return true;
    }

    int count(int x) { return counts.getOrDefault(x, 0); }

    int size() { return size; }               // O(1): a TreeMap's size() counts keys, not copies

    Integer min() { return counts.isEmpty() ? null : counts.firstKey(); }   // firstKey() throws when empty

    Integer max() { return counts.isEmpty() ? null : counts.lastKey(); }

    Integer floor(int x) { return counts.floorKey(x); }       // null when nothing is <= x: keep it Integer

    Integer higher(int x) { return counts.higherKey(x); }
}
```

**Complexity:** O(log n) for every operation except `size()`, which is O(1). O(d) space for d distinct values.

**Trap:** Two traps, both caught by the stress test. `removeOne` of a missing value must return `false` **without** touching the map: `merge(x, -1, …)` would store a count of −1, and `min()` would then report a value that isn't there. And a key whose count reaches 0 must be removed, or `floor`/`higher` keep finding it. Test `min()` on an empty multiset (`firstKey()` throws there) and `removeOne` on an empty one.

</details>

---

## 12. Ready to move on when

- [ ] I score at least 8 of 9 on the lab (§10) without running anything.
- [ ] For each structure in §1, I can say its fast operations and its traps without looking.
- [ ] I can explain why `int k = treeMap.floorKey(x);` and `int z = queue.poll();` can crash.
- [ ] My multiset passes 100 000 random operations against the brute force.
