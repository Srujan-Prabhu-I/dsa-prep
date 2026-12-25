# Chapter 1 — Introduction: Data Structures, Algorithms and ADTs

> **Part 0** · Prerequisites: basic Go (variables, loops, `if`, functions, structs) · Used by: every chapter

This chapter sets up the vocabulary for the whole book: what a data structure is, what an algorithm is, how an **abstract data type** differs from a data structure, and what a DSA problem looks like when you sit down to solve one.

---

## 1. Why the way you store data matters

Here is a small task: you have `n` numbers, and for each of `q` queries you must say whether the query number is among them.

```go
// Version 1: scan the whole slice for every query.
func countFoundByScanning(data, queries []int) int {
	found := 0
	for _, q := range queries {
		for _, x := range data {
			if x == q {
				found++
				break
			}
		}
	}
	return found
}

// Version 2: organise the data first, then each query is one lookup.
func countFoundWithSet(data, queries []int) int {
	seen := map[int]bool{}
	for _, x := range data {
		seen[x] = true
	}
	found := 0
	for _, q := range queries {
		if seen[q] {
			found++
		}
	}
	return found
}
```

With `data = {42, 7, 19, 3, 88}` and `queries = {7, 5, 88, 100}`, both return `2`. The answers are the same; the amount of work is not:

| | Work per query | Total for n = q = 10⁵ |
| :--- | :--- | :--- |
| Version 1 (array, scan) | up to n comparisons | up to 10¹⁰ comparisons: minutes |
| Version 2 (hash set) | about one lookup | about 2·10⁵ operations: instant |

Nothing about the task changed. Only the **way the data was organised** changed, and with it, the steps you could take to answer a question. That is the whole subject of this book: choosing how to organise data (**data structures**) and the steps that use it (**algorithms**) so that the work stays small as the input grows.

---

## 2. Data structures

**A data structure is a way of organising data in memory so that certain operations are efficient.**

Every data structure is three things together:

1. **A layout:** how the data sits in memory (one contiguous block, nodes linked by references, a tree of nodes, buckets…).
2. **Operations:** what you can do with it (add, remove, find, get the smallest…).
3. **Costs:** how much work each operation takes. The layout decides the costs.

