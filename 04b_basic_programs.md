# Warm-Up — The Basic Programs Behind Every Solution

> **Between Ch 4 and Ch 5** · Prerequisites: basic Go (loops, functions, slices, maps)
> **Programs:** 54 basics · 8 predict-the-output questions · 12 practice problems

A DSA problem looks hard when you have to invent everything at once: the idea *and* the loop *and* the index arithmetic. This chapter removes the second half of that. It collects the small programs that keep reappearing inside bigger ones: taking the last digit, finding the largest value, reversing, counting letters, visiting neighbours in a grid. Once they're automatic, all your attention is free for the actual idea.

There are no DSA techniques here. Every program needs only loops, `if`, slices, maps and strings.

---

## 0. How to use this chapter

**Reading a program once isn't enough.** It will feel obvious, and then your hands won't be able to write it. For each program:

1. Read the task and the idea. Cover the code and try it yourself for 3–5 minutes.
2. Compare with the code here. If yours works, it's right, even if it looks different.
3. Next day, write it again from a blank file. When it takes under 3 minutes, you own it.

Seven sittings work well: one for each group A–G. Then do §8 to §10.

**If you have only one day,** do these ten: 3, 10, 17, 22, 24, 26, 34, 43, 48 and 52.

### 0.1 The file you type into

Every program is a function. Put it in a file like this and call it from `main` with a few inputs:

```go
package main

import "fmt"

// sumTo returns 1 + 2 + ... + n.
func sumTo(n int) int {
	total := 0
	for i := 1; i <= n; i++ {
		total += i
	}
	return total
}

func main() {
	fmt.Println(sumTo(5)) // 15
	fmt.Println(sumTo(1)) // 1
	fmt.Println(sumTo(0)) // 0
}
```

The programs below leave out `package main` and the imports. Keep the function separate from the printing: the function **returns** the answer, and `main` prints it. LeetCode works the same way.

### 0.2 Four habits to practise along the way

**1. Dry-run on paper.** Before running a loop, make a table with one column per variable, and fill one row per step. This is the single best way to understand a loop, and to find a bug in one. For `sumTo(3)`:

| Step | `i` | `total` after the step |
| :-- | :-: | :-: |
| start | – | 0 |
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |

**2. Get the loop bounds right.** A slice of length `n` has indexes `0` to `n-1`. Nearly every loop is one of these:

| You want | Loop |
| :--- | :--- |
| Every element | `for i := 0; i < n; i++` |
| Every element, backwards | `for i := n - 1; i >= 0; i--` |
| Every neighbouring pair `a[i], a[i+1]` | `for i := 0; i+1 < n; i++` |
| Every element compared with the one before it | `for i := 1; i < n; i++` |
| The numbers 1 to n | `for i := 1; i <= n; i++` |

To check a bound, ask: *what is the largest index I touch, and does it exist?*

**3. Say what each variable means.** "`best` = the largest value seen so far." If you can say it, you know how to start it and when to update it.

**4. Test four inputs, not one.** The sample, an empty slice (or 0), a single element, and something awkward: all equal, all negative, or already sorted.

---

## 1. Group A · Numbers

### 1 · Sum of 1 to n

**Task.** Add the numbers 1 to n. `5` → `15`.

**Idea.** Keep a running total. It starts at 0, because adding to 0 changes nothing. This is called an **accumulator**: a variable that collects a result as the loop runs. The code is `sumTo` in §0.1.

There's also a formula, `n * (n + 1) / 2`. Pair the first number with the last: 1 + 5, 2 + 4, … each pair adds up to `n + 1`.

```go
func sumToFormula(n int) int {
	return n * (n + 1) / 2
}
```

**Remember:** a sum starts at 0, a product starts at 1.

**Watch out:** the 1 to n loop needs `i <= n`. With `i < n` you lose the last number.

**Comes back in:** counting pairs. A slice of n elements has `n * (n - 1) / 2` pairs, which is why "check all pairs" costs O(n²). Also LeetCode *Missing Number*.

### 2 · Remainder: divisible, even, and splitting into units

**Task.** Turn 135 minutes into hours and minutes. `135` → `2 15`.

**Idea.** `/` tells you how many whole groups fit. `%` (the **remainder**) tells you what's left over. 135 / 60 is 2 whole hours, and 135 % 60 is the 15 minutes left over.

```go
func hoursAndMinutes(minutes int) (int, int) {
	return minutes / 60, minutes % 60
}

func isDivisible(a, b int) bool {
	return a%b == 0 // nothing left over
}

func isEven(x int) bool {
	return x%2 == 0
}
```

**Remember:** `x % k` is always one of `0, 1, …, k-1` when x isn't negative.

**Watch out:** test for odd with `x%2 != 0`, never `x%2 == 1`. In Go, `-3 % 2` is `-1`.

**Comes back in:** digits (program 3), circular positions (program 6), and grid cells numbered 0, 1, 2, … (program 53).

### 3 · Take a number apart: count and sum of its digits

**Task.** Return how many digits `n` has, and their sum (n ≥ 0). `4072` → `4` digits, sum `13`.

**Idea.** `n % 10` is the last digit, because dividing by 10 leaves it over. `n / 10` is the number without its last digit. Repeat until nothing is left.

```go
func digits(n int) (count, sum int) {
	if n == 0 {
		return 1, 0 // the number 0 has one digit
	}
	for n > 0 {
		sum += n % 10 // use the last digit
		count++
		n /= 10 // drop it
	}
	return count, sum
}
```

| Step | `n` | last digit | `count` | `sum` |
| :-- | --: | :-: | :-: | :-: |
| start | 4072 | – | 0 | 0 |
| 1 | 407 | 2 | 1 | 2 |
| 2 | 40 | 7 | 2 | 9 |
| 3 | 4 | 0 | 3 | 9 |
| 4 | 0 | 4 | 4 | 13 |

**Remember:** `% 10` reads the last digit, `/ 10` removes it. The digits come out **right to left**.

**Watch out:** `n = 0`. The loop never runs, so the digit count would be 0 instead of 1.

**Comes back in:** LeetCode *Happy Number* and *Add Digits*, and digit DP (Ch 32).

### 4 · Build a number: reverse the digits

**Task.** Reverse the digits of n (n ≥ 0). `1205` → `5021`.

**Idea.** To add a digit to the end of a number, multiply by 10 to make room and then add it: 50 becomes 50 × 10 + 2 = 502. Take digits off one number and push them onto the other.

```go
func reverseNumber(n int) int {
	reversed := 0
	for n > 0 {
		reversed = reversed*10 + n%10
		n /= 10
	}
	return reversed
}

func isPalindromeNumber(n int) bool {
	return n >= 0 && reverseNumber(n) == n
}
```

| Step | `n` | digit taken | `reversed` |
| :-- | --: | :-: | --: |
| start | 1205 | – | 0 |
| 1 | 120 | 5 | 5 |
| 2 | 12 | 0 | 50 |
| 3 | 1 | 2 | 502 |
| 4 | 0 | 1 | 5021 |

**Remember:** `x = x*10 + digit` appends a digit.

**Watch out:** zeros at the end vanish: 120 becomes 21, not 021. And `n` is 0 after the loop, so if you still need the original, keep a copy.

**Comes back in:** reading a number from text (program 35), and *Reverse Integer*, with its overflow check, in Ch 3 (Worked J1).

### 5 · Digits into a slice

**Task.** Return the digits of n in order (n ≥ 0). `4072` → `[4 0 7 2]`.

**Idea.** Digits come out right to left, so collect them and then reverse the slice.

```go
func digitSlice(n int) []int {
	if n == 0 {
		return []int{0}
	}
	list := []int{}
	for n > 0 {
		list = append(list, n%10)
		n /= 10
	}
	slices.Reverse(list) // they were collected right to left
	return list
}
```

**Remember:** when things come out backwards, collect first and reverse once at the end. Inserting at the front each time is O(n) per insert.

**Comes back in:** *Add Binary* and *Multiply Strings* (Ch 5), where the answer is also built from its right end.

### 6 · Go round in a circle

