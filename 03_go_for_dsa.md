# Chapter 3 — Go for DSA: Essentials and Traps

> **Part 0** · Prerequisites: basic Go (variables, loops, `if`, functions, structs) · Used by: every chapter
> **Problems:** 2 worked · 22-item predict-the-output lab · 3 practice · 2 stretch (Pow and the stretch problems are in §21)

This chapter covers the Go you need for DSA, and the places where Go **silently** gives a wrong answer: no panic, no warning, just a wrong value that fails one hidden test out of fifty. Those bugs cost more OA points than wrong algorithms do. The aim is that from Ch 5 on, every mistake you make is a mistake of reasoning, never of language.

* **Part A — Essentials (§1–§8):** program shapes, input/output, types, slices, strings, functions, generics.
* **Part B — Where Go silently goes wrong (§9–§16):** overflow, division, floating point, equality, comparators, map keys, recursion depth.
* **Look up later (§21):** rare cases and competitive-programming extras. **Skip it on the first read.**

The containers (slices as lists, stacks and queues, heaps, maps, ordered maps) get their own chapter, Ch 4.

The code in this book sticks to features available in **Go 1.22**, because coding platforms are often a few versions behind the newest release. §21.7 lists the features to check before you rely on them.

---

# Part A — Essentials

## 1. Two program shapes

**LeetCode / interview shape.** You fill in one function. Input arrives as parameters, and you return the answer. No `main`, no I/O.

```go
func twoSum(nums []int, target int) []int {
	// ...
	return []int{0, 1}
}
```

**OA / CSES / HackerRank shape.** You write a complete program that reads **standard input** and writes **standard output**. It must be `package main` with a `func main()`. (CSES itself doesn't accept Go. Run its problems on your own machine with the sample input.)

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()

	// read input, solve, print output
	var n int
	fmt.Fscan(in, &n)
	fmt.Fprintln(out, n)
}
```

An unused import or an unused local variable is a **compile error** in Go. In a timed test, remove it, or assign it to the blank name: `_ = x`.

Most code blocks in this book show only the functions, without `package` and `import` lines. The packages you'll need are few: `fmt`, `bufio`, `os`, `slices`, `cmp`, `strings`, `strconv`, `math`, `math/bits`, `container/heap`.

## 2. Reading input

### 2.1 `fmt.Fscan`: simple, fast enough for most inputs

```go
in := bufio.NewReader(os.Stdin)

var n int
var word string
fmt.Fscan(in, &n)        // reads the next whitespace-separated value into n
fmt.Fscan(in, &word)     // one token
fmt.Fscan(in, &n, &word) // several at once
```

`Fscan` treats newlines as ordinary spaces, so it doesn't matter whether the numbers sit on one line or many. You must pass **pointers** (`&n`).

> **Never read straight from `os.Stdin`.** `fmt.Scan(&n)` works, but it is unbuffered: it asks the operating system for one byte at a time, and 10⁵ numbers can already be too slow. Always wrap `os.Stdin` in a `bufio.NewReader` and use `fmt.Fscan`.

With the buffer, `Fscan` is comfortable up to a few times 10⁵ numbers. Around 10⁶, use the faster reader in §21.1.

### 2.2 Very large inputs

For about 10⁶ values or more, there is a faster reader in §21.1. You don't need it now.

### 2.3 The input formats you'll meet

```go
in := bufio.NewReader(os.Stdin)

// (a) n, then n numbers (on one line or several: it doesn't matter)
var n int
fmt.Fscan(in, &n)
a := make([]int, n)
for i := range a {
	fmt.Fscan(in, &a[i])
}

// (b) T test cases
var t int
for fmt.Fscan(in, &t); t > 0; t-- {
	var m int
	fmt.Fscan(in, &m)
	// read and solve one test
}

// (c) a matrix of R rows and C columns
var rows, cols int
fmt.Fscan(in, &rows, &cols)
grid := make([][]int, rows)
for r := range grid {
	grid[r] = make([]int, cols)
	for c := range grid[r] {
		fmt.Fscan(in, &grid[r][c])
	}
}

// (d) a character grid, each row given as one word like "#..#."
board := make([][]byte, rows)
for r := range board {
	var row string
	fmt.Fscan(in, &row)
	board[r] = []byte(row)
}
```

Four rarer formats (sentences, reading to the end of the input, edge lists, `[1, 2, 3]` on one line) are in §21.2.

## 3. Writing output

`fmt.Println` writes to the operating system on every call, and printing 10⁵ lines with it can cost a full second. Buffer instead:

```go
out := bufio.NewWriter(os.Stdout)
defer out.Flush() // FORGET THIS AND NOTHING IS PRINTED

fmt.Fprintln(out, answer)
fmt.Fprint(out, x, " ", y, "\n")
fmt.Fprintf(out, "%.6f\n", value) // fixed decimals for real-valued answers
```

> **`os.Exit` skips deferred calls**, so `defer out.Flush()` never runs and the output is lost. Finish with a plain `return` from `main`.

Printing a slice the way judges expect (space-separated, not `[1 2 3]`):

```go
for i, x := range a {
	if i > 0 {
		out.WriteByte(' ')
	}
	out.WriteString(strconv.Itoa(x))
}
out.WriteByte('\n')
```

`fmt.Println(a)` prints `[1 2 3]`. That's useful for debugging and almost never the required output format.

### 3.1 The OA skeleton: rebuild this from memory

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()

	var t int
	for fmt.Fscan(in, &t); t > 0; t-- {
		var n int
		fmt.Fscan(in, &n)
		a := make([]int, n)
		for i := range a {
			fmt.Fscan(in, &a[i])
		}
		fmt.Fprintln(out, solve(a))
	}
}

func solve(a []int) int {
	sum := 0
	for _, x := range a {
		sum += x
	}
	return sum
}
```

Keep `solve` separate from the I/O. It lets you test `solve` directly, and that is exactly what the stress harness in Ch 5 does. For very large inputs, swap `Fscan` for the `FastReader` of §21.1.

### Worked J0 · [CSES Weird Algorithm](https://cses.fi/problemset/task/1068)

> Read `n` (`1 ≤ n ≤ 10⁶`). Repeat: if `n` is even, halve it; otherwise replace it with `3n + 1`. Print every value, including the first and the final `1`, on one line.

