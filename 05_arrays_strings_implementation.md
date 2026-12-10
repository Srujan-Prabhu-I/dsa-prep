# Chapter 5 — Arrays, Strings & Implementation

> **Part I** · Prerequisites: Ch 1–2. The Java this chapter needs is in its first section.
> **Problems:** 6 worked (1 ★) · 16 practice · 1 stretch

Arrays and strings aren't a technique. They're the material almost every problem is made of. This chapter makes handling them **automatic**: traversing, building, parsing and transforming them in place, without fumbling. It also introduces the most important tool in the book: the **stress-testing harness**, which finds the bugs your eyes can't.

Three things you'll be able to do by the end:

1. **Build a dynamic array from scratch**, and explain exactly why `add` is O(1) on average.
2. **Write grid and string code that is correct the first time**, because every loop has a stated invariant and every boundary has a reason.
3. **Prove your solution matches a brute force on 100 000 random inputs**, in the five minutes after you finish coding.

---

## Java for this chapter

You don't need all of Ch 3 and Ch 4 before starting here. This section is the part this chapter uses: what each thing is, why it exists, and the few methods you'll actually type. The comments show the Python equivalent where there is one. Every snippet was run on JDK 25, and the outputs shown are real. Put `import java.util.*;` at the top of your own files; LeetCode adds it for you.

### Arrays

An **array** is a fixed-size row of values of one type. You choose the size when you create it, and it never changes (Python's `list` can grow; a Java array can't).

```java
int[] a = new int[5];      // five ints, all 0. Numbers start at 0, booleans at false, objects at null
int[] b = {7, 2, 9};       // create and fill in one go
a[0] = 4;                  // indexes run 0 .. a.length - 1
b.length                   // 3: a field, no brackets
for (int x : b) ...        // for-each: every element in order   (Python: for x in b)
```

A **2D array** is an array whose elements are arrays, one per row:

```java
int[][] grid = new int[3][4];   // 3 rows × 4 columns, all 0
grid.length                     // 3: the number of rows
grid[0].length                  // 4: the length of row 0, i.e. the number of columns
grid[r][c]                      // row r, column c

int[][] tri = new int[3][];     // 3 rows, not created yet: tri[0] is null
tri[0] = new int[1];            // each row gets its own length (a "jagged" array, as in Pascal's Triangle)
tri[1] = new int[2];
tri[2] = new int[3];            // Arrays.deepToString(tri) → [[0], [0, 0], [0, 0, 0]]
```

The helpers you'll use come from `java.util.Arrays`:

| Call | What it does |
| :--- | :--- |
| `Arrays.toString(a)` | `"[7, 2, 9]"`, for printing. `System.out.println(a)` prints a label like `[I@225129c` instead. |
| `Arrays.deepToString(grid)` | The same for 2D arrays |
| `Arrays.fill(a, -1)` | Sets every element to −1 |
| `Arrays.sort(a)` | Sorts `a` itself, ascending |
| `Arrays.copyOf(a, len)` | A **new** array of length `len` holding `a`'s elements; extra slots are 0 |
| `a.clone()` | A new array with the same elements |
| `Arrays.equals(a, b)` | Same length and same elements? `a == b` only asks "are these the *same array object*?", so a clone gives `==` false but `equals` true. |
| `System.arraycopy(src, from, dst, to, count)` | Copies `count` elements from `src[from…]` to `dst[to…]`; correct even when `src` and `dst` are the same array |

**A method that receives an array gets the same array, not a copy.** If it changes an element, the caller sees the change (Ch 3 §7).

### Building your own small class

§0.2 writes a class, `IntList`. The pieces that may be new:

* **A field** is a variable that belongs to the object and lives as long as it does: `private int[] data` and `private int size`. **`private`** means only code inside the class can touch it, so nobody can break the list from outside.
* **`throw new IndexOutOfBoundsException("…")`** stops the method and reports an error, like Python's `raise`.
* **`size++` and `--size` inside an expression.** `data[size++] = x` uses the *old* `size` as the index, then adds 1. `data[--size]` subtracts 1 *first*, then uses the new value. With `size = 0`, `data[size++] = 7` writes slot 0 and leaves `size = 1`; then `data[--size]` sets `size` back to 0 and reads slot 0.

### Strings and characters

A **`String`** is a piece of text, and it's **immutable**: no method changes it. `trim()`, `substring()` and the rest return a *new* string and leave the original alone.

```java
String s = "  the sky  ";
s.length()               // 11: a method, with brackets (unlike an array's length)
s.charAt(2)              // 't'        (Python: s[2]. Java strings have no [ ] indexing)
s.trim()                 // "the sky": spaces removed from both ends
"the sky".substring(4, 7)   // "sky": from index 4 up to, not including, 7   (Python: s[4:7])
s.trim().split("\\s+")   // ["the", "sky"]: split on runs of whitespace → String[]
s.split("\\s+")          // ["", "the", "sky"]: the leading spaces make an empty first word. Trim first.
s.equals(t)              // compare text. Never == for strings: == compares objects, not text (Ch 3 §13)
s.toCharArray()          // a char[] copy that you *can* change; String.valueOf(chars) turns it back
```

A **`char`** is one character in single quotes, `'a'`, and Java stores it as a number, its character code: `'a'` is 97, `'b'` 98, …, `'0'` is 48. So you can do arithmetic on characters:

```java
c - 'a'                  // 'a'→0, 'b'→1, …, 'n'→13: an index into int[26]   (Python: ord(c) - ord('a'))
c - '0'                  // '7' → 7: a digit character to its value
(char) ('a' + 2)         // 'c': the (char) cast turns the number back into a character   (Python: chr)
'a' + 2                  // 99, not 'c': without the cast, the result is an int
Character.isDigit(c)     // also isLetter, isLowerCase, toLowerCase, …
```

### `StringBuilder`: a string you can change

Because a `String` can't change, `s = s + c` makes a whole new copy each time, so building an n-character string that way costs O(n²). A **`StringBuilder`** is a growable array of characters (the same idea as `IntList` in §0.2), so adding to the end is O(1) on average. Build with it, then convert once at the end. (Python's version of this is collecting pieces in a list and calling `"".join(parts)`.)

```java
StringBuilder sb = new StringBuilder();
sb.append("sky");               // append accepts a String, char, int, …
sb.append(' ').append(42);      // append returns sb itself, so calls can chain: "sky 42"
sb.length()                     // 6
sb.charAt(0)                    // 's'
sb.setCharAt(0, 'S');           // "Sky 42"
sb.reverse();                   // reverses in place: "24 ykS"
String out = sb.toString();     // back to a String when you're done
sb.append(s, start, end);       // append only s[start, end), without making a substring first
```

### `ArrayList`: the list that grows

**`ArrayList`** is Java's built-in dynamic array: the thing you build yourself in §0.2, and the closest match to Python's `list`. LeetCode uses it whenever a method returns `List<Integer>`. Its declaration has three new ideas in it:

```java
List<Integer> list = new ArrayList<>();
```

