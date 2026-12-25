# Chapter 5 — Arrays, Strings & Implementation

> **Part I** · Prerequisites: Ch 1–2. The Go this chapter needs is in its first section.
> **Problems:** 6 worked (1 ★) · 16 practice · 1 stretch

Arrays and strings aren't a technique. They're the material almost every problem is made of. This chapter makes handling them **automatic**: traversing, building, parsing and transforming them in place, without fumbling. It also introduces the most important tool in the book: the **stress-testing harness**, which finds the bugs your eyes can't.

Three things you'll be able to do by the end:

1. **Build a dynamic array from scratch**, and explain exactly why `add` is O(1) on average.
2. **Write grid and string code that is correct the first time**, because every loop has a stated invariant and every boundary has a reason.
3. **Prove your solution matches a brute force on 100 000 random inputs**, in the five minutes after you finish coding.

---

## Go for this chapter

You don't need all of Ch 3 and Ch 4 before starting here. This section is the part this chapter uses: what each thing is, why it exists, and the few methods you'll actually type. The comments show the Python equivalent where there is one. Every snippet was run on Go 1.27, and the outputs shown are real. Your own files need `package main` and an `import` for each package used; your editor can add the imports for you.

### Arrays and slices

An **array** in Go is a fixed-size row of values of one type, such as `[5]int`. You'll rarely use one directly. A **slice**, written `[]int`, is a view of an array that can also grow, and it's the closest match to Python's `list`. This book says "array" for the idea and uses slices in the code.

```go
a := make([]int, 5)   // five ints, all 0. Numbers start at 0, booleans at false, strings at "", pointers at nil
b := []int{7, 2, 9}   // create and fill in one go
a[0] = 4              // indexes run 0 .. len(a) - 1
n := len(b)           // 3
for i, x := range b { // every index and element in order   (Python: for i, x in enumerate(b))
	fmt.Println(i, x)
}
for _, x := range b { // only the elements                  (Python: for x in b)
	fmt.Println(x)
}
```

A **2D array** is an array whose elements are arrays, one per row:

```go
grid := make([][]int, 3) // 3 rows, not created yet: each one is an empty nil slice
for r := range grid {
	grid[r] = make([]int, 4) // give every row its 4 columns, all 0
}
rows := len(grid)    // 3
cols := len(grid[0]) // 4: the length of row 0, i.e. the number of columns
grid[r][c] = 1       // row r, column c

tri := make([][]int, 3) // rows may have different lengths (a "jagged" array, as in Pascal's Triangle)
for r := range tri {
	tri[r] = make([]int, r+1)
}
fmt.Println(tri) // [[0] [0 0] [0 0 0]]
```

The helpers you'll use are built in or come from the `slices` package:

| Call | What it does |
| :--- | :--- |
| `fmt.Println(a)` | Prints `[7 2 9]`; it works for 2D slices too |
| `append(a, x)` | A slice with `x` added at the end. Always assign it back: `a = append(a, x)` |
| `for i := range a { a[i] = -1 }` | Sets every element to −1 (there's no `fill` function) |
| `slices.Sort(a)` | Sorts `a` itself, ascending |
| `a[l:r]` | A **view** of elements `l` to `r − 1`. It shares memory with `a`: changing one changes the other (Ch 3 §5) |
| `slices.Clone(a)` | A **new** slice with the same elements |
| `slices.Equal(a, b)` | Same length and same elements? `a == b` doesn't compile for slices. |
| `copy(dst, src)` | Copies elements from `src` to `dst`, as many as fit; correct even when they overlap in the same array |

**A function that receives a slice works on the same elements, not on a copy.** If it changes an element, the caller sees the change (Ch 3 §7).

### Building your own small type

§0.2 writes a type, `IntList`. The pieces that may be new:

* **A struct** groups variables that belong together: `type IntList struct { data []int; size int }`. A **method** is a function attached to it: `func (l *IntList) Add(x int)`. The `*` means the method gets a pointer to the struct, so its changes last. Always use `*` for methods that change something.
* **`panic("…")`** stops the program and reports an error, like an uncaught `raise` in Python. In real backend code you'd return an `error` instead; for DSA structures, a panic on misuse is fine.
* **`x++` is a statement in Go, not a value.** `data[size++] = x` doesn't compile; write two lines, `data[size] = x` and then `size++`.

### Strings and characters

A **`string`** is a piece of text, and it's **immutable**: nothing changes it. `strings.TrimSpace` and the rest return a *new* string and leave the original alone.

```go
s := "  the sky  "
n := len(s)                        // 11
ch := s[2]                         // 't': one byte, printed as its number, 116
t := strings.TrimSpace(s)          // "the sky": spaces removed from both ends
sub := "the sky"[4:7]              // "sky": from index 4 up to, not including, 7   (Python: s[4:7])
words := strings.Fields(s)         // ["the" "sky"]: split on runs of whitespace; extra spaces do no harm
parts := strings.Split("a,b", ",") // ["a" "b"]: split on an exact separator
same := s == t                     // compares the text
chars := []byte(s)                 // a copy that you *can* change; string(chars) turns it back
```

A **`byte`** holds one plain (ASCII) character. It's written in single quotes, `'a'`, and it is a number, the character code: `'a'` is 97, `'b'` 98, …, `'0'` is 48. So you can do arithmetic on characters:

```go
i := int(c - 'a')     // 'a'→0, 'b'→1, …, 'n'→13: an index into [26]int   (Python: ord(c) - ord('a'))
d := int(c - '0')     // '7' → 7: a digit character to its value
next := byte('a' + 2) // 'c'                                              (Python: chr(ord('a') + 2))
text := string(next)  // "c": a byte becomes a one-character string
isDigit := c >= '0' && c <= '9'
```

### `[]byte`: a string you can change

Because a `string` can't change, `s += "x"` makes a whole new copy each time, so building an n-character string that way costs O(n²). A **`[]byte`** is a growable array of characters (the same idea as `IntList` in §0.2), so adding to the end is O(1) on average. Build with it, then convert once at the end. (Python's version of this is collecting pieces in a list and calling `"".join(parts)`.)

```go
buf := []byte("sky")                   // start from a string, or from []byte{}
buf = append(buf, ' ')                 // one character
buf = append(buf, "is"...)             // a whole string: note the three dots
buf = append(buf, strconv.Itoa(42)...) // a number: "sky is42"
n := len(buf)                          // 8
buf[0] = 'S'                           // "Sky is42"
slices.Reverse(buf)                    // reverses in place: "24si ykS"
out := string(buf)                     // back to a string when you're done
buf = append(buf, s[start:end]...)     // append only s[start:end]
```

### `append`: the list that grows

A slice is also Go's built-in **dynamic array**: the thing you build yourself in §0.2. You start with an empty one and `append`:

```go
list := []int{}
```

Three things to know about it:

* **`append` returns the new slice, and you must keep it.** `append(list, 5)` alone doesn't compile; write `list = append(list, 5)`. When the memory behind the slice is full, `append` moves everything to a bigger block, and the result points there.
* **Length and capacity.** `len(list)` is how many elements you have. `cap(list)` is how many fit before the next move. You rarely need `cap`, except to understand §0.2.
* **`make([]int, n)` already contains n zeros.** Appending to it adds *after* them. Use `[]int{}` or `make([]int, 0, n)` when you plan to append.

```go
list = append(list, 10, 20, 30)    // [10 20 30]                          (Python: append)
x := list[1]                       // 20
list[1] = 25                       // [10 25 30]
n := len(list)                     // 3
list = slices.Insert(list, 0, 5)   // insert at index 0: [5 10 25 30], O(n) because everything shifts
last := list[len(list)-1]          // 30
list = list[:len(list)-1]          // remove the last element: O(1)       (Python: pop)
found := slices.Contains(list, 25) // true, but O(n): it scans the whole list
fmt.Println(list)                  // [5 10 25]
slices.Sort(list)                  // sorts the list itself
```

A **list of lists**, which Pascal's Triangle returns as `[][]int`:

```go
rows := [][]int{}
rows = append(rows, []int{})     // add an empty row
rows[0] = append(rows[0], 1)     // put 1 into row 0: [[1]]
rows = append(rows, []int{1, 1}) // a row built from given values: [[1] [1 1]]
```

Two traps to know now:

* **Two slices can share the same elements.** After `b := a`, or `b := a[:2]`, writing `b[0] = 9` changes `a[0]` too. Use `slices.Clone(a)` when you need an independent copy.
* **`range` gives you copies.** `for _, x := range a { x *= 2 }` changes nothing in `a`. Write `for i := range a { a[i] *= 2 }`.

### `map`: "have I seen this?" in O(1)

A **`map`** stores key–value pairs and finds a key in O(1) on average, where a list would scan everything. It's Python's `dict`. Go has no separate set type: a map from the value to `true` does the job of Python's `set()`. How it manages that is hashing, the subject of Ch 7; for now, use it.

```go
seen := map[int]bool{}
seen[3] = true // add
if seen[3] {   // true: 3 is in the set. A missing key reads as false  (Python: 3 in seen)
	fmt.Println("already there")
}
delete(seen, 3)   // remove
size := len(seen) // 0
```

To store a **grid cell (x, y)**, as Walking Robot needs, use a small **struct** as the key. Structs compare by their values, so this just works (Ch 3 §8).

```go
type Cell struct{ x, y int } // declare it once, next to your functions

blocked := map[Cell]bool{}
blocked[Cell{2, 4}] = true
hit := blocked[Cell{2, 4}] // true

blocked2 := map[[2]int]bool{} // the shorter alternative: a fixed-size array as the key
blocked2[[2]int{2, 4}] = true
```

**A slice can't be a key.** `map[[]int]bool` doesn't compile, because slices can't be compared with `==`. Use a struct or a fixed-size array such as `[2]int` (Ch 3 §15).

### `math/rand`: for the stress-test harness in §6

```go
rng := rand.New(rand.NewSource(42)) // the seed: the same seed gives the same numbers on every run
x := rng.Intn(7)                    // 0 to 6: the bound itself is excluded   (Python: random.randrange(7))
y := rng.Intn(7) - 3                // −3 to 3
coin := rng.Intn(2) == 0            // true or false
```

### Numbers: how big an `int` gets

An `int` in Go has 64 bits and holds about ±9.2 × 10¹⁸ (`math.MaxInt`, `math.MinInt`). Past that it silently **wraps around** to a wrong value; Python integers never do this. Nearly every sum and product in this book fits. The smaller types don't have that room: an `int32` stops at about ±2.1 × 10⁹, and a `byte` at 255.

```go
r, cols := 100_000, 100_000 // underscores are only for readability
cells := r * cols           // 10000000000: fine in Go. Java's and C++'s 32-bit int would wrap here

var p, q int32 = 100_000, 100_000
bad := p * q                // 1410065408: wrapped, wrong
good := int64(p) * int64(q) // 10000000000: convert BEFORE multiplying, not after
```

And `%` keeps the sign of the left side: with `x := -1`, `x % 4` is `-1` in Go (Python gives 3). That's why §1 turns left with `(d + 3) % 4` (Ch 3 §9–10).

### Function values, used in §6

* A function can be passed around like any other value: `less := func(a, b int) bool { return a < b }`, then `less(1, 2)`. Go calls this a *function value* (Ch 3 §8).
* `slices.SortFunc(a, func(x, y int) int { … })` sorts by your own rule. The function you pass is a **comparator**: given two items, it returns a negative number if `x` should come first, a positive one if `y` should, and 0 for a tie (Ch 3 §14).

---

## 0. From zero: how arrays work

### 0.1 The array

An array is **one contiguous block of memory** holding `n` values of the same type. Element `i` lives at

> address of `a[i]` = address of `a[0]` + `i` × (size of one element)

so reaching *any* index is a single multiplication and addition: **O(1)**, however big the array is. For `a := []int{7, 2, 9, 4, 1}` (8 bytes per `int`), starting at address 1000:

```text
index:      0      1      2      3      4
          +------+------+------+------+------+
a ──────► |  7   |  2   |  9   |  4   |  1   |      len(a) = 5
          +------+------+------+------+------+
address:  1000   1008   1016   1024   1032

a[3] is at 1000 + 3 × 8 = 1024: computed directly, never searched for.
```

The variable `a` doesn't hold the values. It holds a small header with a **pointer** (the arrow) to the block, plus the length and capacity. That's why passing a slice to a function lets the function change your elements (Ch 3 §7).

**Inserting in the middle** is what's expensive. Inserting 5 at index 1 means opening a gap, so every later element moves one slot right, starting from the end:

```text
before:            [ 7 | 2 | 9 | 4 | 1 | _ ]       _ = spare slot
shift 1 → slot 5   [ 7 | 2 | 9 | 4 | 1 | 1 ]
shift 4 → slot 4   [ 7 | 2 | 9 | 4 | 4 | 1 ]
shift 9 → slot 3   [ 7 | 2 | 9 | 9 | 4 | 1 ]
shift 2 → slot 2   [ 7 | 2 | 2 | 9 | 4 | 1 ]
write 5 at 1       [ 7 | 5 | 2 | 9 | 4 | 1 ]       4 moves for n = 5: O(n) in the worst case
```

Shifting from the **end** backwards matters: going forwards would overwrite 9 with 2 before 9 had been moved. Direct addressing and shifting together explain the whole cost table:

| Operation | Cost | Why |
| :--- | :-: | :--- |
| Read or write `a[i]` | O(1) | One address calculation |
| Find a value (unsorted) | O(n) | Nothing tells you where it is, so you look everywhere |
| Insert or delete in the middle | O(n) | Everything after the position must shift by one |
| Insert or delete at the end | O(1) | Nothing shifts, *if there's spare room* (see §0.2) |

Go adds two things on top: every slice knows its length, and every access is **bounds-checked**. Reading `a[n]` panics with `index out of range` instead of reading garbage memory, as C would.

**2D slices are slices of slices.** A `[][]int` with R rows and C columns is one slice of R row headers, each pointing to a separate block of C ints. Each row is contiguous, but the rows are not contiguous with each other. For 3 rows and 4 columns:

```text
g ──► +---+
      | ●─┼──► [ 0 | 0 | 0 | 0 ]     g[0]      g[r][c]: follow g[r], then index c
      +---+
      | ●─┼──► [ 0 | 0 | 0 | 0 ]     g[1]      len(g)    = 3 (rows)
      +---+
      | ●─┼──► [ 0 | 0 | 0 | 0 ]     g[2]      len(g[0]) = 4 (columns)
      +---+
```

Two consequences:
* Rows can have **different lengths** (jagged arrays), and `len(g[r])` is the length of row `r`.
* **Traverse row by row** (`for r … for c …`), not column by column. Reading along a row uses memory the CPU has just loaded; jumping between rows doesn't. On a 4000 × 4000 grid the column-first loop can be several times slower, with the same Big-O.
* `g := make([][]int, 3)` makes 3 **nil** rows, not a grid. Each row must be created before use.

### 0.2 The dynamic array: building one yourself

A plain array has a fixed size. `append` gives you an array that **grows**. Here's the whole trick:

* Keep an internal array (the **capacity**) that is usually larger than the number of elements actually stored (the **size**).
* Appending writes into the spare room: O(1).
* When the room runs out, allocate a **bigger** array, copy everything across (O(n) for that one append), and continue.

Appending 1, 2, 3, 4, 5 to a list that starts with capacity 2 and doubles:

```text
add 1   [1 | _ ]                    size 1, capacity 2
add 2   [1 | 2 ]                    size 2, capacity 2   (full)
add 3   [1 | 2 | 3 | _ ]            no room: new array of 4, copy 2 elements, then write
add 4   [1 | 2 | 3 | 4 ]            size 4, capacity 4   (full)
add 5   [1 | 2 | 3 | 4 | 5 | _ | _ | _ ]   no room: new array of 8, copy 4, then write
```

