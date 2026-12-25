# Chapter 12 — Stacks, Queues & Dominance

> **Part II** · Prerequisites: Ch 2 §3, Ch 5, Ch 11
> **Problems:** 9 worked (1 ★) · 10 practice · 3 stretch

A stack is the simplest structure in this book, and one of the most powerful. Its power comes from a single idea: **dominance**. When a new element arrives, some older elements become useless for every future question, so you throw them away. If they're always thrown away from the same end, the survivors form a stack (or a deque), kept in sorted order *for free*. This chapter turns that idea into a family of O(n) algorithms for "nearest greater/smaller", areas, contributions and window maxima. Interviewers love these, because the brute force is obvious and the O(n) solution needs a real insight.

---

## 0. From zero: stacks, queues and deques

| Structure | Rule | Operations (all O(1)) | Natural use |
| :--- | :--- | :--- | :--- |
| **Stack** | Last in, first out (LIFO) | `push`, `pop`, `peek` | The most recent unfinished thing: nesting, undo, recursion |
| **Queue** | First in, first out (FIFO) | `offer` (at the back), `poll` (from the front), `peek` | Processing in arrival order: BFS (Ch 21), scheduling |
| **Deque** | Both ends | Add/remove/peek at front and back | Windows (§5), 0-1 BFS (Ch 23) |

These are **interfaces**: they say which element comes out next, not how it's stored. The pictures, after the operations shown:

```text
STACK   push 1, push 2, push 3                 QUEUE   offer 1, offer 2, offer 3
          ┌───┐  ← top: pop() returns 3                front                  back
          │ 3 │                                  poll() ← [ 1 | 2 | 3 ] ← offer(4)
          │ 2 │                                  returns 1               joins here
          │ 1 │
          └───┘                                DEQUE   both ends work
                                               pollFirst ← [ 1 | 2 | 3 ] → pollLast
                                               offerFirst →             ← offerLast
```

A stack reverses the order things arrived in; a queue preserves it.

### 0.1 A stack from an array

A stack needs only an array and a count. The top is at `size − 1`.

```go
type IntStack struct {
	data []int
	size int
}

func (s *IntStack) Push(x int) {
	if s.size == len(s.data) { // grow like IntList (Ch 5)
		bigger := make([]int, max(8, 2*s.size))
		copy(bigger, s.data)
		s.data = bigger
	}
	s.data[s.size] = x
	s.size++
}

func (s *IntStack) Pop() int {
	top := s.Peek()
	s.size--
	return top
}

func (s *IntStack) Peek() int {
	if s.size == 0 {
		panic("empty stack")
	}
	return s.data[s.size-1]
}

func (s *IntStack) IsEmpty() bool { return s.size == 0 }
```