* **`List` vs `ArrayList`.** `List` is an *interface*: it only names the operations (add, get, size, …). `ArrayList` is a *class* that carries them out using a growable array. Ch 1 §4 calls these an ADT and a data structure. You declare the variable as a `List` and create an `ArrayList`.
* **`<Integer>` says what the list holds.** This is a *generic type*: like a label on a box, it lets the compiler reject anything else you try to put in. The empty `<>` on the right means "same as on the left".
* **`Integer`, not `int`.** Collections can only hold objects, so every primitive type has an object version, its **wrapper**: `int` → `Integer`, `long` → `Long`, `char` → `Character`, `boolean` → `Boolean`. Java converts between the two automatically (**autoboxing**), so `list.add(5)` and `int x = list.get(0)` both just work.

```java
list.add(10); list.add(20); list.add(30);    // [10, 20, 30]          (Python: append)
list.get(1)                    // 20                                   (Python: list[1])
list.set(1, 25);               // [10, 25, 30]                         (Python: list[1] = 25)
list.size()                    // 3: size(), not length
list.add(0, 5);                // insert at index 0: [5, 10, 25, 30], O(n) because everything shifts
list.remove(list.size() - 1)   // removes and returns the last element (30): O(1)
list.contains(25)              // true, but O(n): it scans the whole list
System.out.println(list);      // [5, 10, 25]: lists print properly, unlike arrays
Collections.sort(list);        // sorts the list itself
list.equals(other)             // same elements in the same order?
```

A **list of lists**, which Pascal's Triangle returns as `List<List<Integer>>`:

```java
List<List<Integer>> rows = new ArrayList<>();
rows.add(new ArrayList<>());          // add an empty row
rows.get(0).add(1);                   // put 1 into row 0: [[1]]
rows.add(new ArrayList<>(List.of(1, 1)));   // a row built from given values: [[1], [1, 1]]
```

Two traps to know now:

* **`list.remove(1)` removes the element at *index* 1, not the value 1.** On `[3, 1, 2]` it gives `[3, 2]`. To remove a value, pass an `Integer`: `list.remove(Integer.valueOf(3))`.
* **Compare `Integer`s from a list with `.equals`, never `==`.** `==` checks whether they're the same object, which happens to work for small values (−128 to 127) and fails for others: two lists each holding 1000 give `false` with `==` (Ch 3 §13).

### `HashSet`: "have I seen this?" in O(1)

A **`HashSet`** stores values without duplicates and answers "is x in here?" in O(1) on average, where a list would scan everything. It's Python's `set()`. How it manages that is hashing, the subject of Ch 7; for now, use it.

```java
Set<Integer> seen = new HashSet<>();
seen.add(3)              // true: it was new
seen.add(3)              // false: already there, nothing changes
seen.contains(3)         // true                    (Python: 3 in seen)
seen.remove(3);
seen.size()
```

To store a **grid cell (x, y)**, as Walking Robot needs, the key must compare by its values. A **record** does that: a one-line class that gets `equals` and `hashCode` written for you (Ch 3 §8). A string key also works, more slowly.

```java
record Cell(int x, int y) {}                 // declare it once, next to your methods
Set<Cell> blocked = new HashSet<>();
blocked.add(new Cell(2, 4));
blocked.contains(new Cell(2, 4))             // true

Set<String> keys = new HashSet<>();          // the simple alternative: "2,4"
keys.add(x + "," + y);
```

**Don't use an `int[]` as a key.** Arrays compare as objects, not by their contents, so `contains(new int[] {2, 4})` is `false` even right after you added `{2, 4}` (Ch 3 §15).

### `Random`: for the stress-test harness in §6

```java
Random rng = new Random(42);    // the seed: the same seed gives the same numbers on every run
rng.nextInt(7)                  // 0 to 6: the bound itself is excluded   (Python: random.randrange(7))
rng.nextInt(7) - 3              // −3 to 3
rng.nextBoolean()               // true or false
```

### Numbers: `long` and the `int` limits

An `int` holds about ±2.1 × 10⁹ (`Integer.MAX_VALUE` = 2147483647, `Integer.MIN_VALUE` = −2147483648). Past that it silently **wraps around** to a wrong value; Python integers never do this. A **`long`** holds about ±9.2 × 10¹⁸.

```java
int r = 100_000, cols = 100_000;     // underscores are only for readability
r * cols                             // 1410065408: wrapped, wrong
(long) r * cols                      // 10000000000: right
long bad = r * cols;                 // still 1410065408: the multiplication happened in int first
```

Cast **before** the operation, not after. And `%` keeps the sign of the left side: `-1 % 4` is `-1` in Java (Python gives 3). That's why §1 turns left with `(d + 3) % 4` (Ch 3 §9–10).

### Two lines in §6 you only need to read

* `Arrays.stream(a).distinct().sorted().toArray()` is a **stream**: read it left to right as steps over the elements. Take the array's values, drop the duplicates, sort them, and collect them into a new array. You never need to write one (Ch 3 §8).
* `copy.sort((x, y) -> …)` passes a **lambda**, a short unnamed function. This one is a **comparator**: given two items, it returns a negative number if `x` should come first, a positive one if `y` should, and 0 for a tie (Ch 3 §14).

---

## 0. From zero: how arrays work

### 0.1 The array

An array is **one contiguous block of memory** holding `n` values of the same type. Element `i` lives at

> address of `a[i]` = address of `a[0]` + `i` × (size of one element)

so reaching *any* index is a single multiplication and addition: **O(1)**, however big the array is. For `int[] a = {7, 2, 9, 4, 1}` (4 bytes per `int`), starting at address 1000:

```text
index:      0      1      2      3      4
          +------+------+------+------+------+
a ──────► |  7   |  2   |  9   |  4   |  1   |      a.length = 5
          +------+------+------+------+------+
address:  1000   1004   1008   1012   1016

a[3] is at 1000 + 3 × 4 = 1012: computed directly, never searched for.
```

The variable `a` doesn't hold the values. It holds a **reference** (the arrow) to the block. That's why passing an array to a method lets the method change your elements (Ch 3 §7).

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

Java adds two things on top: every array knows its `length`, and every access is **bounds-checked**. `a[n]` throws `ArrayIndexOutOfBoundsException` instead of reading garbage memory, as C would.

**2D arrays in Java are arrays of arrays.** `int[][] g = new int[R][C]` is an array of R references, each pointing to a separate row of C ints. Each row is contiguous, but the rows are not contiguous with each other. For `new int[3][4]`:

```text
g ──► +---+
      | ●─┼──► [ 0 | 0 | 0 | 0 ]     g[0]      g[r][c]: follow g[r], then index c
      +---+
      | ●─┼──► [ 0 | 0 | 0 | 0 ]     g[1]      g.length    = 3 (rows)
      +---+
      | ●─┼──► [ 0 | 0 | 0 | 0 ]     g[2]      g[0].length = 4 (columns)
      +---+
```

