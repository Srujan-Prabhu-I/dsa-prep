# Go Essentials for DSA

Only the Go you'll use in almost every problem. Everything else, look up when a problem needs it. Every snippet was run on Go 1.27; the comments show the real output.

In your own files, import each package you use (`fmt`, `slices`, `strings`, …). An unused import is a compile error. LeetCode imports the common packages for you.

---

## 1. Slices

A **slice** is a row of values of one type. It can grow with `append`. Go also has fixed-size arrays (`[26]int`), mostly used for counting.

**Create**

```go
a := make([]int, 5)        // [0 0 0 0 0]: numbers start at 0
b := []int{4, 1, 3}        // create and fill in one go
seen := make([]bool, n)    // all false
names := make([]string, n) // all ""
```

**Length and access**

```go
len(b)      // 3
b[0]        // 4: first
b[len(b)-1] // 3: last
b[3]        // panic: index out of range (valid indexes are 0 .. len-1)
b[1:]       // [1 3]: from index 1 to the end
b[:2]       // [4 1]: the first two
```

**Traverse**

```go
for i, x := range b { ... }             // index and value
for _, x := range b { ... }             // only the values
for i := range b { ... }                // only the indexes
for i := len(b) - 1; i >= 0; i-- { ... } // backwards
```

**Grow and shrink**

```go
list := []int{}
list = append(list, 5, 6) // [5 6]: always assign the result back
list = list[:len(list)-1] // [5]: remove the last
```

**2D slices**

```go
g := make([][]int, 3) // 3 rows...
for r := range g {
	g[r] = make([]int, 4) // ...of 4 columns, all 0
}
h := [][]int{{1, 2, 3}, {4, 5, 6}}
len(h)    // 2: rows
len(h[0]) // 3: columns
h[1][2]   // 6: row 1, column 2
```

**The helpers you'll actually use**

```go
slices.Sort(b)        // [1 3 4]: ascending, in place
slices.Max(b)         // 4
slices.Contains(b, 3) // true
c := slices.Clone(b)  // an independent copy
fmt.Println(b)        // prints [1 3 4]
```

**Traps**
* `c := b` does **not** copy. Both names see the same values, so changing `c[0]` changes `b[0]`. Use `slices.Clone`.
* A function that receives a slice can change your values. There's no copy.
* When you save a slice that keeps changing (backtracking), append `slices.Clone(path)`, not `path`.

---

## 2. Strings

A `string` is text. **It can never be changed**: you build a new one instead.

```go
s := "hello"
len(s)       // 5
s[1]         // 101: the byte 'e', printed as a number
string(s[1]) // "e"
s[1:4]       // "ell": from 1 up to, not including, 4
s[2:]        // "llo"
s == t       // compares the text
s < t        // alphabetical order

strings.Index(s, "l")            // 2: first position, or -1 if not found
strings.Contains(s, "ell")       // true
strings.Fields("  the sky  is ") // [the sky is]: split into words
strings.Split("a,b", ",")        // [a b]
strings.Join(words, " ")         // "the sky is"
n, err := strconv.Atoi("123")    // 123: text to number
strconv.Itoa(42)                 // "42": number to text
```

**Traverse**

```go
for i := range s { c := s[i]; ... } // c is a byte: right for a-z, 0-9 and other ASCII text
```

**To change characters,** go through a `[]byte`:

```go
b := []byte("sky")
b[0] = 'S'
b = append(b, '!')
string(b) // "Sky!"
```

**Traps**
* `result += string(c)` in a loop copies the whole string every time: O(n²) in total. Append to a `[]byte`, or use a `strings.Builder`.
* `for _, c := range s` gives `rune` values, not bytes. That's fine for reading, but `c` and `s[i]` have different types, so they don't mix.
* `string(65)` is `"A"`, not `"65"`. Use `strconv.Itoa`.

---

## 3. Characters

A character in **single** quotes is a number (`'a'` = 97, `'b'` = 98, …), so you can do maths with it.

```go
c - 'a'              // 'a'→0, 'b'→1, … 'z'→25: index into [26]int
int(c - '0')         // '7' → 7: digit character to number
byte('a' + 2)        // 99, the byte 'c'
c >= '0' && c <= '9' // is it a digit?
c >= 'a' && c <= 'z' // is it a lowercase letter?
```

The most common use: counting letters.

```go
var count [26]int
for i := range s {
	count[s[i]-'a']++
}
```

Two `[26]int` arrays can be compared with `==`.

---

## 4. Numbers

```go
int // 64-bit: about ±9.2 × 10¹⁸
math.MaxInt, math.MinInt // starting values for min/max searches
min(a, b), max(a, b)     // built in
max(x, -x)               // absolute value of an int

7 / 2            // 3: int ÷ int drops the decimal
-7 / 2           // -3: towards zero
7 % 2            // 1
-7 % 3           // -1: the remainder can be negative
float64(7) / 2   // 3.5
```

**Traps**
* **Overflow is silent.** `int` is 64-bit, so sums rarely overflow, but a product of two numbers near 10¹⁰ does. `math.MaxInt + x` wraps to a negative number when `x` is a variable: use `math.MaxInt / 2` as "infinity" if you add to it.
* Some problems ask for 32-bit limits. Check against `math.MaxInt32` yourself.
* Go never converts types for you: `int64(a) + b` needs `b` to be an `int64` too.

---

## 5. Maps: counting and "have I seen this?"

```go
count := map[string]int{}
count["a"]++          // a missing key starts at 0
count["z"]            // 0: missing keys give the zero value, not an error
v, ok := count["z"]   // 0 false: ok says whether the key exists
delete(count, "a")
len(count)            // 0

seen := map[int]bool{} // a set
seen[7] = true
if seen[7] { ... }

for key, value := range count { ... } // the order is random on every run
```

**Traps**
* `var m map[string]int` is `nil`: reading works, but writing panics. Create it with `map[string]int{}`.
* Slices can't be keys. Use a string, a struct or an array such as `[2]int{r, c}`.

---

## 6. Functions inside functions

Most recursive solutions use a function variable that can see the outer variables:

```go
func subsets(nums []int) [][]int {
	result, path := [][]int{}, []int{}
	var walk func(i int) // declare first, so it can call itself
	walk = func(i int) {
		if i == len(nums) {
			result = append(result, slices.Clone(path))
			return
		}
		walk(i + 1)
		path = append(path, nums[i])
		walk(i + 1)
		path = path[:len(path)-1]
	}
	walk(0)
	return result
}
```

Sorting with your own order also takes a function:

```go
slices.SortFunc(people, func(a, b Person) int { return cmp.Compare(a.Age, b.Age) })
```

---

## Not here yet

These are just as essential, but you meet them later in the book:

| What | Used for | Where |
| :--- | :--- | :--- |
| Stack and queue as slices | last in, first out; first in, first out | [Ch 4 §3](04_go_collections.md), Ch 12 |
| The `Heap` type | always get the smallest (or largest) next | [Ch 4 §4](04_go_collections.md), Ch 15 |
| The `TreeMap` type | nearest key above or below | [Ch 4 §6](04_go_collections.md), Ch 15 |
