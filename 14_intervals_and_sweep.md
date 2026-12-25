# Chapter 14 — Intervals & Sweep Line

> **Part II** · Prerequisites: Ch 4 §6 (ordered maps and sorted slices), Ch 8 (difference arrays), Ch 9, Ch 11
> **Problems:** 6 worked (1 ★) · 7 practice · 3 stretch

Meetings, bookings, time ranges, segments on a line: interval problems are everywhere in interviews, and especially in backend-flavoured ones (calendars, rate limits, resource allocation). Almost all of them come down to **one decision: what do you sort by, and why?** Sorting by start time and sorting by end time solve *different* problems. Picking the wrong one gives a plausible algorithm that fails. This chapter gives each choice its proof, then adds the **sweep line**: walk along the timeline processing "starts" and "ends" as events, which turns many interval questions into a counting problem.

---

## 0. From zero: intervals and overlap

An interval `[s, e]` is every point from `s` to `e`. In code it's a slice `[]int{s, e}` or an array `[2]int{s, e}`. **Two intervals overlap exactly when neither one ends before the other starts.** The easiest way to get that right is to write the *opposite* first: `a` and `b` don't overlap if `a` ends before `b` starts, or `b` ends before `a` starts. Negating that gives

> `a` and `b` overlap ⟺ `a.s ≤ b.e` **and** `b.s ≤ a.e`.

**Decide whether touching counts.** Do `[1, 4]` and `[4, 5]` overlap? It depends on the problem:
* For closed intervals of *points* (both share the point 4), use `≤` as above.
* For *time ranges* where one meeting ends exactly when the next begins, they don't conflict. Those are half-open intervals `[s, e)`, and the test becomes `a.s < b.e && b.s < a.e`.

Read the statement's examples to find out which one applies, and write it as a comment. **Most interval bugs are this one decision.**

---

## 1. Attempt first ★