Two consequences:
* Rows can have **different lengths** (jagged arrays), and `g[r].length` is the length of row `r`.
* **Traverse row by row** (`for r … for c …`), not column by column. Reading along a row uses memory the CPU has just loaded; jumping between rows doesn't. On a 4000 × 4000 grid the column-first loop can be several times slower, with the same Big-O.
* `int[][] g = new int[3][]` makes 3 **null** row references, not a grid. Each row must be created before use.

### 0.2 The dynamic array: building one yourself

A plain array has a fixed size. `ArrayList` gives you an array that **grows**. Here's the whole trick:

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

(a geometric sum, Ch 2 §2.2). So n appends cost O(n) in total, which is **amortised O(1) per append**, even though an individual append is sometimes O(n). If you instead grew by a *fixed* amount (say, 10 more slots each time), the copies would cost 10 + 20 + 30 + … ≈ n²/20, which is quadratic. **Growing by a constant factor is what makes it work.** Java's `ArrayList` uses 1.5×; the argument is the same.

Build it:

```java
import java.util.Arrays;
import java.util.NoSuchElementException;

final class IntList {
    private int[] data = new int[4];   // capacity = data.length
    private int size = 0;              // elements in use: data[0 .. size)

    void add(int x) {                                    // amortised O(1)
        if (size == data.length) data = Arrays.copyOf(data, data.length * 2);
        data[size++] = x;
    }

    int get(int i) { checkIndex(i); return data[i]; }   // O(1)
    void set(int i, int x) { checkIndex(i); data[i] = x; }
    int size() { return size; }

    int removeLast() {                                   // O(1)
        if (size == 0) throw new NoSuchElementException();
        return data[--size];
    }

    void insert(int i, int x) {                          // O(size - i): shift the tail right
        if (i < 0 || i > size) throw new IndexOutOfBoundsException("index " + i + ", size " + size);
        if (size == data.length) data = Arrays.copyOf(data, data.length * 2);
        System.arraycopy(data, i, data, i + 1, size - i);
        data[i] = x;
        size++;
    }

    int removeAt(int i) {                                // O(size - i): shift the tail left
        checkIndex(i);
        int removed = data[i];
        System.arraycopy(data, i + 1, data, i, size - i - 1);
        size--;
        return removed;
    }

    private void checkIndex(int i) {
        if (i < 0 || i >= size) throw new IndexOutOfBoundsException("index " + i + ", size " + size);
    }
}
```

`System.arraycopy(src, srcPos, dst, dstPos, length)` copies a block correctly even when the source and destination overlap, which is exactly the situation when shifting within one array.

**Verify it.** Run 100 000 random operations (add, get, set, removeLast, insert, removeAt) on your `IntList` and on a `java.util.ArrayList<Integer>` side by side, and compare after every step. §6 turns this into a general tool.

### 0.3 Strings are arrays you can't change

A `String` is an array of `char`s that can't be modified: every "change" builds a new string, so `s += c` in a loop is O(n²). Build strings with a `StringBuilder` (a dynamic array of chars, exactly like `IntList`) or a `char[]` (Ch 3 §6).

**Characters are small numbers.** `'a'` is 97, `'b'` is 98, …, so `c - 'a'` turns a lowercase letter into an index 0–25, which is how a `count[26]` array works:

```text
"banana"  →  count[ 'a'-'a' = 0 ] = 3,  count[ 'b'-'a' = 1 ] = 1,  count[ 'n'-'a' = 13 ] = 2
```

---

## 1. The rules of correct implementation

Most implementation bugs come from a handful of habits. These rules remove them, and every solution in this book follows them.

1. **State what each variable means, as a comment, before writing the loop.** "`write` = the number of elements kept so far" or "the unvisited cells are rows `[top, bottom]` × columns `[left, right]`". If you can't say what a variable means, you can't update it correctly.
2. **Pick one interval convention and keep it.** This book uses **half-open `[l, r)`** for ranges: `l` included, `r` excluded. The length is `r − l`, an empty range is `l == r`, and splitting `[l, r)` at `m` gives `[l, m)` and `[m, r)` with no overlap and no gap. Java's own APIs agree (`substring`, `copyOfRange`, `subList`). When a problem is naturally closed, like the four borders of a spiral, say so in the invariant.
3. **Check bounds before you access**, and in the right order: `r >= 0 && r < rows && grid[r][c] == '#'`. Java's `&&` stops at the first `false`, so the access never happens out of range.
4. **Use direction arrays instead of copy-pasting four blocks:**

   ```java
   static final int[] DR = {-1, 0, 1, 0};     // up, right, down, left (clockwise)
   static final int[] DC = {0, 1, 0, -1};
   for (int d = 0; d < 4; d++) {
       int nr = r + DR[d], nc = c + DC[d];
       if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;
       // visit (nr, nc)
   }
   ```

   Turning right is `d = (d + 1) % 4`; turning left is `d = (d + 3) % 4`. Never write `(d − 1) % 4`: in Java that's `-1` when `d = 0` (Ch 3 §10).
5. **Keep parse, solve and print separate.** The `solve` method takes values and returns values. That's what lets you stress-test it (§6).
6. **Flattening a grid cell to one number:** `id = r * cols + c`, and back with `r = id / cols`, `c = id % cols`. Use `long` if `rows × cols` can exceed about 2·10⁹.

---

## 2. Building and parsing strings

### Worked I1 · [Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/)

> Given a string `s` of words separated by spaces (possibly with leading, trailing or repeated spaces), return the words in reverse order, separated by single spaces.
>
> `"  the sky  is blue "` → `"blue is sky the"`.

**The quick version** uses the library: trim the string, split on runs of whitespace, then join the words in reverse.

```java
public String reverseWords(String s) {
    String[] words = s.trim().split("\\s+");      // trim first, or a leading space gives an empty word
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]);
        if (i > 0) sb.append(' ');
    }
    return sb.toString();
}
```

That's acceptable, but interviewers often follow up with "do it without `split`". **The manual scan** walks from the right, skips spaces, finds each word's boundaries, and appends it. The invariant: `i` is the position we're about to examine, and everything to its right has been handled.

```java
public String reverseWords(String s) {
    StringBuilder result = new StringBuilder();
    int i = s.length() - 1;
    while (i >= 0) {
        while (i >= 0 && s.charAt(i) == ' ') i--;     // skip spaces
        if (i < 0) break;
        int end = i + 1;                               // the word is s[start, end)
        while (i >= 0 && s.charAt(i) != ' ') i--;
        int start = i + 1;
        if (result.length() > 0) result.append(' ');
        result.append(s, start, end);                  // appends s[start, end) without a substring copy
    }
    return result.toString();
}
```

Both versions are O(n). The second makes every boundary explicit, and that skill is what parsing questions test.

**Variation (preview):** "the input is a `char[]`, reverse the words *in place*". Reverse the whole array, then reverse each word back. The words end up in reverse order and each one reads forwards again. Rotate Array in Mixed Set II uses the same three-reversal trick.

---

## 3. Traversing in a pattern

### Worked I2 · [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) ★

> **Attempt first (20 minutes).** Given an `m × n` matrix, return all its elements in clockwise spiral order, starting at the top-left. `[[1,2,3],[4,5,6],[7,8,9]]` → `[1,2,3,6,9,8,7,4,5]`.