The array and `size` after each operation (`_` = a slot not in use; its old contents don't matter):

```text
push 4   [4 _ _ _ _ _ _ _]  size 1
push 9   [4 9 _ _ _ _ _ _]  size 2
push 2   [4 9 2 _ _ _ _ _]  size 3      peek() = data[2] = 2
pop      [4 9 _ _ _ _ _ _]  size 2      returns 2; nothing is erased, size just moves down
push 7   [4 9 7 _ _ _ _ _]  size 3      overwrites the old slot
```

That's exactly what a Go slice does for you, so in practice you never write this type: `stack = append(stack, x)` pushes, `stack[len(stack)-1]` peeks, and `stack = stack[:len(stack)-1]` pops (Ch 4 §3). Popping or peeking an empty slice panics, so check `len(stack) > 0` first.

### Worked P0 · [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/)

> Implement a queue with fixed capacity k: `enQueue`, `deQueue`, `Front`, `Rear`, `isEmpty`, `isFull`.

A queue on a plain array has a problem. Removing from the front would shift everything (O(n)), and if you don't shift, the used region drifts right and runs off the end. The fix is to **let the queue wrap around**. Keep the index of the front element (`head`) and the number of elements (`size`). Element `j` of the queue lives at `(head + j) % capacity`. With capacity 4:

```text
offer A, B, C         [A B C _]   head 0, size 3        queue: A B C
poll, poll            [_ _ C _]   head 2, size 1        queue: C
offer D               [_ _ C D]   head 2, size 2        D goes to (2 + 1) % 4 = 3
offer E               [E _ C D]   head 2, size 3        E goes to (2 + 2) % 4 = 0: wrapped round
                                                         queue, front to back: C D E
```

Think of the array as a ring: the slot after index 3 is index 0.

```go
type MyCircularQueue struct {
	data       []int
	head, size int // the queue is data[head], data[head + 1], ... wrapping at the end
}

func Constructor(k int) MyCircularQueue {
	return MyCircularQueue{data: make([]int, k)}
}

func (q *MyCircularQueue) EnQueue(value int) bool {
	if q.IsFull() {
		return false
	}
	q.data[(q.head+q.size)%len(q.data)] = value // the slot just past the back
	q.size++
	return true
}

func (q *MyCircularQueue) DeQueue() bool {
	if q.IsEmpty() {
		return false
	}
	q.head = (q.head + 1) % len(q.data)
	q.size--
	return true
}

func (q *MyCircularQueue) Front() int {
	if q.IsEmpty() {
		return -1
	}
	return q.data[q.head]
}

func (q *MyCircularQueue) Rear() int {
	if q.IsEmpty() {
		return -1
	}
	return q.data[(q.head+q.size-1)%len(q.data)]
}

func (q *MyCircularQueue) IsEmpty() bool { return q.size == 0 }
func (q *MyCircularQueue) IsFull() bool  { return q.size == len(q.data) }
```

Storing `size` rather than a separate tail index removes the classic ambiguity, where `head == tail` could mean either empty or full. Library deques (Java's `ArrayDeque`, for example) are exactly this circular buffer, plus growth. Implement Queue using Stacks (practice) shows another way to build FIFO from LIFO, with amortised O(1) operations.

**Common misconceptions:**

| Belief | Reality |
| :--- | :--- |
| "Go has a stack type in the library" | It doesn't, and you don't need one: a slice is the stack |
| "`x := stack[len(stack)-1]` pops" | It only peeks. You must also shorten the slice: `stack = stack[:len(stack)-1]` |
| "Removing any element of a queue is cheap" | Removing from the middle of a queue or deque is O(n); only the ends are O(1) |
| "A queue needs a linked list" | A circular array (above) is faster and simpler; so is a slice with `q = q[1:]` (Ch 4 §3) |
| "Popping an empty slice gives 0" | It panics; check `len(stack) > 0` first |

---

## 1. Matching and nesting: the most recent unfinished thing

A stack answers "**what is the most recent thing that's still unfinished?**" That's the shape of every nesting problem: brackets, tags, function calls, expressions.

### Worked P1a · [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)

> Is a string of `()[]{}` balanced and properly nested?

Each closing bracket must match the **most recent unmatched** opening one, which is exactly the top of a stack.

```go
func isValid(s string) bool {
	opener := map[byte]byte{')': '(', ']': '[', '}': '{'}
	open := []byte{}
	for i := 0; i < len(s); i++ {
		c := s[i]
		if c == '(' || c == '[' || c == '{' {
			open = append(open, c)
			continue
		}
		if len(open) == 0 || open[len(open)-1] != opener[c] { // nothing to close, or the wrong kind
			return false
		}
		open = open[:len(open)-1]
	}
	return len(open) == 0 // nothing left unclosed
}
```

### Worked P1b · [Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/)

> Evaluate a string like `"3+2*2"` or `" 3/2 "` containing non-negative integers, `+ − * /` and spaces (no parentheses). Division truncates toward zero.

**The structure:** the expression is a **sum of terms**, where each term is a product or quotient chain (`3 + 2*2` = `3 + (2·2)`). Multiplication and division act on the **most recent term**, and addition and subtraction start a new one. So keep a stack of terms. On `+` or `−`, push `±num`. On `*` or `/`, replace the top term. At the end, add the stack up.

```go
func calculate(s string) int {
	terms := []int{} // the expression's value = the sum of these terms
	num := 0
	op := byte('+') // the operator that came BEFORE the number being read
	for i := 0; i < len(s); i++ {
		c := s[i]
		isDigit := c >= '0' && c <= '9'
		if isDigit {
			num = num*10 + int(c-'0')
		}
		numberEnds := (!isDigit && c != ' ') || i == len(s)-1
		if !numberEnds {
			continue
		}
		top := len(terms) - 1
		switch op {
		case '+':
			terms = append(terms, num)
		case '-':
			terms = append(terms, -num)
		case '*':
			terms[top] *= num
		default:
			terms[top] /= num // Go truncates toward zero, as required
		}
		op, num = c, 0
	}
	result := 0
	for _, t := range terms {
		result += t
	}
	return result
}
```

Only the top of the stack is ever modified, so you could keep just the running total plus the last term instead, for O(1) space. With **parentheses** (Basic Calculator, stretch), each `(` pushes the current state and each `)` pops it back, which is the same "most recent unfinished thing" idea applied to nesting levels.

---

## 2. Nearest greater / smaller: the monotonic stack

[Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) asks, for every day, how long until a *warmer* day. It's one of four questions that come up constantly:

> For each element, find the **nearest** element to its **left/right** that is **greater/smaller**.

**The dominance argument, once more.** Scan left to right and keep the elements still *waiting* for their answer (here, the next greater one). When `x` arrives, it **is** the answer for every waiting element smaller than `x`. Waiting elements always have non-increasing values: a smaller one sitting after a larger one would already have been resolved. So the ones `x` resolves are a run at the **top** of the stack. Pop them, then push `x`. Each index is pushed once and popped at most once, so the whole scan is **O(n)**.

**A trace** of "next greater to the right" on `a = [2, 1, 5, 3, 4]`. The stack holds indices; their values are shown in brackets:

```text
i=0  a=2   stack empty: push 0                        stack: 0[2]
i=1  a=1   top 2 > 1: nothing resolves; push 1        stack: 0[2] 1[1]
i=2  a=5   pop 1 (1 < 5): answer[1] = 5
           pop 0 (2 < 5): answer[0] = 5; push 2       stack: 2[5]
i=3  a=3   5 > 3: push 3                              stack: 2[5] 3[3]
i=4  a=4   pop 3 (3 < 4): answer[3] = 4; 5 > 4: push  stack: 2[5] 4[4]
end        indices 2 and 4 never resolve: answer -1

answer = [5, 5, -1, 4, -1]
```

Notice that the values on the stack always read non-increasing from bottom to top, which is why the resolved elements are always a run at the top.

| Question | Scan | Pop while the top is … than the new element | After popping, the top is … |
| :--- | :--- | :--- | :--- |
| Next greater (to the right) | left → right | smaller | — (popped elements get the answer `i`) |
| Next smaller | left → right | greater | — |
| Previous greater (to the left) | left → right | smaller **or equal** | the previous greater, if any |
| Previous smaller | left → right | greater or equal | the previous smaller, if any |

**Strict or non-strict** ("greater" versus "greater or equal") changes the answer only when values repeat. Decide it explicitly every time; §4 shows a problem where getting it wrong double-counts.

### Worked P2 · [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/)

> In a **circular** array, return for each element the next greater element (wrapping around), or −1.

The only change from the plain next-greater scan: elements near the end must be able to "see" the beginning. **Scan twice**, using `i % n`, and push each index only during the first lap.

```go
func nextGreaterElements(nums []int) []int {
	n := len(nums)
	answer := make([]int, n)
	for i := range answer {
		answer[i] = -1
	}
	stack := []int{} // indices still waiting; their values are non-increasing
	for i := 0; i < 2*n; i++ {
		x := nums[i%n]
		for len(stack) > 0 && nums[stack[len(stack)-1]] < x {
			answer[stack[len(stack)-1]] = x
			stack = stack[:len(stack)-1]
		}
		if i < n { // the second lap only resolves; it doesn't add waiters
			stack = append(stack, i)
		}
	}
	return answer
}
```

Always **store indices** on the stack, not values. The index gives you the value *and* the position, which you need for distances, widths and contributions.

---

## 3. Areas: each bar's extent is set by its nearest smaller neighbours

### Worked P3 · [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) ★

> **Attempt first (30 minutes).** `heights[i]` is the height of a bar of width 1. Return the area of the largest rectangle that fits under the histogram. `[2, 1, 5, 6, 2, 3]` → 10 (the bars 5 and 6, height 5, width 2).

**Brute force:** for every pair `(l, r)`, the area is `min(heights[l..r]) × (r − l + 1)`: O(n²) with a running minimum. **Change what you iterate over** (Appendix C §7, move 7): instead of iterating over ranges, iterate over **which bar is the shortest in the rectangle**. If bar `i` is the shortest, the rectangle has height `heights[i]` and stretches as far as it can in both directions while the bars are at least as tall. That's up to the **previous smaller** bar on the left and the **next smaller** bar on the right:

> area(i) = `heights[i] × (nextSmaller(i) − previousSmaller(i) − 1)`. The best rectangle is the maximum over all `i`.

Both boundaries come from §2's table, and a single stack pass gives both at once. When bar `i` pops bar `j` (because `heights[i] < heights[j]`), `i` is `j`'s next smaller bar. After the pop, the new top is `j`'s previous smaller bar.

```go
func largestRectangleArea(heights []int) int {
	n, best := len(heights), 0
	stack := []int{} // indices whose heights increase from bottom to top
	for i := 0; i <= n; i++ {
		h := 0 // a virtual height-0 bar at the end flushes the stack
		if i < n {
			h = heights[i]
		}
		for len(stack) > 0 && heights[stack[len(stack)-1]] >= h {
			height := heights[stack[len(stack)-1]] // this bar is the shortest in its rectangle
			stack = stack[:len(stack)-1]
			left := -1 // nearest shorter bar on the left (or -1)
			if len(stack) > 0 {
				left = stack[len(stack)-1]
			}
			best = max(best, height*(i-left-1)) // i is the first bar on the right that isn't taller
		}
		stack = append(stack, i)
	}
	return best
}
```

**The trace** on `[2, 1, 5, 6, 2, 3]` (the stack holds indices; a pop computes the rectangle for the popped bar):

```text
i  h   pops                                                         stack after   best
0  2   —                                                            [0]           0
1  1   bar 0 (h 2): left = −1, width = 1 − (−1) − 1 = 1, area 2      [1]           2
2  5   —                                                            [1, 2]        2
3  6   —                                                            [1, 2, 3]     2
4  2   bar 3 (h 6): left = 2, width = 1, area 6                      [1, 4]        6
       bar 2 (h 5): left = 1, width = 4 − 1 − 1 = 2, area 10                       10
5  3   —                                                            [1, 4, 5]     10
6  0   bar 5 (h 3): left = 4, width 1, area 3   (virtual bar flushes)
       bar 4 (h 2): left = 1, width 4, area 8
       bar 1 (h 1): left = −1, width 6, area 6                       [6]           10
```

Each pop happens at the first bar to the right that is *not taller* (i), and the new stack top is the nearest *shorter* bar to the left. So the popped bar's rectangle is exactly `(left, i)`, both ends exclusive.

**Equal heights.** The loop pops on `>=`, so a bar is popped by an *equal* bar to its right, and its computed width stops short. That's harmless: the **last** bar in a run of equal heights is popped by a genuinely shorter bar (or the virtual 0), and it computes the full width. The maximum is still found. The general lesson: **with duplicates, make sure that at least one representative computes the true answer and that no one computes something too large.**

Maximal Rectangle (practice) applies this row by row to a binary matrix: each row turns into a histogram of how many consecutive 1s stand above each cell.

---

## 4. Contribution: summing over every subarray without listing them

### Worked P4 · [Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/)

> Return the sum of `min(subarray)` over **all** contiguous subarrays, modulo 10⁹ + 7. (`n ≤ 3·10⁴`.)

There are about n²/2 subarrays. Even with a running minimum that's O(n²), roughly 4.5·10⁸. **Turn the sum around** (the per-element counting of Ch 2 §5): instead of "for each subarray, its minimum", ask **"for each element, in how many subarrays is it the minimum?"**. Then

> answer = Σ over i of `arr[i] × (number of subarrays whose minimum is arr[i])`.

Element `i` is the minimum of exactly those subarrays that contain `i` and stay strictly between its nearest smaller neighbours: `left[i] < l ≤ i ≤ r < right[i]`. That's `(i − left[i]) × (right[i] − i)` choices of `(l, r)`.

**The duplicate trap.** With `[2, 2]`, the subarray `[2, 2]` has two minimum positions. If both boundaries are "strictly smaller", *both* elements claim it and it's counted twice. **Break ties asymmetrically:** `left` = previous element **< arr[i]**, `right` = next element **≤ arr[i]**. Then element `i` claims exactly the subarrays in which it is the **rightmost** minimum. Every subarray has exactly one rightmost minimum, so every subarray is counted exactly once. ✓

```go
func sumSubarrayMins(arr []int) int {
	const mod = 1_000_000_007
	n := len(arr)
	left, right := make([]int, n), make([]int, n)
	stack := []int{}
	for i := 0; i < n; i++ { // left[i]: previous index with value < arr[i], else -1
		for len(stack) > 0 && arr[stack[len(stack)-1]] >= arr[i] {
			stack = stack[:len(stack)-1]
		}
		left[i] = -1
		if len(stack) > 0 {
			left[i] = stack[len(stack)-1]
		}
		stack = append(stack, i)
	}
	stack = stack[:0]
	for i := n - 1; i >= 0; i-- { // right[i]: next index with value <= arr[i], else n
		for len(stack) > 0 && arr[stack[len(stack)-1]] > arr[i] {
			stack = stack[:len(stack)-1]
		}
		right[i] = n
		if len(stack) > 0 {
			right[i] = stack[len(stack)-1]
		}
		stack = append(stack, i)
	}
	total := 0
	for i, x := range arr {
		subarrays := (i - left[i]) * (right[i] - i) // those where arr[i] is the rightmost minimum
		total = (total + subarrays%mod*x) % mod
	}
	return total
}
```

**This technique is called contribution counting**, and it's one of the highest-value ideas for hard problems. *Sum of something over all subarrays* (or all pairs, or all subsets) becomes *the sum over elements of (value × how many structures it's responsible for)*. Sum of Subarray Ranges (practice) is this for max − min. Ch 37 returns to it with strings.

---

## 5. Sliding window maximum: the monotonic deque

### Worked P5 · [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)

> Return the maximum of every window of length k. (`n ≤ 10⁵`.)

Rescanning each window is O(nk). The window's maximum isn't O(1) to maintain with a sum-style update (Ch 11 §8), because removing the maximum means you have to *find* the next one. **Dominance:** when a new element `x` enters, every older element that is `≤ x` can **never** be a window maximum again. `x` is at least as large, *and* it stays in the window longer. So keep only the undominated elements, in index order. Their values then strictly decrease, so the front is the maximum.

The difference from §2: elements also leave from the **front** when they fall out of the window. Removal at both ends needs a **deque**.

```go
func maxSlidingWindow(nums []int, k int) []int {
	result := []int{}
	deque := []int{} // indices, front to back, with strictly decreasing values
	for i, x := range nums {
		for len(deque) > 0 && nums[deque[len(deque)-1]] <= x { // dominated by nums[i]: discard
			deque = deque[:len(deque)-1]
		}
		deque = append(deque, i)
		if deque[0] <= i-k { // the front has left the window
			deque = deque[1:]
		}
		if i >= k-1 { // the front is the maximum
			result = append(result, nums[deque[0]])
		}
	}
	return result
}
```

**Invariant:** the deque holds, in index order, exactly the elements of the current window that have no larger-or-equal element after them in the window. The largest of these is the first. Each index enters and leaves at most once: **O(n)**.

**Where the deque idea goes next:** with prefix sums, it solves *Shortest Subarray with Sum at Least K* even with negative numbers (stretch; the case Ch 11's window couldn't handle). In DP, it speeds up transitions of the form "best of the last k states" (Ch 33).

---

## 6. Greedy with a stack: the smallest result in lexicographic order

### Worked P6 · [Remove K Digits](https://leetcode.com/problems/remove-k-digits/)

> Remove exactly `k` digits from the number string `num` so that the result is as small as possible. Return it without leading zeros (`"0"` if empty). `num = "1432219", k = 3` → `"1219"`.

**Removing one digit.** The leftmost digits matter most. Scan from the left: as long as the digits are non-decreasing, removing any of them would pull a larger-or-equal digit forward, which doesn't help. At the **first place where a digit is greater than the one after it** (a "peak"), removing that digit makes the number smaller at the earliest possible position. *Exchange argument:* any other single removal leaves that larger digit in place, at or before a position where this removal has a smaller digit. If there's no peak (the digits are non-decreasing), remove the last digit.

**Removing k digits** means applying that rule k times (the greedy stays optimal at each step), and a stack does all k applications in one left-to-right pass. When a smaller digit arrives, pop the larger digits before it while removals remain.

```go
func removeKdigits(num string, k int) string {
	kept := []byte{} // used as a stack of kept digits
	for i := 0; i < len(num); i++ {
		for k > 0 && len(kept) > 0 && kept[len(kept)-1] > num[i] {
			kept = kept[:len(kept)-1] // a larger digit just before a smaller one: remove it
			k--
		}
		kept = append(kept, num[i])
	}
	kept = kept[:len(kept)-k]                     // leftover removals: kept is non-decreasing, so cut the tail
	result := strings.TrimLeft(string(kept), "0") // strip leading zeros
	if result == "" {
		return "0"
	}
	return result
}
```

The same stack-greedy shape solves Remove Duplicate Letters (practice). The extra rule there: only pop a letter if it **appears again later**, otherwise you'd lose it entirely.

---

## 7. Where stack techniques break

| Situation | Why | Instead |
| :--- | :--- | :--- |
| Queries for an **arbitrary** range's min/max (not nearest, not a sliding window) | The stack only answers "nearest" questions in scan order | Sparse table, segment tree (Ch 34) |
| A window whose left end can move **backwards**, or jump around | The deque relies on both ends moving forward | Ordered multiset (Ch 15), segment tree (Ch 34) |
| The **k-th** nearest greater, or a count of the greater elements to the right | Popped elements are gone forever | Ordered structures / a Fenwick tree (Ch 34) |
| The window **median** | Not decided by dominance | Two heaps with lazy deletion (Ch 15) |
| Contribution counting with **ties** | Both tied elements claim the same subarray | Asymmetric strictness (§4) |

---

## 8. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| Next greater in another array (Next Greater Element I) | Run §2 on the second array; map value → answer |
| Number of people each person can see (Number of Visible People in a Queue) | A decreasing stack, scanning from the right (Mixed Set II) |
| Furthest `j > i` with `a[j] ≥ a[i]` (Maximum Width Ramp) | A decreasing stack of candidates, then a scan from the right (Mixed Set II) |
| Window minimum | The mirror deque (pop while `≥`) |
| Sum of subarray *maximums* | Mirror the comparisons in §4 |

---

## 9. Recognition

**Signals:**
* Matching, nesting, undo, "the most recent unfinished …" → a **stack**.
* "For each element, the **nearest / next / previous greater or smaller**", "how many days until …", "span", "visible", "the first element that blocks …" → a **monotonic stack**.
* An area or width **limited by the minimum** of a range (histograms, rectangles) → nearest-smaller boundaries.
* "**Sum over all subarrays** of min / max / range" → **contribution**, with boundaries from a monotonic stack.
* The maximum or minimum of **every window** of fixed size → a **monotonic deque**.
* "The **smallest number / lexicographically smallest string** after removing …" → a **greedy stack**.

**False friends:**
* "Maximum of an arbitrary range, many queries": that needs a range structure (Ch 34).
* "k-th largest in a window": heaps or ordered sets (Ch 15).

---

## 10. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Pushing values instead of indices | Push indices; read values through them |
| Inconsistent strictness with duplicates | Choose `<` versus `≤` deliberately; use asymmetric strictness for contributions |
| Forgetting the elements left on the stack at the end | A sentinel (the height-0 bar), or a final flush loop |
| The deque front isn't expired | `if (deque[head] <= i − k) head++` before reading the front |
| Popping an empty stack | Check `size > 0` (or `!isEmpty()`) inside every `while` |
| Area or contribution overflow | 64-bit products (Go's `int` is); reduce modulo where required |
| Peeking or popping an empty stack | Test `len(stack) > 0` first in every loop condition |

---

## 11. Practice

1. **[Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/)** *(Easy; amortised O(1))*
2. **[Min Stack](https://leetcode.com/problems/min-stack/)** *(Medium)*
3. **[Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/)** *(Medium)*
4. **[Asteroid Collision](https://leetcode.com/problems/asteroid-collision/)** *(Medium)*
5. **[Online Stock Span](https://leetcode.com/problems/online-stock-span/)** *(Medium)*
6. **[Decode String](https://leetcode.com/problems/decode-string/)** *(Medium)*
7. **[Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/)** *(Medium)*
8. **[132 Pattern](https://leetcode.com/problems/132-pattern/)** *(Medium)*
9. **[Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/)** *(Medium)*
10. **[Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/)** *(Hard)*

**Stretch:** **[Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)** *(Hard)* · **[Basic Calculator](https://leetcode.com/problems/basic-calculator/)** *(Hard)* · **[Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/)** *(Hard)*

<details><summary>Nudges</summary>

1. Queue via Stacks: an "in" stack and an "out" stack. Move everything from in to out only when out is empty. Why is each element moved at most once?
2. Min Stack: keep a second stack holding the minimum *at each depth*.
3. RPN: numbers push; an operator pops two (careful with the order for `−` and `/`) and pushes the result.
4. Asteroids: a stack of survivors. A left-moving asteroid fights the right-moving tops until one side is destroyed.
5. Stock Span: the previous *greater* price (§2), with the stack kept across calls. Store (price, span) pairs.
6. Decode String: on `[`, push the current string and the repeat count; on `]`, pop and repeat.
7. Subarray Ranges: Σ max − Σ min, each by contribution (§4).
8. 132: scan from the right, keeping a decreasing stack. Values popped become candidates for the "2"; you need some earlier element smaller than the best such candidate.
9. Duplicate Letters: like Remove K Digits, but pop a letter only if it appears later, and skip letters that are already in the stack.
10. Maximal Rectangle: build a histogram for each row (the run of 1s above each cell) and run P3 on it.
11. Stretch, Shortest Subarray ≥ K: over prefix sums `P`, keep a deque of increasing `P` values. Pop from the front while `P[i] − P[front] ≥ k` (recording an answer); pop from the back while `P[back] ≥ P[i]` (dominated).
12. Stretch, Basic Calculator: a stack of the signs in effect at each nesting level.
13. Stretch, Longest Valid: keep a stack of indices, with the index of the last unmatched `)` at the bottom as the base.
</details>

<details><summary>Key</summary>

Queue via Stacks → P0 (amortised transfer) · Min Stack → auxiliary stack of minimums · RPN → P1 · Asteroids → stack simulation · Stock Span → P2 (previous greater) · Decode String → P1 nested · Subarray Ranges → P4 for both max and min · 132 → P2 scanning from the right · Remove Duplicate Letters → P6 + last-occurrence guard · Maximal Rectangle → P3 per row · Shortest Subarray ≥ K → P5 over prefix sums · Basic Calculator → P1 with a sign stack · Longest Valid → P1 with an index stack
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Implement Queue using Stacks</summary>

**Idea.** Two stacks: `in` takes every push, and `out` serves pops and peeks. Pouring `in` into `out` reverses the order, so the oldest element ends up on top of `out`. Pour **only when `out` is empty**: then each element is moved at most once in its life, which makes every operation amortised O(1).

```go
type MyQueue struct {
	in  []int // new elements are pushed here
	out []int // the queue's front is on top here
}

func Constructor() MyQueue { return MyQueue{} }

func (q *MyQueue) Push(x int) { q.in = append(q.in, x) }

func (q *MyQueue) Pop() int {
	front := q.Peek()
	q.out = q.out[:len(q.out)-1]
	return front
}

func (q *MyQueue) Peek() int {
	q.refillOut()
	return q.out[len(q.out)-1]
}

func (q *MyQueue) Empty() bool { return len(q.in) == 0 && len(q.out) == 0 }

// Only when out is empty: pour all of in into it, which reverses the order (the oldest ends on top).
func (q *MyQueue) refillOut() {
	if len(q.out) > 0 {
		return
	}
	for len(q.in) > 0 {
		q.out = append(q.out, q.in[len(q.in)-1])
		q.in = q.in[:len(q.in)-1]
	}
}
```

**Complexity:** amortised O(1) per operation (each element is pushed twice and popped twice in total), O(n) space.

**Trap:** Pouring while `out` still has elements puts newer elements on top of older ones and breaks the FIFO order. Test push 1, push 2, pop, push 3, pop, pop: the answers must be 1, 2, 3.

</details>

<details><summary>Solution 2 · Min Stack</summary>

**Idea.** Next to the stack of values, keep a second stack of the same height: entry `d` holds the minimum of the bottom `d + 1` values. A push adds `min(val, current minimum)`, and a pop removes one entry from both. The minimum at each depth never changes while that depth exists, so `getMin` is just a peek.

```go
type MinStack struct {
	values []int
	mins   []int // same depth as values; top = minimum of everything below
}

func Constructor() MinStack { return MinStack{} }

func (s *MinStack) Push(val int) {
	smallest := val
	if len(s.mins) > 0 {
		smallest = min(val, s.GetMin())
	}
	s.values = append(s.values, val)
	s.mins = append(s.mins, smallest) // the minimum at this depth
}

func (s *MinStack) Pop() {
	s.values = s.values[:len(s.values)-1]
	s.mins = s.mins[:len(s.mins)-1] // the minimum goes back to what it was one level down
}

func (s *MinStack) Top() int { return s.values[len(s.values)-1] }

func (s *MinStack) GetMin() int { return s.mins[len(s.mins)-1] }
```

**Complexity:** O(1) for every operation, O(n) extra space.

**Trap:** A common space-saving variant pushes onto `mins` only when `val < min`. It breaks with duplicates: push 0, 0, then pop once, and the minimum is lost. Pushing at every depth (as here) avoids that. Test with very negative values and repeated minimums.

</details>

<details><summary>Solution 3 · Evaluate Reverse Polish Notation</summary>

**Idea.** P1's stack, at its simplest. A number is pushed. An operator pops its two operands, applies itself, and pushes the result. The top of the stack is the **second** operand, so pop `b` first, then `a`, and compute `a op b`.

```go
func evalRPN(tokens []string) int {
	stack := []int{}
	for _, t := range tokens {
		if t != "+" && t != "-" && t != "*" && t != "/" {
			v, _ := strconv.Atoi(t) // a number, possibly negative like "-11"
			stack = append(stack, v)
			continue
		}
		n := len(stack)
		a, b := stack[n-2], stack[n-1] // the top is the SECOND operand
		stack = stack[:n-1]            // two operands out, one result in (over a's slot)
		switch t {
		case "+":
			stack[n-2] = a + b
		case "-":
			stack[n-2] = a - b
		case "*":
			stack[n-2] = a * b
		default:
			stack[n-2] = a / b // Go truncates toward zero, as required
		}
	}
	return stack[0]
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** The operand order: `"3","5","-"` is `3 − 5 = −2`, not `2`. And `"-11"` is a number, not an operator, so don't test `t[0] == '-'`. Comparing the whole string handles it. Division truncates toward zero in Go, which is what the problem wants.

</details>

<details><summary>Solution 4 · Asteroid Collision</summary>

**Idea.** A stack of survivors, scanned left to right. Only a right-mover followed by a left-mover can meet, so a new left-mover fights the right-moving tops of the stack one by one: it destroys smaller ones, dies against larger ones, and both die on a tie. Whatever survives is pushed.

```go
func asteroidCollision(asteroids []int) []int {
	stack := []int{} // the survivors so far, left to right
	for _, a := range asteroids {
		alive := true
		// Only a right-mover (top > 0) followed by a left-mover (a < 0) can meet.
		for alive && a < 0 && len(stack) > 0 && stack[len(stack)-1] > 0 {
			top := stack[len(stack)-1]
			if top <= -a { // top explodes
				stack = stack[:len(stack)-1]
			}
			if top >= -a { // a explodes (equal sizes: both do)
				alive = false
			}
		}
		if alive {
			stack = append(stack, a)
		}
	}
	return stack
}
```

**Complexity:** O(n) time (each asteroid is pushed and popped at most once), O(n) space.

**Trap:** A left-mover on top of the stack, or a right-mover arriving, never collides: `[-2, -1, 1, 2]` stays as it is. The equal-size case must pop the top **and** stop the newcomer. Test `[8, -8]` → `[]`.

</details>

<details><summary>Solution 5 · Online Stock Span</summary>

**Idea.** The span ends at the previous **greater** price (§2's "previous greater" row), so pop every day whose price is `≤` today's. Store `{price, span}` pairs: a popped day brings along its own span, because those days were all `≤` its price and so `≤` today's too. The stack lives across calls.

```go
type day struct{ price, span int }

type StockSpanner struct {
	stack []day // prices strictly fall from bottom to top
}

func Constructor() StockSpanner { return StockSpanner{} }

func (s *StockSpanner) Next(price int) int {
	span := 1 // today itself
	for len(s.stack) > 0 && s.stack[len(s.stack)-1].price <= price {
		span += s.stack[len(s.stack)-1].span // that day, and every day it covered, is <= price too
		s.stack = s.stack[:len(s.stack)-1]
	}
	s.stack = append(s.stack, day{price, span}) // the entry below it is the previous greater day
	return span
}
```

**Complexity:** amortised O(1) per call (each day is pushed once and popped at most once), O(n) space.

**Trap:** Pop on `<=`, not `<`: an equal price is part of the span. Check the sample `100, 80, 60, 70, 60, 75, 85` → `1, 1, 1, 2, 1, 4, 6`.

</details>

<details><summary>Solution 6 · Decode String</summary>

**Idea.** P1's "most recent unfinished thing" is the innermost open `[`. On `[`, save the text built so far and the repeat count on two stacks, and start a fresh level. On `]`, the level is finished: pop the outer text and append the inner text repeated `count` times.

```go
func decodeString(s string) string {
	type level struct {
		before []byte // the text built before this '['
		count  int    // the repeat count of this '['
	}
	open := []level{}
	cur := []byte{} // the text of the innermost open level
	k := 0
	for i := 0; i < len(s); i++ {
		switch c := s[i]; {
		case c >= '0' && c <= '9':
			k = k*10 + int(c-'0') // counts can have several digits: "10[a]"
		case c == '[':
			open = append(open, level{cur, k}) // save this level, start a fresh one
			cur, k = []byte{}, 0
		case c == ']':
			top := open[len(open)-1]
			open = open[:len(open)-1]
			cur = append(top.before, bytes.Repeat(cur, top.count)...) // cur was the level just closed
		default:
			cur = append(cur, c)
		}
	}
	return string(cur)
}
```

**Complexity:** O(length of the output) time and space.

**Trap:** Counts can have more than one digit (`"10[a]"`), so build `k` digit by digit and reset it after `[`. Test nesting (`"3[a2[c]]"` → `"accaccacc"`) and text after the last `]` (`"2[abc]3[cd]ef"`).

</details>

<details><summary>Solution 7 · Sum of Subarray Ranges</summary>

**Idea.** The sum of `max − min` over all subarrays is (Σ of maxima) − (Σ of minima), and each sum is P4's contribution counting. To get the maxima without writing a mirrored copy, negate the array: the maximum of a subarray is minus the minimum of the negated subarray.

```go
func subArrayRanges(nums []int) int64 {
	negated := make([]int, len(nums))
	for i, x := range nums {
		negated[i] = -x
	}
	sumOfMaxes := -sumOfMins(negated) // max(subarray) = -min(negated subarray)
	return int64(sumOfMaxes - sumOfMins(nums))
}

// P4 without the modulo: each element times the number of subarrays where it is the rightmost minimum.
func sumOfMins(arr []int) int {
	n := len(arr)
	left, right := make([]int, n), make([]int, n)
	stack := []int{}
	for i := 0; i < n; i++ { // left[i]: previous index with value < arr[i], else -1
		for len(stack) > 0 && arr[stack[len(stack)-1]] >= arr[i] {
			stack = stack[:len(stack)-1]
		}
		left[i] = -1
		if len(stack) > 0 {
			left[i] = stack[len(stack)-1]
		}
		stack = append(stack, i)
	}
	stack = stack[:0]
	for i := n - 1; i >= 0; i-- { // right[i]: next index with value <= arr[i], else n
		for len(stack) > 0 && arr[stack[len(stack)-1]] > arr[i] {
			stack = stack[:len(stack)-1]
		}
		right[i] = n
		if len(stack) > 0 {
			right[i] = stack[len(stack)-1]
		}
		stack = append(stack, i)
	}
	total := 0
	for i, x := range arr {
		total += (i - left[i]) * (right[i] - i) * x
	}
	return total
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** The total can reach about 5·10⁵ subarrays × 2·10⁹ ≈ 10¹⁵, past 32 bits, which is why the signature returns an `int64`. The asymmetric `<` / `≤` from P4 is still needed: with `[1, 3, 3]` the answer is 4, and strict comparisons on both sides count the tied 3s twice.

</details>

<details><summary>Solution 8 · 132 Pattern</summary>

**Idea.** Scan from the right with a stack of values. When `nums[i]` pops smaller values, `nums[i]` is a "3" for each of them, so they are candidates for the "2"; keep the largest such candidate in `two`. Any later (further left) element below `two` is the "1". The values popped last are the largest ones popped, so `two` only grows.

```go
func find132pattern(nums []int) bool {
	stack := []int{}   // values to the right of i; non-increasing from bottom to top
	two := math.MinInt // the best "2" so far: a value with a bigger "3" to its left
	for i := len(nums) - 1; i >= 0; i-- {
		if nums[i] < two { // nums[i] is the "1"
			return true
		}
		for len(stack) > 0 && stack[len(stack)-1] < nums[i] {
			two = stack[len(stack)-1] // nums[i] is a "3" for every value it pops
			stack = stack[:len(stack)-1]
		}
		stack = append(stack, nums[i])
	}
	return false
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** Check `nums[i] < two` **before** popping, and pop only values strictly less than `nums[i]` (an equal value can't be both the 3 and the 2). Test `[1, 1, 1]` → false and `[-1, 3, 2, 0]` → true.

</details>

<details><summary>Solution 9 · Remove Duplicate Letters</summary>

**Idea.** P6's greedy stack, with two extra rules. A letter already in the stack is skipped: it already sits at an earlier, better place. And a larger letter on top is popped only if it **appears again later** (its last index is after `i`); otherwise popping it would lose it for good.

```go
func removeDuplicateLetters(s string) string {
	var last [26]int // the last index of each letter
	for i := 0; i < len(s); i++ {
		last[s[i]-'a'] = i
	}
	var inStack [26]bool
	stack := []byte{} // the answer being built, used as a stack
	for i := 0; i < len(s); i++ {
		c := s[i]
		if inStack[c-'a'] { // already kept, at a better (earlier) place
			continue
		}
		for len(stack) > 0 {
			top := stack[len(stack)-1]
			if top < c || last[top-'a'] < i { // keep top: it's smaller, or it never comes back
				break
			}
			stack = stack[:len(stack)-1] // a larger letter that appears again later: drop it
			inStack[top-'a'] = false
		}
		stack = append(stack, c)
		inStack[c-'a'] = true
	}
	return string(stack)
}
```

**Complexity:** O(n) time, O(1) extra space (26 letters).

**Trap:** When you pop a letter, clear its `inStack` flag, or its later copy will be skipped and the letter disappears. Test `"cbacdcbc"` → `"acdb"`.

</details>

<details><summary>Solution 10 · Maximal Rectangle</summary>

**Idea.** Treat each row as the floor of a histogram. `heights[c]` is the number of consecutive `'1'`s ending at that row in column `c`: one more than the row above if the cell is `'1'`, else 0. The best rectangle whose bottom edge is on this row is P3 on `heights`, so run P3 once per row.

```go
func maximalRectangle(matrix [][]byte) int {
	heights := make([]int, len(matrix[0])) // heights[c] = the run of '1's ending at this row in column c
	best := 0
	for _, row := range matrix {
		for c, cell := range row {
			if cell == '1' {
				heights[c]++
			} else { // a '0' resets it
				heights[c] = 0
			}
		}
		best = max(best, largestRectangleArea(heights))
	}
	return best
}

// P3, unchanged.
func largestRectangleArea(heights []int) int {
	n, best := len(heights), 0
	stack := []int{} // indices whose heights increase from bottom to top
	for i := 0; i <= n; i++ {
		h := 0 // a virtual height-0 bar at the end flushes the stack
		if i < n {
			h = heights[i]
		}
		for len(stack) > 0 && heights[stack[len(stack)-1]] >= h {
			height := heights[stack[len(stack)-1]] // this bar is the shortest in its rectangle
			stack = stack[:len(stack)-1]
			left := -1
			if len(stack) > 0 {
				left = stack[len(stack)-1]
			}
			best = max(best, height*(i-left-1))
		}
		stack = append(stack, i)
	}
	return best
}
```

**Complexity:** O(rows · cols) time, O(cols) space.

**Trap:** The cells are the characters `'1'` and `'0'`, not the numbers 1 and 0. A `'0'` must **reset** the height to 0, not just skip adding. Test a single `"0"` and a single `"1"`.

</details>

<details><summary>Solution Stretch 1 · Shortest Subarray with Sum at Least K</summary>

**Idea.** A subarray sum is `prefix[i] − prefix[j]`, so for each end `i` you want the latest start `j` with `prefix[j] ≤ prefix[i] − k`. Keep a deque of start indices with increasing prefix values. From the **front**, pop every start that already works with `i`: a later end would only make it longer. From the **back**, pop starts whose prefix is `≥ prefix[i]`: `i` is a later start with a smaller-or-equal prefix, so it is always at least as good.

```go
func shortestSubarray(nums []int, k int) int {
	n := len(nums)
	prefix := make([]int, n+1) // prefix[i] = nums[0] + ... + nums[i-1]
	for i, x := range nums {
		prefix[i+1] = prefix[i] + x
	}
	deque := []int{} // indices into prefix, with increasing prefix values
	best := math.MaxInt
	for i, p := range prefix {
		for len(deque) > 0 && p-prefix[deque[0]] >= k {
			best = min(best, i-deque[0]) // the shortest good subarray starting at the front;
			deque = deque[1:]            // a later i would only be longer, so the front is done
		}
		for len(deque) > 0 && prefix[deque[len(deque)-1]] >= p {
			deque = deque[:len(deque)-1] // dominated: i starts later with a smaller-or-equal prefix
		}
		deque = append(deque, i)
	}
	if best == math.MaxInt {
		return -1
	}
	return best
}
```

**Complexity:** O(n) time (each index enters and leaves the deque once), O(n) space.

**Trap:** With negative numbers the Ch 11 sliding window fails, which is why the deque is needed. Test `[2, -1, 2]` with `k = 3` → 3 and `[1, 2]` with `k = 4` → −1.

</details>

<details><summary>Solution Stretch 2 · Basic Calculator</summary>

**Idea.** With only `+` and `−`, every number is just added with a sign, and that sign is the product of the signs of all the brackets around it. Keep a stack of the sign in effect at each open bracket. A `+` or `−` sets the next number's sign from the top of that stack; `(` pushes the current sign, and `)` pops it.

```go
func calculate(s string) int {
	signs := []int{1}            // the sign in effect at each open bracket level; outside every bracket: +
	result, num, sign := 0, 0, 1 // sign = the sign the number being read will get
	for i := 0; i < len(s); i++ {
		c := s[i]
		if c >= '0' && c <= '9' {
			num = num*10 + int(c-'0')
			continue
		}
		result += sign * num // any number before c has ended
		num = 0
		switch c {
		case '+':
			sign = signs[len(signs)-1]
		case '-':
			sign = -signs[len(signs)-1] // a minus flips whatever sign this level already has
		case '(':
			signs = append(signs, sign) // everything inside gets the sign that came before '('
		case ')':
			signs = signs[:len(signs)-1]
		}
	}
	return result + sign*num // the last number
}
```

**Complexity:** O(n) time, O(depth) space.

**Trap:** A minus right before a bracket flips everything inside: `"-(2+3)"` is −5, and `"1-(-2)"` is 3. The last number has no operator after it, so add it after the loop. Spaces must not break a number (`" 2-1 + 2 "` → 3).

</details>

<details><summary>Solution Stretch 3 · Longest Valid Parentheses</summary>

**Idea.** A stack of indices with a **base** at the bottom: the index just before the current valid run (−1 at the start). `(` pushes its index. `)` pops; if the stack is now empty, this `)` is unmatched and becomes the new base; otherwise the valid run ends at `i` and starts just after the new top, so its length is `i − top`.

```go
func longestValidParentheses(s string) int {
	stack := []int{-1} // a base (the index just before the current valid run), then unmatched '(' above it
	best := 0
	for i := 0; i < len(s); i++ {
		if s[i] == '(' {
			stack = append(stack, i)
			continue
		}
		stack = stack[:len(stack)-1] // match the most recent '(' (or remove the base)
		if len(stack) == 0 {
			stack = append(stack, i) // an unmatched ')': it becomes the new base
		} else {
			best = max(best, i-stack[len(stack)-1]) // valid from just after the new top to i
		}
	}
	return best
}
```

**Complexity:** O(n) time, O(n) space.

**Trap:** Without the base, a run like `"()(())"` would be measured in pieces. The length is `i − top`, using the top **after** popping. Test `")()())"` → 4, `"(()"` → 2 and the empty string → 0.

</details>

---

## 12. Self-test

<details><summary>1. Why is a monotonic-stack scan O(n) even though one step can pop many elements?</summary>

Each index is pushed once and popped at most once, so the total number of pops over the whole scan is at most n (Ch 2 §3).
</details>

<details><summary>2. In the histogram, why is the rectangle for bar i bounded by its previous and next smaller bars?</summary>

If bar i is the shortest bar in the rectangle, the rectangle can extend over every bar at least as tall as it, and it must stop at the first strictly shorter bar on each side.
</details>

<details><summary>3. Why does Sum of Subarray Minimums use "< on the left, ≤ on the right"?</summary>

So that each subarray is credited to exactly one element: its rightmost minimum. With strict comparisons on both sides, tied minimums would each claim the subarray.
</details>

<details><summary>4. In the sliding window maximum, why can an element be discarded as soon as a larger-or-equal element arrives?</summary>

The newcomer is at least as large and leaves the window later, so in every future window containing the old element, the newcomer is there too and is at least as big.
</details>

<details><summary>5. Why must leftover removals in Remove K Digits come from the end?</summary>

After the pass, the kept digits are non-decreasing, so there's no peak left, and by the one-removal rule the best single removal is the last digit. Repeating that k times removes the tail.
</details>

---

## 13. Exit gate

Move on when you can:

* build an array stack and a circular queue from scratch, and say why `size` beats a separate tail index;
* fill in §2's four-row table (scan direction, pop condition, strictness) without notes;
* write Largest Rectangle in Histogram, Sum of Subarray Minimums and Sliding Window Maximum from blank files, each in under 12 minutes, and explain how each handles duplicates;
* explain the dominance argument behind each monotonic structure in one sentence;
* solve 8 of the 10 practice problems.
