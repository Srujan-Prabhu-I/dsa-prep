# Chapter 6 — Recursion & Backtracking

> **Part I** · Prerequisites: Ch 1–5
> **Problems:** 9 worked (1 ★) · 10 practice · 3 stretch

Recursion is the first idea in this book that people often "understand" by watching, and then can't produce on a blank page. The reason is almost always the same: they try to *trace* the recursion in their head, every call and every return, and drown. This chapter teaches the other way, the one that scales. You **state what a function promises**, check the smallest cases, and **trust the promise** for the smaller calls. That's mathematical induction, and once it clicks, recursion stops being mysterious.

Then we use recursion to **search**: try every possibility, but abandon a branch the moment it can't succeed. That's *backtracking*. It's how you solve "return all …" problems, puzzles like N-Queens and Sudoku, and every problem where n is small enough that trying everything is the intended answer.

Recursion is also the foundation for most of what follows: merge sort (Ch 9), linked lists (Ch 13), every tree chapter (Ch 19–20), depth-first search (Ch 21) and dynamic programming (Ch 27).

---

## 0. From zero: what happens when a function calls itself

### 0.1 Two parts, always

A recursive function solves a problem by solving **smaller versions of the same problem**. Every correct one has exactly two parts:

* **A base case:** an input small enough to answer directly, with no further calls.
* **A recursive case:** an answer built from the answers to one or more *strictly smaller* inputs.

```go
// The sum of a[i:]: everything from index i to the end.
func sumFrom(a []int, i int) int {
	if i == len(a) { // base case: an empty range sums to 0
		return 0
	}
	return a[i] + sumFrom(a, i+1) // recursive case: first element + sum of the rest
}
```

"Strictly smaller" is what guarantees the recursion **stops**. Here `i` grows by one each call and stops at `len(a)`. A recursive case that doesn't shrink the input, or a missing base case, recurses until the stack overflows.

### 0.2 The call stack

Each call gets its own **frame**: its own copy of the parameters and local variables, plus a note of where to resume when it returns. Frames pile up on the **call stack** and come off in reverse order. For `sumFrom({4, 7, 1}, 0)`:

```text
call sumFrom(a, 0)                         stack: [i=0]
  call sumFrom(a, 1)                       stack: [i=0][i=1]
    call sumFrom(a, 2)                     stack: [i=0][i=1][i=2]
      call sumFrom(a, 3) → base case: 0    stack: [i=0][i=1][i=2][i=3]
    sumFrom(a, 2) returns 1 + 0 = 1        stack: [i=0][i=1][i=2]
  sumFrom(a, 1) returns 7 + 1 = 8          stack: [i=0][i=1]
sumFrom(a, 0) returns 4 + 8 = 12           stack: [i=0]
```

Two consequences:
* **Depth costs memory.** n nested calls use O(n) stack space, even if nothing else is allocated. Go's stack grows on demand up to 1 GB, so a recursion 10⁵ or 10⁶ calls deep is fine (Ch 3 §16). In Java or Python the same recursion can crash with a stack overflow, while a loop wouldn't.
* **Each frame's variables are private.** That's why recursion is a natural fit for problems where every branch needs its own state.

### 0.3 The recursion tree, and how it can explode

When a call makes **more than one** recursive call, the calls form a tree (Ch 2 §4). The total work is the number of nodes in that tree times the work per node.

### Worked R0a · [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/)

> `F(0) = 0`, `F(1) = 1`, `F(n) = F(n − 1) + F(n − 2)`. Return `F(n)` for `n ≤ 30`.

The definition translates directly:

```go
func fib(n int) int {
	if n <= 1 { // base cases F(0) = 0, F(1) = 1
		return n
	}
	return fib(n-1) + fib(n-2)
}
```

It's correct, but look at the tree for `fib(5)`:

```text
                     fib(5)
              /                \
          fib(4)              fib(3)
         /      \            /      \
     fib(3)    fib(2)    fib(2)    fib(1)
     /   \      /  \      /  \
 fib(2) fib(1) ...   ...  ...
```

`fib(3)` is computed twice and `fib(2)` three times. The number of calls grows like 1.6ⁿ: computing `fib(30)` makes 2 692 537 calls to find a number we could build in 30 steps. The waste is **the same subproblem solved again and again**, a bottleneck called **overlapping subproblems**. Two fixes:

* **Remember each answer the first time it's computed** (*memoisation*), so every `fib(k)` is computed once: O(n). That's the doorway to dynamic programming, Ch 27.
* **Build upwards with a loop**, keeping only the last two values:

```go
func fib(n int) int {
	if n == 0 {
		return 0
	}
	prev, cur := 0, 1 // F(i - 1) and F(i), starting at i = 1
	for i := 2; i <= n; i++ {
		prev, cur = cur, prev+cur
	}
	return cur
}
```

**The lesson:** recursion is a way of *thinking*, and it doesn't have to be the way of *running*. When the tree repeats work, fix it.

### Worked R0b *(custom)* · Tower of Hanoi

> Three pegs. `n` disks of different sizes sit on peg A, largest at the bottom. Move them all to peg C. Rules: move one disk at a time, and never put a larger disk on a smaller one. Output the moves.