The difficulty isn't the idea; it's the boundaries. Single rows, single columns, and the moment the spiral's last ring is one cell wide are where most attempts break. The fix is an invariant:

> **Invariant:** the unvisited cells are exactly rows `[top, bottom]` × columns `[left, right]`, both inclusive.

Each lap peels off one side of that rectangle and moves the matching border inwards. The two `if` guards handle the cases where peeling the top row or the right column has already used up the rectangle:

```java
public List<Integer> spiralOrder(int[][] matrix) {
    List<Integer> order = new ArrayList<>();
    int top = 0, bottom = matrix.length - 1, left = 0, right = matrix[0].length - 1;
    while (top <= bottom && left <= right) {
        for (int c = left; c <= right; c++) order.add(matrix[top][c]);      // top row, left to right
        top++;
        for (int r = top; r <= bottom; r++) order.add(matrix[r][right]);    // right column, downwards
        right--;
        if (top <= bottom) {                                                // a bottom row remains
            for (int c = right; c >= left; c--) order.add(matrix[bottom][c]);
            bottom--;
        }
        if (left <= right) {                                                // a left column remains
            for (int r = bottom; r >= top; r--) order.add(matrix[r][left]);
            left++;
        }
    }
    return order;
}
```

**Test it on the shapes that break spirals:** a 1×1 grid, a 1×4 single row, a 4×1 single column, a 2×3 and a 3×2. In the 1×4 case, without the first guard, the "bottom row" loop would re-read the top row backwards.

**The alternative:** walk with a direction array (§1, rule 4), and turn right whenever the next cell is outside the grid or already visited. It costs an extra `boolean[][]`, but it has no special cases. It's also the easiest way to *fill* a grid in spiral order, the common follow-up.

---

## 4. Index transforms

### Worked I3 · [Rotate Image](https://leetcode.com/problems/rotate-image/)

> Rotate an `n × n` matrix 90° clockwise, **in place**.

**Find the mapping first.** Clockwise rotation sends the cell at `(r, c)` to `(c, n − 1 − r)`: the top row becomes the right column. Writing that mapping directly in place means juggling cycles of four cells. A cleaner route is to **compose two simple flips**:

* **Transpose** (flip across the main diagonal): `(r, c) → (c, r)`.
* **Reverse each row** (flip left to right): `(r, c) → (r, n − 1 − c)`.

Applied in that order, they send `(r, c) → (c, r) → (c, n − 1 − r)`, which is exactly the rotation. ✓ Each flip is easy to do in place, because it's just a set of swaps.

```java
public void rotate(int[][] matrix) {
    int n = matrix.length;
    for (int r = 0; r < n; r++)                        // transpose: swap each pair once (c > r)
        for (int c = r + 1; c < n; c++) {
            int tmp = matrix[r][c];
            matrix[r][c] = matrix[c][r];
            matrix[c][r] = tmp;
        }
    for (int[] row : matrix)                           // reverse every row
        for (int l = 0, r = n - 1; l < r; l++, r--) {
            int tmp = row[l];
            row[l] = row[r];
            row[r] = tmp;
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

```java
public void gameOfLife(int[][] board) {
    int rows = board.length, cols = board[0].length;
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            int live = 0;
            for (int dr = -1; dr <= 1; dr++)
                for (int dc = -1; dc <= 1; dc++) {
                    if (dr == 0 && dc == 0) continue;
                    int nr = r + dr, nc = c + dc;
                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols) live += board[nr][nc] % 2;
                }
            boolean alive = board[r][c] % 2 == 1;
            if ((alive && (live == 2 || live == 3)) || (!alive && live == 3)) {
                board[r][c] += 2;                          // record "live next generation"
            }
        }
    }
    for (int r = 0; r < rows; r++)
        for (int c = 0; c < cols; c++) board[r][c] /= 2;  // next becomes current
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

```java
import java.util.*;

public class Stress {
    // (1) The solution under test.
    static int solve(int[] a) {
        return 0;   // paste your solution here
    }

    // (2) Slow but obviously correct.
    static int brute(int[] a) {
        return 0;   // try every possibility
    }

    // (3) Random small inputs: tiny values make duplicates, zeros and ties common.
    static int[] generate(Random rng, int maxN) {
        int n = 1 + rng.nextInt(maxN);
        int[] a = new int[n];
        for (int i = 0; i < n; i++) a[i] = rng.nextInt(7) - 3;     // values in [-3, 3]
        return a;
    }

    public static void main(String[] args) {
        long seed = args.length > 0 ? Long.parseLong(args[0]) : System.nanoTime();
        Random rng = new Random(seed);
        for (int iter = 1; iter <= 100_000; iter++) {
            int maxN = Math.min(10, 1 + iter / 5_000);   // sizes 1, then up to 2, … up to 10
            int[] a = generate(rng, maxN);
            int expected = brute(a.clone());              // clone: neither may see the other's changes
            int actual = solve(a.clone());
            if (expected != actual) {
                System.out.println("Counterexample after " + iter + " tests (seed " + seed + ")");
                System.out.println("  input:    " + Arrays.toString(a));
                System.out.println("  expected: " + expected);
                System.out.println("  actual:   " + actual);
                return;
            }
        }
        System.out.println("100000 random tests passed (seed " + seed + ")");
    }
}
```

Three details that matter:
* **The seed is printed.** Running `java Stress.java 12345` replays exactly the same tests, so you can confirm your fix.
* **Inputs are cloned** before each call. If `solve` sorts its input in place, the brute force must not see the sorted version, or the two aren't testing the same thing.
* **`main` doesn't `catch` exceptions.** If `solve` crashes with an index error, you *want* the stack trace, plus the input that caused it: print the input before calling `solve` if you suspect a crash.

### 6.3 When there's more than one correct answer: the checker

Some problems accept *any* valid answer: "return any peak", "return any valid ordering". Comparing with a brute-force answer would report false failures. Replace the comparison with a **checker** that validates the answer directly:

```java
static boolean isValid(int[] input, int answer) {
    // Example, "return the index of any peak": the index is in range and the element there
    // is at least as large as both neighbours that exist.
    int n = input.length;
    if (answer < 0 || answer >= n) return false;
    boolean leftOk = answer == 0 || input[answer] >= input[answer - 1];
    boolean rightOk = answer == n - 1 || input[answer] >= input[answer + 1];
    return leftOk && rightOk;
}
// in the loop:  if (!isValid(a, solve(a.clone()))) { print the input; return; }
```

If the problem also needs the *best* value (say, the minimum cost), check both: the answer is valid, and its cost equals the brute force's optimal cost.

### 6.4 Adapting the harness to any problem

The template's `int[] → int` shape is only an example. Change three things to match your problem: the **types** of `solve` and `brute`, the **comparison**, and the **generator**.