**Task.** n seats stand in a circle, numbered 0 to n−1. From seat `i`, move `step` seats (negative means backwards). Where do you land? `i = 4, step = 3, n = 5` → `2`; `i = 0, step = -1, n = 5` → `4`.

**Idea.** `% n` wraps a position back to the start. In Go the remainder of a negative number is negative (`-1 % 5` is `-1`), so add `n` and take the remainder once more.

```go
func move(i, step, n int) int {
	return ((i+step)%n + n) % n
}
```

**Remember:** next is `(i + 1) % n`. Previous is `(i - 1 + n) % n`.

**Watch out:** `(i - 1) % n` gives `-1` at `i = 0`, and using that as an index panics.

**Comes back in:** rotating slices (program 29), circular queues (Ch 12), and turning left or right with direction arrays (Ch 5).

### 7 · Divide and round up

**Task.** 10 people, 4 per car. How many cars? `10, 4` → `3`.

**Idea.** `10 / 4` is 2, because Go drops the fraction. But the last two people need a car as well. Adding `b - 1` first pushes any leftover over the edge to the next whole number, and changes nothing when the division is exact.

```go
func divideRoundUp(a, b int) int {
	return (a + b - 1) / b // for a >= 0, b > 0
}
```

`(10 + 3) / 4 = 3` and `(8 + 3) / 4 = 2`. Both are right.

**Remember:** round up with `(a + b - 1) / b`. No `float64` needed.

**Comes back in:** "minimum days / speed / capacity" problems in Ch 10.

### 8 · Largest, smallest, distance and clamping

**Task.** Find the largest of three numbers, the distance between two numbers, and the value of `x` kept inside a range.

**Idea.** Go has `min` and `max` built in, for two or more values. It has no built-in absolute value for `int`, so you write it. **Clamping** means: if x is below the range use the lower end, if it's above use the upper end.

```go
func largestOfThree(a, b, c int) int {
	best := a
	if b > best {
		best = b
	}
	if c > best {
		best = c
	}
	return best // the same as max(a, b, c)
}

func abs(x int) int {
	if x < 0 {
		return -x
	}
	return x
}

func clamp(x, low, high int) int {
	return max(low, min(x, high))
}
```

`abs(3 - 10)` is `7`, the distance between 3 and 10. `clamp(15, 0, 9)` is `9`.

**Remember:** assume the first is the best, then let each of the others try to beat it. That's the same idea as program 16.

**Comes back in:** distances on a grid, `abs(r1 - r2) + abs(c1 - c2)`, and square borders such as `max(0, r - 1)`.

### 9 · Factorial and power: a running product

**Task.** `factorial(5)` → `120`. `power(2, 10)` → `1024`.

**Idea.** The same accumulator as program 1, but multiplying. So it starts at **1**: starting at 0 would keep it at 0 forever.

```go
func factorial(n int) int {
	product := 1
	for i := 2; i <= n; i++ {
		product *= i
	}
	return product
}

func power(base, exponent int) int {
	result := 1
	for range exponent { // repeat exponent times
		result *= base
	}
	return result
}
```

**Remember:** `0! = 1` and `x⁰ = 1`. The loops handle both, because they start at 1 and never run.

**Watch out:** products grow very fast. `factorial(20)` still fits in an `int`; `factorial(21)` silently wraps to a negative number.

**Comes back in:** modular arithmetic, and a much faster power, in Ch 18.

### 10 · Fibonacci with two variables

**Task.** 0, 1, 1, 2, 3, 5, 8, … Each number is the sum of the two before it. Return number n, counting from 0. `6` → `8`.

**Idea.** You never need the whole list, only the last two numbers. Keep them in `a` and `b`, and slide both one step forward.

```go
func fibonacci(n int) int {
	a, b := 0, 1 // numbers 0 and 1 of the sequence
	for range n {
		a, b = b, a+b // slide forward one step
	}
	return a
}
```

| Step | `a` | `b` |
| :-- | :-: | :-: |
| start | 0 | 1 |
| 1 | 1 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 3 |
| 4 | 3 | 5 |
| 5 | 5 | 8 |
| 6 | **8** | 13 |

**Remember:** `a, b = b, a+b` works out the whole right side first, and only then assigns. After k steps, `a` is number k.

**Watch out:** on two lines, `a = b` and then `b = a + b`, the second line uses the *new* `a`, and the answer is wrong.

**Comes back in:** recursion (Ch 6) and dynamic programming (Ch 27), where "keep only what the next step needs" saves memory. LeetCode *Climbing Stairs* is this program.

### 11 · Divisors and primes

**Task.** List the divisors of n, and decide whether n is prime. `36` → `[1 36 2 18 3 12 4 9 6]`. `29` → prime.

**Idea.** Divisors come in pairs that multiply to n: for 36 they're 1 × 36, 2 × 18, 3 × 12, 4 × 9 and 6 × 6. The smaller one of a pair is never above √n. So check only up to √n, and each hit gives you two divisors.

A **prime** has exactly two divisors, 1 and itself. If nothing from 2 up to √n divides it, nothing does.

```go
func divisors(n int) []int {
	list := []int{}
	for i := 1; i*i <= n; i++ { // i up to the square root of n
		if n%i == 0 {
			list = append(list, i)
			if i != n/i { // 6 x 6: don't add 6 twice
				list = append(list, n/i)
			}
		}
	}
	return list
}

func isPrime(n int) bool {
	if n < 2 {
		return false
	}
	for i := 2; i*i <= n; i++ {
		if n%i == 0 {
			return false // found a divisor: stop at once
		}
	}
	return true
}
```

**Remember:** `i*i <= n` means "up to the square root", without `float64`. For n = 10⁹ that's about 31 600 steps instead of a billion.

**Watch out:** 1 is not prime. And `i*i < n`, without the `=`, calls 9 and 25 prime.

**Comes back in:** the sieve and factorising (Ch 18).

### 12 · Greatest common divisor

**Task.** Find the largest number that divides both a and b. `48, 18` → `6`.

**Idea.** Anything that divides both 48 and 18 also divides what's left when you divide 48 by 18, which is 12. So swap the pair (48, 18) for the smaller pair (18, 12), and repeat until the second number is 0. This is **Euclid's algorithm**.

```go
func gcd(a, b int) int {
	for b != 0 {
		a, b = b, a%b
	}
	return a
}

func lcm(a, b int) int {
	return a / gcd(a, b) * b // divide first, so the product stays small
}
```

(48, 18) → (18, 12) → (12, 6) → (6, 0), so the answer is 6.

**Remember:** `a, b = b, a%b` until b is 0. It's fast: even for huge numbers it takes well under 100 steps.

**Comes back in:** fractions and slopes (Ch 7), Ch 18.

### 13 · Halving, and binary digits

**Task.** Write n in binary. `13` → `"1101"`.

**Idea.** Program 3 again, with 2 in place of 10: `n % 2` is the last binary digit, and `n / 2` drops it.

```go
func toBinary(n int) string {
	if n == 0 {
		return "0"
	}
	bits := []byte{}
	for n > 0 {
		bits = append(bits, byte('0'+n%2)) // 0 or 1, as a character
		n /= 2
	}
	slices.Reverse(bits)
	return string(bits)
}
```

**Remember:** halving reaches 0 very quickly: a million takes only 20 halvings. That count is **log₂ n**, and it's what "O(log n)" means.

**Comes back in:** complexity (Ch 2), binary search (Ch 10), bits (Ch 17).

---

## 2. Group B · One pass over a slice

These all walk a slice once, holding on to a small amount of information. The question is always the same: **what must I remember from the part I've already seen?**

### 14 · Every way to walk a slice

**Task.** Visit the elements forwards, backwards, every second one, and in neighbouring pairs.

```go
func walks(a []int) {
	for i, x := range a {
		fmt.Println(i, x) // index and value
	}
	for i := len(a) - 1; i >= 0; i-- {
		fmt.Println(a[i]) // backwards
	}
	for i := 0; i < len(a); i += 2 {
		fmt.Println(a[i]) // indexes 0, 2, 4, ...
	}
	for i := 0; i+1 < len(a); i++ {
		fmt.Println(a[i], a[i+1]) // each element with the next one
	}
}
```