Only the appends that hit a full array pay for a copy, and they get rarer as the array grows.

**How much bigger?** This decides everything. Suppose you grow by **doubling**, starting from capacity 1, and append n elements. The copies happen at sizes 1, 2, 4, 8, …, up to n, so the total number of elements ever copied is

> 1 + 2 + 4 + … + n < 2n

(a geometric sum, Ch 2 §2.2). So n appends cost O(n) in total, which is **amortised O(1) per append**, even though an individual append is sometimes O(n). If you instead grew by a *fixed* amount (say, 10 more slots each time), the copies would cost 10 + 20 + 30 + … ≈ n²/20, which is quadratic. **Growing by a constant factor is what makes it work.** Go's `append` doubles small slices and grows large ones by about 1.25×; the argument is the same.

Build it:

```go
type IntList struct {
	data []int // len(data) is the CAPACITY here; we manage the free room ourselves
	size int   // elements in use: data[0:size]
}

func NewIntList() *IntList { return &IntList{data: make([]int, 4)} }

// grow doubles the storage when it's full.
func (l *IntList) grow() {
	if l.size == len(l.data) {
		bigger := make([]int, 2*len(l.data))
		copy(bigger, l.data)
		l.data = bigger
	}
}

func (l *IntList) Add(x int) { // amortised O(1)
	l.grow()
	l.data[l.size] = x
	l.size++
}

func (l *IntList) Get(i int) int    { l.check(i); return l.data[i] } // O(1)
func (l *IntList) Set(i int, x int) { l.check(i); l.data[i] = x }
func (l *IntList) Size() int        { return l.size }

func (l *IntList) RemoveLast() int { // O(1)
	if l.size == 0 {
		panic("RemoveLast on an empty list")
	}
	l.size--
	return l.data[l.size]
}

func (l *IntList) Insert(i int, x int) { // O(size - i): shift the tail right
	if i < 0 || i > l.size {
		panic(fmt.Sprintf("index %d, size %d", i, l.size))
	}
	l.grow()
	copy(l.data[i+1:l.size+1], l.data[i:l.size])
	l.data[i] = x
	l.size++
}

func (l *IntList) RemoveAt(i int) int { // O(size - i): shift the tail left
	l.check(i)
	removed := l.data[i]
	copy(l.data[i:l.size-1], l.data[i+1:l.size])
	l.size--
	return removed
}

func (l *IntList) check(i int) {
	if i < 0 || i >= l.size {
		panic(fmt.Sprintf("index %d, size %d", i, l.size))
	}
}
```

`copy(dst, src)` copies a block correctly even when the source and destination overlap, which is exactly the situation when shifting within one array.

**Verify it.** Run 100 000 random operations (Add, Get, Set, RemoveLast, Insert, RemoveAt) on your `IntList` and on a plain `[]int` with `append`, `slices.Insert` and `slices.Delete` side by side, and compare after every step. §6 turns this into a general tool.

### 0.3 Strings are arrays you can't change

A `string` is an array of bytes that can't be modified: every "change" builds a new string, so `s += c` in a loop is O(n²). Build strings in a `[]byte` (a dynamic array of characters, exactly like `IntList`) or with a `strings.Builder` (Ch 3 §6).

**Characters are small numbers.** `'a'` is 97, `'b'` is 98, …, so `c - 'a'` turns a lowercase letter into an index 0–25, which is how a `count[26]` array works:

```text
"banana"  →  count[ 'a'-'a' = 0 ] = 3,  count[ 'b'-'a' = 1 ] = 1,  count[ 'n'-'a' = 13 ] = 2
```

---

## 1. The rules of correct implementation

Most implementation bugs come from a handful of habits. These rules remove them, and every solution in this book follows them.

1. **State what each variable means, as a comment, before writing the loop.** "`write` = the number of elements kept so far" or "the unvisited cells are rows `[top, bottom]` × columns `[left, right]`". If you can't say what a variable means, you can't update it correctly.
2. **Pick one interval convention and keep it.** This book uses **half-open `[l, r)`** for ranges: `l` included, `r` excluded. The length is `r − l`, an empty range is `l == r`, and splitting `[l, r)` at `m` gives `[l, m)` and `[m, r)` with no overlap and no gap. Go's slicing, `a[l:r]`, works exactly this way. When a problem is naturally closed, like the four borders of a spiral, say so in the invariant.
3. **Check bounds before you access**, and in the right order: `r >= 0 && r < rows && grid[r][c] == '#'`. Go's `&&` stops at the first `false`, so the access never happens out of range.
4. **Use direction arrays instead of copy-pasting four blocks:**

   ```go
   var dirs = [4][2]int{{-1, 0}, {0, 1}, {1, 0}, {0, -1}} // up, right, down, left (clockwise)

   for _, dir := range dirs {
   	nr, nc := r+dir[0], c+dir[1]
   	if nr < 0 || nr >= rows || nc < 0 || nc >= cols {
   		continue
   	}
   	// visit (nr, nc)
   }
   ```

   Turning right is `d = (d + 1) % 4`; turning left is `d = (d + 3) % 4`. Never write `(d − 1) % 4`: in Go that's `-1` when `d = 0` (Ch 3 §10).
5. **Keep parse, solve and print separate.** The `solve` function takes values and returns values. That's what lets you stress-test it (§6).
6. **Flattening a grid cell to one number:** `id = r * cols + c`, and back with `r = id / cols`, `c = id % cols`.

---

## 2. Building and parsing strings

### Worked I1 · [Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/)

> Given a string `s` of words separated by spaces (possibly with leading, trailing or repeated spaces), return the words in reverse order, separated by single spaces.
>
> `"  the sky  is blue "` → `"blue is sky the"`.

**The quick version** uses the library: trim the string, split on runs of whitespace, then join the words in reverse.

```go
func reverseWords(s string) string {
	words := strings.Fields(s) // splits on runs of spaces and never gives empty words
	slices.Reverse(words)
	return strings.Join(words, " ")
}
```

That's acceptable, but interviewers often follow up with "do it without `split`". **The manual scan** walks from the right, skips spaces, finds each word's boundaries, and appends it. The invariant: `i` is the position we're about to examine, and everything to its right has been handled.

```go
func reverseWords(s string) string {
	result := []byte{}
	i := len(s) - 1
	for i >= 0 {
		for i >= 0 && s[i] == ' ' { // skip spaces
			i--
		}
		if i < 0 {
			break
		}
		end := i + 1 // the word is s[start:end]
		for i >= 0 && s[i] != ' ' {
			i--
		}
		start := i + 1
		if len(result) > 0 {
			result = append(result, ' ')
		}
		result = append(result, s[start:end]...)
	}
	return string(result)
}
```

Both versions are O(n). The second makes every boundary explicit, and that skill is what parsing questions test.

**Variation (preview):** "the input is a `[]byte`, reverse the words *in place*". Reverse the whole array, then reverse each word back. The words end up in reverse order and each one reads forwards again. Rotate Array in Mixed Set II uses the same three-reversal trick.

---

## 3. Traversing in a pattern

### Worked I2 · [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) ★

> **Attempt first (20 minutes).** Given an `m × n` matrix, return all its elements in clockwise spiral order, starting at the top-left. `[[1,2,3],[4,5,6],[7,8,9]]` → `[1,2,3,6,9,8,7,4,5]`.

The difficulty isn't the idea; it's the boundaries. Single rows, single columns, and the moment the spiral's last ring is one cell wide are where most attempts break. The fix is an invariant:

> **Invariant:** the unvisited cells are exactly rows `[top, bottom]` × columns `[left, right]`, both inclusive.

Each lap peels off one side of that rectangle and moves the matching border inwards. The two `if` guards handle the cases where peeling the top row or the right column has already used up the rectangle:

```go
func spiralOrder(matrix [][]int) []int {
	order := []int{}
	top, bottom, left, right := 0, len(matrix)-1, 0, len(matrix[0])-1
	for top <= bottom && left <= right {
		for c := left; c <= right; c++ { // top row, left to right
			order = append(order, matrix[top][c])
		}
		top++
		for r := top; r <= bottom; r++ { // right column, downwards
			order = append(order, matrix[r][right])
		}
		right--
		if top <= bottom { // a bottom row remains
			for c := right; c >= left; c-- {
				order = append(order, matrix[bottom][c])
			}
			bottom--
		}
		if left <= right { // a left column remains
			for r := bottom; r >= top; r-- {
				order = append(order, matrix[r][left])
			}
			left++
		}
	}
	return order
}
```

**Test it on the shapes that break spirals:** a 1×1 grid, a 1×4 single row, a 4×1 single column, a 2×3 and a 3×2. In the 1×4 case, without the first guard, the "bottom row" loop would re-read the top row backwards.

**The alternative:** walk with a direction array (§1, rule 4), and turn right whenever the next cell is outside the grid or already visited. It costs an extra `[][]bool`, but it has no special cases. It's also the easiest way to *fill* a grid in spiral order, the common follow-up.

---

## 4. Index transforms

### Worked I3 · [Rotate Image](https://leetcode.com/problems/rotate-image/)

> Rotate an `n × n` matrix 90° clockwise, **in place**.

**Find the mapping first.** Clockwise rotation sends the cell at `(r, c)` to `(c, n − 1 − r)`: the top row becomes the right column. Writing that mapping directly in place means juggling cycles of four cells. A cleaner route is to **compose two simple flips**:

* **Transpose** (flip across the main diagonal): `(r, c) → (c, r)`.
* **Reverse each row** (flip left to right): `(r, c) → (r, n − 1 − c)`.

Applied in that order, they send `(r, c) → (c, r) → (c, n − 1 − r)`, which is exactly the rotation. ✓ Each flip is easy to do in place, because it's just a set of swaps.

```go
func rotate(matrix [][]int) {
	n := len(matrix)
	for r := 0; r < n; r++ { // transpose: swap each pair once (c > r)
		for c := r + 1; c < n; c++ {
			matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]
		}
	}
	for _, row := range matrix { // reverse every row
		slices.Reverse(row)
	}
}
```

The transpose loop starts at `c = r + 1`. Starting at 0 would swap every pair *twice* and undo itself.

**The family of transforms.** Every square-grid symmetry is a composition of a few flips. Derive each one with the same mapping method rather than memorising it:

| Transform | Mapping | In place |
| :--- | :--- | :--- |
| Rotate 90° clockwise | `(r, c) → (c, n−1−r)` | transpose, then reverse each row |
| Rotate 90° counter-clockwise | `(r, c) → (n−1−c, r)` | transpose, then reverse each column |
| Rotate 180° | `(r, c) → (n−1−r, n−1−c)` | reverse the row order, then reverse each row |

---

## 5. Updating everything at once: in-place state encoding

### Worked I4 · [Game of Life](https://leetcode.com/problems/game-of-life/)

> Each cell of a grid is live (1) or dead (0). Compute the next generation **in place**, where every cell updates *simultaneously* from its 8 neighbours:
> * a live cell with 2 or 3 live neighbours stays live; otherwise it dies;
> * a dead cell with exactly 3 live neighbours becomes live.

**The trap:** if you overwrite a cell with its new state, its neighbours, processed later, read the *new* value instead of the old one. The easy fix is a copy of the board (O(rows × cols) extra space). The in-place fix is to **store both states in the same cell** until everyone has read the old state:

> cell value = **current** + 2 × **next**. Then `value % 2` is the current state and `value / 2` is the next one.

During the first pass, everyone reads `% 2`, the current state, which is never disturbed. The second pass replaces each cell with `/ 2`:

```go
func gameOfLife(board [][]int) {
	rows, cols := len(board), len(board[0])
	for r := 0; r < rows; r++ {
		for c := 0; c < cols; c++ {
			live := 0
			for dr := -1; dr <= 1; dr++ {
				for dc := -1; dc <= 1; dc++ {
					if dr == 0 && dc == 0 {
						continue
					}
					nr, nc := r+dr, c+dc
					if nr >= 0 && nr < rows && nc >= 0 && nc < cols {
						live += board[nr][nc] % 2
					}
				}
			}
			alive := board[r][c]%2 == 1
			if live == 3 || (alive && live == 2) {
				board[r][c] += 2 // record "live next generation"
			}
		}
	}
	for r := range board {
		for c := range board[r] {
			board[r][c] /= 2 // next becomes current
		}
	}
}
```

The same idea, *packing extra information into values the algorithm still reads correctly*, solves Set Matrix Zeroes in the practice set (there, the first row and column become marker storage) and Find All Duplicates in Ch 7 (there, the sign of a number becomes a marker). Ch 17 shows the bitwise version of the same trick.

---

## 6. The stress-testing harness

If you did the multiset lab in Ch 4, you've already run one stress test. Here is the general tool. It finds a bug in seconds that would take an hour to find by staring at the code, or that you'd never find, because it lives in a case you didn't think of.

### 6.1 The idea

You need three pieces:

1. **`solve`:** the fast solution you want to check.
2. **`brute`:** a slow solution that is **obviously correct**. Try every possibility; no cleverness. If it takes more than 5 minutes to write, it's too clever.
3. **`generate`:** random **small** inputs. "Small" matters for two reasons. It keeps the brute force fast, and it produces failing cases you can trace by hand in a minute.

Then loop: generate an input, run both, compare. Stop at the first disagreement and print the input.

**Make the random inputs nasty.** Use tiny value ranges (−3 to 3, not −10⁹ to 10⁹) so duplicates, zeros and ties appear constantly. That's where bugs live. And **start with tiny sizes and grow them slowly**, so the first failure you find is as small as possible.

### 6.2 The template

Copy this file for every problem. Only the three marked methods change.

```go
package main

import (
	"fmt"
	"math/rand"
	"os"
	"slices"
	"strconv"
	"time"
)

// (1) The solution under test.
func solve(a []int) int {
	return 0 // paste your solution here
}

// (2) Slow but obviously correct.
func brute(a []int) int {
	return 0 // try every possibility
}

// (3) Random small inputs: tiny values make duplicates, zeros and ties common.
func generate(rng *rand.Rand, maxN int) []int {
	a := make([]int, 1+rng.Intn(maxN))
	for i := range a {
		a[i] = rng.Intn(7) - 3 // values in [-3, 3]
	}
	return a
}

func main() {
	seed := time.Now().UnixNano()
	if len(os.Args) > 1 {
		seed, _ = strconv.ParseInt(os.Args[1], 10, 64)
	}
	rng := rand.New(rand.NewSource(seed))
	for iter := 1; iter <= 100_000; iter++ {
		maxN := min(10, 1+iter/5_000) // sizes 1, then up to 2, … up to 10
		a := generate(rng, maxN)
		expected := brute(slices.Clone(a)) // clone: neither may see the other's changes
		actual := solve(slices.Clone(a))
		if expected != actual {
			fmt.Printf("Counterexample after %d tests (seed %d)\n", iter, seed)
			fmt.Println("  input:   ", a)
			fmt.Println("  expected:", expected)
			fmt.Println("  actual:  ", actual)
			return
		}
	}
	fmt.Printf("100000 random tests passed (seed %d)\n", seed)
}
```

Three details that matter:
* **The seed is printed.** Running `go run stress.go 12345` replays exactly the same tests, so you can confirm your fix.
* **Inputs are cloned** before each call. If `solve` sorts its input in place, the brute force must not see the sorted version, or the two aren't testing the same thing.
* **`main` doesn't `recover` from panics.** If `solve` crashes with an index error, you *want* the stack trace, plus the input that caused it: print the input before calling `solve` if you suspect a crash.

### 6.3 When there's more than one correct answer: the checker

Some problems accept *any* valid answer: "return any peak", "return any valid ordering". Comparing with a brute-force answer would report false failures. Replace the comparison with a **checker** that validates the answer directly:

```go
func isValid(input []int, answer int) bool {
	// Example, "return the index of any peak": the index is in range and the element there
	// is at least as large as both neighbours that exist.
	n := len(input)
	if answer < 0 || answer >= n {
		return false
	}
	leftOk := answer == 0 || input[answer] >= input[answer-1]
	rightOk := answer == n-1 || input[answer] >= input[answer+1]
	return leftOk && rightOk
}

// in the loop:  if !isValid(a, solve(slices.Clone(a))) { print the input; return }
```

If the problem also needs the *best* value (say, the minimum cost), check both: the answer is valid, and its cost equals the brute force's optimal cost.

### 6.4 Adapting the harness to any problem

The template's `[]int → int` shape is only an example. Change three things to match your problem: the **types** of `solve` and `brute`, the **comparison**, and the **generator**.

| Output type | Compare with |
| :--- | :--- |
| `int`, `bool`, `string` | `expected != actual` |
| `[]int`, `[]byte`, `[]string` | `!slices.Equal(expected, actual)` |
| `[][]int`, `[][]byte` | `!reflect.DeepEqual(expected, actual)` |
| Anything else | `fmt.Sprint(expected) != fmt.Sprint(actual)`: slow, but it always works |
| A list of answers in **any order** (all subsets, all paths) | Sort both first (below), then compare |
| `float64` | `math.Abs(expected-actual) > 1e-9` |
| "Any valid answer" | A checker (§6.3) |

Sorting a `[][]int` so that two answer lists can be compared regardless of order:

```go
func canonical(answers [][]int) [][]int {
	result := make([][]int, len(answers))
	for i, a := range answers {
		result[i] = slices.Clone(a)
		slices.Sort(result[i]) // skip this inner sort if the order inside matters
	}
	slices.SortFunc(result, slices.Compare[[]int]) // compares element by element, then by length
	return result
}
```

**Generators for other inputs,** always small, with tiny value ranges:

```go
word := make([]byte, 1+rng.Intn(8)) // a random string over {a, b, c}
for i := range word {
	word[i] = byte('a' + rng.Intn(3))
}
s := string(word)

grid := make([][]byte, 1+rng.Intn(4)) // a random 0/1 grid
cols := 1 + rng.Intn(4)
for r := range grid {
	grid[r] = make([]byte, cols)
	for c := range grid[r] {
		grid[r][c] = byte('0' + rng.Intn(2))
	}
}

parent := make([]int, n) // a random tree on n vertices:
parent[0] = -1           // each vertex hangs under an earlier one
for v := 1; v < n; v++ {
	parent[v] = rng.Intn(v)
}

edges := [][2]int{} // a random graph: each pair with probability 1/3
for u := 0; u < n; u++ {
	for v := u + 1; v < n; v++ {
		if rng.Intn(3) == 0 {
			edges = append(edges, [2]int{u, v})
		}
	}
}
```

For linked lists and binary trees, generate an array and convert it with the builders in Ch 13 §0 and Ch 19 §0.2. For a "random tree" whose labels shouldn't follow the parent order, shuffle the labels afterwards.

### Worked I5 *(custom)* · The planted-bug hunt

Here's a solution with a bug in it. It passes all the "obvious" examples. Find the bug **with the harness, not by reading.**

> Return the **second-largest distinct** value in an array, or `math.MinInt` if there isn't one. `[3, 1, 2]` → 2, `[1, 2]` → 1, `[7]` → `math.MinInt`.

```go
func solve(a []int) int {
	first, second := math.MinInt, math.MinInt
	for _, x := range a {
		if x > first {
			second = first
			first = x
		} else if x > second {
			second = x
		}
	}
	return second
}

func brute(a []int) int {
	slices.Sort(a)
	distinct := slices.Compact(a) // drops neighbouring duplicates
	if len(distinct) < 2 {
		return math.MinInt
	}
	return distinct[len(distinct)-2]
}
```