| Output type | Compare with |
| :--- | :--- |
| `int`, `long`, `boolean` | `expected != actual` |
| `int[]`, `long[]`, `char[]` | `!Arrays.equals(expected, actual)` |
| `int[][]`, `char[][]` | `!Arrays.deepEquals(expected, actual)` |
| `String`, `List<Integer>`, `List<String>` | `!expected.equals(actual)` (list `equals` compares element by element) |
| A list of answers in **any order** (all subsets, all paths) | Sort both first (below), then `equals` |
| `double` | `Math.abs(expected - actual) > 1e-9` |
| "Any valid answer" | A checker (§6.3) |

Sorting a `List<List<Integer>>` so that two answer lists can be compared regardless of order:

```java
static List<List<Integer>> canonical(List<List<Integer>> answers) {
    List<List<Integer>> copy = new ArrayList<>();
    for (List<Integer> a : answers) { List<Integer> s = new ArrayList<>(a); Collections.sort(s); copy.add(s); }  // skip the inner sort if order inside matters
    copy.sort((x, y) -> {                                            // compare element by element, then by length
        for (int i = 0; i < Math.min(x.size(), y.size()); i++) {
            int c = Integer.compare(x.get(i), y.get(i));
            if (c != 0) return c;
        }
        return Integer.compare(x.size(), y.size());
    });
    return copy;
}
```

**Generators for other inputs,** always small, with tiny value ranges:

```java
StringBuilder sb = new StringBuilder();                                     // a random string over {a, b, c}
for (int i = 1 + rng.nextInt(8); i > 0; i--) sb.append((char) ('a' + rng.nextInt(3)));
String s = sb.toString();

char[][] grid = new char[1 + rng.nextInt(4)][1 + rng.nextInt(4)];          // a random 0/1 grid
for (char[] row : grid) for (int c = 0; c < row.length; c++) row[c] = rng.nextBoolean() ? '1' : '0';

int[] parent = new int[n];                                                  // a random tree on n vertices:
parent[0] = -1;                                                             // each vertex hangs under an earlier one
for (int v = 1; v < n; v++) parent[v] = rng.nextInt(v);

List<int[]> edges = new ArrayList<>();                                      // a random graph: each pair with probability 1/3
for (int u = 0; u < n; u++) for (int v = u + 1; v < n; v++) if (rng.nextInt(3) == 0) edges.add(new int[] {u, v});
```

For linked lists and binary trees, generate an array and convert it with the builders in Ch 13 §0 and Ch 19 §0.2. For a "random tree" whose labels shouldn't follow the parent order, shuffle the labels afterwards.

### Worked I5 *(custom)* · The planted-bug hunt

Here's a solution with a bug in it. It passes all the "obvious" examples. Find the bug **with the harness, not by reading.**

> Return the **second-largest distinct** value in an array, or `Integer.MIN_VALUE` if there isn't one. `[3, 1, 2]` → 2, `[1, 2]` → 1, `[7]` → `Integer.MIN_VALUE`.

```java
static int solve(int[] a) {
    int first = Integer.MIN_VALUE, second = Integer.MIN_VALUE;
    for (int x : a) {
        if (x > first) {
            second = first;
            first = x;
        } else if (x > second) {
            second = x;
        }
    }
    return second;
}

static int brute(int[] a) {
    int[] distinct = Arrays.stream(a).distinct().sorted().toArray();
    return distinct.length >= 2 ? distinct[distinct.length - 2] : Integer.MIN_VALUE;
}
```

Put both into the template and run it. Within a few dozen tests, it reports an input like **`[0, 0]`**: expected `Integer.MIN_VALUE`, actual `0`. Now the bug is obvious. A *second copy of the maximum* fails the `x > first` test and lands in `else if (x > second)`, so the maximum gets recorded as the second-largest. The fix is `else if (x > second && x != first)`. Rerun with the same seed to confirm.

Notice also that using `Integer.MIN_VALUE` to mean "none" breaks if the input can contain `Integer.MIN_VALUE`; returning an `Integer` (`null` for none) avoids that.

### 6.5 Programs that read standard input

For OA programs, keep `solve` separate from the I/O (Ch 3 §3.1) and stress-test `solve` directly with §6.2. That covers almost every case; testing a whole stdin program needs a script around `java`, which is rarely worth it.

---

## 7. Implementation traps

| Trap | Example | Prevention |
| :--- | :--- | :--- |
| Off-by-one on a boundary | Spiral re-reading a row | Write the invariant; test 1×1, 1×n, n×1 |
| Reading a cell after overwriting it | Game of Life without encoding | Encode both states, or write into a copy |
| Swapping a pair twice | Transpose loop starting at `c = 0` | Visit each unordered pair once (`c > r`) |
| Negative modulo in a direction turn | `(d − 1) % 4` | `(d + 3) % 4` |
| Shared state between calls | `static` fields on LeetCode (Ch 3 §7) | Instance fields or locals |
| Mutated input in a test | `solve` sorts the array the brute force then reads | Clone the input for each call |
| An empty string from `split` | `" a b".split(" ")` | `trim()` and `split("\\s+")`, or a manual scan |
| Overflow in index arithmetic | `r * cols + c` with 10⁵ × 10⁵ | `long`, or keep `(r, c)` separate |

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
2. Anagram: one `int[26]`. Add for one string, subtract for the other, then check every count is zero.
3. LCP: compare column by column across all strings; stop at the first mismatch or the end of the shortest string.
4. Increasing Array: walk left to right keeping the running maximum; each element must be raised to it. The total can exceed `int`.
5. Add Binary: walk both strings from the right with a carry; build in a `StringBuilder`, then reverse.
6. Permutations: there's no answer for n = 2 or 3. For larger n, try all the even numbers, then all the odd ones.
7. Compression: a reader index and a writer index over the same array. Write each character, then its count's digits if the count is more than 1.
8. Set Zeroes: use the first row and first column as marker storage. Remember whether they themselves need zeroing *before* you use them.
9. Sudoku: the 3×3 box index of `(r, c)` is `(r / 3) * 3 + c / 3`.
10. Diagonal Traverse: all cells on one diagonal share `r + c`. Alternate the direction on each diagonal.
11. Zigzag: the row pattern repeats with period `2 · numRows − 2`. Or simulate with a direction that bounces between the first and last rows.
12. Robot Bounded: after running the instructions once, the robot is bounded if it's back at the origin *or* facing a different direction. Why does that mean it returns within 4 runs?
13. Walking Robot: put the obstacles in a `HashSet` of packed keys or records; move one step at a time.
14. Number Spiral: the answer depends on `max(row, col)` and on whether that value is even or odd. Find the formula from small cases. Use `long`.
15. Coin Piles: removing 2 from one pile and 1 from the other. What must hold for `a + b`, and for `max(a, b)` compared with `min(a, b)`?
16. Multiply Strings: digit `i` of one number times digit `j` of the other lands in position `i + j + 1` of an `int[m + n]`.
17. Stretch, Text Justification: greedily fill each line, then share the extra spaces out, giving the leftmost gaps the remainder. The last line is a special case.
</details>

<details><summary>Key</summary>