Two decisions decide whether this passes:

1. **The type.** The values climb far above `n`. Starting below 10⁶, the sequence peaks at about 5.7·10¹⁰, well past 32 bits. Go's `int` is 64-bit on every judge you'll meet, so it holds this easily. In a 32-bit type (`int32`, or `int` in Java and C++), `3 * n + 1` silently wraps, and the program may never reach 1.
2. **The output.** The sequence can have hundreds of terms; write it through a buffered writer.

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	out := bufio.NewWriter(os.Stdout)
	defer out.Flush()

	var n int
	fmt.Scan(&n) // a single number: no need for a buffered reader
	fmt.Fprint(out, n)
	for n != 1 {
		if n%2 == 0 {
			n /= 2
		} else {
			n = 3*n + 1 // no overflow below ~3·10^18
		}
		fmt.Fprint(out, " ", n)
	}
	fmt.Fprintln(out)
}
```

## 4. Basic types, literals and conversions

| Type | Bits | Range | Use it for |
| :--- | :-: | :--- | :--- |
| `int` | 64 | −2⁶³ … 2⁶³−1 ≈ **±9.2·10¹⁸** | The default for everything: indices, counts, values, sums |
| `int32` | 32 | −2³¹ … 2³¹−1 ≈ **±2.1·10⁹** | Halving the memory of a huge slice; problems about 32-bit behaviour |
| `uint32`, `uint64` | 32, 64 | 0 … 2ᵏ−1 | Bit problems (Ch 17), hashing (Ch 35) |
| `float64` | 64 | ~15–16 significant digits | Real-valued answers only (see §11) |
| `byte` (= `uint8`) | 8 | 0 … 255 | One ASCII character; what `s[i]` gives you |
| `rune` (= `int32`) | 32 | any Unicode character | What `for _, r := range s` gives you |
| `bool` | 8 | `true` / `false` | Flags, visited arrays |

(`int` is 32-bit only when compiling for a 32-bit machine. Judges are 64-bit.)

**Facts to know cold:** `math.MaxInt` ≈ 9.22·10¹⁸ and `math.MaxInt32 = 2 147 483 647`. 10⁹ · 10⁹ = 10¹⁸ fits in `int`; 10¹⁰ · 10⁹ does not.

**Literals.** `1_000_000_007` (underscores are allowed in numbers). `1e9` is an untyped constant: `var x int = 1e9` compiles, because the value is a whole number, but `x := 1e9` makes a **`float64`**. `'a'` is a character (a number); `"a"` is a string.

**Conversions are always written out.** Go never converts between number types for you:
* `var i int = 5; var f float64 = i` doesn't compile; write `float64(i)`. The same goes for `int` with `int32`, and `int` with `byte`.
* Narrowing keeps only the **low bits**, with no error: `int32(someInt)`, and `byte(x)` gives 44 when `x` holds 300.
* Converting a `float64` to an `int` truncates **toward zero**: a variable holding `-3.99` becomes `-3`.
* `string(65)` is **not** `"65"`; it's `"A"`, the character with that code. Use `strconv.Itoa(65)`.

**`byte` arithmetic.** A `byte` minus a `byte` is still a `byte`, so convert before mixing with an `int`:

```go
c := byte('d')
index := int(c - 'a')    // 3: the letter's position, for [26]int tables
next := byte('a' + 4)    // 'e'
digit := int('7' - '0')  // 7
asDigit := byte('0' + 5) // '5'
isLower := c >= 'a' && c <= 'z'
```

`freq[c-'a']++` works without converting, because any integer type may be used as an index. But bytes are **unsigned**: `'a' - c` on byte variables with `c > 'a'` wraps around to a large positive number instead of going negative (§9).

## 5. Arrays, slices and the `slices` package

You'll use **slices** almost everywhere. A fixed-size **array**, such as `[26]int`, is useful for small tables and as a map key (§15).

```go
a := make([]int, n) // length n, all 0; []bool → false, []string → "", pointers → nil
b := []int{3, 1, 2}
length := len(a)
var freq [26]int // an array: the size is part of the type

grid := make([][]int, rows) // a slice of rows, all nil so far
for r := range grid {
	grid[r] = make([]int, cols) // each row must be made separately
}
```

| Call | Does | Note |
| :--- | :--- | :--- |
| `for i := range a { a[i] = -1 }` | Fill | Go has no `fill` function |
| `slices.Sort(a)` | Sort ascending | To sort a part: `slices.Sort(a[l:r])` |
| `slices.SortFunc(a, cmpFunc)` | Sort by your own rule | §14 |
| `slices.Clone(a)` | Copy | For `[][]int` the copy is **shallow**: the rows are shared |
| `copy(dst, src)` | Copy elements | Copies only `min(len(dst), len(src))` of them |
| `slices.Equal(a, b)` | Compare contents | `a == b` doesn't compile for slices |
| `slices.Reverse(a)` | Reverse in place | — |
| `slices.Max(a)`, `slices.Min(a)` | Largest, smallest | **Panics** on an empty slice |
| `slices.Contains(a, x)`, `slices.Index(a, x)` | Linear search | O(n) |
| `slices.BinarySearch(a, x)` | First position with `a[i] >= x`, and whether `x` is there | Needs a sorted slice (Ch 10) |
| `min(x, y)`, `max(x, y)` | Built-in functions | Take any number of arguments, but not a slice |

**What a slice is.** A slice is a small header: a pointer to an array, a length and a capacity. Slicing (`a[l:r]`, half-open) makes a new header over the **same** array. Three consequences cause real bugs:

```go
a := []int{1, 2, 3, 4}
b := a[:2]        // shares memory with a
b[0] = 99         // a[0] is now 99 too
b = append(b, 77) // b still has capacity, so this OVERWRITES a[2]
fmt.Println(a, b) // [99 2 77 4] [99 2 77]
```

1. Changing an element through one slice changes it in every slice sharing the array.
2. `append` may write into shared memory (when there's spare capacity) or move to a new array (when there isn't). Always use the result: `a = append(a, x)`.
3. When you save a slice you'll keep modifying, save a **copy**: `slices.Clone(cur)`. This is the most common backtracking bug (Ch 6).

## 6. Strings, bytes and builders

A Go `string` is an **immutable** sequence of **bytes**. For plain ASCII text (nearly every problem), one byte is one character.

| Expression | Cost | Note |
| :--- | :-: | :--- |
| `len(s)`, `s[i]` | O(1) | `len` counts bytes; `s[i]` is a `byte` |
| `s[b:e]` | **O(1)** | Half-open. It shares memory instead of copying, which is safe because strings can't change |
| `s == t`, `s < t` | O(length) | Compares contents, alphabetically by byte |
| `s + t` | O(length of both) | Creates a new string |
| `[]byte(s)`, `string(b)` | O(n) | Each one copies |
| `strings.Contains`, `strings.Index`, `strings.HasPrefix` | O(n) or more | Avoid inside loops |
| `strconv.Itoa(42)`, `strconv.Atoi("42")` | — | number ↔ text; `Atoi` also returns an error |
| `strings.Split(s, ",")` | O(n) | Keeps empty parts: `"a,,b"` gives 3 parts, and `""` gives 1 (an empty one) |
| `strings.Fields(s)` | O(n) | Splits on runs of whitespace, never gives empty parts |
| `strings.Join(parts, ",")`, `strings.TrimSpace(s)`, `strings.Repeat(s, k)` | O(n) | — |

**Never build a string with `+=` in a loop.** Each `+=` copies the whole string so far, so n appends cost O(n²). Use a `[]byte`, or a `strings.Builder` when you only append:

```go
buf := []byte{}
buf = append(buf, 'x')               // amortised O(1)
buf = append(buf, "abc"...)          // append a whole string
buf = strconv.AppendInt(buf, 42, 10) // append a number
buf[0] = 'y'                         // O(1)
buf = buf[:len(buf)-1]               // drop the last byte: O(1)
slices.Reverse(buf)                  // O(n)
result := string(buf)