> **[Merge Intervals](https://leetcode.com/problems/merge-intervals/) (20 minutes).** Merge all overlapping intervals and return the result. `[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`. Here `[1,4]` and `[4,5]` *do* merge.

---

## 2. Sort by start: merging and coverage

### Worked P1 · [Merge Intervals](https://leetcode.com/problems/merge-intervals/)

Comparing every pair and merging repeatedly can take O(n²) or worse. **Sort by start.** Then a new interval can only overlap the **most recently merged** interval, never an earlier one:

> **Invariant:** after processing the first i intervals (sorted by start), `merged` holds disjoint intervals in increasing order, and only the **last** one can still grow.
>
> *Why earlier ones are final:* interval i + 1 starts at or after every earlier start. If it doesn't overlap the last merged interval, which ends at least as late as any earlier one, it can't overlap anything before that. And every later interval starts even further right.

```go
func merge(intervals [][]int) [][]int {
	sorted := slices.Clone(intervals)
	slices.SortFunc(sorted, func(a, b []int) int { return cmp.Compare(a[0], b[0]) })
	merged := [][]int{}
	for _, cur := range sorted {
		if n := len(merged); n > 0 && cur[0] <= merged[n-1][1] { // overlaps (touching counts here): extend the last one
			merged[n-1][1] = max(merged[n-1][1], cur[1]) // max: cur might lie entirely inside last
		} else {
			merged = append(merged, []int{cur[0], cur[1]}) // a copy, so the caller's input isn't modified
		}
	}
	return merged
}
```

O(n log n) for the sort, then O(n). The `max` handles an interval nested inside the last one: `[1, 10]` followed by `[2, 3]` must stay `[1, 10]`.

**Sort by start whenever the question is about the *union* or *coverage* of intervals:** merging, inserting into a sorted list, total length covered, gaps between meetings, whether a range is completely covered.

---

## 3. Sort by end: choosing the most non-overlapping intervals

### Worked P2 · [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)

> Return the minimum number of intervals to remove so that the rest don't overlap. Touching (`[1,2]` and `[2,3]`) is allowed.

Removing as few as possible means **keeping as many as possible**, so find the largest set of pairwise non-overlapping intervals. Two plausible greedy rules fail (Appendix D §8.4 collects more): earliest start (`[1,10]` blocks `[2,3]` and `[4,5]`) and shortest interval. The rule that works is:

> **Repeatedly keep the interval that ends earliest among those that don't overlap what's already kept.**

**Exchange proof.** Let `g` be the interval that ends earliest overall, and take any optimal selection O. Let `o` be the interval in O that ends earliest. Since `g` ends no later than `o`, swapping `o` for `g` can't create an overlap: everything else in O starts after `o` ends, so it also starts after `g` ends. The swapped set is still optimal and contains `g`. Repeat the argument on the intervals that start after `g` ends. ✓

**Why ending early is the right thing to optimise:** the end of the last kept interval is the only thing that limits future choices. Ending earlier leaves at least as much room.

```go
func eraseOverlapIntervals(intervals [][]int) int {
	sorted := slices.Clone(intervals)
	slices.SortFunc(sorted, func(a, b []int) int { return cmp.Compare(a[1], b[1]) }) // by END
	kept := 0
	lastEnd := math.MinInt // nothing kept yet
	for _, cur := range sorted {
		if cur[0] >= lastEnd { // starts at or after the last kept end: compatible (touching allowed)
			kept++
			lastEnd = cur[1]
		}
	}
	return len(intervals) - kept
}
```

`lastEnd` starts as `math.MinInt`, a sentinel below every possible start, so the first interval is always kept without a special case.

**Sort by end whenever you choose a maximum set of compatible intervals, or the fewest points that hit every interval.** Minimum Number of Arrows to Burst Balloons (practice) is the same proof: shoot each arrow at the earliest end among the remaining balloons.

| Question | Sort by | Why |
| :--- | :--- | :--- |
| Merge, union, total coverage, gaps, insert | **start** | A new interval can only touch the most recent merged one |
| The most compatible intervals, the fewest hitting points | **end** | Ending early leaves the most room (exchange) |
| How many overlap at once; the fewest rooms or groups | **events** (§4) | It's a running count over time |
| The most *weight* of compatible intervals | — | Greedy fails; DP + binary search (Ch 33) |

---

## 4. The sweep line: counting overlaps over time

Imagine a vertical line sweeping left to right along the timeline. Each interval becomes two **events**: it becomes active at its start and inactive after its end. The number of **active** intervals at any moment is a running sum of +1s and −1s. That's a difference array (Ch 8 §5), evaluated only at event points, so huge coordinates don't matter.

### Worked P3 · [Divide Intervals Into Minimum Number of Groups](https://leetcode.com/problems/divide-intervals-into-minimum-number-of-groups/)

> Split closed intervals into the fewest groups so that no two intervals in a group intersect (sharing an endpoint counts as intersecting). This is the classic "minimum meeting rooms" problem.

**Lower bound.** If k intervals all contain some point x, they must be in k different groups. So we need at least `maxActive` groups, the largest number of intervals covering any single point.

**It's achievable.** Process the intervals by start time, and give each one any group whose last interval has already ended. A new group is opened only when every existing group is busy at this interval's start, which means the number of groups never exceeds the number of intervals active at that moment. So **the answer is exactly `maxActive`**.

Computing `maxActive` doesn't even need the groups. Sort the starts and the ends separately, then sweep:

```go
func minGroups(intervals [][]int) int {
	starts, ends := []int{}, []int{}
	for _, iv := range intervals {
		starts = append(starts, iv[0])
		ends = append(ends, iv[1])
	}
	slices.Sort(starts)
	slices.Sort(ends)
	active, best, j := 0, 0, 0
	for _, start := range starts {
		for ends[j] < start { // closed intervals: one ending exactly at start still overlaps it
			active--
			j++
		}
		active++ // the next interval (in start order) begins
		best = max(best, active)
	}
	return best
}
```

Sorting the starts and ends *independently* is safe, because the count of active intervals at time x only depends on how many starts are ≤ x and how many ends are < x, not on which end belongs to which start. For **half-open** time ranges, where a meeting ending at 5 frees its room for one starting at 5, change the condition to `ends[j] <= starts[i]`.

The same sweep answers "**how many intervals cover point x?**" for many query points (Number of Flowers in Full Bloom, practice): the answer is the number of starts ≤ x minus the number of ends < x, each found by binary search in the sorted arrays (Ch 10).

---

## 5. Two sorted lists

### Worked P4 · [Interval List Intersections](https://leetcode.com/problems/interval-list-intersections/)

> Two lists of closed intervals, each sorted and internally disjoint. Return their intersections.

Use two pointers (Ch 11). The intersection of `a = A[i]` and `b = B[j]` is `[max(a.s, b.s), min(a.e, b.e)]`, if that's non-empty. Then **advance whichever interval ends first.** It can't intersect anything later in the other list, because everything there starts after the current interval of that list, which already reaches past this end. That's the elimination argument again.

```go
func intervalIntersection(first [][]int, second [][]int) [][]int {
	result := [][]int{}
	i, j := 0, 0
	for i < len(first) && j < len(second) {
		lo := max(first[i][0], second[j][0])
		hi := min(first[i][1], second[j][1])
		if lo <= hi { // closed: a single shared point counts
			result = append(result, []int{lo, hi})
		}
		if first[i][1] < second[j][1] { // the one ending first is finished
			i++
		} else {
			j++
		}
	}
	return result
}
```

---

## 6. Intervals that arrive one at a time: an ordered map

When intervals arrive **online** (book this meeting, then answer the next request), you can't sort everything up front. Keep the accepted intervals in a **slice sorted by start**. The *neighbours* of a new interval are then one binary search away (Ch 4 §6).

### Worked P5 · [My Calendar I](https://leetcode.com/problems/my-calendar-i/)

> Implement `book(start, end)` for half-open `[start, end)`: accept it and return true if it overlaps no existing booking; otherwise return false.

The accepted bookings never overlap each other, so a new booking can only conflict with **the booking starting just before it, or the one starting just after it**:

```go
type MyCalendar struct {
	booked [][2]int // {start, end}, pairwise disjoint, sorted by start
}

func Constructor() MyCalendar { return MyCalendar{} }

func (c *MyCalendar) Book(start int, end int) bool {
	n := len(c.booked)
	i := sort.Search(n, func(i int) bool { return c.booked[i][0] >= start }) // the first booking starting >= start
	if i > 0 && c.booked[i-1][1] > start {                                   // the one before hasn't ended yet when we start
		return false
	}
	if i < n && c.booked[i][0] < end { // the one after starts before we end
		return false
	}
	c.booked = slices.Insert(c.booked, i, [2]int{start, end})
	return true
}
```

O(log n) to find the place, then O(n) to shift the later bookings along. The shift is a plain memory copy, so even 10⁵ bookings are fine; for O(log n) inserts too, use a `TreeMap` (Ch 4 §6) with `Lower` and `Ceiling`. Note the `i > 0` and `i < n` checks: there may be no neighbour on that side. For "**at most two** overlaps allowed" (My Calendar II, practice), keep the +1/−1 events sorted by time instead, and sweep it to check the maximum count. That's §4 done online.

---

## 7. Sweeping with an active set

Sometimes you need more than a *count* of the active intervals: you need their maximum, minimum or some other summary. Keep the active intervals in an **ordered multiset** (Ch 4 §6), adding at each start and removing at each end.

### Worked P6 · [The Skyline Problem](https://leetcode.com/problems/the-skyline-problem/)

> Each building is `[left, right, height]`. Return the "key points" of the skyline: each `[x, h]` where the outline's height changes to h.

**Sweep the x-coordinates.** At each building edge the set of buildings covering the next stretch changes, and the skyline's height is the **maximum height among them**. Use a `TreeMap` from height to count as a multiset, so the maximum is `Max()`. At each x, apply **every** event at that x, *then* read the maximum. Record a key point whenever the maximum differs from the last one recorded.

```go
// uses TreeMap (Ch 4 §6)
func getSkyline(buildings [][]int) [][]int {
	type event struct{ x, height, delta int } // delta: +1 = starts here, -1 = ends here
	events := []event{}
	for _, b := range buildings {
		events = append(events, event{b[0], b[2], 1}, event{b[1], b[2], -1})
	}
	slices.SortFunc(events, func(p, q event) int { return cmp.Compare(p.x, q.x) })
	active := NewTreeMap[int, int](cmp.Compare[int]) // multiset of the heights of active buildings
	skyline := [][]int{}
	prevHeight := 0
	for i := 0; i < len(events); {
		x := events[i].x
		for ; i < len(events) && events[i].x == x; i++ { // apply ALL events at this x first
			e := events[i]
			count := e.delta
			if old := active.Get(e.height); old != nil {
				count += old.Value
			}
			if count == 0 {
				active.Delete(e.height)
			} else {
				active.Put(e.height, count)
			}
		}
		height := 0
		if tallest := active.Max(); tallest != nil {
			height = tallest.Key
		}
		if height != prevHeight {
			skyline = append(skyline, []int{x, height})
			prevHeight = height
		}
	}
	return skyline
}
```

O(n log n). **Processing every event at the same x before reading the height** is what avoids the classic bugs: a spurious dip when one building ends exactly where another of the same height starts, or a duplicate point when two buildings start together. A priority queue with lazy deletion (Ch 15) does the same job. The ordered multiset is simpler, because it supports removing an arbitrary height directly.

---

## 8. Where interval techniques break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Maximise the total **weight** (or profit) of compatible intervals | Earliest-end greedy can drop one heavy interval to keep two light ones | DP over intervals sorted by end + binary search (Ch 33, Maximum Profit in Job Scheduling) |
| Coordinates up to 10⁹ with a difference array | An array that large doesn't fit | Sort the events, or compress coordinates (Ch 9 §5) |
| Intervals inserted and *removed* online, with coverage queries | Re-sorting is too slow | A sorted slice or `TreeMap`, merging on insert (stretch: Range Module); segment trees (Ch 34) |
| Touching endpoints handled inconsistently | Off-by-one in overlap tests | State closed or half-open in a comment, and use one test throughout |
| Intervals on a circle (time of day that wraps) | "Sorted" has no natural start | Split wrapping intervals in two, or double the timeline |

---

## 9. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| Insert one interval into a sorted, disjoint list | Three phases: the intervals before it, the ones merging with it, the ones after it (practice) |
| Free time common to everyone | Merge all the busy intervals, then report the gaps |
| A minimum number of intervals covering `[0, T]` | Greedy: from the current covered end, take the interval reaching furthest (Video Stitching, practice) |
| For each query point, the smallest interval containing it | Sort the queries and the intervals; keep the active intervals in an ordered set by length (stretch) |
| Rectangles instead of intervals (union area) | Sweep in x, keep the active y-coverage in a segment tree (Ch 34, Rectangle Area II) |

---

## 10. Recognition

**Signals:** meetings, bookings, time ranges, segments, "overlap", "conflict", "merge", "cover", "rooms", "platforms", "maximum concurrent".

**The decision to make first:** is it **union/coverage** (sort by start), **selection** (sort by end), **concurrency** (events), **online** (a sorted slice or `TreeMap`), or **weighted selection** (DP)?

**False friends:** "maximum total value of non-overlapping intervals" looks like Non-overlapping Intervals, but it's DP (§8).

---

## 11. Implementation traps

| Trap | Fix |
| :--- | :--- |
| `<` versus `≤` for touching endpoints | Decide closed or half-open from the examples; comment it |
| Forgetting `max` when merging a nested interval | `last[1] = max(last[1], cur[1])` |
| A subtracting comparator on coordinates up to 10⁹ | `cmp.Compare` (Ch 3 §14) |
| Reading the sweep state between two events at the same x | Apply every event at x first |
| Mutating the caller's interval arrays | Copy before changing them |
| Using a neighbour that doesn't exist | Check `i > 0` and `i < n` (or `!= nil` for a `TreeMap`) |

---

## 12. Practice

1. **[Insert Interval](https://leetcode.com/problems/insert-interval/)** *(Medium)*
2. **[Count Days Without Meetings](https://leetcode.com/problems/count-days-without-meetings/)** *(Medium)*
3. **[Minimum Number of Arrows to Burst Balloons](https://leetcode.com/problems/minimum-number-of-arrows-to-burst-balloons/)** *(Medium)*
4. **[Remove Covered Intervals](https://leetcode.com/problems/remove-covered-intervals/)** *(Medium)*
5. **[Video Stitching](https://leetcode.com/problems/video-stitching/)** *(Medium)*
6. **[My Calendar II](https://leetcode.com/problems/my-calendar-ii/)** *(Medium)*
7. **[Number of Flowers in Full Bloom](https://leetcode.com/problems/number-of-flowers-in-full-bloom/)** *(Hard)*

**Stretch:** **[Data Stream as Disjoint Intervals](https://leetcode.com/problems/data-stream-as-disjoint-intervals/)** *(Hard)* · **[Range Module](https://leetcode.com/problems/range-module/)** *(Hard)* · **[Minimum Interval to Include Each Query](https://leetcode.com/problems/minimum-interval-to-include-each-query/)** *(Hard)*

<details><summary>Nudges</summary>

1. Insert: copy the intervals ending before the new one; merge everything overlapping it (min start, max end); copy the rest.
2. Days Without Meetings: merge (§2), add up the covered days, subtract from the total.
3. Arrows: sort by end, and shoot at the end of the first un-burst balloon. Balloons touching at a point are burst by the same arrow.
4. Covered: sort by start ascending and, for equal starts, end *descending*. Then an interval is covered exactly when its end ≤ the largest end seen so far.
5. Video Stitching: from the current covered end, choose the clip starting at or before it that reaches furthest. This is greedy that stays ahead (Appendix D §6), much like Jump Game II.
6. Calendar II: +1/−1 events kept sorted by time. Tentatively add the new booking, sweep, and remove it again if the count ever reaches 3.
7. Flowers: sort the starts and the ends; for person p, the answer is (starts ≤ p) − (ends < p), via two binary searches.
8. Stretch, Disjoint Intervals: disjoint ranges in a slice sorted by start; on `addNum`, merge with the neighbour on each side.
9. Stretch, Range Module: disjoint intervals in a sorted slice; add means merge everything overlapping; remove means cut the overlapping ones, possibly splitting one into two.
10. Stretch, Min Interval per Query: sort the queries; sweep, adding the intervals that have started into a min-heap keyed by length (Ch 4 §4), and drop the ones that have ended before the query.
</details>

<details><summary>Key</summary>

Insert → P1 linear · Days Without Meetings → P1 · Arrows → P2 · Covered → sort by (start ↑, end ↓) · Video Stitching → greedy cover that stays ahead · Calendar II → P3 events, online (P5) · Flowers → P3 + binary search on sorted starts and ends · Disjoint Intervals → P5 merging on insert · Range Module → P5 split/merge · Min Interval per Query → offline sorted queries + P6-style active set
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Insert Interval</summary>

**Idea.** The list is already sorted and disjoint, so no sort is needed: P1's invariant holds already. Three phases in one pass: copy the intervals that end before the new one starts, absorb every interval that overlaps it (min of the starts, max of the ends), then copy the rest.

```go
func insert(intervals [][]int, newInterval []int) [][]int {
	result := [][]int{}
	i, n := 0, len(intervals)
	for i < n && intervals[i][1] < newInterval[0] { // 1. ends before it starts
		result = append(result, intervals[i])
		i++
	}
	start, end := newInterval[0], newInterval[1]
	for i < n && intervals[i][0] <= end { // 2. overlaps (touching counts): absorb it
		start = min(start, intervals[i][0])
		end = max(end, intervals[i][1])
		i++
	}
	result = append(result, []int{start, end})
	return append(result, intervals[i:]...) // 3. starts after it ends
}
```

**Complexity:** O(n) time.

**Trap:** Here touching counts as overlapping: `[1, 5]` plus `[5, 7]` gives `[1, 7]`. So phase 1 uses `<` (strictly before) and phase 2 uses `<=`. Test an empty list and a new interval before or after everything.

</details>

<details><summary>Solution 2 · Count Days Without Meetings</summary>

**Idea.** Merge the meetings exactly as in P1 (sort by start, then grow the last block), and count each block's days once it is final. The free days are `days` minus the covered days. Merging first is what stops a day shared by two meetings being counted twice.

```go
func countDays(days int, meetings [][]int) int {
	sorted := slices.Clone(meetings)
	slices.SortFunc(sorted, func(a, b []int) int { return cmp.Compare(a[0], b[0]) })
	covered := 0
	start, end := sorted[0][0], sorted[0][1] // the merged block being built
	for _, m := range sorted {
		if m[0] <= end {
			end = max(end, m[1]) // overlaps the block: extend it (max: m may be inside)
		} else {
			covered += end - start + 1 // the block is final: count its days
			start, end = m[0], m[1]
		}
	}
	covered += end - start + 1 // the last block
	return days - covered
}
```

**Complexity:** O(m log m) time for the sort, where m is the number of meetings.

**Trap:** `days` can be 10⁹, so a `[]bool` with one entry per day is too big; work with the meetings only. A day count is `end − start + 1`, because both ends are included. Don't forget to count the last block after the loop. Test `days = 5, [[2,4],[1,3]]` → 1.

</details>

<details><summary>Solution 3 · Minimum Number of Arrows to Burst Balloons</summary>

**Idea.** P2's exchange argument, as "the fewest points that hit every interval". Sort by end. The balloon that ends first must be hit somewhere in it, and shooting at its **end** also hits every other balloon that has started by then. Shoot a new arrow only when a balloon starts after the last arrow.

```go
func findMinArrowShots(points [][]int) int {
	sorted := slices.Clone(points)
	slices.SortFunc(sorted, func(a, b []int) int { return cmp.Compare(a[1], b[1]) }) // by END
	arrows := 0
	arrowAt := math.MinInt // no arrow shot yet
	for _, p := range sorted {
		if p[0] > arrowAt { // the last arrow misses this balloon (touching = hit)
			arrows++
			arrowAt = p[1] // shoot at the end of the earliest-ending balloon left
		}
	}
	return arrows
}
```

**Complexity:** O(n log n) time.

**Trap:** The coordinates go from −2³¹ to 2³¹ − 1, so "no arrow yet" must be below −2³¹: `math.MinInt32` is a real start here, `math.MinInt` isn't. (In Java, a subtracting comparator would also overflow on these values.) Touching balloons share an arrow, so the test is `p[0] > arrowAt`, not `>=`. Test `[[1,2],[2,3],[3,4],[4,5]]` → 2.

</details>

<details><summary>Solution 4 · Remove Covered Intervals</summary>

**Idea.** Sort by start ascending and, for equal starts, by end **descending**. Then every earlier interval starts no later than the current one, so the current one is covered exactly when some earlier interval ends at or after it, that is, when its end is `≤` the largest end seen so far.

```go
func removeCoveredIntervals(intervals [][]int) int {
	sorted := slices.Clone(intervals)
	slices.SortFunc(sorted, func(a, b []int) int {
		return cmp.Or(cmp.Compare(a[0], b[0]), // start ascending
			cmp.Compare(b[1], a[1])) // equal starts: longest first
	})
	remaining, maxEnd := 0, -1 // maxEnd = the largest end seen so far
	for _, cur := range sorted {
		if cur[1] > maxEnd { // sticks out past every earlier interval: not covered
			remaining++
			maxEnd = cur[1]
		} // else an earlier one starts no later and ends no earlier
	}
	return remaining
}
```

**Complexity:** O(n log n) time.

**Trap:** The descending tie-break is the whole trick. With `[1, 2]` sorted before `[1, 4]`, the end 2 is seen first and `[1, 2]` is wrongly counted as not covered. Test `[[1,2],[1,4],[3,4]]` → 1.

</details>

<details><summary>Solution 5 · Video Stitching</summary>

**Idea.** Greedy that stays ahead. `[0, covered]` is covered so far. Among the clips that start at or before `covered`, take the one that reaches furthest; no other choice could leave you covering more. Sorting by start lets one pointer scan each clip once.

```go
func videoStitching(clips [][]int, time int) int {
	sorted := slices.Clone(clips)
	slices.SortFunc(sorted, func(a, b []int) int { return cmp.Compare(a[0], b[0]) }) // by start
	count, covered, i := 0, 0, 0                                                     // [0, covered] is covered so far
	for covered < time {
		reach := covered
		for i < len(sorted) && sorted[i][0] <= covered { // every clip that can continue from here
			reach = max(reach, sorted[i][1])
			i++
		}
		if reach == covered { // no clip moves us forward: there's a gap
			return -1
		}
		count++ // take the clip that reaches furthest
		covered = reach
	}
	return count
}
```

**Complexity:** O(n log n) time for the sort, then O(n).

**Trap:** If no clip moves `covered` forward, there's a gap: return −1, or the loop never ends. A clip that starts exactly at `covered` does continue the cover (`<=`). Test `[[0,1],[1,2]]` with `time = 5` → −1.

</details>

<details><summary>Solution 6 · My Calendar II</summary>

**Idea.** P3's events, kept online: a map from each time to its net change (+1 for each start, −1 for each end), plus the times in a sorted slice. Add the new booking tentatively, sweep the changes in time order with a running count, and if it ever reaches 3, undo the two changes and refuse.

```go
type MyCalendarTwo struct {
	times []int       // every time with an event, sorted
	delta map[int]int // time -> (+1 per start, -1 per end) there
}

func Constructor() MyCalendarTwo { return MyCalendarTwo{delta: map[int]int{}} }

func (c *MyCalendarTwo) add(time, change int) {
	if i, found := slices.BinarySearch(c.times, time); !found {
		c.times = slices.Insert(c.times, i, time)
	}
	c.delta[time] += change
}

func (c *MyCalendarTwo) Book(start int, end int) bool {
	c.add(start, 1) // tentatively add [start, end)
	c.add(end, -1)
	active := 0
	for _, t := range c.times { // sweep the events in time order
		active += c.delta[t]
		if active >= 3 { // a triple booking: undo and refuse
			c.add(start, -1)
			c.add(end, 1)
			return false
		}
	}
	return true
}
```

**Complexity:** O(n) per booking (the sweep), so O(n²) over at most 1000 calls.

**Trap:** The bookings are half-open `[start, end)`. Storing the **net** change per time is what makes one booking ending at 10 and another starting at 10 not count as overlapping. You must undo on failure, otherwise a refused booking stays in the calendar.

</details>

<details><summary>Solution 7 · Number of Flowers in Full Bloom</summary>

**Idea.** §4's counting rule. The flowers blooming at time `p` are those that started at or before `p`, minus those that ended before `p`. Sort the starts and the ends separately, then each count is one binary search for "how many values are `≤ x`" (Ch 10's template).

```go
func fullBloomFlowers(flowers [][]int, people []int) []int {
	starts, ends := []int{}, []int{}
	for _, f := range flowers {
		starts = append(starts, f[0])
		ends = append(ends, f[1])
	}
	slices.Sort(starts)
	slices.Sort(ends)
	answer := make([]int, len(people))
	for i, p := range people {
		answer[i] = countAtMost(starts, p) - countAtMost(ends, p-1) // started by p, minus ended before p
	}
	return answer
}

// How many values in the sorted slice are <= x (Ch 10's template).
func countAtMost(sorted []int, x int) int {
	lo, hi := -1, len(sorted) // invariant: sorted[lo] <= x (or lo = -1), sorted[hi] > x (or hi = n)
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if sorted[mid] > x {
			hi = mid
		} else {
			lo = mid
		}
	}
	return hi // the first index with a value > x = the count of values <= x
}
```

**Complexity:** O((n + m) log n) time, where m is the number of people.

**Trap:** The bloom interval is closed, so a flower ending exactly at `p` is still in bloom: subtract the ends `≤ p − 1`, not `≤ p`. Test a flower `[5, 5]` with people at 4, 5 and 6 → `0, 1, 0`.

</details>

<details><summary>Solution Stretch 1 · Data Stream as Disjoint Intervals</summary>

**Idea.** P5's slice of ranges sorted by start, kept disjoint and never touching. A new value can only affect its two neighbours: the last range starting at or before it and the first range starting after it. If it's already inside, do nothing; otherwise it joins the left range, the right range, both, or neither.

```go
type SummaryRanges struct {
	ranges [][]int // {start, end}, sorted; disjoint, never touching
}

func Constructor() SummaryRanges { return SummaryRanges{ranges: [][]int{}} }

func (s *SummaryRanges) AddNum(value int) {
	r := s.ranges
	i := sort.Search(len(r), func(i int) bool { return r[i][0] > value }) // the first range starting after value
	if i > 0 && r[i-1][1] >= value {                                      // already covered
		return
	}
	joinLeft := i > 0 && r[i-1][1] == value-1
	joinRight := i < len(r) && r[i][0] == value+1
	switch {
	case joinLeft && joinRight: // value fills the gap: two ranges become one
		r[i-1][1] = r[i][1]
		s.ranges = slices.Delete(r, i, i+1)
	case joinLeft:
		r[i-1][1] = value // extend the left range by one
	case joinRight:
		r[i][0] = value // the right range now starts one earlier
	default:
		s.ranges = slices.Insert(r, i, []int{value, value}) // a new range holding just value
	}
}

func (s *SummaryRanges) GetIntervals() [][]int { return s.ranges }
```

**Complexity:** O(log n) per `addNum`, O(n) per `getIntervals`.

**Trap:** Ranges that would touch (`[1,1]` and `[2,2]`) must be joined, which is why the checks are `value − 1` and `value + 1`. Check that a neighbour exists (`i > 0`, `i < len(r)`) before reading it. Test adding the same value twice.

</details>

<details><summary>Solution Stretch 2 · Range Module</summary>

**Idea.** A sorted slice of disjoint, non-touching half-open ranges. The ranges that a call `[left, right)` affects are always next to each other, so two binary searches find them as `ranges[i:j]`, and one `slices.Replace` swaps them for what's left. **Add:** the affected ranges are those touching or overlapping `[left, right)`; replace them all with one range from the smallest start to the largest end. **Query:** only the last range starting at or before `left` can contain `left`, so check that it reaches `right`. **Remove:** replace the overlapping ranges with the head of the first one (the part before `left`) and the tail of the last one (the part from `right` on), where those exist.

```go
type RangeModule struct {
	ranges [][2]int // {start, end}, half-open, sorted; disjoint, never touching
}

func Constructor() RangeModule { return RangeModule{} }

// The first index whose range ends at or after x.
func (m *RangeModule) endsFrom(x int) int {
	return sort.Search(len(m.ranges), func(i int) bool { return m.ranges[i][1] >= x })
}

// The first index whose range starts after x.
func (m *RangeModule) startsAfter(x int) int {
	return sort.Search(len(m.ranges), func(i int) bool { return m.ranges[i][0] > x })
}

func (m *RangeModule) AddRange(left int, right int) {
	i, j := m.endsFrom(left), m.startsAfter(right) // ranges[i:j] touch or overlap [left, right)
	if i < j {
		left = min(left, m.ranges[i][0])
		right = max(right, m.ranges[j-1][1])
	}
	m.ranges = slices.Replace(m.ranges, i, j, [2]int{left, right}) // all of them become one range
}

func (m *RangeModule) QueryRange(left int, right int) bool {
	i := m.startsAfter(left) - 1 // the only range that could hold left
	return i >= 0 && m.ranges[i][1] >= right
}

func (m *RangeModule) RemoveRange(left int, right int) {
	i, j := m.endsFrom(left+1), m.startsAfter(right-1) // ranges[i:j] overlap [left, right)
	if i >= j {
		return
	}
	first, last := m.ranges[i], m.ranges[j-1]
	rest := [][2]int{}
	if first[0] < left { // its head survives
		rest = append(rest, [2]int{first[0], left})
	}
	if last[1] > right { // its tail survives
		rest = append(rest, [2]int{right, last[1]})
	}
	m.ranges = slices.Replace(m.ranges, i, j, rest...)
}
```

**Complexity:** O(log n) per operation, plus the ranges removed (each range is removed at most once after being added).

**Trap:** In `removeRange`, read both neighbours **before** changing the map. One range can cover the whole removed part, and then it must split into two pieces. Test `add(10, 20)`, `remove(14, 16)`, `query(13, 15)` → false and `query(16, 17)` → true.

</details>

<details><summary>Solution Stretch 3 · Minimum Interval to Include Each Query</summary>

**Idea.** Answer the queries offline in increasing order. Sweep: before query `q`, add every interval that has started (`start ≤ q`) to an ordered set sorted by (length, end). Then drop from the front any interval that ended before `q`; it has also ended for every later query, so it's never needed again. The front is the smallest interval containing `q`.

```go
// uses Heap (Ch 4 §4)
func minInterval(intervals [][]int, queries []int) []int {
	byStart := slices.Clone(intervals)
	slices.SortFunc(byStart, func(a, b []int) int { return cmp.Compare(a[0], b[0]) })
	order := make([]int, len(queries)) // query indices, sorted by query value
	for i := range order {
		order[i] = i
	}
	slices.SortFunc(order, func(a, b int) int { return cmp.Compare(queries[a], queries[b]) })
	type active struct{ length, end int }
	pq := &Heap[active]{less: func(a, b active) bool { return a.length < b.length }} // smallest length on top
	answer := make([]int, len(queries))
	next := 0 // the next interval (by start) not yet added
	for _, qi := range order {
		q := queries[qi]
		for next < len(byStart) && byStart[next][0] <= q { // started by q: it becomes active
			iv := byStart[next]
			heap.Push(pq, active{iv[1] - iv[0] + 1, iv[1]})
			next++
		}
		for pq.Len() > 0 && pq.items[0].end < q {
			heap.Pop(pq) // ended before q, so before every later query too
		}
		answer[qi] = -1
		if pq.Len() > 0 {
			answer[qi] = pq.items[0].length
		}
	}
	return answer
}
```

**Complexity:** O((n + m) log n) time, where m is the number of queries.

**Trap:** Sort the query **indices**, not the values, so each answer goes back to its original position. An interval that has ended may stay in the heap below the top; it does no harm, because it's dropped if it ever gets there. Intervals are closed, so the length is `end − start + 1`. Test `[[2,3],[2,5],[1,8],[20,25]]` with queries `[2,19,5,22]` → `[2,-1,4,6]`.

</details>

---

## 13. Self-test

<details><summary>1. Write the overlap test for two closed intervals, and for two half-open ones.</summary>

Closed: `a.s <= b.e && b.s <= a.e`. Half-open: `a.s < b.e && b.s < a.e`.
</details>

<details><summary>2. Why sort by end, not by start, to keep the most non-overlapping intervals?</summary>

Only the end of the last kept interval constrains future choices, so ending earliest leaves the most room. The exchange argument swaps the optimum's earliest-ending interval for the overall earliest-ending one without creating a conflict. Sorting by start fails on `[1,10], [2,3], [4,5]`.
</details>

<details><summary>3. Why is the minimum number of meeting rooms equal to the maximum number of meetings active at once?</summary>

That many meetings overlap at some moment, so you need at least that many rooms. Assigning each meeting, in start order, to any free room never needs more rooms than the number of meetings active at that start.
</details>

<details><summary>4. In Interval List Intersections, why advance the interval that ends first?</summary>

Every later interval in the other list starts after the current one there, which already extends past this end, so the interval that ended first can't intersect anything else.
</details>

<details><summary>5. Why can greedy fail for maximum-weight interval selection?</summary>

Keeping the earliest-ending interval can block a single much heavier interval. Example: `[1,3]` weight 1, `[2,10]` weight 100. Greedy keeps `[1,3]` and gets 1, while the optimum takes `[2,10]` for 100.
</details>

---

## 14. Exit gate

Move on when you can:

* say, for any interval problem, whether it needs sort-by-start, sort-by-end, events, an ordered map or DP, and give the one-line reason;
* prove the earliest-end greedy and the rooms = maximum-overlap theorem out loud;
* write Merge Intervals, the two-array sweep, My Calendar I and the Skyline from blank files, each in under 12 minutes;
* solve 6 of the 7 practice problems.