Pascal → 2D jagged building (§0.1) · Anagram → `int[26]` + `c − 'a'` (Ch 3 §4) · LCP → column scan with early exit · Increasing Array → running max, `long` total (fast I/O) · Add Binary → right-to-left carry with `StringBuilder` (§2) · Permutations → construction + stdout · Compression → reader/writer in place (§1, rule 1) · Set Zeroes → in-place markers (§5) · Sudoku → box-index transform (§4) · Diagonal Traverse → index sums (§3) · Zigzag → period arithmetic or a bouncing direction (§1, rule 4) · Robot Bounded → direction array + "after 4 runs" invariant · Walking Robot → direction array + hashed obstacles · Number Spiral → formula from small cases, `long` · Coin Piles → invariants: `(a + b) % 3 == 0` and `2·min ≥ max` · Multiply Strings → digit-position arithmetic · Text Justification → careful simulation with a stated invariant per line
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the method only; CSES solutions are full programs. Every one was run on JDK 25 against the samples and the edge cases named in its Trap.

<details><summary>Solution 1 · Pascal's Triangle</summary>

**Idea.** Build row by row. Row `i` has `i + 1` entries: the two ends are 1, and every inner entry `j` is the sum of entries `j − 1` and `j` in the row above.

```java
public List<List<Integer>> generate(int numRows) {
    List<List<Integer>> rows = new ArrayList<>();
    for (int i = 0; i < numRows; i++) {
        List<Integer> row = new ArrayList<>();
        for (int j = 0; j <= i; j++) {
            if (j == 0 || j == i) row.add(1);                                  // the two edges
            else row.add(rows.get(i - 1).get(j - 1) + rows.get(i - 1).get(j)); // sum of the two above
        }
        rows.add(row);
    }
    return rows;
}
```

**Complexity:** O(n²) time, and O(n²) for the output itself.

**Trap:** `j == i` is the right edge. Without it, `rows.get(i − 1).get(j)` reads past the end of the shorter row above.

</details>

<details><summary>Solution 2 · Valid Anagram</summary>

**Idea.** Two strings are anagrams exactly when every letter appears the same number of times in both. One `int[26]` does it all: `s` adds 1 per letter and `t` subtracts 1. If they are anagrams, every count ends at zero.

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] count = new int[26];
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;   // s adds
        count[t.charAt(i) - 'a']--;   // t takes away
    }
    for (int c : count) if (c != 0) return false;
    return true;
}
```

**Complexity:** O(n) time, O(1) space (26 counters, whatever the length).

**Trap:** Check the lengths first. It's a free early exit, and it lets one loop walk both strings at the same index.

</details>

<details><summary>Solution 3 · Longest Common Prefix</summary>

**Idea.** Scan column by column (vertical scan). Take the character at index `i` of the first string and check that every string has the same character there. Stop at the first mismatch, or as soon as any string runs out.

```java
public String longestCommonPrefix(String[] strs) {
    String first = strs[0];
    for (int i = 0; i < first.length(); i++) {          // column i
        char c = first.charAt(i);
        for (String s : strs) {
            if (i == s.length() || s.charAt(i) != c) {  // s ran out, or mismatch
                return first.substring(0, i);
            }
        }
    }
    return first;                                       // the first string is the prefix
}
```

**Complexity:** O(total characters) time in the worst case, O(1) extra space.

**Trap:** Test `i == s.length()` **before** `s.charAt(i)`. With `{"ab", "a"}` the reverse order throws `StringIndexOutOfBoundsException`.

</details>

<details><summary>Solution 4 · CSES Increasing Array</summary>

**Idea.** Walk left to right, keeping the largest value so far. An element below it must be raised to it, which costs `max − x` moves. Raising it more would only make the later elements cost more.

```java
import java.util.*;

public class IncreasingArray {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        long max = in.nextLong();        // first element: nothing to fix
        long moves = 0;                  // up to ~2·10^5 × 10^9: needs long
        for (int i = 1; i < n; i++) {    // start at 1: element 0 is already read
            long x = in.nextLong();
            if (x < max) moves += max - x;   // raise x up to max
            else max = x;                    // new running maximum
        }
        System.out.println(moves);
    }
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The total can reach about 2·10⁵ × 10⁹ = 2·10¹⁴, so `moves` must be `long`. The loop starts at `i = 1` because element 0 was already read before the loop.

</details>

<details><summary>Solution 5 · Add Binary</summary>

**Idea.** Primary-school addition in base 2. Walk both strings from the right with a carry: digit = `sum % 2`, carry = `sum / 2`. Append to a `StringBuilder`, then reverse it once at the end.

```java
public String addBinary(String a, String b) {
    StringBuilder sb = new StringBuilder();
    int i = a.length() - 1, j = b.length() - 1, carry = 0;
    while (i >= 0 || j >= 0 || carry > 0) {        // carry > 0: "1" + "1" needs one more digit
        int sum = carry;
        if (i >= 0) sum += a.charAt(i--) - '0';
        if (j >= 0) sum += b.charAt(j--) - '0';
        sb.append(sum % 2);                         // this digit
        carry = sum / 2;                            // goes to the next column
    }
    return sb.reverse().toString();                 // built right to left
}
```

**Complexity:** O(max(m, n)) time.

**Trap:** Keep looping while `carry > 0`: `"1" + "1"` = `"10"` needs one extra digit. Don't convert to `int` or `long`: the strings can be 10⁴ digits long.

</details>

<details><summary>Solution 6 · CSES Permutations</summary>

**Idea.** A construction problem: you build one valid answer, you don't search. Print all the even numbers, then all the odd ones. Neighbours inside each group differ by 2, and the join (the largest even next to 1) differs by at least 3 once `n ≥ 4`. For `n = 2` and `3`, every order has two neighbours that differ by 1.

```java
import java.util.*;

public class Permutations {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int n = in.nextInt();
        if (n == 2 || n == 3) {
            System.out.println("NO SOLUTION");
            return;
        }
        StringBuilder sb = new StringBuilder();     // up to 10^6 numbers: one print, not n
        for (int x = 2; x <= n; x += 2) sb.append(x).append(' ');   // evens
        for (int x = 1; x <= n; x += 2) sb.append(x).append(' ');   // then odds
        System.out.println(sb.toString().trim());
    }
}
```

**Complexity:** O(n) time.

**Trap:** For up to 10⁶ numbers, build one `StringBuilder` and print once. A million separate `System.out.print` calls is too slow. `n = 1` prints `1`, and the loops already handle it.

</details>

<details><summary>Solution 7 · String Compression</summary>

**Idea.** A reader index and a writer index over the same array. The reader skips over a whole group of equal characters. The writer writes the character, then the digits of the count if it's more than 1.

```java
public int compress(char[] chars) {
    int read = 0, write = 0;
    while (read < chars.length) {
        char c = chars[read];
        int start = read;
        while (read < chars.length && chars[read] == c) read++;   // skip the whole group
        int count = read - start;
        chars[write++] = c;
        if (count > 1) {
            for (char d : String.valueOf(count).toCharArray()) chars[write++] = d;  // "12" → '1','2'
        }
    }
    return write;
}
```

**Complexity:** O(n) time, O(1) extra space.