**Remember:** if the loop body uses `a[i+1]`, the condition must be `i+1 < len(a)`.

**Watch out:** in `for _, x := range a`, `x` is a **copy**. `x = 0` doesn't change the slice; `a[i] = 0` does. And `for x := range a` gives you the **indexes**, not the values.

### 15 · Sum and average

**Task.** Return the average of a slice. `[3 4 4]` → `3.67`.

**Idea.** Accumulate the sum, then divide. Dividing two `int`s drops the fraction, so convert to `float64` **before** dividing.

```go
func sum(a []int) int {
	total := 0
	for _, x := range a {
		total += x
	}
	return total
}

func average(a []int) float64 {
	if len(a) == 0 {
		return 0
	}
	return float64(sum(a)) / float64(len(a)) // 3.6666...
}
```

**Watch out:** `float64(sum(a) / len(a))` is 3: the fraction is gone before the conversion happens.

### 16 · Largest value and where it is

**Task.** Return the index of the largest value (the first one, if there's a tie). `[-5 -2 -9 -2]` → `1`.

**Idea.** Assume the first element is the best. Every other element gets a chance to beat it.

```go
func indexOfMax(a []int) int {
	best := 0 // index of the largest value so far
	for i := 1; i < len(a); i++ {
		if a[i] > a[best] {
			best = i
		}
	}
	return best // the value itself is a[best]; a must not be empty
}
```

**Remember:** store the **index**. It gives you the value for free, but not the other way round.

**Watch out:** starting with `best := 0` as a *value* breaks when everything is negative. Start from the first element, or from `math.MinInt`. And `>` keeps the first of equal values, while `>=` keeps the last.

### 17 · Largest and second largest

**Task.** Find the two largest **different** values. `[3 -1 7 7 4]` → `7 4`.

**Idea.** Keep two variables. A new largest value pushes the old one down to second place. A value between the two replaces only the second.

```go
func topTwo(a []int) (first, second int) {
	first, second = math.MinInt, math.MinInt // MinInt means "none yet"
	for _, x := range a {
		if x > first {
			second = first // the old best becomes second
			first = x
		} else if x < first && x > second {
			second = x
		}
	}
	return first, second
}
```

| `x` | `first` | `second` | What happened |
| :-: | :-: | :-: | :--- |
| 3 | 3 | none | new best |
| -1 | 3 | -1 | between the two |
| 7 | 7 | 3 | new best, 3 pushed down |
| 7 | 7 | 3 | equal to the best: ignored |
| 4 | 7 | 4 | between the two |

**Remember:** update `second` **before** overwriting `first`.

**Watch out:** without `x < first`, the second 7 would be stored as the second largest.

**Comes back in:** LeetCode *Third Maximum Number*, and tree problems that need the best two branches (Ch 19).

### 18 · Find a value

**Task.** Return the first index where `target` appears, or `-1`. `[4 8 1 8], 8` → `1`.

**Idea.** Look at each element, and return the moment you find it. If the loop finishes, it isn't there.

```go
func indexOf(a []int, target int) int {
	for i, x := range a {
		if x == target {
			return i // found: no need to look further
		}
	}
	return -1 // only now do we know it's missing
}
```

**Remember:** `return` inside the loop for "found", `return` **after** the loop for "not found". For the *last* index, walk backwards.

**Watch out:** the classic bug is `else { return -1 }` inside the loop. It gives up after looking at one element.

### 19 · Count, any, all

**Task.** How many elements are negative? Is at least one negative? Are all of them?

**Idea.** *Count* must see everything. *Any* can stop at the first **yes**. *All* can stop at the first **no**.

```go
func countNegative(a []int) int {
	count := 0
	for _, x := range a {
		if x < 0 {
			count++
		}
	}
	return count
}

func anyNegative(a []int) bool {
	for _, x := range a {
		if x < 0 {
			return true // one is enough
		}
	}
	return false
}

func allNegative(a []int) bool {
	for _, x := range a {
		if x >= 0 {
			return false // one failure is enough
		}
	}
	return true
}
```

**Remember:** "all" is the same as "no element fails". For an empty slice, *any* is `false` and *all* is `true`.

**Comes back in:** nearly every `isValid` helper you'll write.

### 20 · Is it sorted?

**Task.** Is the slice in non-decreasing order? `[1 2 2 5]` → `true`.

**Idea.** You don't need to compare everything with everything. If every element is at least as big as the one before it, the whole slice is sorted.

```go
func isSorted(a []int) bool {
	for i := 1; i < len(a); i++ {
		if a[i] < a[i-1] {
			return false
		}
	}
	return true
}
```

**Remember:** start at `i = 1` when you look back at `a[i-1]`. Slices of length 0 and 1 then work by themselves.

### 21 · Longest streak

**Task.** Find the length of the longest run of equal neighbours. `[1 1 2 2 2 3]` → `3`.

**Idea.** Keep the length of the **current** streak and the **best** one so far. If this element matches the previous one, the streak grows. If not, a new streak of length 1 starts here.

```go
func longestStreak(a []int) int {
	best, current := 0, 0
	for i, x := range a {
		if i > 0 && x == a[i-1] {
			current++
		} else {
			current = 1 // a new streak starts with this element
		}
		best = max(best, current)
	}
	return best
}
```

| `i` | `x` | `current` | `best` |
| :-: | :-: | :-: | :-: |
| 0 | 1 | 1 | 1 |
| 1 | 1 | 2 | 2 |
| 2 | 2 | 1 | 2 |
| 3 | 2 | 2 | 2 |
| 4 | 2 | 3 | 3 |
| 5 | 3 | 1 | 3 |

**Remember:** `current` and `best` are two different things. Update `best` on **every** step, and you can't forget the streak that ends at the last element.

**Comes back in:** LeetCode *Max Consecutive Ones*, windows (Ch 11), and "best answer ending here" (Ch 27).

### 22 · Running total

**Task.** Build a slice where position i holds the sum of everything up to and including i. `[2 4 1 5]` → `[2 6 7 12]`.

**Idea.** Don't add from the start each time. Each total is the previous total plus one new element.

```go
func runningTotal(a []int) []int {
	totals := make([]int, len(a))
	total := 0
	for i, x := range a {
		total += x
		totals[i] = total
	}
	return totals
}
```

**Remember:** reuse the previous answer rather than starting again. This turns O(n²) work into O(n).

**Comes back in:** all of Ch 8, where these totals give the sum of *any* range with one subtraction.

### 23 · Smallest so far, largest still to come

**Task.** For each position, find the smallest value up to it, and the largest value from it to the end. `[3 1 4 2]` → `[3 1 1 1]` and `[4 4 4 2]`.

**Idea.** The first is a running minimum, walking left to right. The second is the same thing **walking from the right**.

```go
func smallestSoFar(a []int) []int {
	result := make([]int, len(a))
	for i, x := range a {
		result[i] = x
		if i > 0 {
			result[i] = min(x, result[i-1])
		}
	}
	return result
}

func largestFrom(a []int) []int {
	result := make([]int, len(a))
	for i := len(a) - 1; i >= 0; i-- {
		result[i] = a[i]
		if i+1 < len(a) {
			result[i] = max(a[i], result[i+1])
		}
	}
	return result
}
```

**Remember:** if you need information about what's on the **right**, make a pass from the right.

**Comes back in:** LeetCode *Trapping Rain Water* (the tallest wall on each side), and any problem where the left part and the right part are worked out separately.

---

## 3. Group C · Changing a slice

"**In place**" means changing the given slice without making a second one.

### 24 · Reverse in place

**Task.** `[1 2 3 4 5]` → `[5 4 3 2 1]`.

**Idea.** Swap the two ends, step inwards from both sides, and stop when the two indexes meet.

```go
func reverse(a []int) {
	left, right := 0, len(a)-1
	for left < right {
		a[left], a[right] = a[right], a[left]
		left++
		right--
	}
}
```

| `left` | `right` | slice after the swap |
| :-: | :-: | :--- |
| 0 | 4 | `[5 2 3 4 1]` |
| 1 | 3 | `[5 4 3 2 1]` |
| 2 | 2 | stop: they met |

**Remember:** two indexes moving towards each other, `for left < right`. To reverse only a part, start them at its two ends, or call `reverse(a[2:5])`.

**Watch out:** looping over the whole slice swaps every pair twice, and you get the original back.

**Comes back in:** palindromes (33), rotation (29), and two pointers (Ch 11).

### 25 · Keep only some elements

**Task.** Return the even numbers, in the same order. `[3 8 5 2]` → `[8 2]`.

**Idea.** Start with an empty slice, and append the elements that pass the test.

```go
func onlyEven(a []int) []int {
	kept := []int{}
	for _, x := range a {
		if x%2 == 0 {
			kept = append(kept, x)
		}
	}
	return kept
}
```

**Remember:** building a new slice is the simplest correct way to remove things. Do it in place only when the problem asks.

**Watch out:** deleting from a slice while looping over it skips elements, because everything after the hole moves one place left.

### 26 · Move the zeros to the end

**Task.** Do it in place, keeping the order of the other numbers. `[0 1 0 3 12]` → `[1 3 12 0 0]`.

**Idea.** Use two indexes that both move right. `i` **reads** every element. `write` marks **where the next non-zero element belongs**. On a non-zero element, swap it into place and move `write` on.

```go
func moveZeros(a []int) {
	write := 0 // a[:write] holds the non-zero elements so far
	for i := range a {
		if a[i] != 0 {
			a[write], a[i] = a[i], a[write]
			write++
		}
	}
}
```

| `i` | `a[i]` | action | slice | `write` |
| :-: | :-: | :--- | :--- | :-: |
| 0 | 0 | skip | `[0 1 0 3 12]` | 0 |
| 1 | 1 | swap with index 0 | `[1 0 0 3 12]` | 1 |
| 2 | 0 | skip | `[1 0 0 3 12]` | 1 |
| 3 | 3 | swap with index 1 | `[1 3 0 0 12]` | 2 |
| 4 | 12 | swap with index 2 | `[1 3 12 0 0]` | 3 |

**Remember:** a **reader** and a **writer** over the same slice. The writer never overtakes the reader.

**Comes back in:** *String Compression* (Ch 5), and every "remove in place, O(1) extra space" problem.

### 27 · Remove duplicates from a sorted slice

**Task.** In place, return how many different values there are, with those values at the front. `[1 1 2 3 3]` → `3`, and the slice starts `[1 2 3 …]`.

**Idea.** In a sorted slice, equal values sit next to each other. So an element is new exactly when it differs from the last one you **kept**. Reader and writer again.

```go
func removeDuplicates(a []int) int {
	write := 0 // a[:write] holds the different values so far
	for _, x := range a {
		if write == 0 || x != a[write-1] {
			a[write] = x
			write++
		}
	}
	return write
}
```

**Remember:** compare with `a[write-1]`, the last value kept.

**Watch out:** this works only on **sorted** input. For unsorted input, use a set (program 44).

### 28 · Insert and delete at a position

**Task.** Insert 9 at index 1 of `[5 6 7]` → `[5 9 6 7]`. Delete index 0 → `[9 6 7]`.

**Idea.** To insert, open a gap by moving everything after it one place right, **starting from the end** so nothing gets overwritten. To delete, close the gap by moving everything one place left.

```go
func insertAt(a []int, index, value int) []int {
	a = append(a, 0) // make room for one more
	for i := len(a) - 1; i > index; i-- {
		a[i] = a[i-1] // move right, last element first
	}
	a[index] = value
	return a
}

func deleteAt(a []int, index int) []int {
	for i := index; i+1 < len(a); i++ {
		a[i] = a[i+1] // move left
	}
	return a[:len(a)-1]
}
```

The library versions are `slices.Insert(a, 1, 9)` and `slices.Delete(a, 0, 1)`.

**Remember:** both are O(n), because everything behind the position has to move. In a loop that becomes O(n²). At the **end** of the slice, both are O(1).

**Comes back in:** the cost table in Ch 5 §0.1, and the reason linked lists exist (Ch 13).

### 29 · Rotate by k

**Task.** Move everything k places to the right; what falls off the end comes back at the front. `[1 2 3 4 5], k = 2` → `[4 5 1 2 3]`.

**Idea.** The element at index i goes to index `(i + k) % n` (program 6). Write into a new slice, so nothing gets overwritten.

```go
func rotate(a []int, k int) []int {
	n := len(a)
	result := make([]int, n)
	for i, x := range a {
		result[(i+k)%n] = x
	}
	return result
}
```

**In place, with three reversals.** Reverse everything, then reverse the first k, then reverse the rest: `[1 2 3 4 5]` → `[5 4 3 2 1]` → `[4 5 3 2 1]` → `[4 5 1 2 3]`.

```go
func rotateInPlace(a []int, k int) {
	if len(a) == 0 {
		return
	}
	k %= len(a) // rotating by len(a) changes nothing
	reverse(a)
	reverse(a[:k])
	reverse(a[k:])
}
```

**Watch out:** k can be larger than n. Without `k %= len(a)`, `a[:k]` can panic.

### 30 · Merge two sorted slices

**Task.** `[1 4 6]` and `[2 4 5 9]` → `[1 2 4 4 5 6 9]`.

**Idea.** The smallest value not yet used is at the front of one of the two slices. Compare the two fronts, take the smaller one, and move that index on. When one slice runs out, copy the rest of the other.

```go
func mergeSorted(a, b []int) []int {
	merged := make([]int, 0, len(a)+len(b))
	i, j := 0, 0
	for i < len(a) && j < len(b) {
		if a[i] <= b[j] {
			merged = append(merged, a[i])
			i++
		} else {
			merged = append(merged, b[j])
			j++
		}
	}
	merged = append(merged, a[i:]...) // at most one of these two
	merged = append(merged, b[j:]...) // still has elements
	return merged
}
```

**Remember:** one index per slice, and only the one you took from moves. The total work is O(len(a) + len(b)).

**Watch out:** the loop condition uses `&&`. Don't forget the leftovers after it.

**Comes back in:** merge sort (Ch 9), merging linked lists (Ch 13).

---

## 4. Group D · Strings

In Go, `s[i]` is a **byte**: a small number standing for a character. `'a'` is 97, `'b'` is 98, and so on, so letters can be compared and subtracted. All the programs here assume ordinary English text, where one character is one byte.

### 31 · Which kind of character?

**Task.** Count the vowels, and the digits, in a string. `"route 66"` → `3` vowels, `2` digits.

**Idea.** Walk over the bytes and test each one. Letters sit in one unbroken block, and so do digits, so a range check is enough.

```go
func isDigit(c byte) bool { return c >= '0' && c <= '9' }
func isLower(c byte) bool { return c >= 'a' && c <= 'z' }
func isUpper(c byte) bool { return c >= 'A' && c <= 'Z' }

func countVowelsAndDigits(s string) (vowels, digitCount int) {
	for i := range s {
		switch c := s[i]; {
		case c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u':
			vowels++
		case isDigit(c):
			digitCount++
		}
	}
	return vowels, digitCount
}
```

**Remember:** single quotes for one character (`'a'`), double quotes for text (`"a"`). They're different types, and don't compare.

**Watch out:** write `'a'`, not `97`. The number is easy to get wrong, and impossible to read.

### 32 · Upper case, and shifting letters

**Task.** Turn lowercase letters into capitals. Then shift every lowercase letter k places forward, going from `z` back to `a`. `"xyz", 2` → `"zab"`.

**Idea.** `c - 'a'` turns a letter into its position: a → 0, b → 1, … z → 25. Do the arithmetic on the position, wrap it with `% 26`, and add `'a'` to get a letter again.

```go
func toUpper(s string) string {
	b := []byte(s) // a string can't be changed; a []byte can
	for i, c := range b {
		if c >= 'a' && c <= 'z' {
			b[i] = c - 'a' + 'A'
		}
	}
	return string(b)
}

func shiftLetters(s string, k int) string {
	b := []byte(s)
	for i, c := range b {
		if c >= 'a' && c <= 'z' {
			position := (int(c-'a') + k) % 26 // k >= 0
			b[i] = byte('a' + position)
		}
	}
	return string(b)
}
```

**Remember:** letter → position → arithmetic → letter.

**Watch out:** convert to `int` before adding k. A `byte` only holds 0 to 255, and silently wraps past that.

**Comes back in:** LeetCode *Shifting Letters*, and every `[26]int` table.

### 33 · Reverse a string, and check a palindrome

**Task.** `"hello"` → `"olleh"`. Is `"level"` the same in both directions?

**Idea.** Reversing is program 24 on a `[]byte`. For the palindrome you don't need to reverse at all: compare the two ends and move inwards. One mismatch settles it.

```go
func reverseString(s string) string {
	b := []byte(s)
	for left, right := 0, len(b)-1; left < right; left, right = left+1, right-1 {
		b[left], b[right] = b[right], b[left]
	}
	return string(b)
}

func isPalindrome(s string) bool {
	for left, right := 0, len(s)-1; left < right; left, right = left+1, right-1 {
		if s[left] != s[right] {
			return false
		}
	}
	return true
}
```

**Remember:** an empty string and a single character are palindromes. The loop simply never runs.

### 34 · Palindrome, ignoring spaces and punctuation

**Task.** Only letters and digits count, and capitals equal small letters. `"A man, a plan, a canal: Panama"` → `true`.

**Idea.** The same two indexes. If either one stands on a character that doesn't count, move just that one and look again.

```go
func isPalindromeText(s string) bool {
	s = strings.ToLower(s)
	counts := func(c byte) bool {
		return c >= 'a' && c <= 'z' || c >= '0' && c <= '9'
	}
	left, right := 0, len(s)-1
	for left < right {
		if !counts(s[left]) {
			left++
		} else if !counts(s[right]) {
			right--
		} else if s[left] != s[right] {
			return false
		} else {
			left++
			right--
		}
	}
	return true
}
```

**Remember:** do **one** move per round, and let the loop condition check the bounds again. That's safer than inner loops, which must repeat the `left < right` check themselves.

**Comes back in:** LeetCode *Valid Palindrome*, two pointers (Ch 11).

### 35 · Text to number

**Task.** `"-407"` → `-407`, without `strconv`.

**Idea.** `c - '0'` turns a digit character into its value: `'7'` → 7. Then append each digit as in program 4. Reading left to right gives the digits in the right order.

```go
func parseNumber(s string) int {
	sign, i := 1, 0
	if len(s) > 0 && s[0] == '-' {
		sign, i = -1, 1 // start after the minus sign
	}
	value := 0
	for ; i < len(s); i++ {
		value = value*10 + int(s[i]-'0')
	}
	return sign * value
}
```

For `"407"`, `value` goes 4 → 40 → 407.

**Remember:** `value = value*10 + digit`.

**Watch out:** `int('7')` is 55, the character's code. You need `int('7' - '0')`.

**Comes back in:** *String to Integer (atoi)* (Ch 3), and calculators and decoders (Ch 12).

### 36 · Number to text

**Task.** `4072` → `"4072"` (n ≥ 0), without `strconv`.

**Idea.** Take the digits off the right end, turn each into a character with `+ '0'`, and reverse at the end. It's program 13 with 10 instead of 2.

```go
func numberToText(n int) string {
	if n == 0 {
		return "0"
	}
	text := []byte{}
	for n > 0 {
		text = append(text, byte('0'+n%10))
		n /= 10
	}
	slices.Reverse(text)
	return string(text)
}
```

In real solutions, use `strconv.Itoa(4072)`.

**Watch out:** `string(65)` is `"A"`, not `"65"`. (`go vet` warns you about it.)

### 37 · Cut a sentence into words

**Task.** `"  the sky  is blue "` → `[the sky is blue]`, by hand.

**Idea.** Walk along the string. A word starts at the first non-space character, and ends at the next space or at the end of the string. Slice out what's in between.

```go
func splitWords(s string) []string {
	words := []string{}
	i := 0
	for i < len(s) {
		if s[i] == ' ' {
			i++ // skip spaces, however many there are
			continue
		}
		start := i
		for i < len(s) && s[i] != ' ' {
			i++ // walk to the end of the word
		}
		words = append(words, s[start:i])
	}
	return words
}
```

`strings.Fields(s)` does exactly this. `strings.Split(s, " ")` does not: it gives empty strings wherever there are extra spaces.

**Remember:** outer loop finds the start, inner loop finds the end. `i` only ever moves forward, so it's still O(n), although it's a loop in a loop.

**Watch out:** in the inner loop, check `i < len(s)` **before** reading `s[i]`.

**Comes back in:** *Reverse Words in a String* (Ch 5, Worked I1), and every parsing problem.

### 38 · Build a string piece by piece

**Task.** Join words with a dash between them. `[a b c]` → `"a-b-c"`.

**Idea.** The dash goes **before** every word except the first. Collect the pieces in a `strings.Builder`, which grows like a slice.

```go
func joinWithDash(words []string) string {
	var out strings.Builder
	for i, word := range words {
		if i > 0 {
			out.WriteByte('-')
		}
		out.WriteString(word)
	}
	return out.String()
}
```

**Remember:** "between" means before every item except the first.

**Watch out:** `result += word` copies the whole string on every step, so a long loop becomes O(n²).

### 39 · Does the text contain a word?

**Task.** Return the first position where `word` appears in `text`, or `-1`. `"banana", "nan"` → `2`.

**Idea.** Try every start. At each one, compare character by character, and give up on the first mismatch.

```go
func findWord(text, word string) int {
	for start := 0; start+len(word) <= len(text); start++ {
		matched := 0
		for matched < len(word) && text[start+matched] == word[matched] {
			matched++
		}
		if matched == len(word) {
			return start
		}
	}
	return -1
}
```

**Remember:** the last possible start is `len(text) - len(word)`, so the condition is `start+len(word) <= len(text)`, with `<=`.

**Comes back in:** Ch 35, which finds the same answer without starting over each time. In practice: `strings.Index`.

### 40 · Are the letters there, in order?

**Task.** Can you get `small` by crossing letters out of `big`? `"ace", "abcde"` → `true`. `"aec", "abcde"` → `false`.

**Idea.** Use one index per string. Walk through `big`; each time its letter is the one you're waiting for, wait for the next one.

```go
func isSubsequence(small, big string) bool {
	waiting := 0 // index in small of the letter we need next
	for i := 0; i < len(big) && waiting < len(small); i++ {
		if big[i] == small[waiting] {
			waiting++
		}
	}
	return waiting == len(small)
}
```

**Remember:** a **subsequence** may skip elements, but keeps their order. A **substring** or **subarray** may not skip. Problems use these words very precisely.

**Comes back in:** LeetCode *Is Subsequence*, Ch 29.

---

## 5. Group E · Counting and remembering

A slice answers "what's at position 3?". A **map** answers "have I seen this, and what do I know about it?", in O(1) expected time. This group turns slow double loops into single passes more often than any other.

### 41 · Count the letters

**Task.** Count each lowercase letter. `"banana"` → a 3, b 1, n 2.

**Idea.** Letters turn into the positions 0 to 25, so an array of 26 counters is enough. No map needed.

```go
func letterCounts(s string) [26]int {
	var counts [26]int // starts as 26 zeros
	for i := range s {
		counts[s[i]-'a']++
	}
	return counts
}
```

**Remember:** `counts[c-'a']++`. To turn position i back into a letter: `byte('a' + i)`.

**Watch out:** a capital letter or a space gives an index outside 0 to 25, and panics. Use `[256]int` with `counts[s[i]]++` for any text.

**Comes back in:** *Valid Anagram*, waiting for you in Ch 5: do two words have the same counts?

### 42 · Count anything, and find the most frequent

**Task.** Return the value that appears most often (the smallest one, if there's a tie). `[4 2 4 7 2]` → `2`.

**Idea.** A map from each value to its count. A missing key reads as 0, so `count[x]++` works the first time too. Then find the best entry, as in program 16.

```go
func mostFrequent(a []int) int {
	count := map[int]int{}
	for _, x := range a {
		count[x]++
	}
	best, bestCount := 0, 0
	for x, c := range count {
		if c > bestCount || c == bestCount && x < best {
			best, bestCount = x, c
		}
	}
	return best
}
```

**Remember:** `count[x]++` is the whole trick.

**Watch out:** a Go map is visited in a **random order**, different on every run. Without the tie rule, this function could return 4 one time and 2 the next.

### 43 · First character that appears only once

**Task.** Return its index, or `-1`. `"swiss"` → `1` (the `w`).

**Idea.** While reading a character you can't know whether it will come again. So make two passes: first count everything, then walk the string **again, in order**, and stop at the first count of 1.

```go
func firstUnique(s string) int {
	var counts [256]int
	for i := range len(s) {
		counts[s[i]]++
	}
	for i := range len(s) {
		if counts[s[i]] == 1 {
			return i
		}
	}
	return -1
}
```

**Remember:** two passes one after the other are still O(n). Don't be afraid of a second pass.

**Watch out:** the second pass goes over the **string**, not the counts, because "first" is about order in the string.

### 44 · Any duplicates?

**Task.** Does any value appear twice? `[1 2 3 1]` → `true`.

**Idea.** Keep a **set** of what you've seen. In Go that's a `map[int]bool`. Before adding each element, ask whether it's already in there.

```go
func hasDuplicate(a []int) bool {
	seen := map[int]bool{}
	for _, x := range a {
		if seen[x] {
			return true
		}
		seen[x] = true
	}
	return false
}
```

**Remember:** check **first**, then add. The other way round, every element finds itself.

**Comes back in:** Ch 7, cycle detection, and "visited" sets in graphs (Ch 21).

### 45 · What do two slices share?

**Task.** Return the values that appear in both, each once. `[1 2 2 3]` and `[2 2 3 5]` → `[2 3]`.

**Idea.** Put the first slice into a set. Walk the second one, and keep what's in the set. Remove each value once it's used, so it can't be reported twice.

```go
func shared(a, b []int) []int {
	inA := map[int]bool{}
	for _, x := range a {
		inA[x] = true
	}
	result := []int{}
	for _, x := range b {
		if inA[x] {
			result = append(result, x)
			delete(inA, x) // so it isn't added again
		}
	}
	return result
}
```

**Remember:** "for each x, search the other slice" is O(n·m). With a set it's O(n + m).

### 46 · Remember where you saw it

**Task.** What's the smallest distance between two equal values? Return `-1` if there are none. `[7 1 5 1 7 7]` → `1`.

**Idea.** Map each value to the **last index** where it appeared. When it appears again, the closest earlier copy is that one.

```go
func closestEqual(a []int) int {
	last := map[int]int{} // value -> the last index where we saw it
	best := -1
	for i, x := range a {
		if j, ok := last[x]; ok {
			if best == -1 || i-j < best {
				best = i - j
			}
		}
		last[x] = i
	}
	return best
}
```

**Remember:** `j, ok := last[x]` tells "stored at index 0" apart from "not stored". Both read as 0 if you look only at the value.

**Comes back in:** *Two Sum* (Ch 7) and *Longest Substring Without Repeating Characters* (Ch 11).

---

## 6. Group F · Loops inside loops

This is **brute force**: trying every possibility. It's worth knowing well. It's the first idea you should have for any problem, it gives you a correct answer to test a faster one against, and for small inputs it's all you need.

### 47 · All pairs

**Task.** Return all index pairs i < j with `a[i] + a[j] == target`. `[2 7 11 -2], 9` → `[[0 1] [2 3]]`.

**Idea.** Fix the first element, then try every element **after** it. Starting at `i + 1` means no element is paired with itself, and no pair comes up twice.

```go
func pairsWithSum(a []int, target int) [][2]int {
	pairs := [][2]int{}
	for i := 0; i < len(a); i++ {
		for j := i + 1; j < len(a); j++ {
			if a[i]+a[j] == target {
				pairs = append(pairs, [2]int{i, j})
			}
		}
	}
	return pairs
}
```

**Remember:** `j := i + 1`. That's n(n−1)/2 pairs, which is O(n²): fine for n up to a few thousand, too slow for 10⁵.

**Comes back in:** *Two Sum*, where Ch 7 removes the inner loop with a map.

### 48 · All subarrays

**Task.** A **subarray** is a piece with no gaps. Return the sum of each one. `[1 2 3]` → `[1 3 6 2 5 3]`.

**Idea.** A subarray is fixed by where it starts and where it ends. For each start, move the end to the right. The sum doesn't need its own loop: each step adds just one more element.

```go
func subarraySums(a []int) []int {
	sums := []int{}
	for start := 0; start < len(a); start++ {
		sum := 0 // sum of a[start..end]
		for end := start; end < len(a); end++ {
			sum += a[end]
			sums = append(sums, sum)
		}
	}
	return sums
}
```

| `start` | `end` | subarray | `sum` |
| :-: | :-: | :--- | :-: |
| 0 | 0 | `[1]` | 1 |
| 0 | 1 | `[1 2]` | 3 |
| 0 | 2 | `[1 2 3]` | 6 |
| 1 | 1 | `[2]` | 2 |
| 1 | 2 | `[2 3]` | 5 |
| 2 | 2 | `[3]` | 3 |

**Remember:** `sum := 0` goes **inside** the outer loop: every start begins again. There are n(n+1)/2 subarrays.

**Watch out:** a third loop that adds up each piece makes it O(n³) for nothing.

**Comes back in:** LeetCode *Maximum Subarray*, Ch 8 and Ch 11. All of them start from this double loop and remove one of its loops. For a string, the same two loops give every **substring**, `s[start:end+1]`.

---

## 7. Group G · Grids

A grid is a slice of rows, and each row is a slice. `grid[r][c]` means row r, column c: **row first**, counted from the top. So `r + 1` is one step **down**.

### 49 · Make a grid and visit every cell

**Task.** Make a grid with `rows` rows and `cols` columns, filled with 1, 2, 3, … `2, 3` → `[[1 2 3] [4 5 6]]`.

```go
func makeGrid(rows, cols int) [][]int {
	grid := make([][]int, rows)
	next := 1
	for r := range grid {
		grid[r] = make([]int, cols) // each row must be made too
		for c := range grid[r] {
			grid[r][c] = next
			next++
		}
	}
	return grid
}
```

**Remember:** `rows := len(grid)` and `cols := len(grid[0])`.

**Watch out:** don't assume the grid is square. Always test with a 2 × 3 grid. If rows and columns are mixed up, it panics straight away, which a 3 × 3 grid would hide.

### 50 · Row sums and column sums

**Task.** `[[1 2 3] [4 5 6]]` → rows `[6 15]`, columns `[5 7 9]`.

**Idea.** One visit per cell is enough. The cell (r, c) belongs to row r **and** to column c, so add it to both totals.

```go
func rowAndColumnSums(grid [][]int) (rowSums, colSums []int) {
	rowSums = make([]int, len(grid))
	colSums = make([]int, len(grid[0]))
	for r := range grid {
		for c := range grid[r] {
			rowSums[r] += grid[r][c]
			colSums[c] += grid[r][c]
		}
	}
	return rowSums, colSums
}
```

**Remember:** one counter per row and one per column. *Valid Sudoku* and N-Queens use the same picture.

### 51 · Diagonals, and flipping rows into columns

**Task.** Sum the two diagonals of a square grid, then swap its rows and columns in place (this is called the **transpose**). `[[1 2] [3 4]]` → sums `5 5`, transpose `[[1 3] [2 4]]`.

**Idea.** On the main diagonal, the row equals the column. On the other one, they add up to `n - 1`. Transposing swaps (r, c) with (c, r), so visit only the cells **above** the main diagonal: visiting all of them swaps everything back.

```go
func diagonalSums(grid [][]int) (main, other int) {
	n := len(grid)
	for i := range n {
		main += grid[i][i]
		other += grid[i][n-1-i]
	}
	return main, other
}

func transpose(grid [][]int) {
	for r := range grid {
		for c := r + 1; c < len(grid); c++ { // only above the diagonal
			grid[r][c], grid[c][r] = grid[c][r], grid[r][c]
		}
	}
}
```

**Remember:** `r == c`, `r + c == n - 1`, and `c := r + 1`, which is the "all pairs" loop of program 47.

**Comes back in:** *Rotate Image* (Ch 5) and N-Queens (Ch 6).

### 52 · The four neighbours of a cell

**Task.** Add up the cells directly above, below, left and right of (r, c). In `[[1 2 3] [4 5 6] [7 8 9]]`, cell (0, 1) → `1 + 3 + 5 = 9`.

**Idea.** Each neighbour is one small step away: (−1, 0) is up, (1, 0) is down, (0, −1) is left and (0, 1) is right. Put the steps in a list and loop over it, so that the border check is written only **once**.

```go
func neighbourSum(grid [][]int, r, c int) int {
	steps := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}} // up, down, left, right
	total := 0
	for _, step := range steps {
		nr, nc := r+step[0], c+step[1]
		if nr < 0 || nr >= len(grid) || nc < 0 || nc >= len(grid[0]) {
			continue // outside the grid
		}
		total += grid[nr][nc]
	}
	return total
}
```

**Remember:** new position → check the borders → use it. In that order.

**Watch out:** don't change `r` and `c` themselves inside the loop, or the second step starts from the wrong cell. For eight neighbours, add the four diagonal steps.

**Comes back in:** every grid problem in Ch 21. It's worth being able to write this one without thinking.

### 53 · Give every cell a number

**Task.** Number the cells 0, 1, 2, … row by row. With 4 columns, cell (2, 1) → `9`, and 9 → (2, 1).

**Idea.** Before row r there are r full rows of `cols` cells each. Going back is program 2: how many whole rows fit, and what's left over?

```go
func cellToNumber(r, c, cols int) int {
	return r*cols + c
}

func numberToCell(id, cols int) (r, c int) {
	return id / cols, id % cols
}
```

**Remember:** both use the number of **columns**, never the number of rows.

**Comes back in:** searching a sorted matrix (Ch 10), and union–find on grids (Ch 24).

### 54 · Follow instructions

**Task.** Start at (0, 0) and follow the letters U, D, L, R (up, down, left, right). Where do you end? `"RRDDL"` → `(2, 1)`.

**Idea.** This is **simulation**: do exactly what the text says, one step at a time. Keep the current state (here, the position) in variables, and update it for every instruction.

```go
func walk(moves string) (r, c int) {
	for i := range moves {
		switch moves[i] {
		case 'U':
			r--
		case 'D':
			r++
		case 'L':
			c--
		case 'R':
			c++
		}
	}
	return r, c
}
```

**Remember:** down means r goes **up** by one, because rows are counted from the top.

**Comes back in:** the robot problems of Ch 5.

---

## 8. Predict the output

Write down your answer before you open it. These are the Go surprises that break basic programs most often.

<details><summary>1. <code>fmt.Println(7/2, -7/2, 7%3, -7%3)</code></summary>

`3 -3 1 -1`. Integer division drops the fraction (towards zero), and the remainder takes the sign of the left number.
</details>

<details><summary>2. <code>a := []int{1, 2, 3}; for _, x := range a { x = 0 }; fmt.Println(a)</code></summary>

This one doesn't even compile: `declared and not used: x`, because `x` is assigned but never read. That's Go telling you `x` is only a copy. To change the slice, write `a[i] = 0`.
</details>

<details><summary>3. <code>a := []int{1, 2, 3}; b := a; b[0] = 9; fmt.Println(a)</code></summary>

`[9 2 3]`. `b := a` doesn't copy the elements; both names see the same ones. Use `slices.Clone(a)` for a real copy.
</details>

<details><summary>4. <code>s := "abc"; fmt.Println(s[0], string(s[0]), s[1:])</code></summary>

`97 a bc`. `s[0]` is a byte, so it prints as a number.
</details>

<details><summary>5. <code>fmt.Println('7'-'0', '7', "7")</code></summary>

`7 55 7`. First the digit's value, then the code of the character `'7'`, then the text `"7"`.
</details>

<details><summary>6. <code>m := map[string]int{}; fmt.Println(m["x"], len(m)); m["x"]++; fmt.Println(m["x"], len(m))</code></summary>

`0 0`, then `1 1`. Reading a missing key gives 0 and doesn't add it. Writing does.
</details>

<details><summary>7. <code>a := []int{5, 6, 7}; fmt.Println(a[1:], a[:1], a[3:])</code></summary>

`[6 7] [5] []`. `a[3:]` is allowed: it's the empty piece at the end. `a[3]` alone would panic.
</details>

<details><summary>8. <code>for i := 0; i < 3; i++ { for j := i + 1; j < 3; j++ { fmt.Print(i, j, " ") } }</code></summary>

`0 1 0 2 1 2`, because `fmt.Print` puts a space between two numbers. The pairs are (0,1), (0,2) and (1,2): three pairs, 3 · 2 / 2.
</details>

---

## 9. Practice

Each of these is one or two basics put together. Before you code, say **which programs** you'll combine.

1. **[Subtract the Product and Sum of Digits of an Integer](https://leetcode.com/problems/subtract-the-product-and-sum-of-digits-of-an-integer/)** *(Easy)*
2. **[Find Numbers with Even Number of Digits](https://leetcode.com/problems/find-numbers-with-even-number-of-digits/)** *(Easy)*
3. **[Plus One](https://leetcode.com/problems/plus-one/)** *(Easy)*
4. **[Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/)** *(Easy)*
5. **[Find the Highest Altitude](https://leetcode.com/problems/find-the-highest-altitude/)** *(Easy)*
6. **[Length of Last Word](https://leetcode.com/problems/length-of-last-word/)** *(Easy)*
7. **[Merge Strings Alternately](https://leetcode.com/problems/merge-strings-alternately/)** *(Easy)*
8. **[Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/)** *(Easy)*
9. **[Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/)** *(Easy)*
10. **[Happy Number](https://leetcode.com/problems/happy-number/)** *(Easy)*
11. **[Matrix Diagonal Sum](https://leetcode.com/problems/matrix-diagonal-sum/)** *(Easy)*
12. **[Island Perimeter](https://leetcode.com/problems/island-perimeter/)** *(Easy)*

<details><summary>Nudges</summary>

1. Take the digits off one at a time. Keep two accumulators, and think about what each starts at.
2. Count the digits of every number, then count the numbers that pass.
3. Go from the right. When does the carry stop? What if it never does?
4. A streak of ones, with a current and a best.
5. A running total, with a best. What height does the ride start at?
6. Start from the end. What do you skip first?
7. One index is enough for both words. What happens after the shorter one ends?
8. Two indexes from both ends. When does each one have to wait?
9. All pairs works. Then try to do it in one pass: how many equal numbers came before this one?
10. Repeat "sum of the squares of the digits". How do you notice you're going in circles?
11. Two diagonals. When do they share a cell?
12. A side of a land cell counts when the neighbour on that side is water or outside the grid.
</details>

<details><summary>Key</summary>

Product and Sum → 3 + 9 · Even Digits → 3 + 19 · Plus One → digits from the right with a carry · Consecutive Ones → 21 · Highest Altitude → 22 + 16 · Last Word → 37, backwards · Merge Alternately → 38 with two bounds checks · Reverse Vowels → 24 + 34 · Good Pairs → 47, then 42 · Happy Number → 3 + 44 · Diagonal Sum → 51 · Island Perimeter → 52
</details>

### Solutions

Open a solution only **after** an honest attempt (15 minutes). Then write it again the next day from a blank file.

<details><summary>Solution 1 · Subtract the Product and Sum of Digits</summary>

**Idea.** Take the digits off with `% 10` and `/ 10`. The product starts at 1, the sum at 0.

```go
func subtractProductAndSum(n int) int {
	product, sum := 1, 0
	for n > 0 {
		digit := n % 10
		product *= digit
		sum += digit
		n /= 10
	}
	return product - sum
}
```

**Complexity:** O(number of digits).

**Trap:** Save the digit in a variable before you drop it, because you use it twice. `234` → 24 − 9 = 15.

</details>

<details><summary>Solution 2 · Find Numbers with Even Number of Digits</summary>

**Idea.** A helper counts the digits of one number. The main loop counts how many numbers pass the test.

```go
func findNumbers(nums []int) int {
	countDigits := func(x int) int {
		count := 1 // every number has at least one digit
		for x >= 10 {
			x /= 10
			count++
		}
		return count
	}
	result := 0
	for _, x := range nums {
		if countDigits(x)%2 == 0 {
			result++
		}
	}
	return result
}
```

**Complexity:** O(n · digits).

**Trap:** Test 9 and 10: they have 1 and 2 digits. An off-by-one shows up right there.

</details>

<details><summary>Solution 3 · Plus One</summary>

**Idea.** Go from the last digit to the first. A digit below 9 just grows by one, and you're finished. A 9 becomes 0, and the carry moves on to the left. If every digit was a 9, a new 1 goes in front.

```go
func plusOne(digits []int) []int {
	for i := len(digits) - 1; i >= 0; i-- {
		if digits[i] < 9 {
			digits[i]++
			return digits // no carry left
		}
		digits[i] = 0
	}
	return append([]int{1}, digits...) // 999 -> 1000
}
```

**Complexity:** O(n).

**Trap:** Don't turn the digits into an `int`: there can be 100 of them. Test `[9]` and `[1,9,9]`.

</details>

<details><summary>Solution 4 · Max Consecutive Ones</summary>

**Idea.** A 1 makes the current streak longer. A 0 ends it.

```go
func findMaxConsecutiveOnes(nums []int) int {
	best, current := 0, 0
	for _, x := range nums {
		if x == 1 {
			current++
		} else {
			current = 0
		}
		best = max(best, current)
	}
	return best
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** If you update `best` only when a streak *ends*, you miss the one that runs to the last element. Test `[1,1,0,1,1,1]`.

</details>

<details><summary>Solution 5 · Find the Highest Altitude</summary>

**Idea.** `gain[i]` is how much higher (or lower) each step takes you. Your height is the running total. Keep the best height seen.

```go
func largestAltitude(gain []int) int {
	height, best := 0, 0 // the ride starts at height 0
	for _, g := range gain {
		height += g
		best = max(best, height)
	}
	return best
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The starting height 0 counts as well. If the road only goes down, `[-4,-3,-2]`, the answer is 0. Here `best := 0` is right, because 0 is a real height and not a guess.

</details>

<details><summary>Solution 6 · Length of Last Word</summary>

**Idea.** Start at the end. First skip the spaces, then count until the next space.

```go
func lengthOfLastWord(s string) int {
	i := len(s) - 1
	for i >= 0 && s[i] == ' ' {
		i--
	}
	length := 0
	for i >= 0 && s[i] != ' ' {
		length++
		i--
	}
	return length
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Both loops need `i >= 0`, and it must come **first**. Test `"a"` and `"hi  "`.

</details>

<details><summary>Solution 7 · Merge Strings Alternately</summary>

**Idea.** Use one index for both words. At each step, take a letter from each word that still has one. The longer word's tail then comes out by itself.

```go
func mergeAlternately(word1 string, word2 string) string {
	merged := []byte{}
	for i := 0; i < max(len(word1), len(word2)); i++ {
		if i < len(word1) {
			merged = append(merged, word1[i])
		}
		if i < len(word2) {
			merged = append(merged, word2[i])
		}
	}
	return string(merged)
}
```

**Complexity:** O(n + m).

**Trap:** Two separate `if`s, not `if … else`. Test `"ab"`, `"pqrs"` → `"apbqrs"`.

</details>

<details><summary>Solution 8 · Reverse Vowels of a String</summary>

**Idea.** Program 24, except that each index waits until it stands on a vowel. One move per round, as in program 34.

```go
func reverseVowels(s string) string {
	isVowel := func(c byte) bool {
		return strings.IndexByte("aeiouAEIOU", c) >= 0
	}
	b := []byte(s)
	left, right := 0, len(b)-1
	for left < right {
		if !isVowel(b[left]) {
			left++
		} else if !isVowel(b[right]) {
			right--
		} else {
			b[left], b[right] = b[right], b[left]
			left++
			right--
		}
	}
	return string(b)
}
```

**Complexity:** O(n).

**Trap:** Capital vowels count too. After a swap, move **both** indexes, or the loop never ends.

</details>

<details><summary>Solution 9 · Number of Good Pairs</summary>

**Idea.** All pairs (program 47) is fine for n ≤ 100. In one pass: each number makes a pair with every equal number **before** it, so add its count so far, and then count it.

```go
func numIdenticalPairs(nums []int) int {
	count := map[int]int{}
	pairs := 0
	for _, x := range nums {
		pairs += count[x] // equal numbers seen before this one
		count[x]++
	}
	return pairs
}
```

**Complexity:** O(n) time and space.

**Trap:** Add first, count second. The other way round, every number pairs with itself. `[1,1,1,1]` → 6.

</details>

<details><summary>Solution 10 · Happy Number</summary>

**Idea.** Keep replacing n by the sum of the squares of its digits. It either reaches 1, or it comes back to a number you've already had and circles forever. A set notices the repeat.

```go
func isHappy(n int) bool {
	seen := map[int]bool{}
	for n != 1 {
		if seen[n] {
			return false // going in circles
		}
		seen[n] = true
		sum := 0
		for n > 0 {
			digit := n % 10
			sum += digit * digit
			n /= 10
		}
		n = sum
	}
	return true
}
```

**Complexity:** The numbers drop below 1000 almost at once, so only a small number of steps is possible.

**Trap:** Without the set, `n = 2` loops forever.

</details>

<details><summary>Solution 11 · Matrix Diagonal Sum</summary>

**Idea.** In row i, the diagonals are at columns `i` and `n - 1 - i`. In a grid of odd size they meet in the middle, and that cell counts only once.

```go
func diagonalSum(mat [][]int) int {
	n, total := len(mat), 0
	for i := range n {
		total += mat[i][i]
		if i != n-1-i { // not the shared middle cell
			total += mat[i][n-1-i]
		}
	}
	return total
}
```

**Complexity:** O(n).

**Trap:** Test 1 × 1 (`[[5]]` → 5) and 3 × 3.

</details>

<details><summary>Solution 12 · Island Perimeter</summary>

**Idea.** Look at each land cell's four sides. A side is on the edge of the island exactly when the neighbour there is water, or outside the grid.

```go
func islandPerimeter(grid [][]int) int {
	steps := [4][2]int{{-1, 0}, {1, 0}, {0, -1}, {0, 1}}
	rows, cols := len(grid), len(grid[0])
	perimeter := 0
	for r := range rows {
		for c := range cols {
			if grid[r][c] == 0 {
				continue
			}
			for _, step := range steps {
				nr, nc := r+step[0], c+step[1]
				if nr < 0 || nr >= rows || nc < 0 || nc >= cols || grid[nr][nc] == 0 {
					perimeter++
				}
			}
		}
	}
	return perimeter
}
```

**Complexity:** O(rows · cols).

**Trap:** The border checks must come before `grid[nr][nc]`: `||` stops at the first `true`, so the bad index is never read. `[[1]]` → 4.

</details>

---

## 10. Ready to move on when

- [ ] I can write any of the ten programs in §0 from a blank file, in under 3 minutes each.
- [ ] **The real test:** I pick three programs from three different groups. With no notes, no AI and no looking up syntax, I write all three in 45 minutes. They pass on an empty input, a single element and an awkward case, without changing `+1` and `-1` at random.
- [ ] I got at least 6 of the 8 predictions in §8 right.
- [ ] I solved at least 9 of the 12 practice problems, and for each I can say which basics it uses.
- [ ] I can dry-run program 26 and program 48 on paper, for an input I made up.

You don't need to be perfect. Move on to [Ch 5](05_arrays_strings_implementation.md) when these mostly hold, and come back to a single program whenever one lets you down.