No data structure is fast at everything. An array reaches any position instantly but must shift elements to insert in the middle. A linked list inserts in the middle instantly (once you're there) but must walk node by node to reach a position. **Choosing a data structure means choosing which operations should be cheap.**

### 2.1 How data structures are classified

| Way of classifying | Kinds | Examples |
| :--- | :--- | :--- |
| **Built into the language?** | Basic · composite | `int`, `byte`, `bool` · arrays, slices, maps, structs |
| **Shape** | Linear: elements in a sequence, each with at most one next element | array, linked list, stack, queue, deque |
| | Non-linear: an element can connect to several others | tree, heap, trie, graph |
| | Hash-based: position computed from the key | hash table (hash set, hash map) |
| **Size** | Static: fixed when created · dynamic: grows and shrinks | `[5]int` · slices (`[]int`), `map` |
| **Memory layout** | Contiguous: one block, neighbours side by side | array, dynamic array |
| | Linked: separate nodes holding references to each other | linked list, tree nodes |

Contiguous versus linked is the distinction that explains most costs. In a contiguous block, position `i` is at a computable address, so access by index is one step; but inserting in the middle shifts everything after it. In a linked layout, inserting next to a node you're holding only rewires a reference; but reaching position `i` means following `i` references.

### 2.2 The structures in this book

| Structure | What it's good at | Built in |
| :--- | :--- | :-: |
| Array, dynamic array | Access by index; scanning | Ch 5 |
| Hash table (set, map) | "Have I seen this key?" "What's stored under it?" | Ch 7 |
| Stack, queue, deque | Work at the ends only: last-in-first-out, first-in-first-out | Ch 12 |
| Linked list | Inserting and removing next to a node you hold | Ch 13 |
| Heap (priority queue) | Repeatedly taking the smallest (or largest) item | Ch 15 |
| Balanced search tree (an ordered map) | Keys kept sorted: nearest key, smallest, largest | Ch 15, Ch 20 |
| Binary tree, trie | Hierarchies; words by prefix | Ch 19, Ch 20 |
| Graph | Things connected by relationships: maps, networks, dependencies | Ch 21–25 |
| Disjoint-set union | "Are these two in the same group?" with merging | Ch 24 |
| Segment tree, Fenwick tree | Range sums or minimums with updates | Ch 34 |

Each chapter that introduces a structure has you **build it yourself** before you use the ready-made version.

---

## 3. Algorithms

**An algorithm is a finite sequence of well-defined steps that takes an input and produces the correct output.**

The definition has five parts, and each one rules something out:

| Property | Meaning | Rules out |
| :--- | :--- | :--- |
| **Input** | It takes zero or more values to work on | — |
| **Output** | It produces at least one result | A procedure that never answers |
| **Definiteness** | Every step is exact and unambiguous | "Pick a good element" |
| **Finiteness** | It stops after a finite number of steps on every input | A loop that can run forever |
| **Effectiveness** | Every step is simple enough to actually carry out | "Try all real numbers" |

On top of these, an algorithm is only useful if it is **correct** (the right output for *every* valid input, not just the examples) and **efficient** (its work grows slowly as the input grows).

**An algorithm is not a program.** The algorithm is the method; a program is one implementation of it in one language. "Check the middle element and keep the half that can contain the target" is an algorithm. The Go function below is a program implementing it.

### 3.1 Two algorithms for one task

Task: find the position of `target` in an array, or return −1.

```go
// Works on any slice: check every position.
func linearSearch(a []int, target int) int {
	for i, x := range a {
		if x == target {
			return i
		}
	}
	return -1
}

// Needs a SORTED slice: look at the middle, keep the half that can still hold target.
func binarySearch(a []int, target int) int {
	lo, hi := 0, len(a)-1 // target, if present, is in a[lo..hi]
	for lo <= hi {
		mid := lo + (hi-lo)/2
		if a[mid] == target {
			return mid
		}
		if a[mid] < target {
			lo = mid + 1 // everything up to mid is too small
		} else {
			hi = mid - 1 // everything from mid on is too big
		}
	}
	return -1
}
```

On `sorted = {3, 8, 15, 21, 30, 42, 57}`:

| Search for | Linear search | Binary search |
| :-: | :--- | :--- |
| 42 | returns 5 after checking 6 elements | returns 5 after checking 2 (21, then 42) |
| 10 | returns −1 after checking all 7 | returns −1 after checking 3 (21, 8, 15) |

On a sorted array of 10⁶ elements, linear search may check all 10⁶; binary search never checks more than 20, because each check halves what's left.

Two lessons from this one example:

* **An algorithm can depend on a property of the data.** Binary search is correct only because the array is sorted. On an unsorted array it returns wrong answers without any error.
* **The data structure and the algorithm come as a pair.** Sorting the data (organising it) is what makes the faster algorithm possible.

---

## 4. Abstract data types

**An abstract data type (ADT) describes *what* operations a collection supports and what they mean, without saying *how* they are implemented.**

A data structure is the *how*. One ADT can be implemented by several data structures, each making different operations cheap.

| ADT | Operations it promises | Implemented by | In Go |
| :--- | :--- | :--- | :--- |
| **List** | get/set by position, add, remove, size | Dynamic array · linked list | a slice, `[]T`; `container/list` |
| **Stack** | push, pop, peek (last in, first out) | Array · linked list | a slice, used at its end |
| **Queue** | add at the back, remove from the front (first in, first out) | Circular array · linked list | a slice, or a circular buffer you write (Ch 12) |
| **Deque** | add and remove at both ends | Circular array · doubly linked list | a slice or a circular buffer; `container/list` |
| **Set** | add, remove, contains | Hash table · balanced search tree | `map[T]bool`; no built-in ordered set |
| **Map** | put(key, value), get(key), remove(key) | Hash table · balanced search tree | `map[K]V`; no built-in ordered map (Ch 4 §6 has the book's) |
| **Priority queue** | add, remove the smallest (or largest) | Binary heap | `container/heap`, plus a small type you write (Ch 4 §4) |

In Go, **an interface can express the ADT, and a type with those methods is the data structure.** Code written against the interface works with any implementation:

```go
type Stack interface { // the ADT: what a stack can do
	Push(x int)
	Pop() int
	Peek() int
}

func useStack(s Stack) string {
	s.Push(1)
	s.Push(2)
	s.Push(3)
	top := s.Pop()
	return fmt.Sprint(top, " then ", s.Peek())
}

// Data structure 1: backed by a slice.
type SliceStack struct{ items []int }

func (s *SliceStack) Push(x int) { s.items = append(s.items, x) }
func (s *SliceStack) Peek() int  { return s.items[len(s.items)-1] }
func (s *SliceStack) Pop() int {
	x := s.Peek()
	s.items = s.items[:len(s.items)-1]
	return x
}

// Data structure 2: backed by linked nodes.
type node struct {
	val  int
	next *node
}
type LinkedStack struct{ head *node }

func (s *LinkedStack) Push(x int) { s.head = &node{x, s.head} }
func (s *LinkedStack) Peek() int  { return s.head.val }
func (s *LinkedStack) Pop() int {
	x := s.head.val
	s.head = s.head.next
	return x
}

func main() {
	fmt.Println(useStack(&SliceStack{}))
	fmt.Println(useStack(&LinkedStack{}))
}
```

Both calls print `3 then 2`. The **behaviour** is fixed by the ADT; the **cost** depends on the data structure behind it. That's why the same ADT has several implementations: reading position `i` is one step in a slice but a walk of `i` nodes in a linked list, and a search tree keeps its keys sorted where a hash map doesn't, at the price of slower operations. In day-to-day DSA code you won't declare the interface: you'll use slices and maps directly, and the ADT is the way you *think* about them.

When you design a solution, think in two layers:

1. **Which operations do I need?** That picks the ADT: "I need to repeatedly take the smallest item" means a priority queue.
2. **Which implementation makes those operations cheap enough?** That picks the data structure.

---

## 5. The main algorithm-design techniques

Most interview problems are solved by one of a small number of techniques, or two combined. This is the map of the book:

| Technique | The idea in one line | Taught in |
| :--- | :--- | :-: |
| **Brute force** | Try every candidate. Always correct, often too slow, always your starting point | everywhere |
| **Hashing** | Remember what you've seen so you never search for it again | Ch 7 |
| **Prefix sums** | Precompute running totals so any range total is one subtraction | Ch 8 |
| **Sorting** | Put the data in order so structure appears (neighbours, runs, pairs) | Ch 9 |
| **Binary search** | Halve the search range at every step, on positions or on the answer itself | Ch 10 |
| **Two pointers, sliding window** | Move two indices across the data in one direction only | Ch 11 |
| **Stacks and monotonic structures** | Throw away elements that can never matter again | Ch 12 |
| **Recursion, backtracking** | Solve a problem using smaller copies of itself; build choices one at a time and undo them | Ch 6 |
| **Divide and conquer** | Split the input, solve the parts, combine the answers (merge sort) | Ch 9 |
| **Greedy** | Make the locally best choice at every step, when you can prove it's safe | Ch 26 |
| **Dynamic programming** | Solve each subproblem once, store it, build bigger answers from smaller ones | Ch 27–33 |
| **Graph search** | Model the problem as nodes and edges, then explore them (BFS, DFS, shortest paths) | Ch 21–25 |

You don't need to understand these yet. The point of the table is that every chapter adds one row's worth of tools, and by the end you'll recognise which row a new problem belongs to. The method for choosing between them on an unlabeled problem is in [Appendix C](appendix_c_problem_solving_method.md), which you'll read once you've learned enough techniques to choose between (after Ch 16).

---

## 6. What a DSA problem looks like

Every problem on LeetCode, in an online assessment (OA) or in an interview has the same parts:

| Part | What it tells you |
| :--- | :--- |
| **Statement** | The task: what you're given and what you must return |
| **Input / output format** | Exact types and shapes (an `[]int`, a `string`, a grid…) |
| **Examples** | Sample inputs with their correct outputs |
| **Constraints** | Limits on sizes and values, such as `1 ≤ n ≤ 10⁵`, `−10⁹ ≤ nums[i] ≤ 10⁹` |

The constraints are the most important line and the most often skipped. They tell you **how much work your solution is allowed to do** (n = 10⁵ rules out checking every pair) and **which types you need** (values up to 10⁹ summed over 10⁵ elements overflow 32 bits, though not Go's 64-bit `int`). Ch 2 turns constraints into a precise budget.

Problems come in two formats, and Ch 3 shows both in full:

* **Function style** (LeetCode, most interviews): you write one function, such as `func twoSum(nums []int, target int) []int`. The platform passes the input in and checks what you return.
* **Full-program style** (many OAs, CSES, Codeforces): you write `main`, read the input from standard input yourself, and print the answer.

A reliable way to start any problem:

1. Read the statement, then the constraints, then work one example **by hand**.
2. Write the **brute force**: the simplest solution that's obviously correct, even if slow.
3. Compare its cost with what the constraints allow. If it's too slow, find which part of it does wasted work, and use a technique to remove that waste.

That third step is what the technique chapters teach, one tool at a time.

---

## 7. How this book is organised

| Part | Chapters | What you get |
| :--- | :--- | :--- |
| **0 · Foundations** | 1–4 | This vocabulary, complexity analysis, and the Go you need |
| **I · Building blocks** | 5–6 | Arrays and strings fluently; recursion and backtracking |
| **II · Linear structures** | 7–16 | Hashing, prefix sums, sorting, binary search, two pointers, stacks, linked lists, intervals, heaps, design problems |
| **III · Bits and math** | 17–18 | Bit manipulation; number theory |
| **IV · Trees** | 19–20 | Binary trees, BSTs and tries |
| **V · Graphs** | 21–25 | BFS, DFS, topological order, shortest paths, union-find |
| **VI · Greedy and DP** | 26–33 | Greedy with proofs; dynamic programming in depth |
| **VII · Advanced** | 34–37 | Range queries, string algorithms, tree techniques |
| **VIII · Performance** | 38–40 | Recognising techniques, OA tactics, interview communication |

Two appendices teach *how to think* rather than a technique, and each is placed where it becomes useful:

* **[Appendix C: The problem-solving method](appendix_c_problem_solving_method.md):** read after Ch 16, before Mixed Set II, when you start solving problems without a topic label.
* **[Appendix D: Proving and breaking ideas](appendix_d_proofs_and_counterexamples.md):** read before Ch 26 (Greedy), where every rule has to be proved or refuted.

---

## 8. Self-check

<details><summary>1. What three things make up a data structure?</summary>

A memory layout, the operations it supports, and the cost of each operation. The layout determines the costs.
</details>

<details><summary>2. What's the difference between an ADT and a data structure? Give an example.</summary>

An ADT says *what* operations exist and what they mean; a data structure says *how* they're implemented. "Map" is an ADT; a hash table (Go's built-in `map`) and a balanced search tree are two data structures implementing it, with different costs and different iteration order.
</details>

<details><summary>3. Which of the five algorithm properties does "repeat until the array looks sorted" violate?</summary>

Definiteness ("looks sorted" isn't exact) and possibly finiteness (nothing guarantees it stops).
</details>

<details><summary>4. Binary search returns −1 for a target that is in the array. What's the most likely cause?</summary>

The array isn't sorted. Binary search is only correct on sorted input, and on unsorted input it fails silently.
</details>

<details><summary>5. You need to repeatedly remove the smallest element while also adding new ones. Which ADT, and which data structure?</summary>

A priority queue (the ADT), implemented by a binary heap (the data structure): `container/heap` in Go.
</details>

<details><summary>6. Why read the constraints before choosing an approach?</summary>

They decide how much work is allowed (and so which approaches are fast enough) and which types are safe (when a value can overflow). Ch 2 turns them into a precise budget.
</details>