**Trap:** The writer never overtakes the reader, because a group of length `k` is written in at most `k` cells. That's why it's safe in place. A count of 12 is written as two characters, `'1'` and `'2'`.

</details>

<details><summary>Solution 8 · Set Matrix Zeroes (O(1) space)</summary>

**Idea.** Use row 0 and column 0 as the "this row or column must be zero" flags for the rest of the grid. But they are also real data, so **first** record in two booleans whether they themselves contain a zero.

```java
public void setZeroes(int[][] matrix) {
    int rows = matrix.length, cols = matrix[0].length;
    // 1. Remember whether row 0 and column 0 need zeroing, BEFORE they become markers.
    boolean firstRowZero = false, firstColZero = false;
    for (int c = 0; c < cols; c++) if (matrix[0][c] == 0) firstRowZero = true;
    for (int r = 0; r < rows; r++) if (matrix[r][0] == 0) firstColZero = true;
    // 2. Mark: a zero at (r, c) writes 0 into row r's marker and column c's marker.
    for (int r = 1; r < rows; r++)
        for (int c = 1; c < cols; c++)
            if (matrix[r][c] == 0) { matrix[r][0] = 0; matrix[0][c] = 0; }
    // 3. Fill the inner cells from the markers.
    for (int r = 1; r < rows; r++)
        for (int c = 1; c < cols; c++)
            if (matrix[r][0] == 0 || matrix[0][c] == 0) matrix[r][c] = 0;
    // 4. Only now zero the marker row and column themselves.
    if (firstRowZero) for (int c = 0; c < cols; c++) matrix[0][c] = 0;
    if (firstColZero) for (int r = 0; r < rows; r++) matrix[r][0] = 0;
}
```

**Complexity:** O(m·n) time, O(1) extra space.

**Trap:** The order of the four steps is the whole problem. If you zero row 0 or column 0 before step 3, every marker reads as "zero" and the whole grid gets wiped.

</details>

<details><summary>Solution 9 · Valid Sudoku</summary>

**Idea.** One "seen" table each for the rows, the columns and the boxes. The cell `(r, c)` belongs to box `(r / 3) * 3 + c / 3`. A digit already seen in its row, column or box means the board is invalid.

```java
public boolean isValidSudoku(char[][] board) {
    boolean[][] inRow = new boolean[9][9], inCol = new boolean[9][9], inBox = new boolean[9][9];
    for (int r = 0; r < 9; r++) {
        for (int c = 0; c < 9; c++) {
            if (board[r][c] == '.') continue;
            int d = board[r][c] - '1';            // digit '1'..'9' → index 0..8
            int b = (r / 3) * 3 + c / 3;          // which 3×3 box, 0..8
            if (inRow[r][d] || inCol[c][d] || inBox[b][d]) return false;
            inRow[r][d] = inCol[c][d] = inBox[b][d] = true;
        }
    }
    return true;
}
```

**Complexity:** O(81) = O(1).

**Trap:** `board[r][c] - '1'` turns `'1'..'9'` into `0..8`. Skip the `'.'` cells **before** converting them.

</details>

<details><summary>Solution 10 · Diagonal Traverse</summary>

**Idea.** Every cell on one anti-diagonal has the same `r + c = s`, from `s = 0` to `m + n − 2`. On even `s` you walk up (row decreasing), and on odd `s` you walk down. The only work is finding where each diagonal starts.

```java
public int[] findDiagonalOrder(int[][] mat) {
    int m = mat.length, n = mat[0].length;
    int[] result = new int[m * n];
    int k = 0;
    for (int s = 0; s <= m + n - 2; s++) {          // every cell on diagonal s has r + c == s
        if (s % 2 == 0) {                           // even s: go up (row falls, column rises)
            int r = Math.min(s, m - 1);             // lowest row on this diagonal
            while (r >= 0 && s - r < n) { result[k++] = mat[r][s - r]; r--; }
        } else {                                    // odd s: go down (row rises)
            int r = Math.max(0, s - n + 1);         // highest row whose column s - r fits
            while (r < m && s - r >= 0) { result[k++] = mat[r][s - r]; r++; }
        }
    }
    return result;
}
```

**Complexity:** O(m·n) time.

**Trap:** Start the upward walk at `min(s, m − 1)`. Start the downward walk at `max(0, s − n + 1)` so that the column `s − r` is still inside the grid. Test 1×n, n×1 and non-square grids.

</details>

<details><summary>Solution 11 · Zigzag Conversion</summary>

**Idea.** The output reads row by row, so only each character's **row** matters, not its column. Give every row its own `StringBuilder`, and move a row index that bounces between the top and the bottom.

```java
public String convert(String s, int numRows) {
    if (numRows == 1) return s;                    // no bouncing possible: step would never flip
    StringBuilder[] rows = new StringBuilder[numRows];
    for (int i = 0; i < numRows; i++) rows[i] = new StringBuilder();
    int row = 0, step = 1;
    for (char ch : s.toCharArray()) {
        rows[row].append(ch);
        if (row == 0) step = 1;                    // bounce off the top
        else if (row == numRows - 1) step = -1;    // bounce off the bottom
        row += step;
    }
    StringBuilder result = new StringBuilder();
    for (StringBuilder r : rows) result.append(r);
    return result.toString();
}
```

**Complexity:** O(n) time.

**Trap:** `numRows == 1` must return straight away. Otherwise the row is both the top and the bottom at once, the step never flips, and the index runs off the end of the array.

</details>

<details><summary>Solution 12 · Robot Bounded In Circle</summary>

**Idea.** Simulate the instructions once. The robot is bounded if it's back at the origin, **or** if it's facing any direction other than north. A turned robot repeats the same path rotated: after 2 runs (facing south) or 4 runs (facing east or west), the rotated moves cancel out and it's home.

```java
public boolean isRobotBounded(String instructions) {
    int[][] dirs = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};   // north, east, south, west (clockwise)
    int x = 0, y = 0, d = 0;                              // start at origin, facing north
    for (char c : instructions.toCharArray()) {
        if (c == 'G') { x += dirs[d][0]; y += dirs[d][1]; }
        else if (c == 'R') d = (d + 1) % 4;               // turn right = next clockwise
        else d = (d + 3) % 4;                             // 'L': turn left; +3, not -1 (Java's % keeps the sign)
    }
    return (x == 0 && y == 0) || d != 0;
}
```

**Complexity:** O(n) time.

**Trap:** Turn left with `(d + 3) % 4`, not `(d − 1) % 4`: in Java, `-1 % 4` is `-1`. If it ends facing north away from the origin, it drifts the same way forever.

</details>

<details><summary>Solution 13 · Walking Robot Simulation</summary>

**Idea.** A direction array, plus the obstacles in a `HashSet`. Move one cell at a time. Before each step, check whether the next cell is blocked; if it is, stop that command early. Track the largest `x² + y²` as you go.