Put both into the template and run it. As soon as it reaches arrays of size 2 (after about 5 000 tests, well under a second), it reports an input like **`[1 1]`**: expected `-9223372036854775808` (that's `math.MinInt`), actual `1`. Now the bug is obvious. A *second copy of the maximum* fails the `x > first` test and lands in `else if x > second`, so the maximum gets recorded as the second-largest. The fix is `else if x > second && x != first`. Rerun with the same seed to confirm.

Notice also that using `math.MinInt` to mean "none" breaks if the input can contain that value; returning `(int, bool)`, with `false` for none, avoids that.

### 6.5 Programs that read standard input

For OA programs, keep `solve` separate from the I/O (Ch 3 §3.1) and stress-test `solve` directly with §6.2. That covers almost every case; testing a whole stdin program needs a script around `go run`, which is rarely worth it.

---

## 7. Implementation traps

| Trap | Example | Prevention |
| :--- | :--- | :--- |
| Off-by-one on a boundary | Spiral re-reading a row | Write the invariant; test 1×1, 1×n, n×1 |
| Reading a cell after overwriting it | Game of Life without encoding | Encode both states, or write into a copy |
| Swapping a pair twice | Transpose loop starting at `c = 0` | Visit each unordered pair once (`c > r`) |
| Negative modulo in a direction turn | `(d − 1) % 4` | `(d + 3) % 4` |
| Shared state between calls | Package-level variables on LeetCode (Ch 3 §7) | Local variables and closures |
| Mutated input in a test | `solve` sorts the array the brute force then reads | Clone the input for each call |
| An empty string from `split` | `strings.Split(" a b", " ")` | `strings.Fields`, or a manual scan |
| Two slices sharing one array | `saved = append(saved, cur)`, then changing `cur` | `slices.Clone(cur)` when saving (Ch 3 §5) |

---

## 8. Practice

The CSES problems are full stdin/stdout programs, so use the OA skeleton from Ch 3 §3.1. Everything else is LeetCode. **Stress-test at least three of these with the harness**, including one you're confident is correct.

1. **[Pascal's Triangle](https://leetcode.com/problems/pascals-triangle/)** *(Easy)*
2. **[Valid Anagram](https://leetcode.com/problems/valid-anagram/)** *(Easy)*
3. **[Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)** *(Easy)*
4. **[CSES Increasing Array](https://cses.fi/problemset/task/1094)** *(Easy)*
5. **[Add Binary](https://leetcode.com/problems/add-binary/)** *(Easy)*
6. **[CSES Permutations](https://cses.fi/problemset/task/1070)** *(Easy)*
7. **[String Compression](https://leetcode.com/problems/string-compression/)** *(Medium)*
8. **[Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/)** *(Medium; follow-up: O(1) extra space)*
9. **[Valid Sudoku](https://leetcode.com/problems/valid-sudoku/)** *(Medium)*
10. **[Diagonal Traverse](https://leetcode.com/problems/diagonal-traverse/)** *(Medium)*
11. **[Zigzag Conversion](https://leetcode.com/problems/zigzag-conversion/)** *(Medium)*
12. **[Robot Bounded In Circle](https://leetcode.com/problems/robot-bounded-in-circle/)** *(Medium)*
13. **[Walking Robot Simulation](https://leetcode.com/problems/walking-robot-simulation/)** *(Medium)*
14. **[CSES Number Spiral](https://cses.fi/problemset/task/1071)** *(Medium)*
15. **[CSES Coin Piles](https://cses.fi/problemset/task/1754)** *(Medium)*
16. **[Multiply Strings](https://leetcode.com/problems/multiply-strings/)** *(Medium)*

**Stretch:** **[Text Justification](https://leetcode.com/problems/text-justification/)** *(Hard)*

<details><summary>Nudges</summary>

1. Pascal: row `i` has `i + 1` entries; each inner entry is the sum of the two above it.
2. Anagram: one `[26]int`. Add for one string, subtract for the other, then check every count is zero.
3. LCP: compare column by column across all strings; stop at the first mismatch or the end of the shortest string.
4. Increasing Array: walk left to right keeping the running maximum; each element must be raised to it. How big can the total get?
5. Add Binary: walk both strings from the right with a carry; build in a `[]byte`, then reverse.
6. Permutations: there's no answer for n = 2 or 3. For larger n, try all the even numbers, then all the odd ones.
7. Compression: a reader index and a writer index over the same array. Write each character, then its count's digits if the count is more than 1.
8. Set Zeroes: use the first row and first column as marker storage. Remember whether they themselves need zeroing *before* you use them.
9. Sudoku: the 3×3 box index of `(r, c)` is `(r / 3) * 3 + c / 3`.
10. Diagonal Traverse: all cells on one diagonal share `r + c`. Alternate the direction on each diagonal.
11. Zigzag: the row pattern repeats with period `2 · numRows − 2`. Or simulate with a direction that bounces between the first and last rows.
12. Robot Bounded: after running the instructions once, the robot is bounded if it's back at the origin *or* facing a different direction. Why does that mean it returns within 4 runs?
13. Walking Robot: put the obstacles in a `map` with struct keys; move one step at a time.
14. Number Spiral: the answer depends on `max(row, col)` and on whether that value is even or odd. Find the formula from small cases.
15. Coin Piles: removing 2 from one pile and 1 from the other. What must hold for `a + b`, and for `max(a, b)` compared with `min(a, b)`?
16. Multiply Strings: digit `i` of one number times digit `j` of the other lands in position `i + j + 1` of an array of size `m + n`.
17. Stretch, Text Justification: greedily fill each line, then share the extra spaces out, giving the leftmost gaps the remainder. The last line is a special case.
</details>

<details><summary>Key</summary>

Pascal → 2D jagged building (§0.1) · Anagram → `[26]int` + `c − 'a'` (Ch 3 §4) · LCP → column scan with early exit · Increasing Array → running max, total up to 2·10¹⁴ (fast I/O) · Add Binary → right-to-left carry with a `[]byte` (§2) · Permutations → construction + stdout · Compression → reader/writer in place (§1, rule 1) · Set Zeroes → in-place markers (§5) · Sudoku → box-index transform (§4) · Diagonal Traverse → index sums (§3) · Zigzag → period arithmetic or a bouncing direction (§1, rule 4) · Robot Bounded → direction array + "after 4 runs" invariant · Walking Robot → direction array + hashed obstacles · Number Spiral → formula from small cases · Coin Piles → invariants: `(a + b) % 3 == 0` and `2·min ≥ max` · Multiply Strings → digit-position arithmetic · Text Justification → careful simulation with a stated invariant per line
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only; CSES solutions are full programs (CSES has no Go judge, so test them on your machine). Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Pascal's Triangle</summary>

**Idea.** Build row by row. Row `i` has `i + 1` entries: the two ends are 1, and every inner entry `j` is the sum of entries `j − 1` and `j` in the row above.

```go
func generate(numRows int) [][]int {
	rows := make([][]int, numRows)
	for i := range rows {
		rows[i] = make([]int, i+1)
		for j := range rows[i] {
			if j == 0 || j == i {
				rows[i][j] = 1 // the two edges
			} else {
				rows[i][j] = rows[i-1][j-1] + rows[i-1][j] // sum of the two above
			}
		}
	}
	return rows
}
```

**Complexity:** O(n²) time, and O(n²) for the output itself.

**Trap:** `j == i` is the right edge. Without it, `rows[i-1][j]` reads past the end of the shorter row above.

</details>

<details><summary>Solution 2 · Valid Anagram</summary>

**Idea.** Two strings are anagrams exactly when every letter appears the same number of times in both. One `[26]int` does it all: `s` adds 1 per letter and `t` subtracts 1. If they are anagrams, every count ends at zero.

```go
func isAnagram(s string, t string) bool {
	if len(s) != len(t) {
		return false
	}
	var count [26]int
	for i := range len(s) {
		count[s[i]-'a']++ // s adds
		count[t[i]-'a']-- // t takes away
	}
	return count == [26]int{} // arrays compare by value: every count is 0
}
```

**Complexity:** O(n) time, O(1) space (26 counters, whatever the length).

**Trap:** Check the lengths first. It's a free early exit, and it lets one loop walk both strings at the same index.

</details>

<details><summary>Solution 3 · Longest Common Prefix</summary>

**Idea.** Scan column by column (vertical scan). Take the character at index `i` of the first string and check that every string has the same character there. Stop at the first mismatch, or as soon as any string runs out.

```go
func longestCommonPrefix(strs []string) string {
	first := strs[0]
	for i := 0; i < len(first); i++ { // column i
		for _, s := range strs {
			if i == len(s) || s[i] != first[i] { // s ran out, or mismatch
				return first[:i]
			}
		}
	}
	return first // the first string is the prefix
}
```

**Complexity:** O(total characters) time in the worst case, O(1) extra space.

**Trap:** Test `i == len(s)` **before** `s[i]`. With `{"ab", "a"}` the reverse order panics with `index out of range`.

</details>

<details><summary>Solution 4 · CSES Increasing Array</summary>

**Idea.** Walk left to right, keeping the largest value so far. An element below it must be raised to it, which costs `max − x` moves. Raising it more would only make the later elements cost more.

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	var n, highest int
	fmt.Fscan(in, &n, &highest) // the first element is the running maximum: nothing to fix
	moves := 0                  // up to ~2·10^5 × 10^9 = 2·10^14: fits in a 64-bit int
	for i := 1; i < n; i++ {    // start at 1: element 0 is already read
		var x int
		fmt.Fscan(in, &x)
		if x < highest {
			moves += highest - x // raise x up to the maximum
		} else {
			highest = x // new running maximum
		}
	}
	fmt.Println(moves)
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The total can reach about 2·10⁵ × 10⁹ = 2·10¹⁴, far past 32 bits. Go's `int` holds it; in Java or C++ `moves` would have to be `long`. The loop starts at `i = 1` because element 0 was already read before the loop.

</details>

<details><summary>Solution 5 · Add Binary</summary>

**Idea.** Primary-school addition in base 2. Walk both strings from the right with a carry: digit = `sum % 2`, carry = `sum / 2`. Append to a `[]byte`, then reverse it once at the end.

```go
func addBinary(a string, b string) string {
	buf := []byte{}
	i, j, carry := len(a)-1, len(b)-1, 0
	for i >= 0 || j >= 0 || carry > 0 { // carry > 0: "1" + "1" needs one more digit
		sum := carry
		if i >= 0 {
			sum += int(a[i] - '0')
			i--
		}
		if j >= 0 {
			sum += int(b[j] - '0')
			j--
		}
		buf = append(buf, byte('0'+sum%2)) // this digit
		carry = sum / 2                    // goes to the next column
	}
	slices.Reverse(buf) // built right to left
	return string(buf)
}
```

**Complexity:** O(max(m, n)) time.

**Trap:** Keep looping while `carry > 0`: `"1" + "1"` = `"10"` needs one extra digit. Don't convert the strings to `int`: the strings can be 10⁴ digits long.

</details>

<details><summary>Solution 6 · CSES Permutations</summary>

**Idea.** A construction problem: you build one valid answer, you don't search. Print all the even numbers, then all the odd ones. Neighbours inside each group differ by 2, and the join (the largest even next to 1) differs by at least 3 once `n ≥ 4`. For `n = 2` and `3`, every order has two neighbours that differ by 1.

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"strconv"
)

func main() {
	out := bufio.NewWriter(os.Stdout) // up to 10^6 numbers: buffer them
	defer out.Flush()

	var n int
	fmt.Scan(&n)
	if n == 2 || n == 3 {
		fmt.Fprintln(out, "NO SOLUTION")
		return
	}
	for x := 2; x <= n; x += 2 { // evens
		out.WriteString(strconv.Itoa(x) + " ")
	}
	for x := 1; x <= n; x += 2 { // then odds
		out.WriteString(strconv.Itoa(x) + " ")
	}
	out.WriteByte('\n')
}
```

**Complexity:** O(n) time.

**Trap:** For up to 10⁶ numbers, write through one `bufio.Writer`. A million separate `fmt.Print` calls is too slow. (Judges ignore the space at the end of the line.) `n = 1` prints `1`, and the loops already handle it.

</details>

<details><summary>Solution 7 · String Compression</summary>

**Idea.** A reader index and a writer index over the same array. The reader skips over a whole group of equal characters. The writer writes the character, then the digits of the count if it's more than 1.

```go
func compress(chars []byte) int {
	read, write := 0, 0
	for read < len(chars) {
		c, start := chars[read], read
		for read < len(chars) && chars[read] == c { // skip the whole group
			read++
		}
		chars[write] = c
		write++
		if count := read - start; count > 1 {
			write += copy(chars[write:], strconv.Itoa(count)) // "12" → '1','2'; copy returns how many
		}
	}
	return write
}
```

**Complexity:** O(n) time, O(1) extra space.

**Trap:** The writer never overtakes the reader, because a group of length `k` is written in at most `k` cells. That's why it's safe in place. A count of 12 is written as two characters, `'1'` and `'2'`.

</details>

<details><summary>Solution 8 · Set Matrix Zeroes (O(1) space)</summary>

**Idea.** Use row 0 and column 0 as the "this row or column must be zero" flags for the rest of the grid. But they are also real data, so **first** record in two booleans whether they themselves contain a zero.

```go
func setZeroes(matrix [][]int) {
	rows, cols := len(matrix), len(matrix[0])
	// 1. Remember whether row 0 and column 0 need zeroing, BEFORE they become markers.
	firstRowZero, firstColZero := false, false
	for c := 0; c < cols; c++ {
		if matrix[0][c] == 0 {
			firstRowZero = true
		}
	}
	for r := 0; r < rows; r++ {
		if matrix[r][0] == 0 {
			firstColZero = true
		}
	}
	// 2. Mark: a zero at (r, c) writes 0 into row r's marker and column c's marker.
	for r := 1; r < rows; r++ {
		for c := 1; c < cols; c++ {
			if matrix[r][c] == 0 {
				matrix[r][0], matrix[0][c] = 0, 0
			}
		}
	}
	// 3. Fill the inner cells from the markers.
	for r := 1; r < rows; r++ {
		for c := 1; c < cols; c++ {
			if matrix[r][0] == 0 || matrix[0][c] == 0 {
				matrix[r][c] = 0
			}
		}
	}
	// 4. Only now zero the marker row and column themselves.
	if firstRowZero {
		for c := 0; c < cols; c++ {
			matrix[0][c] = 0
		}
	}
	if firstColZero {
		for r := 0; r < rows; r++ {
			matrix[r][0] = 0
		}
	}
}
```

**Complexity:** O(m·n) time, O(1) extra space.

**Trap:** The order of the four steps is the whole problem. If you zero row 0 or column 0 before step 3, every marker reads as "zero" and the whole grid gets wiped.

</details>

<details><summary>Solution 9 · Valid Sudoku</summary>

**Idea.** One "seen" table each for the rows, the columns and the boxes. The cell `(r, c)` belongs to box `(r / 3) * 3 + c / 3`. A digit already seen in its row, column or box means the board is invalid.

```go
func isValidSudoku(board [][]byte) bool {
	var inRow, inCol, inBox [9][9]bool
	for r := 0; r < 9; r++ {
		for c := 0; c < 9; c++ {
			if board[r][c] == '.' {
				continue
			}
			d := board[r][c] - '1' // digit '1'..'9' → index 0..8
			b := r/3*3 + c/3       // which 3×3 box, 0..8
			if inRow[r][d] || inCol[c][d] || inBox[b][d] {
				return false
			}
			inRow[r][d], inCol[c][d], inBox[b][d] = true, true, true
		}
	}
	return true
}
```

**Complexity:** O(81) = O(1).

**Trap:** `board[r][c] - '1'` turns `'1'..'9'` into `0..8`. Skip the `'.'` cells **before** converting them.

</details>

<details><summary>Solution 10 · Diagonal Traverse</summary>

**Idea.** Every cell on one anti-diagonal has the same `r + c = s`, from `s = 0` to `m + n − 2`. On even `s` you walk up (row decreasing), and on odd `s` you walk down. The only work is finding where each diagonal starts.

```go
func findDiagonalOrder(mat [][]int) []int {
	m, n := len(mat), len(mat[0])
	result := make([]int, 0, m*n)
	for s := 0; s <= m+n-2; s++ { // every cell on diagonal s has r + c == s
		if s%2 == 0 { // even s: go up (row falls, column rises)
			for r := min(s, m-1); r >= 0 && s-r < n; r-- { // from the lowest row on this diagonal
				result = append(result, mat[r][s-r])
			}
		} else { // odd s: go down (row rises)
			for r := max(0, s-n+1); r < m && s-r >= 0; r++ { // from the highest row whose column fits
				result = append(result, mat[r][s-r])
			}
		}
	}
	return result
}
```

**Complexity:** O(m·n) time.

**Trap:** Start the upward walk at `min(s, m − 1)`. Start the downward walk at `max(0, s − n + 1)` so that the column `s − r` is still inside the grid. Test 1×n, n×1 and non-square grids.

</details>

<details><summary>Solution 11 · Zigzag Conversion</summary>

**Idea.** The output reads row by row, so only each character's **row** matters, not its column. Give every row its own `[]byte`, and move a row index that bounces between the top and the bottom.

```go
func convert(s string, numRows int) string {
	if numRows == 1 { // no bouncing possible: step would never flip
		return s
	}
	rows := make([][]byte, numRows)
	row, step := 0, 1
	for i := 0; i < len(s); i++ {
		rows[row] = append(rows[row], s[i])
		if row == 0 {
			step = 1 // bounce off the top
		} else if row == numRows-1 {
			step = -1 // bounce off the bottom
		}
		row += step
	}
	return string(bytes.Join(rows, nil))
}
```

**Complexity:** O(n) time.

**Trap:** `numRows == 1` must return straight away. Otherwise the row is both the top and the bottom at once, the step never flips, and the index runs off the end of the array.

</details>

<details><summary>Solution 12 · Robot Bounded In Circle</summary>

**Idea.** Simulate the instructions once. The robot is bounded if it's back at the origin, **or** if it's facing any direction other than north. A turned robot repeats the same path rotated: after 2 runs (facing south) or 4 runs (facing east or west), the rotated moves cancel out and it's home.

```go
func isRobotBounded(instructions string) bool {
	dirs := [4][2]int{{0, 1}, {1, 0}, {0, -1}, {-1, 0}} // north, east, south, west (clockwise)
	x, y, d := 0, 0, 0                                  // start at origin, facing north
	for _, c := range instructions {
		switch c {
		case 'G':
			x += dirs[d][0]
			y += dirs[d][1]
		case 'R':
			d = (d + 1) % 4 // turn right = next clockwise
		default:
			d = (d + 3) % 4 // 'L': turn left; +3, not -1 (Go's % keeps the sign)
		}
	}
	return (x == 0 && y == 0) || d != 0
}
```

**Complexity:** O(n) time.

**Trap:** Turn left with `(d + 3) % 4`, not `(d − 1) % 4`: in Go, `-1 % 4` is `-1`. If it ends facing north away from the origin, it drifts the same way forever.

</details>

<details><summary>Solution 13 · Walking Robot Simulation</summary>

**Idea.** A direction array, plus the obstacles in a map used as a set. Move one cell at a time. Before each step, check whether the next cell is blocked; if it is, stop that command early. Track the largest `x² + y²` as you go.

```go
func robotSim(commands []int, obstacles [][]int) int {
	type Point struct{ x, y int } // structs compare by value: a safe map key
	blocked := map[Point]bool{}
	for _, o := range obstacles {
		blocked[Point{o[0], o[1]}] = true
	}
	dirs := [4]Point{{0, 1}, {1, 0}, {0, -1}, {-1, 0}} // north, east, south, west
	var pos Point
	d, best := 0, 0
	for _, cmd := range commands {
		switch cmd {
		case -1:
			d = (d + 1) % 4 // turn right
		case -2:
			d = (d + 3) % 4 // turn left
		default:
			for step := 0; step < cmd; step++ { // one cell at a time
				next := Point{pos.x + dirs[d].x, pos.y + dirs[d].y}
				if blocked[next] { // stop in front of it
					break
				}
				pos = next
				best = max(best, pos.x*pos.x+pos.y*pos.y)
			}
		}
	}
	return best
}
```

**Complexity:** O(obstacles + total steps) time.

**Trap:** Move one step at a time, not a whole jump: the robot must stop **in front of** the obstacle. A struct key compares by value, so `Point{3, 4}` finds a stored point. A slice key wouldn't even compile.

</details>

<details><summary>Solution 14 · CSES Number Spiral</summary>

**Idea.** Layer `k = max(y, x)` is an L-shape holding the values `(k − 1)² + 1 … k²`. Its corner `(k, k)` holds `k² − k + 1`. From that corner, even layers increase as `y − x` grows and odd layers as `x − y` grows, so the answer is the corner value plus the signed offset.

```go
package main

import (
	"bufio"
	"fmt"
	"os"
)

func main() {
	in := bufio.NewReader(os.Stdin)
	out := bufio.NewWriter(os.Stdout) // up to 10^5 answers: buffer them
	defer out.Flush()

	var t int
	for fmt.Fscan(in, &t); t > 0; t-- {
		var y, x int
		fmt.Fscan(in, &y, &x)
		fmt.Fprintln(out, solve(y, x))
	}
}

func solve(y, x int) int {
	k := max(y, x)      // which layer (the L-shape) the cell is on
	diag := k*k - k + 1 // value at (k, k); up to 10^18, which fits
	if k%2 == 0 {
		return diag + (y - x) // even layer: runs down, then left
	}
	return diag + (x - y) // odd layer: runs right, then up
}
```

**Complexity:** O(1) per query.

**Trap:** `y` and `x` go up to 10⁹, so `k * k` is about 10¹⁸: close to the 64-bit limit, but it fits. Derive the formula from a drawn 5×5 grid and check it on the samples `(2,3) → 8`, `(1,1) → 1`, `(4,2) → 15`.

</details>

<details><summary>Solution 15 · CSES Coin Piles</summary>

**Idea.** Find what every move preserves (an invariant) instead of simulating. Each move removes exactly 3 coins, so `(a + b) % 3 == 0` is needed. The bigger pile loses at most 2 coins per coin of the smaller one, so `big ≤ 2·small` is needed. These two conditions are also enough.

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
		var a, b int
		fmt.Fscan(in, &a, &b)
		if canEmpty(a, b) {
			fmt.Fprintln(out, "YES")
		} else {
			fmt.Fprintln(out, "NO")
		}
	}
}

func canEmpty(a, b int) bool {
	small, big := min(a, b), max(a, b)
	return (a+b)%3 == 0 && // every move removes exactly 3 coins
		2*small >= big // the big pile loses at most 2 per coin of the small one
}
```

**Complexity:** O(1) per query.

**Trap:** Both conditions are needed: `(1, 5)` has a sum divisible by 3 but can't be emptied. Check `(0, 0)` → YES and `(1, 1)` → NO by hand.

</details>

<details><summary>Solution 16 · Multiply Strings</summary>

**Idea.** Long multiplication, digit by digit. Digit `i` of one number times digit `j` of the other lands in column `i + j + 1` of an array of size `m + n`, and its carry goes to column `i + j`. Then skip the leading zeros.

```go
func multiply(num1 string, num2 string) string {
	m, n := len(num1), len(num2)
	pos := make([]int, m+n) // the product has at most m + n digits
	for i := m - 1; i >= 0; i-- {
		for j := n - 1; j >= 0; j-- {
			product := int(num1[i]-'0') * int(num2[j]-'0')
			sum := product + pos[i+j+1] // add onto what's already in that column
			pos[i+j+1] = sum % 10       // keep one digit here
			pos[i+j] += sum / 10        // carry one column to the left
		}
	}
	buf := []byte{}
	for _, digit := range pos {
		if len(buf) == 0 && digit == 0 { // skip leading zeros
			continue
		}
		buf = append(buf, byte('0'+digit))
	}
	if len(buf) == 0 { // "0" × anything
		return "0"
	}
	return string(buf)
}
```

**Complexity:** O(m·n) time, O(m + n) space.

**Trap:** Add the product onto what's **already** in that column, because many digit pairs land in the same column. An all-zero result must return `"0"`, not `""`. Convert each digit to `int` **before** multiplying: `(num1[i]-'0') * (num2[j]-'0')` happens to fit in a `byte` (at most 81), but adding to it soon wouldn't. Never use `strconv.Atoi` on the whole string: the inputs are up to 200 digits.

</details>

<details><summary>Solution Stretch · Text Justification</summary>

**Idea.** Two phases per line. **Greedy:** take words while their letters plus one space between each still fit. **Distribute:** share out `maxWidth − letters` spaces over `gaps` gaps. Every gap gets `spaces / gaps`, and the leftmost `spaces % gaps` gaps get one more. The last line and single-word lines are left-justified and padded on the right.

```go
func fullJustify(words []string, maxWidth int) []string {
	lines := []string{}
	for i := 0; i < len(words); {
		// 1. Greedy: take words i..j-1 while letters + one space between each still fit.
		j, letters := i, 0
		for j < len(words) && letters+len(words[j])+(j-i) <= maxWidth {
			letters += len(words[j])
			j++
		}
		gaps := j - i - 1
		var line string
		if j == len(words) || gaps == 0 {
			// 2a. Last line, or a single word: left-justify, pad the right with spaces.
			line = strings.Join(words[i:j], " ")
			line += strings.Repeat(" ", maxWidth-len(line))
		} else {
			// 2b. Share the spaces out; the leftmost `extra` gaps get one more.
			spaces := maxWidth - letters
			each, extra := spaces/gaps, spaces%gaps
			buf := []byte{}
			for k := i; k < j; k++ {
				buf = append(buf, words[k]...)
				if k < j-1 {
					width := each
					if k-i < extra {
						width++
					}
					buf = append(buf, strings.Repeat(" ", width)...)
				}
			}
			line = string(buf)
		}
		lines = append(lines, line)
		i = j
	}
	return lines
}
```

**Complexity:** O(total characters) time.

**Trap:** State the invariant before coding: each line is exactly `maxWidth` long. Test the single-word line (`gaps == 0` would divide by zero) and the last line, which is the special case.

</details>

---

## 9. Self-test

<details><summary>1. Why must a dynamic array grow by a constant factor rather than a constant amount?</summary>

With a factor, the copies form a geometric series that sums to O(n), so appends are amortised O(1). With a fixed increment k, the copies cost k + 2k + 3k + … = Θ(n²/k), so appends are amortised O(n/k).
</details>

<details><summary>2. Which two inputs break a spiral traversal that has no guards?</summary>

A single row (1 × n) and a single column (n × 1). Without the guards, the loop walks back over cells it has already visited.
</details>

<details><summary>3. In the in-place Game of Life, what does a cell value of 2 mean?</summary>

Currently dead (2 % 2 = 0) and live next generation (2 / 2 = 1).
</details>

<details><summary>4. Your stress test passes 100 000 cases with values in [−10⁹, 10⁹]. What's wrong with that test?</summary>

With such a wide range, duplicates, ties and zeros almost never occur, so the cases most likely to break your code are barely tested. Use tiny value ranges.
</details>

<details><summary>5. When do you need a checker instead of a brute force to compare against?</summary>

When more than one output is correct ("return any …"). The checker validates the property directly; if optimality matters too, it also compares the cost with the brute force's optimum.
</details>

---

## 10. Exit gate

Move on when you can:

* write `IntList` from a blank file and show it matching a plain slice on 100 000 random operations;
* write Spiral Matrix and Rotate Image from blank files in under 10 minutes each, passing the 1×1, 1×n and n×1 cases first time;
* write the stress harness (§6.2) from memory and use it to find the planted bug in under 5 minutes;
* solve 13 of the 16 practice problems, and have stress-tested at least three of them.