Trying to simulate this in your head fails quickly. Instead, think about **the largest disk**. It has to move from A to C at some point. At that moment, the other n − 1 disks can't be on A (they'd be on top of it) or on C (it's landing there), so they must all be on B. So the solution *must* look like this:

1. move the top n − 1 disks from A to B (using C as the spare);
2. move the largest disk from A to C;
3. move the n − 1 disks from B to C (using A as the spare).

Steps 1 and 3 are the **same problem with n − 1 disks**. We don't need to know how they work, only that a function exists that does them:

```go
// Moves n disks from peg `from` to peg `to`, using `via` as the spare. Returns the list of moves.
func hanoi(n int, from, to, via string) []string {
	if n == 0 { // nothing to move
		return nil
	}
	moves := hanoi(n-1, from, via, to)                 // clear the smaller disks onto the spare
	moves = append(moves, from+"->"+to)                // move the largest disk
	return append(moves, hanoi(n-1, via, to, from)...) // bring the smaller disks back on top of it
}
```

**How many moves?** With M(n) moves for n disks, M(0) = 0 and M(n) = 2·M(n − 1) + 1. By induction, M(n) = 2ⁿ − 1: true for n = 0, and if M(n − 1) = 2ⁿ⁻¹ − 1, then M(n) = 2(2ⁿ⁻¹ − 1) + 1 = 2ⁿ − 1. ✓ The argument above also shows no solution can do better, since the largest disk forces this structure.

Notice what you **didn't** do: trace the calls. You reasoned about one level, and trusted the function for the smaller problem. That's the whole skill.

---

## 1. Recursion as induction: the contract

To write a recursive function, write its **contract** first, in one sentence: *"`f(x)` returns ___ for input x."* Then:

1. **Base case.** Make `f` correct on the smallest inputs.
2. **Recursive case.** *Assume* `f` already honours its contract on every strictly smaller input. Using those answers, build the answer for `x`.
3. **Progress.** Check that every recursive call really is on a smaller input.

If all three hold, `f` is correct by induction (Appendix D §4 states it formally). You never trace it. If the code is wrong, the bug is in exactly one of these three places: the contract is vague, a base case is wrong, or the combine step is wrong.

### Worked B1 · [K-th Symbol in Grammar](https://leetcode.com/problems/k-th-symbol-in-grammar/)

> Row 1 is `0`. Each next row replaces every `0` with `01` and every `1` with `10`. Rows: `0`, `01`, `0110`, `01101001`, …. Return the `k`-th symbol (1-indexed) of row `n`, for `n ≤ 30`.

Row 30 has 2²⁹ ≈ 5·10⁸ symbols, so building it is out. Write the contract instead: **`kth(n, k)` returns the k-th symbol of row n.**

* **Base:** `kth(1, 1) = 0`.
* **Recursive case:** where does symbol k of row n come from? Each symbol of row n − 1 *produces two* symbols of row n. Symbol k comes from **parent position `(k + 1) / 2`** of row n − 1. If k is odd, it's the first symbol of the pair, which equals the parent (`0 → 01`, `1 → 10`). If k is even, it's the second, which is the parent flipped.
* **Progress:** n decreases every call.

```go
func kthGrammar(n int, k int) int {
	if n == 1 {
		return 0
	}
	parent := kthGrammar(n-1, (k+1)/2)
	if k%2 == 1 {
		return parent
	}
	return 1 - parent
}
```

That's O(n) time with O(n) stack depth, which is 30. Trusting the contract turned a problem about a 500-million-symbol string into five lines.

**How to choose "the smaller problem".** These are the usual ways to shrink an input:

| Shrink by | Example |
| :--- | :--- |
| One element (first or last) | `sumFrom(a, i + 1)`, process `n − 1` items |
| Half | Binary search (Ch 10), merge sort (Ch 9) |
| One level of structure | A tree's left and right subtrees (Ch 19) |
| One decision | "Use item i or not", "which column for this row's queen" (§2 onwards) |

---

## 2. Backtracking: searching a tree of decisions

Many problems ask you to **find or list every way** to make a sequence of decisions: which elements to include, what order to put them in, where to place each queen. The decisions form a **tree**. Each level is one decision, each branch is one choice, and each leaf is a complete candidate. Backtracking walks that tree depth-first using recursion:

```go
func backtrack(state) {
	if state is complete {
		record a COPY of the state // the state keeps changing after this
		return
	}
	for each choice available now {
		if choice breaks a rule { // prune: don't walk into a dead branch
			continue
		}
		apply(choice)    // choose
		backtrack(state) // explore
		undo(choice)     // un-choose: put the state back exactly as it was
	}
}
```

**Why "undo" instead of passing a fresh copy down each branch?** A copy per call costs O(n) each time (Ch 2 §6). Instead, one shared state is changed on the way down and restored on the way up, so every branch sees exactly the state it expects. The rule that makes this work:

> **Invariant:** when `backtrack` returns, the state is exactly what it was when it was called.

Break that, by forgetting an undo or undoing the wrong thing, and branches start seeing each other's choices.

### Worked B2 · [Subsets](https://leetcode.com/problems/subsets/) ★

> **Attempt first (20 minutes).** Given an array of distinct integers, return all possible subsets (the power set). `[1, 2, 3]` → `[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]` in any order.

**The decision tree:** for each element in turn, decide *in* or *out*. There are n levels and 2 branches each, so 2ⁿ leaves, each one a subset. For `[1, 2, 3]`, with `chosen` shown at every node:

```text
level 0: decide 1                      []
                              out /         \ in
level 1: decide 2           []                 [1]
                       out /   \ in        out /   \ in
level 2: decide 3     []        [2]       [1]       [1,2]
                     /  \      /   \     /   \      /    \
leaves:            []   [3]  [2] [2,3] [1] [1,3] [1,2] [1,2,3]
```

The depth-first walk visits the leaves left to right. Going **down** an "in" edge is `chosen.add`, and coming back **up** it is the undo, `chosen.remove`. So at any moment, `chosen` holds exactly the choices on the path from the root to the current node.

```go
func subsets(nums []int) [][]int {
	result := [][]int{}
	chosen := []int{} // the elements chosen from nums[:i]

	// Decide in/out for nums[i:].
	var decide func(i int)
	decide = func(i int) {
		if i == len(nums) {
			result = append(result, slices.Clone(chosen)) // a leaf: record a copy
			return
		}
		decide(i + 1)                    // nums[i] out
		chosen = append(chosen, nums[i]) // nums[i] in
		decide(i + 1)
		chosen = chosen[:len(chosen)-1] // undo
	}
	decide(0)
	return result
}
```

**A second shape of the same search.** Here every node is a subset, not only the leaves, and the loop picks *the next element to add*. It only looks forward from `start`, so each set is produced once, in increasing index order:

```go
var extend func(start int)
extend = func(start int) {
	result = append(result, slices.Clone(chosen)) // every node is a subset
	for i := start; i < len(nums); i++ {
		chosen = append(chosen, nums[i])
		extend(i + 1)
		chosen = chosen[:len(chosen)-1]
	}
}
```

The second shape is the one to know. "Choose the next element from `start` onwards" is the skeleton of every combination problem.

**Cost.** There are 2ⁿ subsets and copying each costs up to n, so **O(n · 2ⁿ)**. The output is that big, so no algorithm can do better. At n = 20 that's about 2·10⁷: fine. At n = 30 it isn't.

### Worked B3 · [Permutations II](https://leetcode.com/problems/permutations-ii/)

> Given numbers that **may contain duplicates**, return all *distinct* permutations. `[1, 1, 2]` → `[1,1,2], [1,2,1], [2,1,1]`.

For distinct numbers: at each position, try every unused element. Track "unused" with a `[]bool` called `used`. That gives n · (n − 1) · … = n! leaves.

With duplicates, `[1₁, 1₂, 2]` and `[1₂, 1₁, 2]` are the same permutation, so the plain search outputs it twice. **The fix: give equal values a fixed order.** Sort the array so equal values sit next to each other, and **only allow a copy to be used if the copy before it is already in use**. That forces equal values to be placed left to right, so each distinct arrangement is built exactly one way.

```go
func permuteUnique(nums []int) [][]int {
	nums = slices.Clone(nums)
	slices.Sort(nums) // equal values become adjacent
	result := [][]int{}
	path := []int{}
	used := make([]bool, len(nums))

	var permute func()
	permute = func() {
		if len(path) == len(nums) {
			result = append(result, slices.Clone(path))
			return
		}
		for i, x := range nums {
			if used[i] {
				continue
			}
			// Equal values must be placed left to right: skip nums[i] while the equal value
			// just before it is still unused.
			if i > 0 && x == nums[i-1] && !used[i-1] {
				continue
			}
			used[i] = true
			path = append(path, x)
			permute()
			path = path[:len(path)-1]
			used[i] = false
		}
	}
	permute()
	return result
}
```

**Why it's exactly right.** Take any distinct arrangement. Label the copies of each value 1, 2, 3, … in the order they appear *in that arrangement*. The rule allows exactly that labelling (first copy first, second copy second) and forbids every other labelling of the same arrangement. So each distinct permutation is produced once. ✓

### Worked B4 · [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/)

> Given `candidates` (positive, **possibly with duplicates**) and a `target`, return all distinct combinations that sum to `target`, using each candidate at most once.

Use the "choose the next element from `start`" shape from Subsets, plus two rules:

1. **Skip a value already tried at this level.** If `c[i] == c[i − 1]` and `i > start`, choosing `c[i]` as the *next* element gives exactly the same combinations as choosing `c[i − 1]` did a moment ago, since everything after them is identical. So skip it. (`i > start` matters: using equal values at *different* levels is allowed, e.g. `[1, 1, 6]` for target 8.)
2. **Prune.** The array is sorted, so once `c[i] > remaining`, every later value is too big as well: `break`, not `continue`.

```go
func combinationSum2(candidates []int, target int) [][]int {
	c := slices.Clone(candidates)
	slices.Sort(c)
	result := [][]int{}
	path := []int{}

	// Choose the next element from c[start:]; `remaining` is how much is still needed.
	var combine func(start, remaining int)
	combine = func(start, remaining int) {
		if remaining == 0 {
			result = append(result, slices.Clone(path))
			return
		}
		for i := start; i < len(c); i++ {
			if i > start && c[i] == c[i-1] { // same value as the previous choice at this level
				continue
			}
			if c[i] > remaining { // sorted, so nothing later fits either
				break
			}
			path = append(path, c[i])
			combine(i+1, remaining-c[i]) // i + 1: each element used at most once
			path = path[:len(path)-1]
		}
	}
	combine(0, target)
	return result
}
```

Change `i + 1` to `i` in the recursive call and an element can be reused, which is Combination Sum in the practice set. That one character is the whole difference.

---

## 3. Constraint search and pruning

When the rules of the problem rule out most branches early, backtracking explores only a small part of the full tree. **Pruning** means checking the rules *as soon as* a choice is made, not when the candidate is complete.

### Worked B5 · [N-Queens](https://leetcode.com/problems/n-queens/)

> Place n queens on an n × n board so that no two attack each other (same row, column or diagonal). Return every arrangement, as boards of `'Q'` and `'.'`.

**Decisions:** one queen per row is forced, so the decision at level `r` is *"which column for row r's queen?"*.

**Fast rule checks:** keep three boolean tables. A queen at `(r, c)` occupies its column `c`, its "down-right" diagonal (all cells there share `r − c`), and its "down-left" anti-diagonal (all share `r + c`). `r − c` ranges over `−(n−1) … n−1`, so add `n − 1` to make it a valid index.

```go
func solveNQueens(n int) [][]string {
	result := [][]string{}
	queenCol := make([]int, n) // queenCol[r] = column of the queen already placed in row r
	colUsed := make([]bool, n)
	diagUsed := make([]bool, 2*n-1)
	antiUsed := make([]bool, 2*n-1)

	var place func(row int)
	place = func(row int) {
		if row == n {
			result = append(result, render(queenCol))
			return
		}
		for c := 0; c < n; c++ {
			d, a := row-c+n-1, row+c
			if colUsed[c] || diagUsed[d] || antiUsed[a] { // prune immediately
				continue
			}
			queenCol[row] = c
			colUsed[c], diagUsed[d], antiUsed[a] = true, true, true
			place(row + 1)
			colUsed[c], diagUsed[d], antiUsed[a] = false, false, false // undo
		}
	}
	place(0)
	return result
}

func render(queenCol []int) []string {
	board := make([]string, len(queenCol))
	for r, c := range queenCol {
		row := bytes.Repeat([]byte{'.'}, len(queenCol))
		row[c] = 'Q'
		board[r] = string(row)
	}
	return board
}
```

**How much does pruning save?** Without any checks, there are nⁿ ways to put one queen in each row: 16 777 216 for n = 8. Using each column once cuts that to 8! = 40 320. With diagonal pruning, the search for n = 8 visits about 2 000 nodes and finds 92 solutions.

### Worked B6 · [Word Search](https://leetcode.com/problems/word-search/)

> Given a grid of letters and a word, return whether the word can be traced through horizontally or vertically adjacent cells, using each cell at most once.

**Contract:** `matchFrom(r, c, i)` returns whether `word[i..]` can be traced starting at cell `(r, c)`, without reusing cells on the current path. Mark a cell as used by **temporarily overwriting it** with a character that can't appear in the word, then restore it.

```go
func exist(board [][]byte, word string) bool {
	rows, cols := len(board), len(board[0])

	// Can word[i:] be matched by a path starting at (r, c)?
	var matchFrom func(r, c, i int) bool
	matchFrom = func(r, c, i int) bool {
		if i == len(word) { // everything matched
			return true
		}
		if r < 0 || r >= rows || c < 0 || c >= cols {
			return false
		}
		if board[r][c] != word[i] { // also rejects '#'
			return false
		}
		saved := board[r][c]
		board[r][c] = '#' // in use on this path
		found := matchFrom(r+1, c, i+1) || matchFrom(r-1, c, i+1) ||
			matchFrom(r, c+1, i+1) || matchFrom(r, c-1, i+1)
		board[r][c] = saved // undo
		return found
	}

	for r := range board {
		for c := range board[r] {
			if matchFrom(r, c, 0) {
				return true
			}
		}
	}
	return false
}
```

The `||` stops at the first success. The restore line still runs, because it comes after the whole expression has been evaluated, so the board is always left unchanged.

**Cost.** For each of the R · C start cells, the path branches at most 3 ways at each step (it can't go back), so the worst case is O(R · C · 3^L) for a word of length L. Two cheap prunings matter in practice: give up at once if the board doesn't contain enough of some letter, and search from whichever end of the word has the rarer letter.

### Worked B7 · [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)

> Return every well-formed string of n pairs of parentheses. n = 3 → `((())), (()()), (())(), ()(()), ()()()`.

The brute force generates all 2²ⁿ strings of `(` and `)` and checks each one. Instead, **only generate valid prefixes**. A prefix can still be completed into a valid string exactly when it has **no more `)` than `(` at every point, and at most n `(` in total**. So:
* add `(` if fewer than n have been used;
* add `)` only if it would still close something (`close < open`).

```go
func generateParenthesis(n int) []string {
	result := []string{}
	buf := []byte{}

	// buf holds a valid prefix containing `open` '(' and `closed` ')'.
	var build func(open, closed int)
	build = func(open, closed int) {
		if len(buf) == 2*n {
			result = append(result, string(buf))
			return
		}
		if open < n {
			buf = append(buf, '(')
			build(open+1, closed)
			buf = buf[:len(buf)-1]
		}
		if closed < open {
			buf = append(buf, ')')
			build(open, closed+1)
			buf = buf[:len(buf)-1]
		}
	}
	build(0, 0)
	return result
}
```

Every branch leads to at least one valid answer, so there are **no dead ends**: the work is proportional to the output. The number of answers is the n-th *Catalan number* (Ch 18), about 4ⁿ / n^1.5: 16 796 for n = 10.

---

## 4. Estimating the size of a search

Before writing a backtracking solution, **estimate the tree** and check it against the budget (Ch 2 §8):

| Search | Leaves (worst case) | Safe up to about |
| :--- | :--- | :--- |
| Subsets (in/out per element) | 2ⁿ | n ≈ 20–25 |
| Permutations | n! | n ≈ 10–11 |
| k-element combinations | C(n, k) | depends on k: C(30, 5) ≈ 1.4·10⁵ is fine, C(30, 15) ≈ 1.6·10⁸ is not |
| Grid path of length L | R · C · 3^(L−1) | L ≈ 10–15 |
| Placing items into k groups | kⁿ | small n and k |

Then multiply by the work done at each leaf (often copying an answer: O(n)).

**Pruning changes the average, not the worst case** unless you can prove it does. So the safe reasoning is: *"the full tree fits the budget, and pruning makes it faster still."* When the full tree doesn't fit and you can't prove the pruning is enough, you need a different idea. That's the next section.

---

## 5. Where backtracking breaks

| Symptom | Example | What replaces it |
| :--- | :--- | :--- |
| The same sub-search repeats | Fibonacci; "can the rest of the string be split into dictionary words?" asked again and again from the same position | **Memoisation / DP** (Ch 27): remember each sub-answer |
| You need a *count* or an *optimum*, not a list, and n is large | Number of ways to climb 1000 stairs | **DP** (Ch 27–28): counting doesn't require enumerating |
| n is around 40 for subsets | Closest subset sum with 40 numbers: 2⁴⁰ ≈ 10¹² | **Meet in the middle** (Ch 37): 2 × 2²⁰ |
| The recursion is too deep | DFS on a path-shaped input of 10⁵ nodes | An **explicit stack** (Ch 19, Ch 21), or a bigger thread stack in an OA (Ch 3 §16) |

The first row is the important one. **If the same arguments reach your recursive function many times, it's a DP problem in disguise.** You'll see that turned into a method in Ch 27.

---

## 6. Variations *(previews; each is solved in the chapter shown)*

| Change | Adaptation |
| :--- | :--- |
| Count the answers instead of listing them | Return counts from the recursion instead of recording paths. If the count is huge or sub-searches repeat, use DP (Ch 27) |
| Only ask whether an answer exists | Return a `bool` and stop at the first success, as Word Search does |
| Subsets of exactly size k | Stop when `len(chosen) == k`; prune when there aren't enough elements left |
| Elements may be reused | Recurse with `i` instead of `i + 1` (Combination Sum) |
| Many words to search in one grid | A trie shares common prefixes between words (Ch 20, Word Search II) |
| The best arrangement, with n ≤ 20 | Often bitmask DP over subsets (Ch 32) |

---

## 7. Recognition

**Signals that backtracking is intended:**
* The problem asks for **all** solutions ("return all possible…"), so the output itself is exponential and any algorithm must enumerate.
* The **constraints are tiny**: n ≤ 10 for orderings, n ≤ 20 for subsets, a 9 × 9 board, a word of length ≤ 15.
* The answer is a **sequence of decisions under rules** that you can check partway through (queens, Sudoku, words in a grid).

**False friends:**
* *"Count the number of ways"* with large n looks like enumeration, but it's DP (Ch 27–28).
* *"Minimum / maximum over subsets"* with n ≤ 20 can be backtracking, but it's often bitmask DP (Ch 32), which is more reliable when sub-searches repeat.
* A recursion whose arguments repeat (§5) is DP waiting to happen.

---

## 8. Implementation traps

| Trap | Symptom | Fix |
| :--- | :--- | :--- |
| Recording the live path instead of a copy | Answers already saved get overwritten by later choices | `result = append(result, slices.Clone(path))` |
| A missing or misplaced undo | Branches see each other's choices; answers too long or wrong | Every `apply` has a matching `undo` right after the recursive call |
| `continue` instead of `break` when pruning on sorted input (or the reverse) | Too slow, or answers missing | `break` only when *every* later choice also fails |
| Duplicate skip with `i > 0` instead of `i > start` | Valid combinations like `[1, 1, 6]` disappear | Skip only repeats *at the same level* |
| Building strings with `+` | O(L) per step, plus garbage | A `[]byte`: `append` to add, `buf = buf[:n]` to undo |
| No base case, or one the input never reaches | `goroutine stack exceeds 1000000000-byte limit` | Write the base case first; check every call shrinks the input |
| Modifying the input array without restoring it | Later code (or the caller) sees a damaged board | Restore every change (Word Search) |

---

## 9. Practice

For each problem, write the **contract** (what the recursive function returns or records) and the **decision at each level** before coding. Stress-test at least two against a slower enumeration, using the Ch 5 harness: compare the *sorted* lists of answers.

1. **[Find the Winner of the Circular Game](https://leetcode.com/problems/find-the-winner-of-the-circular-game/)** *(Medium; follow-up: a recurrence instead of simulation)*
2. **[Subsets II](https://leetcode.com/problems/subsets-ii/)** *(Medium)*
3. **[Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)** *(Medium)*
4. **[Combination Sum](https://leetcode.com/problems/combination-sum/)** *(Medium)*
5. **[Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)** *(Medium)*
6. **[Restore IP Addresses](https://leetcode.com/problems/restore-ip-addresses/)** *(Medium)*
7. **[Different Ways to Add Parentheses](https://leetcode.com/problems/different-ways-to-add-parentheses/)** *(Medium)*
8. **[Maximum Length of a Concatenated String with Unique Characters](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/)** *(Medium)*
9. **[Matchsticks to Square](https://leetcode.com/problems/matchsticks-to-square/)** *(Medium)*
10. **[Sudoku Solver](https://leetcode.com/problems/sudoku-solver/)** *(Hard)*

**Stretch:** **[Expression Add Operators](https://leetcode.com/problems/expression-add-operators/)** *(Hard)* · **[Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/)** *(Medium, but pruning-heavy)* · **[Remove Invalid Parentheses](https://leetcode.com/problems/remove-invalid-parentheses/)** *(Hard)*

<details><summary>Nudges</summary>

1. Circular Game: number the friends from 0. If you know the winner's position among n − 1 people, where is that position in the original circle of n? (Contract: `winner(n, k)` returns the 0-indexed position of the winner.)
2. Subsets II: the "choose the next element from `start`" shape, plus the same-level skip rule from Combination Sum II.
3. Phone: one level per digit; the choices are that digit's letters.
4. Combination Sum: Combination Sum II with reuse allowed, and no duplicates in the input.
5. Palindrome Partitioning: the decision at each level is *where the next piece ends*. Only recurse when that piece is a palindrome.
6. IP: exactly 4 levels. Each piece is 1–3 digits, ≤ 255, and has no leading zero unless it is exactly "0". Prune when the remaining length can't fit the remaining pieces.
7. Add Parentheses: contract `ways(expression)` = the list of all values. Split at every operator; combine every left value with every right value.
8. Concatenated: decide in/out for each string; skip any string that repeats its own letters, and any that clashes with the letters used so far (a `[26]bool`).
9. Matchsticks: four sides, each needing total/4. Sort descending, try each stick on each side, and skip a side whose current length equals an earlier side's (it would give the same search).
10. Sudoku: fill empty cells one by one; keep `bool` tables for the digits used in each row, column and 3×3 box (Ch 5 §8 gives the box index).
11. Stretch, Add Operators: carry the current value *and* the last term added, because `*` has to undo that term: `value − last + last × next`.
12. Stretch, K Equal Subsets: like Matchsticks, with k buckets. Sorting descending and skipping equal-sum buckets are what make it pass.
13. Stretch, Invalid Parentheses: first count how many `(` and `)` must be removed, then backtrack removing exactly that many, skipping consecutive equal characters.
</details>

<details><summary>Key</summary>

Circular Game → B1 (Josephus recurrence `(winner(n − 1, k) + k) % n`) · Subsets II → B2 + skip rule · Phone → B2 product of choices · Combination Sum → B4 with reuse · Palindrome Partitioning → B4 over cut positions · IP → B5 with length pruning · Add Parentheses → B1 divide and conquer · Concatenated Unique → B2 with a `[26]bool` · Matchsticks → B5 (sort descending, skip equal sides) · Sudoku → B5 with `bool` tables · Add Operators → B7 carrying the last term · K Equal Subsets → B5 pruning (bitmask DP in Ch 32) · Invalid Parentheses → B7 with a minimum-removal bound
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Find the Winner of the Circular Game</summary>

**Idea.** Contract: `winner(n, k)` returns the 0-indexed seat of the winner. With one friend, it's seat 0. With n friends, the first one out sits at `(k − 1) % n`, and the game restarts from the next seat, `k % n`, with n − 1 friends. Renumber the survivors from that seat: the winner is `winner(n − 1, k)` there, which is `k` seats further on in the old numbering, wrapped with `% n`. That replaces the simulation with a five-line recurrence.

```go
func findTheWinner(n int, k int) int {
	return winner(n, k) + 1 // the problem numbers the friends from 1
}

// Contract: the 0-indexed position of the winner among n friends in a circle, counting k.
func winner(n, k int) int {
	if n == 1 { // one friend left: they win
		return 0
	}
	// The first friend out sits at (k - 1) % n, and counting restarts at k % n.
	// Renumber the n - 1 survivors from there: the winner is winner(n - 1, k) in the new
	// numbering, which is k places further on in the old one.
	return (winner(n-1, k) + k) % n
}
```

**Complexity:** O(n) time, O(n) stack depth (n ≤ 500, so safe). Simulating with a list costs O(n²).

**Trap:** The recurrence works on 0-indexed seats; the problem numbers friends from 1, so add 1 only once, at the outside. Test `n = 1` (answer 1) and `k = 1` (the last friend, n, wins).

</details>

<details><summary>Solution 2 · Subsets II</summary>

**Idea.** Worked B2's second shape (choose the next element from `start`), on a sorted copy, plus Combination Sum II's same-level skip. Two equal values tried as the *same next element* would build the same subsets, so skip a value equal to the one just before it at this level. Using equal values at different levels is still allowed, which is how `[2, 2]` appears.

```go
func subsetsWithDup(nums []int) [][]int {
	nums = slices.Clone(nums)
	slices.Sort(nums) // equal values become adjacent
	result := [][]int{}
	chosen := []int{}

	// Record `chosen`, then try each possible NEXT element from nums[start:].
	var extend func(start int)
	extend = func(start int) {
		result = append(result, slices.Clone(chosen)) // every node is a subset
		for i := start; i < len(nums); i++ {
			if i > start && nums[i] == nums[i-1] { // this value was already tried as the next element
				continue
			}
			chosen = append(chosen, nums[i])
			extend(i + 1)
			chosen = chosen[:len(chosen)-1] // undo
		}
	}
	extend(0)
	return result
}
```

**Complexity:** O(n · 2ⁿ) time in the worst case (all values distinct), O(n) extra space besides the output.

**Trap:** Sort first, or equal values aren't next to each other and the skip misses them. The test is `i > start`, not `i > 0`: with `i > 0`, `[2, 2]` and `[1, 2, 2]` disappear from `[1, 2, 2]`.

</details>

<details><summary>Solution 3 · Letter Combinations of a Phone Number</summary>

**Idea.** One level per digit; the choices at a level are that digit's letters. A shared `[]byte` holds the letters chosen so far: append, recurse, cut the last one off. A full-length string is one answer, so the output is the product of the choices.

```go
func letterCombinations(digits string) []string {
	letters := []string{"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"}
	result := []string{}
	if digits == "" { // no digits: an empty list, not [""]
		return result
	}
	buf := []byte{} // one letter for each digit in digits[:i]

	var build func(i int) // choose a letter for digits[i]
	build = func(i int) {
		if i == len(digits) {
			result = append(result, string(buf))
			return
		}
		choices := letters[digits[i]-'0']
		for j := 0; j < len(choices); j++ {
			buf = append(buf, choices[j])
			build(i + 1)
			buf = buf[:len(buf)-1] // undo
		}
	}
	build(0)
	return result
}
```

**Complexity:** O(4ⁿ · n) time for n digits (at most 4 letters each, and each answer costs n to copy).

**Trap:** An empty `digits` must return an empty list. Without the early return, the base case fires at once and returns `[""]`. Remember that 7 and 9 have four letters each.

</details>

<details><summary>Solution 4 · Combination Sum</summary>

**Idea.** Worked B4 with two changes. The candidates are distinct, so no skip rule is needed. And a candidate may be reused, so the recursive call passes `i` instead of `i + 1`. Only looking forward from `start` still makes each combination appear once, in non-decreasing order.

```go
func combinationSum(candidates []int, target int) [][]int {
	c := slices.Clone(candidates)
	slices.Sort(c) // sorted, so we can stop early
	result := [][]int{}
	path := []int{}

	// Choose the next element from c[start:]; `remaining` is how much is still needed.
	var combine func(start, remaining int)
	combine = func(start, remaining int) {
		if remaining == 0 {
			result = append(result, slices.Clone(path))
			return
		}
		for i := start; i < len(c); i++ {
			if c[i] > remaining { // sorted: nothing later fits either
				break
			}
			path = append(path, c[i])
			combine(i, remaining-c[i]) // i, not i + 1: c[i] may be used again
			path = path[:len(path)-1]
		}
	}
	combine(0, target)
	return result
}
```

**Complexity:** Exponential: the number of nodes is bounded by the number of non-decreasing sequences with sum ≤ target. LeetCode keeps the answer count below 150.

**Trap:** Recursing with `start = 0` instead of `i` gives `[2, 2, 3]`, `[2, 3, 2]` and `[3, 2, 2]` as separate answers. `break` (not `continue`) is correct only because the array is sorted. Test `[2], target 1` → `[]`.

</details>

<details><summary>Solution 5 · Palindrome Partitioning</summary>

**Idea.** The decision at each level is where the next piece ends. From `start`, try every `end`; recurse only when `s[start..end)` is a palindrome. When `start` reaches the end of the string, the pieces so far are one answer. It's Worked B4's "choose the next one from `start`" over cut positions.

```go
func partition(s string) [][]string {
	result := [][]string{}
	pieces := []string{} // splits s[:start] into palindromes

	// Decide where the next piece s[start:end] ends.
	var cut func(start int)
	cut = func(start int) {
		if start == len(s) {
			result = append(result, slices.Clone(pieces))
			return
		}
		for end := start + 1; end <= len(s); end++ {
			if !isPalindrome(s[start:end]) { // only palindromic pieces
				continue
			}
			pieces = append(pieces, s[start:end])
			cut(end)
			pieces = pieces[:len(pieces)-1] // undo
		}
	}
	cut(0)
	return result
}

func isPalindrome(s string) bool {
	for lo, hi := 0, len(s)-1; lo < hi; lo, hi = lo+1, hi-1 {
		if s[lo] != s[hi] {
			return false
		}
	}
	return true
}
```

**Complexity:** O(n · 2ⁿ) time in the worst case (`"aaaa…"`: every cut works), O(n) stack depth.

**Trap:** Save a **copy** of `pieces`. `end` runs up to and including `len(s)`, so the last piece can reach the end of the string. Test `"a"` → `[["a"]]` and `"aab"`.

</details>

<details><summary>Solution 6 · Restore IP Addresses</summary>

**Idea.** Exactly four levels, one per piece; each piece is 1–3 digits. The prune at the top does the heavy lifting: the characters left must fit the pieces left, at least 1 and at most 3 each. A piece is valid when it is ≤ 255 and has no leading zero (only `"0"` itself may start with 0).

```go
func restoreIpAddresses(s string) []string {
	result := []string{}
	parts := []string{} // the pieces cut from s[:start]

	// Choose the next piece of 1-3 digits.
	var place func(start int)
	place = func(start int) {
		left, piecesLeft := len(s)-start, 4-len(parts)
		if left < piecesLeft || left > 3*piecesLeft { // prune: the rest can't fit
			return
		}
		if piecesLeft == 0 { // here left == 0 as well
			result = append(result, strings.Join(parts, "."))
			return
		}
		for size := 1; size <= 3 && start+size <= len(s); size++ {
			piece := s[start : start+size]
			if size > 1 && piece[0] == '0' { // leading zero: longer pieces have it too
				break
			}
			if v, _ := strconv.Atoi(piece); v > 255 { // longer pieces are bigger still
				break
			}
			parts = append(parts, piece)
			place(start + size)
			parts = parts[:len(parts)-1] // undo
		}
	}
	place(0)
	return result
}
```

**Complexity:** At most 3⁴ = 81 leaves, so O(1) work for any input (the prune rejects strings longer than 12 at once).

**Trap:** `"0"` is a valid piece but `"01"` and `"00"` are not. Both `break`s are safe because a longer piece keeps the leading zero and only grows. Test `"0000"` → `["0.0.0.0"]` and `"101023"` (five answers).

</details>

<details><summary>Solution 7 · Different Ways to Add Parentheses</summary>

**Idea.** Divide and conquer with a contract: the function returns every value its expression can take. Every full parenthesisation has one operator that is done **last**. Try each operator as that last one, get all values of the left part and of the right part from the contract, and combine every pair. An expression with no operator is just a number: that's the base case.

```go
// Contract: returns the value of every way to fully parenthesise `expression` (repeats included).
func diffWaysToCompute(expression string) []int {
	values := []int{}
	for i := 0; i < len(expression); i++ {
		op := expression[i]
		if op != '+' && op != '-' && op != '*' {
			continue
		}
		// Let op be the LAST operation done: split around it and trust the contract on both halves.
		left := diffWaysToCompute(expression[:i])
		right := diffWaysToCompute(expression[i+1:])
		for _, a := range left {
			for _, b := range right {
				switch op {
				case '+':
					values = append(values, a+b)
				case '-':
					values = append(values, a-b)
				default:
					values = append(values, a*b)
				}
			}
		}
	}
	if len(values) == 0 { // base case: no operator, just a number
		v, _ := strconv.Atoi(expression)
		values = append(values, v)
	}
	return values
}
```

**Complexity:** Exponential: the number of results is a Catalan number, about 4ⁿ / n^1.5 for n operators. The expression has at most 20 characters, so it runs instantly.

**Trap:** Keep the duplicates: `"2*3-4*5"` returns −10 twice, because two different parenthesisations give it. The base case is "no operator found", so check `len(values) == 0` **after** the loop; `"11"` must return `[11]`.

</details>

<details><summary>Solution 8 · Maximum Length of a Concatenated String with Unique Characters</summary>

**Idea.** Worked B2's in/out decision for each string, returning a number instead of listing subsets. Contract: `best(i, used)` is the most letters we can still add from `arr[i..]`, given the letters already `used`. A string goes "in" only if it repeats none of its own letters and shares none with `used`; then mark its letters, recurse, and unmark them.

```go
func maxLength(arr []string) int {
	var used [26]bool

	// Contract: the most letters we can still ADD using arr[i:], given the letters already used.
	var best func(i int) int
	best = func(i int) int {
		if i == len(arr) {
			return 0
		}
		answer := best(i + 1) // arr[i] out
		word := arr[i]
		if fits(word, used) { // arr[i] in, if nothing clashes
			for _, c := range word {
				used[c-'a'] = true
			}
			answer = max(answer, len(word)+best(i+1))
			for _, c := range word { // undo
				used[c-'a'] = false
			}
		}
		return answer
	}
	return best(0)
}

// True when word repeats none of its own letters and shares none with used.
// An array is passed by value, so marking letters here doesn't affect the caller.
func fits(word string, used [26]bool) bool {
	for _, c := range word {
		if used[c-'a'] {
			return false
		}
		used[c-'a'] = true
	}
	return true
}
```

**Complexity:** O(2ⁿ · 26) time for n ≤ 16 strings, O(n) stack depth.

**Trap:** A string like `"aa"` clashes with itself, so it can never be used; checking only against `used` lets it in. The undo is safe because `fits` proved none of the word's letters were in `used` before. Test `["aa", "bb"]` → 0.

</details>

<details><summary>Solution 9 · Matchsticks to Square</summary>

**Idea.** Four sides, each needing `total / 4`. Place the sticks one at a time, longest first, trying each side that won't overflow. Two prunings make it fast. Long sticks first means bad branches fail near the top. And if a side has the same length as an earlier side, putting the stick there gives the same search again, so skip it (this also tries only one empty side).

```go
func makesquare(matchsticks []int) bool {
	total := 0
	for _, m := range matchsticks {
		total += m
	}
	if total%4 != 0 {
		return false
	}
	side := total / 4
	sticks := slices.Clone(matchsticks)
	slices.Sort(sticks)
	slices.Reverse(sticks) // longest first: bad branches fail sooner
	if sticks[0] > side {
		return false
	}
	var sides [4]int

	// Contract: can sticks[i:] be added to the four sides so that every side reaches exactly `side`?
	var place func(i int) bool
	place = func(i int) bool {
		if i == len(sticks) { // none overfilled and the total is 4·side: all equal
			return true
		}
		for j := range sides {
			if sides[j]+sticks[i] > side { // would overfill this side
				continue
			}
			if slices.Contains(sides[:j], sides[j]) { // same length as an earlier side: same search again
				continue
			}
			sides[j] += sticks[i]
			if place(i + 1) {
				return true
			}
			sides[j] -= sticks[i] // undo
		}
		return false
	}
	return place(0)
}
```

**Complexity:** O(4ⁿ) in the worst case for n ≤ 15 sticks; the prunings make real inputs run in milliseconds.

**Trap:** Check `total % 4` and "longest stick ≤ side" before searching. The base case needs no check: every stick is placed, no side is over `side`, and the total is `4 · side`, so all four are exactly `side`.

</details>

<details><summary>Solution 10 · Sudoku Solver</summary>

**Idea.** Walk the cells in order, `cell = r * 9 + c`. Skip given digits; at an empty cell, try each digit that is free in its row, column and box, using three `bool` tables (box index from Ch 5). Return `true` up the whole chain as soon as cell 81 is reached, so the filled board stays in place.

```go
func solveSudoku(board [][]byte) {
	var inRow, inCol, inBox [9][9]bool
	for r := 0; r < 9; r++ {
		for c := 0; c < 9; c++ {
			if board[r][c] == '.' {
				continue
			}
			d := board[r][c] - '1' // digit '1'..'9' → index 0..8
			inRow[r][d], inCol[c][d], inBox[r/3*3+c/3][d] = true, true, true
		}
	}

	// Contract: fills every empty cell from cell number `cell` (= r * 9 + c) onwards; true if it can.
	var fill func(cell int) bool
	fill = func(cell int) bool {
		if cell == 81 { // every cell is filled
			return true
		}
		r, c := cell/9, cell%9
		if board[r][c] != '.' { // a given digit: skip it
			return fill(cell + 1)
		}
		b := r/3*3 + c/3
		for d := 0; d < 9; d++ {
			if inRow[r][d] || inCol[c][d] || inBox[b][d] { // prune immediately
				continue
			}
			board[r][c] = byte('1' + d)
			inRow[r][d], inCol[c][d], inBox[b][d] = true, true, true
			if fill(cell + 1) { // solved: keep the board as it is
				return true
			}
			inRow[r][d], inCol[c][d], inBox[b][d] = false, false, false // undo
			board[r][c] = '.'
		}
		return false
	}
	fill(0)
}
```

**Complexity:** Exponential in the worst case, but the tables prune so hard that real puzzles take milliseconds.

**Trap:** Load the givens into the tables **before** searching. When the search succeeds, return immediately without undoing; otherwise the undo wipes the answer and the board ends up back at the start. Undo both the table entries and the cell on failure.

</details>

<details><summary>Solution Stretch 1 · Expression Add Operators</summary>

**Idea.** At each level, choose the next operand `num[i..j]` and the operator in front of it. Carry the expression's `value` and its `last` term, with its sign. `+` and `−` just add or subtract the operand. For `*`, the last term binds tighter, so take it back out and put the product in: `value − last + last × next`, and the new last term is `last × next`. Like Worked B7, only valid expressions are ever built.

```go
func addOperators(num string, target int) []string {
	result := []string{}

	// buf holds an expression for num[:i] whose value is `value`; `last` is its last term, with
	// its sign. A '*' has to take that term back out: value - last + last * next.
	var build func(i, value, last int, buf []byte)
	build = func(i, value, last int, buf []byte) {
		if i == len(num) {
			if value == target {
				result = append(result, string(buf))
			}
			return
		}
		next := 0
		for j := i; j < len(num); j++ {
			if j > i && num[i] == '0' { // "05" is not a number; only "0" is
				break
			}
			next = next*10 + int(num[j]-'0') // the operand num[i..j]
			operand := num[i : j+1]
			if i == 0 { // the first operand has no operator before it
				build(j+1, next, next, append(buf, operand...))
				continue
			}
			build(j+1, value+next, next, append(append(buf, '+'), operand...))
			build(j+1, value-next, -next, append(append(buf, '-'), operand...))
			build(j+1, value-last+last*next, last*next, append(append(buf, '*'), operand...))
		}
	}
	build(0, 0, 0, []byte{})
	return result
}
```

**Complexity:** O(4ⁿ · n) time for n ≤ 10 digits (three operators or "keep going" between digits, and copying each answer).

**Trap:** There's no undo line because each call receives its own slice **header**: `append(buf, …)` changes the callee's length, never ours. The calls do share memory and overwrite each other's bytes, but only past our `len(buf)`, and an answer is saved with `string(buf)`, which copies. A multi-digit operand can't start with `0`, so `"05"` is cut off, but `"0"` alone is fine: `"105", 5` gives `"1*0+5"` and `"10-5"`. The first operand gets no operator.

</details>

<details><summary>Solution Stretch 2 · Partition to K Equal Sum Subsets</summary>

**Idea.** Matchsticks with k buckets instead of 4. Each bucket must reach `total / k`. Place the numbers largest first, into any bucket that won't overflow, and skip a bucket whose current sum equals an earlier bucket's, because that branch would repeat a search already done.

```go
func canPartitionKSubsets(nums []int, k int) bool {
	total := 0
	for _, x := range nums {
		total += x
	}
	if total%k != 0 {
		return false
	}
	target := total / k
	nums = slices.Clone(nums)
	slices.Sort(nums)
	slices.Reverse(nums) // largest first: bad branches fail sooner
	if nums[0] > target {
		return false
	}
	buckets := make([]int, k)

	// Contract: can nums[i:] be added to the buckets so that every bucket reaches exactly `target`?
	var place func(i int) bool
	place = func(i int) bool {
		if i == len(nums) { // none overfilled and the total is k·target: all equal
			return true
		}
		for b := range buckets {
			if buckets[b]+nums[i] > target { // would overfill this bucket
				continue
			}
			if slices.Contains(buckets[:b], buckets[b]) { // same sum as an earlier bucket: same search again
				continue
			}
			buckets[b] += nums[i]
			if place(i + 1) {
				return true
			}
			buckets[b] -= nums[i] // undo
		}
		return false
	}
	return place(0)
}
```

**Complexity:** O(kⁿ) in the worst case for n ≤ 16; sorting and the equal-bucket skip make it run in milliseconds. Bitmask DP (Ch 32) gives a guaranteed O(n · 2ⁿ).

**Trap:** Without the equal-bucket skip, an impossible input like 16 numbers into 8 buckets explores every bucket order and times out. Check `total % k` and "largest ≤ target" first.

</details>

<details><summary>Solution Stretch 3 · Remove Invalid Parentheses</summary>

**Idea.** First count the minimum removals: scan left to right, matching each `)` with an earlier `(`; unmatched ones of each kind must go. Then backtrack, removing exactly that many `(` and `)`, and keep the strings that are valid. Like Worked B4, removals go in increasing index order (`start`), and among a run of equal characters only the first is tried, since removing any of them gives the same string.

```go
func removeInvalidParentheses(s string) []string {
	removeOpen, removeClose := 0, 0 // the minimum number of each that MUST go
	for _, c := range s {
		if c == '(' {
			removeOpen++
		} else if c == ')' {
			if removeOpen > 0 {
				removeOpen-- // closes an earlier '('
			} else {
				removeClose++ // nothing to close: must be removed
			}
		}
	}
	result := []string{}

	// Remove exactly `open` '(' and `closed` ')' from s, choosing only indices >= start.
	var remove func(s string, start, open, closed int)
	remove = func(s string, start, open, closed int) {
		if open == 0 && closed == 0 {
			if isValid(s) {
				result = append(result, s)
			}
			return
		}
		for i := start; i < len(s); i++ {
			if i > start && s[i] == s[i-1] { // removing either of two equal neighbours: same string
				continue
			}
			without := s[:i] + s[i+1:]
			if s[i] == '(' && open > 0 {
				remove(without, i, open-1, closed)
			} else if s[i] == ')' && closed > 0 {
				remove(without, i, open, closed-1)
			}
		}
	}
	remove(s, 0, removeOpen, removeClose)
	return result
}

func isValid(s string) bool {
	balance := 0
	for _, c := range s {
		if c == '(' {
			balance++
		} else if c == ')' {
			balance--
			if balance < 0 { // a ')' with nothing to close
				return false
			}
		}
	}
	return balance == 0
}
```

**Complexity:** O(2ⁿ · n) in the worst case for n ≤ 25, but the exact-count bound keeps it small.

**Trap:** After removing index `i`, the next search starts at `i`, not `i + 1`, because the string got one shorter. The equal-neighbour skip is what keeps duplicates out of the answer: `"())"` must return `["()"]` once. Strings with only letters, like `"a"`, and `")("` → `[""]` are the edge cases.

</details>

---

## 10. Self-test

<details><summary>1. What three things must you check for a recursive function to be correct?</summary>

That its base cases are right; that, assuming the recursive calls honour the contract, the combine step is right; and that every call is on a strictly smaller input, so it terminates.
</details>

<details><summary>2. Why does `result = append(result, path)` (without a copy) produce wrong answers?</summary>

A slice is a small header pointing at an array, so every saved entry points at the *same* array as `path`. The later choices overwrite that array, and the entries you already saved change with it.
</details>

<details><summary>3. In Combination Sum II, why is the duplicate check `i > start` and not `i > 0`?</summary>

Equal values may be used at *different* levels (`[1, 1, 6]`). The repeat to avoid is choosing the same value twice *as the same next element*, which only happens at the same level, i.e. for `i > start`.
</details>

<details><summary>4. A backtracking search over subsets of n = 35 elements, with pruning, is your plan. What do you say?</summary>

2³⁵ ≈ 3.4·10¹⁰ in the worst case is far over budget, and pruning isn't guaranteed to help. Look for overlapping sub-searches (DP) or split the set in half (meet in the middle, Ch 37).
</details>

<details><summary>5. How many moves does Tower of Hanoi need for 20 disks, and why can't it be fewer?</summary>

2²⁰ − 1 = 1 048 575. The largest disk must move at some point, and at that moment all the others must be on the third peg. That forces the recursive structure, and with it M(n) = 2·M(n − 1) + 1.
</details>

---

## 11. Exit gate

Move on when you can:

* write the **contract** for any recursive function you write, before writing its body;
* write Subsets (both shapes), Permutations II and Combination Sum II from blank files in under 10 minutes each, and explain each duplicate-skip rule;
* write N-Queens with the three boolean tables from memory;
* estimate a search's size before coding it, and say which alternative to use when it doesn't fit (§5);
* solve 8 of the 10 practice problems, with at least two stress-tested.