```java
record Point(int x, int y) {}                       // equals/hashCode for free: a safe HashSet key

public int robotSim(int[] commands, int[][] obstacles) {
    Set<Point> blocked = new HashSet<>();
    for (int[] o : obstacles) blocked.add(new Point(o[0], o[1]));
    int[][] dirs = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};   // north, east, south, west
    int x = 0, y = 0, d = 0, best = 0;
    for (int cmd : commands) {
        if (cmd == -1) d = (d + 1) % 4;                   // turn right
        else if (cmd == -2) d = (d + 3) % 4;              // turn left
        else {
            for (int step = 0; step < cmd; step++) {      // one cell at a time
                int nx = x + dirs[d][0], ny = y + dirs[d][1];
                if (blocked.contains(new Point(nx, ny))) break;   // stop in front of it
                x = nx;
                y = ny;
                best = Math.max(best, x * x + y * y);
            }
        }
    }
    return best;
}
```

**Complexity:** O(obstacles + total steps) time.

**Trap:** Move one step at a time, not a whole jump: the robot must stop **in front of** the obstacle. A `record` (Java 16+) gives `equals` and `hashCode` for free, so `new Point(nx, ny)` finds a stored point. A plain `int[]` key would never match. LeetCode guarantees the answer fits in `int`.

</details>

<details><summary>Solution 14 · CSES Number Spiral</summary>

**Idea.** Layer `k = max(y, x)` is an L-shape holding the values `(k − 1)² + 1 … k²`. Its corner `(k, k)` holds `k² − k + 1`. From that corner, even layers increase as `y − x` grows and odd layers as `x − y` grows, so the answer is the corner value plus the signed offset.

```java
import java.util.*;

public class NumberSpiral {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int t = in.nextInt();
        StringBuilder out = new StringBuilder();   // up to 10^5 answers: print once at the end
        while (t-- > 0) {
            long y = in.nextLong(), x = in.nextLong();
            out.append(solve(y, x)).append('\n');
        }
        System.out.print(out);
    }

    static long solve(long y, long x) {
        long k = Math.max(y, x);                   // which layer (the L-shape) the cell is on
        long diag = k * k - k + 1;                 // value at (k, k); up to 10^18, so long
        return (k % 2 == 0) ? diag + (y - x)       // even layer: runs down, then left
                            : diag + (x - y);      // odd layer: runs right, then up
    }
}
```

**Complexity:** O(1) per query.

**Trap:** `y` and `x` go up to 10⁹, so `k * k` is about 10¹⁸. Everything must be `long`, including the values you read in. Derive the formula from a drawn 5×5 grid and check it on the samples `(2,3) → 8`, `(1,1) → 1`, `(4,2) → 15`.

</details>

<details><summary>Solution 15 · CSES Coin Piles</summary>

**Idea.** Find what every move preserves (an invariant) instead of simulating. Each move removes exactly 3 coins, so `(a + b) % 3 == 0` is needed. The bigger pile loses at most 2 coins per coin of the smaller one, so `big ≤ 2·small` is needed. These two conditions are also enough.

```java
import java.util.*;

public class CoinPiles {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int t = in.nextInt();
        StringBuilder out = new StringBuilder();
        while (t-- > 0) {
            long a = in.nextLong(), b = in.nextLong();
            out.append(canEmpty(a, b) ? "YES" : "NO").append('\n');
        }
        System.out.print(out);
    }

    static boolean canEmpty(long a, long b) {
        long small = Math.min(a, b), big = Math.max(a, b);
        return (a + b) % 3 == 0          // every move removes exactly 3 coins
            && 2 * small >= big;         // the big pile loses at most 2 per coin of the small one
    }
}
```

**Complexity:** O(1) per query.

**Trap:** `2 * small` can reach 2·10⁹, which overflows `int`, so use `long`. Check `(0, 0)` → YES and `(1, 1)` → NO by hand.

</details>

<details><summary>Solution 16 · Multiply Strings</summary>

**Idea.** Long multiplication, digit by digit. Digit `i` of one number times digit `j` of the other lands in column `i + j + 1` of an `int[m + n]`, and its carry goes to column `i + j`. Then skip the leading zeros.

```java
public String multiply(String num1, String num2) {
    int m = num1.length(), n = num2.length();
    int[] pos = new int[m + n];                     // the product has at most m + n digits
    for (int i = m - 1; i >= 0; i--) {
        for (int j = n - 1; j >= 0; j--) {
            int product = (num1.charAt(i) - '0') * (num2.charAt(j) - '0');
            int sum = product + pos[i + j + 1];     // add onto what's already in that column
            pos[i + j + 1] = sum % 10;              // keep one digit here
            pos[i + j] += sum / 10;                 // carry one column to the left
        }
    }
    StringBuilder sb = new StringBuilder();
    for (int digit : pos) {
        if (sb.length() == 0 && digit == 0) continue;   // skip leading zeros
        sb.append(digit);
    }
    return sb.length() == 0 ? "0" : sb.toString();      // "0" × anything
}
```

**Complexity:** O(m·n) time, O(m + n) space.

**Trap:** Add the product onto what's **already** in that column, because many digit pairs land in the same column. An all-zero result must return `"0"`, not `""`. Never use `Long.parseLong`: the inputs are up to 200 digits.

</details>

<details><summary>Solution Stretch · Text Justification</summary>

**Idea.** Two phases per line. **Greedy:** take words while their letters plus one space between each still fit. **Distribute:** share out `maxWidth − letters` spaces over `gaps` gaps. Every gap gets `spaces / gaps`, and the leftmost `spaces % gaps` gaps get one more. The last line and single-word lines are left-justified and padded on the right.

```java
public List<String> fullJustify(String[] words, int maxWidth) {
    List<String> lines = new ArrayList<>();
    int i = 0;
    while (i < words.length) {
        // 1. Greedy: take words i..j-1 while letters + one space between each still fit.
        int j = i, letters = 0;
        while (j < words.length && letters + words[j].length() + (j - i) <= maxWidth) {
            letters += words[j].length();
            j++;
        }
        int gaps = j - i - 1;
        StringBuilder line = new StringBuilder();
        if (j == words.length || gaps == 0) {
            // 2a. Last line, or a single word: left-justify, pad the right with spaces.
            for (int k = i; k < j; k++) {
                line.append(words[k]);
                if (k < j - 1) line.append(' ');
            }
            while (line.length() < maxWidth) line.append(' ');
        } else {
            // 2b. Share the spaces out; the leftmost `extra` gaps get one more.
            int spaces = maxWidth - letters;
            int each = spaces / gaps, extra = spaces % gaps;
            for (int k = i; k < j; k++) {
                line.append(words[k]);
                if (k < j - 1) line.append(" ".repeat(each + (k - i < extra ? 1 : 0)));
            }
        }
        lines.add(line.toString());
        i = j;
    }
    return lines;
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

* write `IntList` from a blank file and show it matching `ArrayList` on 100 000 random operations;
* write Spiral Matrix and Rotate Image from blank files in under 10 minutes each, passing the 1×1, 1×n and n×1 cases first time;
* write the stress harness (§6.2) from memory and use it to find the planted bug in under 5 minutes;
* solve 13 of the 16 practice problems, and have stress-tested at least three of them.