var sb strings.Builder // append-only, and String() doesn't copy
sb.WriteByte('x')
sb.WriteString("abc")
sb.WriteString(strconv.Itoa(42))
text := sb.String()
```

`[]byte` is the better default for DSA: you can also change, remove and reverse.

**Common string idioms:**

```go
// sort the characters of a string
chars := []byte(s)
slices.Sort(chars)
sorted := string(chars)

// frequency of lowercase letters (much faster than a map)
var freq [26]int
for i := 0; i < len(s); i++ {
	freq[s[i]-'a']++
}

// classify ASCII characters
isDigit := c >= '0' && c <= '9'
isLetter := c >= 'a' && c <= 'z' || c >= 'A' && c <= 'Z'
lower := c | 32 // for a letter: its lowercase form
```

> **`range` over a string gives runes, not bytes.** `for i, r := range s` decodes UTF-8: `r` is a `rune`, and for non-ASCII text `i` skips ahead. For ASCII problems, `for i := 0; i < len(s); i++` with `s[i]` keeps everything a `byte` and avoids type mix-ups.

## 7. Functions, slices as arguments, and state

**Go passes everything by value, but a slice's value is a header pointing at shared memory.** A function can change the *elements* of a slice you pass it, and the caller sees the change. If the function *appends* or reassigns its parameter, the caller's slice keeps its old length:

```go
func touch(arr []int) {
	arr[0] = 99          // visible to the caller: same array underneath
	arr = append(arr, 5) // invisible to the caller: only the local header changes
}
```

To hand back a grown slice, **return it** (`arr = grow(arr)`), or change a variable that a closure captures (below). Maps and pointers are shared too. **Arrays and structs are copied**: a `[26]int` parameter is a full copy.

**Returning several values** is built in: `func bounds(a []int) (int, int)`, then `lo, hi := bounds(a)`. For more than three, return a struct.

**Helper state: use a closure.** A recursive helper declared inside the function can read and change the outer variables, so you don't pass them along:

```go
func countLeaves(root *TreeNode) int {
	leaves := 0
	var dfs func(node *TreeNode) // declare first, so the body can call itself
	dfs = func(node *TreeNode) {
		if node == nil {
			return
		}
		if node.Left == nil && node.Right == nil {
			leaves++
		}
		dfs(node.Left)
		dfs(node.Right)
	}
	dfs(root)
	return leaves
}
```

`dfs := func(…) { … dfs(…) … }` doesn't compile: inside the body, `dfs` isn't declared yet. The `var` line is what makes recursion possible.

> **LeetCode trap:** LeetCode runs all test cases in one process. **Package-level variables keep their values between tests.** A global counter or memo table that you never reset produces a wrong answer on test 2 even though test 1 passes. Keep state inside the function.

> **Shadowing trap.** `:=` inside a block creates a **new** variable. `best := 0; if ok { best := 5; _ = best }` leaves the outer `best` at 0. To change an existing variable, use `=`.

## 8. Generics, closures and structs

**Generics: what the square brackets mean.** `func Max[T cmp.Ordered](a, b T) T` reads "for any type `T` that can be ordered with `<`". The type in brackets is a **type parameter**, and Go usually works it out from the arguments, so you write `Max(3, 5)`. A generic type is used with its element type filled in: `Heap[int]`, `TreeMap[string, int]`. You'll rarely write your own; the book's two generic templates (`Heap` and `TreeMap`, Ch 4) are used in many chapters.

**Function values and closures** are how you pass a sorting rule or a condition:

```go
slices.SortFunc(words, func(a, b string) int { return cmp.Compare(len(a), len(b)) })

i := sort.Search(n, func(i int) bool { return a[i] >= target }) // first i where the condition is true
```

**Structs** group a few values. They're the right choice for heap entries, queue entries and composite map keys, and they are compared **by value**:

```go
type Cell struct{ row, col int }

visited := map[Cell]bool{}
visited[Cell{2, 3}] = true
seen := visited[Cell{2, 3}] // true: compared by value
```

A struct in a slice or a map is a **copy** when you read it out. `for _, p := range people { p.age++ }` changes only the copies; write `people[i].age++`. For linked nodes (lists, trees), use pointers: `*ListNode`.

**Methods** attach a function to a type. Use a pointer receiver, `func (s *Stack) Push(x int)`, whenever the method changes the struct.

---

# Part B — Where Go silently goes wrong

## 9. Integer overflow

Integer arithmetic **wraps around** on overflow, with no panic. For a variable `x` holding `math.MaxInt`, `x + 1 == math.MinInt`.

**64-bit `int` removes most overflow bugs**, but not all of them. This is what's left:

1. **Products and sums above 9.2·10¹⁸.** Two values up to 10⁹ multiply safely (10¹⁸). Three don't, and neither do 10¹⁰ · 10⁹. Before writing a product, bound it.
2. **"Infinity" plus something.** `math.MaxInt + edgeWeight` wraps to a large negative number and corrupts a shortest-path computation. Use a sentinel that survives addition: `math.MaxInt / 4`, or `const inf = int(1e18)`.
3. **Narrow types.** `int32` and `byte` arithmetic wraps early:

```go
var a, b int32 = 1_000_000, 1_000_000
wrong := int64(a * b)        // -727379968: the multiplication happens in int32, THEN it's widened
right := int64(a) * int64(b) // 1000000000000: convert BEFORE the operation

x, y := byte('a'), byte('c')
gap := x - y             // 254, not -2: a byte can't be negative
fixed := int(x) - int(y) // -2
```

4. **Problems that say "32-bit integer".** The result must be checked against `math.MaxInt32` and `math.MinInt32` yourself, because Go's `int` won't wrap there. See Worked J1.

For a guard like "is `a * b > limit`?" with positive values that might overflow, test `a > limit/b` instead.

> **In interviews, still say the word "overflow".** Many interviewers think in Java or C++, where `int` is 32-bit. "Go's `int` is 64-bit, and the sum is at most 10¹⁴, so it fits" shows that you checked. It's also why the middle of a range is written `lo + (hi-lo)/2` in this book: with 64 bits `(lo+hi)/2` is safe too, but the habit carries over to every language.

**Constants are checked at compile time.** `var x int32 = 3_000_000_000` and `byte(300)` on a literal don't compile. The silent wrapping happens only with variables.

## 10. Division, remainder and modular arithmetic

Go's integer division **truncates toward zero**, and `%` takes the **sign of the dividend**:

| Expression | Result | Floor version |
| :--- | :-: | :--- |
| `7 / 2`, `7 % 2` | `3`, `1` | — |
| `-7 / 2`, `-7 % 2` | `-3`, `-1` | floor division gives `-4`, floor remainder gives `1` |
| `7 % -2` | `1` | — |

**Consequences:**
* `x % 2 == 1` is **false for negative odd `x`** (it's `-1`). Test oddness with `x%2 != 0`, or `x&1 == 1`.
* A remainder used as an index, or a hash bucket, must be made non-negative: `((x % m) + m) % m`. Go has no built-in floor remainder.
* `1 / 2` is `0`. For a real-valued result, convert first: `float64(a) / float64(b)`, not `float64(a / b)`.
* Integer division by zero **panics**. Floating-point division by zero gives `+Inf`.

**Ceiling division** for `a ≥ 0, b > 0`: `(a + b - 1) / b`.

**Modular arithmetic** (counting problems that say "modulo 10⁹ + 7"):

```go
const mod = 1_000_000_007

sum := (a + b) % mod            // a, b already in [0, mod)
diff := ((a-b)%mod + mod) % mod // subtraction can go negative: add mod back
prod := a * b % mod             // the product reaches ~10^18, which fits in int
```

Reduce after **every** multiplication, not just at the end. Ch 18 adds fast exponentiation and modular division.

## 11. Floating point

A `float64` has about 15–16 significant decimal digits and can't represent most decimals exactly. With variables `x, y, z := 0.1, 0.2, 0.3`, the test `x+y == z` is **false**. (With literals, `0.1+0.2 == 0.3` is `true`, because Go computes constants exactly at compile time. Don't let that fool you.)

* **Never compare floats with `==`.** Use `math.Abs(x-y) < 1e-9`. For large magnitudes, use a relative tolerance.
* **Avoid floats when integers will do.** To compare fractions `a/b < c/d` with `b, d > 0`, compare `a*d < c*b`. For slopes, store the reduced pair `(dy / g, dx / g)` (Ch 7, Max Points on a Line).
* **`math.Pow` takes and returns `float64`.** Don't use it for integer powers like 10¹⁸, because large results lose precision. Multiply in a loop, or use fast power (Ch 18).
* `math.Floor`, `math.Ceil` and `math.Round` return `float64`. `math.Round` rounds halves **away from zero** (`math.Round(-2.5)` is `-3`).

## 12. Bits and shifts: the Go-specific parts

Only needed for bit problems, so it is in §21.5. Read it together with Ch 17.

## 13. Equality

`==` in Go compares **values**, which removes a whole family of bugs. What's left is knowing what can be compared:

| Type | `==` | Notes |
| :--- | :-: | :--- |
| Numbers, `bool`, `string` | ✓ | Strings compare by content |
| Arrays, `[26]int` | ✓ | Element by element |
| Structs | ✓ | Field by field, if every field is comparable |
| Pointers | ✓ | **Same object**, not equal contents. `p == q` on two `*ListNode` asks "is it the same node?" |
| Slices, maps, functions | ✗ | Compile error, except against `nil`. Use `slices.Equal`, `maps.Equal` |

* **`nil` slice versus empty slice.** `var a []int` is `nil`; `a := []int{}` isn't. Both have length 0 and both work with `append` and `range`. Test emptiness with `len(a) == 0`, never with `a == nil`.
* **NaN is not equal to itself.** If `x != x`, then `x` is NaN.

## 14. Comparators

`slices.SortFunc` takes a function that returns a negative number, zero or a positive number. It must be **consistent**: never both `a < b` and `b < a`, it must be transitive, and comparing an element with itself must give 0. If it isn't, the result can be garbage, with no error.

```go
slices.SortFunc(a, func(x, y int) int { return cmp.Compare(x, y) }) // ascending
slices.SortFunc(a, func(x, y int) int { return cmp.Compare(y, x) }) // descending: swap the arguments
```

**Comparing by subtraction,** `return x - y`, is short and safe for ordinary 64-bit values, but wrong when the difference can overflow: extreme `int` values, or any `int32` values of opposite signs. `cmp.Compare` is never wrong, so the book always uses it.

**Several keys:**

```go
// people: []int{age, height}; sort by age ascending, then height descending
slices.SortFunc(people, func(p, q []int) int {
	if p[0] != q[0] {
		return cmp.Compare(p[0], q[0])
	}
	return cmp.Compare(q[1], p[1])
})

// strings by length, then alphabetically. cmp.Or returns the first non-zero value
slices.SortFunc(words, func(a, b string) int {
	return cmp.Or(cmp.Compare(len(a), len(b)), cmp.Compare(a, b))
})
```

**The older form** is `sort.Slice(a, func(i, j int) bool { return a[i] < a[j] })`. It works everywhere and you'll see it in many solutions. Two differences to remember: it receives **indices**, not elements, and it returns a **bool** meaning "strictly less". Returning `a[i] <= a[j]` breaks the rule above.

**What to know:**
* `slices.Sort`, `slices.SortFunc` and `sort.Slice` are **not stable**: equal elements may change their order. When the original order matters, use `slices.SortStableFunc`, or add the index as a last key.
* All of them are O(n log n) in the worst case, so no input can drive them to O(n²).
* For descending numbers, sorting ascending and calling `slices.Reverse(a)` is fine too.

## 15. Map keys

A map key must be **comparable** with `==`. The compiler checks this, so a bad key type is a compile error and not a silent bug.

| Key type | Works? | Notes |
| :--- | :-: | :--- |
| `int`, `string`, `byte`, `rune`, `bool` | ✓ | Standard |
| `struct{ r, c int }` | ✓ | Best choice for composite keys |
| `[2]int`, `[26]int` | ✓ | Arrays are values, so equal contents mean the same key. A `[26]int` letter count is an excellent anagram key |
| **`[]int`, `[]byte`** | ✗ | Doesn't compile. Convert a `[]byte` with `string(b)`; for a `[]int`, build a string, or copy it into an array of fixed size |
| `float64` | ✓ but avoid | Rounding makes equal values differ, and a NaN key can never be found again |
| Pointers | ✓ | Compares identity: right for "have I visited this node?" |
| A packed `int` | ✓ | Fastest. For grid cells: `row*cols + col` |

Hashing a `string` key costs O(length), and hashing a `[26]int` costs 26 numbers' worth.

## 16. Recursion depth

Each call uses stack memory. Go's stack starts small and **grows as needed, up to 1 GB** on 64-bit machines. A recursion 10⁶ calls deep is fine, and so is a DFS on a path-shaped graph with 10⁵ nodes. This is a real advantage: in Java or Python, the same recursion crashes at about 10⁴ to 10⁵ calls.

What can still go wrong:

* **Infinite recursion** (a missing base case) grows the stack to the limit, then stops the program with `goroutine stack exceeds 1000000000-byte limit`. This is a fatal error, and `recover` can't catch it.
* **Memory limits.** Each call takes roughly 100 bytes or more, so a depth of 10⁶ costs on the order of 100 MB, and growing the stack briefly needs both the old and the new copy. If the limit is tight, use an explicit stack.
* **Interviewers ask anyway.** "What if the tree is a chain of a million nodes?" expects you to know the O(depth) space cost and the iterative version. Ch 6, Ch 19 and Ch 21 show how to write it.

### Worked J1 · [Reverse Integer](https://leetcode.com/problems/reverse-integer/)

> Given a signed 32-bit integer `x`, return `x` with its digits reversed. If the result falls outside the 32-bit range, return 0. *Interview twist: assume you cannot use 64-bit integers.*

**With a 64-bit `int`,** build the result, then check the range once at the end:

```go
func reverse(x int) int {
	result := 0
	for x != 0 {
		result = result*10 + x%10 // x % 10 has the sign of x (§10), so negatives just work
		x /= 10
	}
	if result < math.MinInt32 || result > math.MaxInt32 {
		return 0
	}
	return result
}
```

The interview twist, without 64-bit integers, is in §21.6.

---

## 17. Predict-the-output lab

For each snippet, write down the exact output (or "compile error" / the panic) **before** running it. Snippets 5, 6 and 7 use §21, so skip them the first time.

```go
/* 1 */  var a int32 = 1_000_000; b := int64(a * a); fmt.Println(b)
/* 2 */  c := int64(a) * int64(a); fmt.Println(c)
/* 3 */  fmt.Println(-7/2, -7%2)
/* 4 */  x, m := -7, 3; fmt.Println((x%m+m)%m)
/* 5 */  var mn int32 = math.MinInt32; fmt.Println(-mn)
/* 6 */  one, k := 1, 64; fmt.Println(one<<k, one<<62)
/* 7 */  fmt.Println(1<<3 - 1)
/* 8 */  fmt.Println('a' + 'b')
/* 9 */  fmt.Println("a" + "b", 'a')
/* 10 */ s := "abc"; fmt.Println(s[0], string(s[0]), s[1:])
/* 11 */ p, q := byte('a'), byte('c'); fmt.Println(p-q, int(p)-int(q))
/* 12 */ f, g, h := 0.1, 0.2, 0.3; fmt.Println(f+g == h, 0.1+0.2 == 0.3)
/* 13 */ v := -3.7; fmt.Println(int(v), math.Round(-2.5))
/* 14 */ fmt.Println([2]int{1, 2} == [2]int{1, 2})      // and: []int{1, 2} == []int{1, 2} ?
/* 15 */ t := []int{1, 2, 3, 4}; u := t[:2]; u = append(u, 9); fmt.Println(t, u)
/* 16 */ w := []int{1, 2}; z := append(w, 3); z[0] = 7; fmt.Println(w, z)
/* 17 */ for i, r := range "é!" { fmt.Print(i, ":", string(r), " ") }; fmt.Println(len("é!"))
/* 18 */ arr := [2]int{1, 2}; brr := arr; brr[0] = 9; fmt.Println(arr[0])
/* 19 */ gr := [][]int{{1}, {2}}; hr := slices.Clone(gr); hr[0][0] = 7; fmt.Println(gr[0][0])
/* 20 */ fmt.Println(len(strings.Split("a,b,,c,,", ",")), len(strings.Fields(" a  b")), len(strings.Split("", ",")))
/* 21 */ best := 0; if true { best := 5; _ = best }; fmt.Println(best)
/* 22 */ fmt.Println(string(rune(65)), strconv.Itoa(65))
```

<details><summary>Answers</summary>

| # | Output | Why |
| :-: | :--- | :--- |
| 1 | `-727379968` | `a * a` is computed in `int32` and wraps; then it's widened (§9) |
| 2 | `1000000000000` | Converted first, so the multiplication is 64-bit |
| 3 | `-3 -1` | Truncation toward zero; `%` takes the dividend's sign (§10) |
| 4 | `2` | The non-negative remainder idiom (§10) |
| 5 | `-2147483648` | The smallest value has no positive twin (§21.3) |
| 6 | `0 4611686018427387904` | Shifting an `int` by 64 or more gives 0 (§21.5) |
| 7 | `7` | `<<` binds tighter than `-` in Go: `(1<<3) - 1`. In Java it's 4 (§21.5) |
| 8 | `195` | Characters are numbers: 97 + 98 |
| 9 | `ab 97` | `+` joins strings; a lone character prints as its code |
| 10 | `97 a bc` | `s[0]` is a `byte`, so it prints as a number (§6) |
| 11 | `254 -2` | Bytes are unsigned and wrap (§9) |
| 12 | `false true` | Variables use binary floating point; constants are exact (§11) |
| 13 | `-3 -3` | Conversion truncates toward zero; `Round` goes away from zero (§11) |
| 14 | `true`; the slice version is a **compile error** | Arrays compare by value; slices can't be compared (§13) |
| 15 | `[1 2 9 4] [1 2 9]` | `u` has spare capacity, so `append` overwrites `t[2]` (§5) |
| 16 | `[1 2] [7 2 3]` | `w` is full, so `append` moves to a new array and `z` no longer shares (§5) |
| 17 | `0:é 2:! 3` | `é` takes two bytes; `range` steps by characters, `len` counts bytes (§6) |
| 18 | `1` | Assigning an array copies it (§7) |
| 19 | `7` | `slices.Clone` is shallow: the rows are shared (§5) |
| 20 | `6 2 1` | `Split` keeps empty parts, even for `""`; `Fields` never gives any (§6) |
| 21 | `0` | `:=` made a new `best` inside the block (§7) |
| 22 | `A 65` | Converting a number to a string gives a character; `Itoa` gives the digits (§4) |
</details>

---

## 18. Version check for OA platforms

Only needed when a platform runs an old Go. The table is in §21.7.

---

## 19. Practice

Easiest first. Each problem exercises a trap from this chapter, and the key names it.

1. **[Sqrt(x)](https://leetcode.com/problems/sqrtx/)** *(Easy; uses binary search, so leave it until Ch 10 if that is new to you)*
2. **[String to Integer (atoi)](https://leetcode.com/problems/string-to-integer-atoi/)** *(Medium)*

Pow(x, n) and the two stretch problems are in §21.8.

<details><summary>Nudges</summary>

1. Sqrt: binary search on the answer. How big can `mid * mid` get, and does it fit in your type?
2. atoi: skip spaces, read an optional sign, read digits, and clamp to the 32-bit range **inside** the loop. The input can have 200 digits, so waiting until the end overflows even 64 bits.
</details>

<details><summary>Key</summary>

Sqrt → bound `mid * mid` (§9) · atoi → J1 guarded accumulation
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Sqrt(x)</summary>

**Idea.** Binary search on the answer. The answer is the largest `r` with `r · r ≤ x`, and that test is "yes" for small `r` and "no" from some point on. So keep the last `mid` that passed and move right; on a fail, move left.

```go
func mySqrt(x int) int {
	lo, hi, answer := 0, x, 0 // the answer lies in [0, x]
	for lo <= hi {
		mid := lo + (hi-lo)/2
		if mid*mid <= x { // mid <= 2^31, so mid*mid <= 2^62: it fits in a 64-bit int
			answer = mid // mid fits; try something bigger
			lo = mid + 1
		} else {
			hi = mid - 1
		}
	}
	return answer
}
```

**Complexity:** O(log x) time, O(1) space.

**Trap:** `mid * mid` is only safe because Go's `int` has 64 bits. In a 32-bit type it overflows once `mid` reaches 46 341, turns negative and passes the test. The portable form is `mid <= x / mid`, with `mid ≥ 1`. Test `x = 0`, `x = 1` and `x = 2147483647` (answer 46340).

</details>

<details><summary>Solution 2 · String to Integer (atoi)</summary>

**Idea.** Three plain steps: skip the spaces, read one optional sign, read digits until the first non-digit. After each digit, check whether the magnitude has passed the 32-bit limit. If it has, clamp at once.

```go
func myAtoi(s string) int {
	i, n := 0, len(s)
	for i < n && s[i] == ' ' { // 1. skip leading spaces
		i++
	}
	sign := 1
	if i < n && (s[i] == '+' || s[i] == '-') { // 2. at most one sign
		if s[i] == '-' {
			sign = -1
		}
		i++
	}
	result := 0 // the magnitude, built digit by digit
	for i < n && s[i] >= '0' && s[i] <= '9' {
		result = result*10 + int(s[i]-'0')
		// 3. Clamp INSIDE the loop: 200 digits would overflow 64 bits as well.
		if result > math.MaxInt32 {
			if sign == 1 {
				return math.MaxInt32
			}
			return math.MinInt32
		}
		i++
	}
	return sign * result
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** One check is enough for both signs. `"-2147483648"` trips it on its last digit and returns `MinInt32`, which is the right answer. Checking only after the loop fails on long inputs, because the value wraps around several times on the way. Test `"+-12"` → 0, `"   -042"` → −42, `"2147483648"` → 2147483647 and `"-91283472332"` → −2147483648.

</details>

---

## 20. Ready to move on when

- [ ] I score at least 17 of 19 on the lab (§17, without snippets 5, 6 and 7) without running anything.
- [ ] I can write the **OA skeleton** (§3.1) from a blank file in under 5 minutes, compiling first try.
- [ ] I can explain, without notes, what goes wrong with each of these: `int64(a * b)` on `int32` values · `b := a[:2]; b = append(b, x)` · saving `cur` instead of `slices.Clone(cur)` · `x%2 == 1` for odd · `best := …` inside an `if` · package-level memo tables on LeetCode.

---

## 21. Look up later

Nothing here is needed to start DSA. Skip it on the first read, and come back when a problem sends you.

### 21.1 `FastReader`: for very large inputs

`bufio.Scanner` can split its input into words, and `strconv.Atoi` turns a word into a number. Together they are several times faster than `Fscan`. You don't need to memorise it; copy it from here when an input is really that large.

```go
type FastReader struct{ sc *bufio.Scanner }

func NewFastReader(r io.Reader) *FastReader {
	sc := bufio.NewScanner(r)
	sc.Buffer(make([]byte, 1<<16), 1<<25) // allow tokens up to 32 MB; the default limit is 64 KB
	sc.Split(bufio.ScanWords)             // tokens are separated by any whitespace
	return &FastReader{sc}
}

// Next returns the next token, or false at the end of the input.
func (f *FastReader) Next() (string, bool) {
	ok := f.sc.Scan()
	return f.sc.Text(), ok
}

func (f *FastReader) Int() int {
	f.sc.Scan()
	x, _ := strconv.Atoi(f.sc.Text())
	return x
}
```

> **The 64 KB trap.** Without the `sc.Buffer` line, a `Scanner` stops with an error at any single token longer than 64 KB. `Scan()` just returns `false`, so a string of 10⁵ characters silently reads as empty.

### 21.2 More input formats

These continue the list in §2.3, with the same reader `in`.

```go
// (e) a line that contains spaces (a sentence, a name)
sentence, _ := in.ReadString('\n')
sentence = strings.TrimSpace(sentence)

// (f) read numbers until the input ends
for {
	var x int
	if _, err := fmt.Fscan(in, &x); err != nil {
		break // end of input
	}
	// ...
}

// (g) an edge list with 1-indexed vertices: convert to 0-indexed immediately
var vertices, edges int
fmt.Fscan(in, &vertices, &edges)
for i := 0; i < edges; i++ {
	var u, v int
	fmt.Fscan(in, &u, &v)
	u, v = u-1, v-1
	// add edge u-v
}

// (h) an array written as "[1, 2, 3]" on one line (some company OAs)
raw, _ := in.ReadString('\n')
raw = strings.Trim(strings.TrimSpace(raw), "[]") // "1, 2, 3"
parsed := []int{}
for _, part := range strings.Split(raw, ",") {
	if x, err := strconv.Atoi(strings.TrimSpace(part)); err == nil {
		parsed = append(parsed, x)
	}
}
```

> **The leftover-newline trap.** `Fscan` reads the number but leaves the newline after it. If a sentence (format (e) or (h)) comes after a number, the first `ReadString('\n')` returns only that leftover line end. Call it once to throw away the rest of the line, then read the sentence.

### 21.3 Two rare overflow cases

1. **Unsigned numbers never go below zero.** `for i := uint(5); i >= 0; i--` never ends. `len()` returns an `int`, so `len(a) - 1` is safely `-1` for an empty slice.
2. **`math.MinInt` has no positive twin:** negating it gives `math.MinInt` again.

### 21.4 Exact integer square root

**Integer square root:** `math.Sqrt` can be off by one for large inputs. Correct it:

```go
r := int(math.Sqrt(float64(x))) // x up to ~10^18
for r*r > x {
	r--
}
for (r+1)*(r+1) <= x {
	r++
}
```

### 21.5 Bits and shifts: the Go-specific parts

Ch 17 covers bit manipulation properly. These are the parts where Go itself surprises people:

* **Shifting too far gives 0**, not a wrap-around: for an `int` variable `x`, `x << 64 == 0`. Shifting by a negative amount panics.
* **`>>` copies the sign bit for signed types** and shifts in zeros for unsigned types. There is no `>>>`: convert first, `uint32(x) >> k`.
* **Precedence is friendlier than in C or Java.** `&` and `<<` bind as tightly as `*`, so `x&1 == 0` means `(x&1) == 0`, and `1<<n - 1` means `(1<<n) - 1`. Note that Java and C++ read that last one as `1 << (n-1)`.
* **`^` is both XOR and NOT:** `a ^ b` is XOR, and `^a` flips every bit (other languages write `~a`). **`a &^ b`** clears in `a` the bits that are set in `b`.
* Useful functions, all in `math/bits` and all on unsigned types: `bits.OnesCount(uint(x))`, `bits.TrailingZeros(uint(x))`, `bits.Len(uint(x))`. `strconv.FormatInt(int64(x), 2)` prints the binary form.

### 21.6 Reverse Integer without 64-bit integers

This is the interview twist of Worked J1.

**Without 64-bit integers,** check *before* each step that `result * 10 + digit` will stay in range. `math.MaxInt32 = 2147483647`, so `MaxInt32 / 10 = 214748364` with last digit 7. `math.MinInt32 = -2147483648`, so `MinInt32 / 10 = -214748364` (truncated toward zero) with last digit −8.

```go
func reverse32(x int32) int32 {
	var result int32
	for x != 0 {
		digit := x % 10 // in [-9, 9], same sign as x
		x /= 10
		if result > math.MaxInt32/10 || (result == math.MaxInt32/10 && digit > 7) {
			return 0
		}
		if result < math.MinInt32/10 || (result == math.MinInt32/10 && digit < -8) {
			return 0
		}
		result = result*10 + digit // proven in range by the two checks
	}
	return result
}
```

The technique here, **guarding the next operation instead of detecting overflow afterwards**, also solves String to Integer (atoi) and Divide Two Integers in the practice set.

### 21.7 Version check for OA platforms

| Feature | Needs Go |
| :--- | :-: |
| Generics (`func f[T any]`) | 1.18 |
| Built-in `min`, `max`, `clear`; packages `slices`, `maps`, `cmp` | 1.21 |
| `for i := range n` over an integer; `cmp.Or`; a fresh loop variable per iteration | 1.22 |
| `slices.Sorted`, `slices.Collect`, `maps.Keys` as an iterator | 1.23 *(not used in this book)* |

Print `runtime.Version()` on an unfamiliar platform before you start. If it shows something older than 1.21, use `sort.Slice` and `sort.Ints` instead of the `slices` package, write your own `min` and `max`, and write `for i := 0; i < n; i++`. Below 1.18, write the heap template (Ch 4 §4) for one concrete type instead of `T`.

> **The loop-variable trap in old Go.** Before 1.22, all iterations of a `for` loop shared **one** variable, so closures and `&x` taken in a loop all saw its last value. On an old platform, write `x := x` at the top of the loop body.

### 21.8 Three more practice problems

1. **[Pow(x, n)](https://leetcode.com/problems/powx-n/)** *(Medium; easier after Ch 18 §4)*
2. **[Divide Two Integers](https://leetcode.com/problems/divide-two-integers/)** *(Medium, stretch)*
3. **[Fraction to Recurring Decimal](https://leetcode.com/problems/fraction-to-recurring-decimal/)** *(Medium, stretch)*

<details><summary>Nudges</summary>

1. Pow: multiplying |n| times is too slow (|n| can be 2·10⁹). Halve the exponent instead: xⁿ = (x · x)^(n/2) when n is even, and x · (x · x)^(n/2) when n is odd, so about log₂ |n| ≈ 31 steps (Ch 18 §4 proves and generalises this "fast power"). For negative n, work with 1 / x and |n|.
2. Divide: the only answer outside the 32-bit range is `-2³¹ / -1`. Then subtract doubled multiples of the divisor.
3. Fraction: work with absolute values and handle the sign separately. Store each remainder's position in the output in a map (Ch 4 §5) so you can tell where the repetition starts.
</details>

<details><summary>Key</summary>

Pow → halve the exponent · Divide → J1 edge case `-2³¹ / -1` · Fraction → signs (§10) + hashing remainders
</details>

<details><summary>Solution 1 · Pow(x, n)</summary>

**Idea.** Fast power. Each loop step halves the exponent: if it is odd, one `x` goes into the result; then the base is squared. That is xⁿ = (x · x)^(n/2), times one extra `x` when n is odd, so about 31 steps instead of 2·10⁹. A negative exponent becomes a positive one with base `1 / x`.

```go
func myPow(x float64, n int) float64 {
	if n < 0 {
		x = 1 / x // x^(-n) = (1/x)^n
		n = -n    // safe: |n| <= 2^31 fits easily in a 64-bit int
	}
	result := 1.0
	for n > 0 {
		if n%2 == 1 {
			result *= x // odd exponent: take one x out
		}
		x *= x // x^n = (x·x)^(n/2)
		n /= 2
	}
	return result
}
```

**Complexity:** O(log |n|) time, O(1) space.

**Trap:** Forgetting to make `n` positive: `n%2` is `-1` for a negative odd `n` and the loop condition fails at once, so the answer would be 1. In a 32-bit language, negating `n = -2³¹` overflows as well; mention it in an interview. Test `myPow(1.0, -2147483648)` → 1 and `myPow(2.0, -2147483648)` → 0.

</details>

<details><summary>Solution 2 · Divide Two Integers</summary>

**Idea.** Handle the single out-of-range answer, `-2³¹ / -1`, first. Then work with absolute values. Repeatedly double the divisor while it still fits in what's left, subtract that biggest chunk, and add the matching power of two to the quotient. This is long division in base 2, using only addition and subtraction.

```go
func divide(dividend int, divisor int) int {
	if dividend == math.MinInt32 && divisor == -1 { // the one answer that doesn't fit in 32 bits
		return math.MaxInt32
	}
	negative := (dividend < 0) != (divisor < 0)
	a, b := max(dividend, -dividend), max(divisor, -divisor) // absolute values
	quotient := 0
	for a >= b {
		chunk, times := b, 1   // chunk = b · times
		for chunk+chunk <= a { // double while the doubled chunk still fits
			chunk += chunk
			times += times
		}
		a -= chunk // take the biggest doubled chunk out
		quotient += times
	}
	if negative {
		return -quotient
	}
	return quotient
}
```

**Complexity:** O(log² n) time: up to 31 chunks, each found by up to 31 doublings. O(1) space.

**Trap:** The true answer of `-2³¹ / -1` is 2³¹, one more than the largest 32-bit value, so it must return 2147483647. Go won't overflow there on its own, so you have to test for it. Also test `-2147483648 / 1`, `-2147483648 / -2147483648` and `1 / -2147483648`.

</details>

<details><summary>Solution 3 · Fraction to Recurring Decimal</summary>

**Idea.** Do long division by hand. After the integer part, each step multiplies the remainder by 10 and writes one digit. The digits depend only on the remainder, so the first time a remainder comes back, everything from its first appearance repeats. A map from remainder to the position of its digit tells you where to put the `(`.

```go
func fractionToDecimal(numerator int, denominator int) string {
	if numerator == 0 { // avoids "-0"
		return "0"
	}
	buf := []byte{}
	if (numerator < 0) != (denominator < 0) {
		buf = append(buf, '-')
	}
	num, den := max(numerator, -numerator), max(denominator, -denominator)
	buf = append(buf, strconv.Itoa(num/den)...) // the integer part
	remainder := num % den
	if remainder == 0 {
		return string(buf)
	}
	buf = append(buf, '.')
	positionOf := map[int]int{} // remainder -> index in buf of the digit it produces
	for remainder != 0 {
		if start, ok := positionOf[remainder]; ok { // seen this remainder before: digits repeat from there
			return string(buf[:start]) + "(" + string(buf[start:]) + ")"
		}
		positionOf[remainder] = len(buf)
		remainder *= 10 // long division: bring down a 0
		buf = append(buf, byte('0'+remainder/den))
		remainder %= den
	}
	return string(buf) // the decimal ended
}
```

**Complexity:** O(d) time and space, where d is the number of digits written (at most the denominator, since there are only that many remainders).

**Trap:** Work out the sign separately. With a negative remainder, `'0' + remainder/den` isn't a digit at all. Return `"0"` early so that `0 / -5` doesn't print `"-0"`. Use the two-value map read (`start, ok`), because a plain read returns 0 for a missing key. Test `-50 / 8` → `"-6.25"`, `1 / 6` → `"0.1(6)"` and `-2147483648 / -1` → `"2147483648"`.

</details>
