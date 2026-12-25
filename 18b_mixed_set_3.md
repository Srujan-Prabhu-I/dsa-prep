# Mixed Set III — after Chapter 18

> 25 problems, unlabeled, drawn from Ch 1–18

Same rules as Mixed Set II. Before coding each problem, write the restatement and budget, the brute-force bottleneck, your **top two candidate techniques with their structural reasons**, and the proof sentence. Perform mode: Medium 25 minutes, Hard 45 minutes. Score **solved** and **chose correctly**; the target is ≥ 70% on both.

About a fifth of this set reviews Part II. The rest leans on recursion, bits and math, but nothing tells you which is which.

---

## The set

1. [Permutation Sequence](https://leetcode.com/problems/permutation-sequence/)
2. [Shortest Unsorted Continuous Subarray](https://leetcode.com/problems/shortest-unsorted-continuous-subarray/)
3. [Combination Sum III](https://leetcode.com/problems/combination-sum-iii/)
4. [XOR Queries of a Subarray](https://leetcode.com/problems/xor-queries-of-a-subarray/)
5. [Count Sorted Vowel Strings](https://leetcode.com/problems/count-sorted-vowel-strings/)
6. [Find Kth Bit in Nth Binary String](https://leetcode.com/problems/find-kth-bit-in-nth-binary-string/)
7. [Longest Turbulent Subarray](https://leetcode.com/problems/longest-turbulent-subarray/)
8. [Beautiful Arrangement](https://leetcode.com/problems/beautiful-arrangement/)
9. [Four Divisors](https://leetcode.com/problems/four-divisors/)
10. [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/)
11. [Find Original Array From Doubled Array](https://leetcode.com/problems/find-original-array-from-doubled-array/)
12. [Splitting a String Into Descending Consecutive Values](https://leetcode.com/problems/splitting-a-string-into-descending-consecutive-values/)
13. [Count Numbers with Unique Digits](https://leetcode.com/problems/count-numbers-with-unique-digits/)
14. [Smallest Subarrays With Maximum Bitwise OR](https://leetcode.com/problems/smallest-subarrays-with-maximum-bitwise-or/)
15. [Number of Ways to Split a String](https://leetcode.com/problems/number-of-ways-to-split-a-string/)
16. [The Number of Beautiful Subsets](https://leetcode.com/problems/the-number-of-beautiful-subsets/)
17. [Minimum Number of Operations to Make Array XOR Equal to K](https://leetcode.com/problems/minimum-number-of-operations-to-make-array-xor-equal-to-k/)
18. [Mirror Reflection](https://leetcode.com/problems/mirror-reflection/)
19. [Minimum Array End](https://leetcode.com/problems/minimum-array-end/)
20. [Maximum Score Words Formed by Letters](https://leetcode.com/problems/maximum-score-words-formed-by-letters/)
21. [Kth Smallest Instructions](https://leetcode.com/problems/kth-smallest-instructions/)
22. [Number of Sets of K Non-Overlapping Line Segments](https://leetcode.com/problems/number-of-sets-of-k-non-overlapping-line-segments/)
23. [Minimum Number of Swaps to Make the String Balanced](https://leetcode.com/problems/minimum-number-of-swaps-to-make-the-string-balanced/)
24. [Maximum Number of Removable Characters](https://leetcode.com/problems/maximum-number-of-removable-characters/)
25. [Number of Substrings Containing All Three Characters](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/)

---

<details><summary>Key: open only after attempting</summary>

| # | Technique | Chapter | The insight in one line |
| :-: | :--- | :-: | :--- |
| 1 | Factorial number system | 18 | The first digit is fixed by (k − 1) / (n − 1)!; recurse on the rest |
| 2 | Two scans with running max/min (or sort and compare) | 1, 9 | The right boundary is the last index below the running max from the left; mirror it for the left boundary |
| 3 | Backtracking with pruning | 6 | Choose from 1–9 in increasing order; prune when the sum exceeds n |
| 4 | Prefix XOR | 8 | xor(l..r) = X[r + 1] ^ X[l] |
| 5 | Stars and bars | 18 | Sorted strings of length n over 5 vowels = C(n + 4, 4) |
| 6 | Recursion on halves (the contract) | 6 | Sₙ = Sₙ₋₁ + "1" + reverse(invert(Sₙ₋₁)); recurse into the half that holds k |
| 7 | One pass with run lengths / window | 5, 11 | Extend while the comparison sign alternates; reset otherwise |
| 8 | Backtracking with pruning | 6 | Place positions from the end (fewer valid choices) using a `used` array |
| 9 | Trial division | 18 | Exactly four divisors means p·q (distinct primes) or p³ |
| 10 | Per-bit contribution | 17 | The answer is (OR of all) · 2ⁿ⁻¹ |
| 11 | Sort + hash counts | 7, 9 | Process from the smallest; each x must consume a 2x |
| 12 | Backtracking over split points | 6 | The first piece fixes the rest; stop before the value outgrows 64 bits |
| 13 | Combinatorics by length | 18 | 9 · 9 · 8 · … for each length, plus 1 for zero |
| 14 | Per-bit last positions, right to left | 17 | For each i, the reach is the furthest "next index containing bit b" over all bits b |
| 15 | Counting ones + combinatorics | 18 | With no ones, C(n − 1, 2); otherwise the product of the gap choices at the two cut points |
| 16 | Backtracking (or grouping by residue) | 6, 18 | Skip a number if x − k or x + k is already chosen; or count per residue class mod k |
| 17 | XOR + popcount | 17 | Flip the bits where (XOR of all) differs from k: `bitCount(total ^ k)` |
| 18 | LCM / unfolding the reflections | 18 | Unfold the room; the parities of the multipliers in lcm(p, q) decide the receptor |
| 19 | Bit filling | 17 | Spread the bits of n − 1 into the zero positions of x |
| 20 | Backtracking over subsets | 6 | Try every subset of the words (≤ 14) against the letter counts |
| 21 | Greedy + nCr | 18 | At each step, count the paths that start with 'H'; compare with k |
| 22 | Stars and bars (a bijection) | 18 | C(n + k − 1, 2k), by mapping segments to chosen points |
| 23 | Greedy stack counting | 12 | Unmatched `]` count m; the answer is ⌈m / 2⌉ |
| 24 | Binary search on the answer + subsequence check | 10 | If removing k characters keeps p as a subsequence, removing fewer does too |
| 25 | Window counting (Kind B) | 11 | For each r, every l ≤ the smallest valid left end works; add them up |
</details>

### Solutions

Open a solution only **after** attempting it in Perform mode (Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Permutation Sequence</summary>

**Idea.** The permutations come in blocks: the first `(n − 1)!` start with 1, the next `(n − 1)!` with 2, and so on. So with a 0-based rank `k`, the first digit is the unused digit number `k / (n − 1)!`. Remove it, keep `k % (n − 1)!` as the rank among the rest, and repeat with `(n − 2)!`. That's the factorial number system: each step reads one "digit" of `k`.

```go
func getPermutation(n int, k int) string {
	fact := make([]int, n) // fact[i] = i!
	fact[0] = 1
	for i := 1; i < n; i++ {
		fact[i] = fact[i-1] * i
	}
	digits := []byte("123456789")[:n] // digits not used yet, in increasing order
	k--                               // 0-based rank
	result := []byte{}
	for i := n - 1; i >= 0; i-- {
		block := k / fact[i] // each choice of this digit covers i! permutations
		result = append(result, digits[block])
		digits = slices.Delete(digits, block, block+1) // take the block-th unused digit
		k %= fact[i]                                   // the rank inside that block
	}
	return string(result)
}
```

**Complexity:** O(n²) time (removing from a list of at most 9), O(n) space. With n ≤ 9 that's tiny.

**Trap:** Convert `k` to 0-based first (`k--`). Without it, the last permutation of each block jumps into the next block. Read `digits[block]` **before** deleting it. Test `k = 1` (sorted) and `k = n!` (reversed).

</details>

<details><summary>Solution 2 · Shortest Unsorted Continuous Subarray</summary>

**Idea.** An element is out of place if something bigger comes before it, or something smaller comes after it. Scan left to right with a running max: the **last** index below the running max is the right end of the part that must be sorted. Mirror it from the right with a running min to find the left end. Everything outside those two ends is already in its final position.

```go
func findUnsortedSubarray(nums []int) int {
	n := len(nums)
	start, end := 0, -1 // end - start + 1 == 0 if already sorted
	highest := nums[0]
	for i := 1; i < n; i++ { // left to right: below the running max = out of place
		highest = max(highest, nums[i])
		if nums[i] < highest { // the last such index is the right boundary
			end = i
		}
	}
	lowest := nums[n-1]
	for i := n - 2; i >= 0; i-- { // right to left: above the running min = out of place
		lowest = min(lowest, nums[i])
		if nums[i] > lowest { // the last such index is the left boundary
			start = i
		}
	}
	return end - start + 1
}
```

**Complexity:** O(n) time, O(1) space. (Sorting a copy and comparing is O(n log n) and also accepted.)

**Trap:** The boundary is set by the running max, not by the neighbour: in `[1, 3, 2, 2, 2]` each later `2` is below the max `3`, so the answer is 4, not 2. Start with `start = 0, end = −1` so a sorted array gives `−1 − 0 + 1 = 0`. Test `[1]` and `[2, 1]`.

</details>

<details><summary>Solution 3 · Combination Sum III</summary>

**Idea.** Choose the digits in increasing order, so every combination is built exactly once and no digit repeats. At each level try `d` from the last digit + 1 up to 9. Stop when `k` digits are chosen, and keep the combination if the sum is exactly `n`. Because the digits increase, once `d` exceeds the remaining sum every larger `d` does too, so the loop can stop there.

```go
func combinationSum3(k int, n int) [][]int {
	result := [][]int{}
	chosen := []int{}

	// Choose the next digit from next..9; `remaining` is the sum still needed.
	var choose func(next, remaining int)
	choose = func(next, remaining int) {
		if len(chosen) == k {
			if remaining == 0 {
				result = append(result, slices.Clone(chosen)) // a copy: chosen keeps changing
			}
			return
		}
		for d := next; d <= 9 && d <= remaining; d++ { // prune: d > remaining can't fit
			chosen = append(chosen, d)
			choose(d+1, remaining-d)        // d + 1: increasing, so no repeats
			chosen = chosen[:len(chosen)-1] // undo
		}
	}
	choose(1, n)
	return result
}
```

**Complexity:** At most C(9, k) ≤ 126 combinations, so effectively constant. O(k) recursion depth.

**Trap:** Add a **copy** of `chosen` to the result. Adding `chosen` itself stores one list that the backtracking later empties. Test `k = 4, n = 1` (no answer) and `k = 9, n = 45` (the one answer is all nine digits).

</details>

<details><summary>Solution 4 · XOR Queries of a Subarray</summary>

**Idea.** XOR works like a sum that undoes itself: `x ^ x = 0`. So build prefix XORs exactly like prefix sums. `prefix[r + 1]` covers `arr[0..r]` and `prefix[l]` covers `arr[0..l−1]`. XOR-ing them cancels the shared part and leaves `arr[l..r]`.

```go
func xorQueries(arr []int, queries [][]int) []int {
	prefix := make([]int, len(arr)+1) // prefix[i] = arr[0] ^ ... ^ arr[i-1]
	for i, x := range arr {
		prefix[i+1] = prefix[i] ^ x
	}
	answer := make([]int, len(queries))
	for i, q := range queries {
		answer[i] = prefix[q[1]+1] ^ prefix[q[0]] // the shared part arr[:l] cancels: x ^ x = 0
	}
	return answer
}
```

**Complexity:** O(n + q) time, O(n) space.

**Trap:** The same off-by-one as prefix sums: with `prefix` of length `n + 1`, the range `[l, r]` is `prefix[r + 1] ^ prefix[l]`. And XOR "subtracts" with `^`, not `−`. Test `l == r` (the element itself) and `l = 0`.

</details>

<details><summary>Solution 5 · Count Sorted Vowel Strings</summary>

**Idea.** A sorted string is decided entirely by **how many** of each vowel it uses: the order is forced (all a's, then e's, …). So we're putting `n` identical letters into 5 boxes, some possibly empty. Stars and bars: `n` stars and 4 bars in a row, choose where the 4 bars go among `n + 4` positions, which is C(n + 4, 4).

```go
func countVowelStrings(n int) int {
	return (n + 4) * (n + 3) * (n + 2) * (n + 1) / 24 // C(n + 4, 4)
}
```

**Complexity:** O(1) time and space.

**Trap:** Five boxes need **four** bars, so it's C(n + 4, 4), not C(n + 5, 5). Multiply all four factors before dividing by 24: the product of four consecutive integers is always divisible by 24, but a partial product may not be. Test `n = 1` → 5 and `n = 33` → 66045.

</details>

<details><summary>Solution 6 · Find Kth Bit in Nth Binary String</summary>

**Idea.** `Sₙ = Sₙ₋₁ + "1" + reverse(invert(Sₙ₋₁))`, with length `2ⁿ − 1` and the `"1"` in the middle at position `2ⁿ⁻¹`. Never build the string. Trust the recursion on the half that holds `k`: on the left it's the same bit of `Sₙ₋₁`. On the right, reversing sends position `k` to `2ⁿ − k` in `Sₙ₋₁`, and inverting flips the bit.

```go
func findKthBit(n int, k int) byte {
	if n == 1 { // S1 = "0"
		return '0'
	}
	mid := 1 << (n - 1) // Sn has 2^n - 1 characters; the middle is 2^(n-1)
	if k == mid {       // the "1" in the middle
		return '1'
	}
	if k < mid { // the left half is S(n-1) itself
		return findKthBit(n-1, k)
	}
	mirrored := findKthBit(n-1, 2*mid-k) // the right half is S(n-1) reversed: k mirrors to 2^n - k
	return '0' + '1' - mirrored          // ... and inverted
}
```

**Complexity:** O(n) time and recursion depth (n ≤ 20).

**Trap:** Get the mirror position right. The length is `L = 2ⁿ − 1`, and reversing sends `k` to `L + 1 − k = 2ⁿ − k`. Building the string is 2²⁰ characters per level, which is wasteful but would pass; the recursion is the point. Test `n = 1` and `k` at the very end (`k = 2ⁿ − 1`, which is always `'1'` for n ≥ 2).

</details>

<details><summary>Solution 7 · Longest Turbulent Subarray</summary>

**Idea.** Turbulent means the comparisons between neighbours alternate: up, down, up, … Walk once and keep the length of the turbulent run ending at `i`. If the sign of `arr[i] − arr[i−1]` is the opposite of the previous sign, the run grows by one. If it's the same sign, a new run of two starts. If the two values are equal, the run drops back to the single element `arr[i]`.

```go
func maxTurbulenceSize(arr []int) int {
	best, length := 1, 1 // length = longest turbulent run ending at i
	prev := 0            // the previous direction
	for i := 1; i < len(arr); i++ {
		sign := cmp.Compare(arr[i], arr[i-1]) // -1 down, 0 flat, +1 up
		if sign == 0 {
			length = 1 // equal neighbours break every run
		} else if sign == -prev {
			length++ // the direction flipped: extend
		} else {
			length = 2 // a fresh run: just arr[i-1], arr[i]
		}
		best = max(best, length)
		prev = sign
	}
	return best
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Two different resets: an equal pair restarts at **1**, a repeated direction restarts at **2** (the last pair is still a valid run). A single element counts as length 1. Test `[100]` → 1 and `[9, 9]` → 1.

</details>

<details><summary>Solution 8 · Beautiful Arrangement</summary>

**Idea.** Backtracking: fill one position at a time with an unused value that divides it or is divisible by it, and undo after each try. The order matters for speed. Fill from position `n` down to 1. Big positions have very few valid values, so bad branches die near the top of the tree. Position 1 accepts every value, so it comes last.

```go
func countArrangement(n int) int {
	used := make([]bool, n+1) // the values already placed

	// Fill positions pos, pos - 1, ..., 1.
	var place func(pos int) int
	place = func(pos int) int {
		if pos == 0 { // every position is filled
			return 1
		}
		count := 0
		for v := 1; v <= n; v++ {
			if !used[v] && (v%pos == 0 || pos%v == 0) {
				used[v] = true
				count += place(pos - 1)
				used[v] = false // undo
			}
		}
		return count
	}
	return place(n)
}
```

**Complexity:** Exponential in the worst case, but the pruning keeps n ≤ 15 fast (about 25,000 arrangements, a few milliseconds). O(n) space.

**Trap:** Check the condition **when placing**, not after a full permutation is built. Generating all 15! ≈ 1.3·10¹² permutations is hopeless. Undo `used[v]` after the recursive call. Test `n = 1` → 1, `n = 2` → 2 and `n = 15` → 24679.

</details>

<details><summary>Solution 9 · Four Divisors</summary>

**Idea.** Trial division up to `√x` finds every divisor of `x` in pairs `(d, x/d)`. Count them and add them up, and keep the sum only if there are exactly four. (Those numbers are exactly `p·q` for distinct primes and `p³`, but counting divisors avoids having to test which case you're in.) Stop early once the count passes 4.

```go
func sumFourDivisors(nums []int) int {
	total := 0
	for _, x := range nums {
		count, sum := 0, 0
		for d := 1; d*d <= x && count <= 4; d++ { // divisors come in pairs (d, x / d)
			if x%d != 0 {
				continue
			}
			if other := x / d; d == other { // a square root counts once
				count++
				sum += d
			} else {
				count += 2
				sum += d + other
			}
		}
		if count == 4 {
			total += sum
		}
	}
	return total
}
```

**Complexity:** O(n · √max) time, about 10⁴ × 316 ≈ 3·10⁶ steps. O(1) space.

**Trap:** A perfect square has a divisor that pairs with itself (`d == x / d`). Count it **once**: 4 has divisors 1, 2, 4, which is three, not four. Write the loop as `d * d <= x`, not `d <= math.Sqrt(x)`, to avoid floating-point surprises. Test `[1, 2, 3, 4, 5]` → 0 and `8` (= 2³: divisors 1, 2, 4, 8, sum 15).

</details>

<details><summary>Solution 10 · Sum of All Subset XOR Totals</summary>

**Idea.** Count each bit separately. A bit that no number has never shows up. If some number `x` has bit `b`, pair every subset without `x` with the same subset plus `x`. Adding `x` flips bit `b` of the XOR, so exactly one of each pair has bit `b` set: half of the `2ⁿ` subsets. So every bit of the OR contributes `2^b · 2ⁿ⁻¹`, and the total is `OR · 2ⁿ⁻¹`.

```go
func subsetXORSum(nums []int) int {
	or := 0
	for _, x := range nums { // the bits that appear in at least one number
		or |= x
	}
	return or << (len(nums) - 1) // each such bit is set in exactly half of the 2^n subsets
}
```

**Complexity:** O(n) time, O(1) space. (Listing all 2ⁿ subsets also passes for n ≤ 12, but this is the insight.)

**Trap:** It's the OR, not the XOR, of all numbers: a bit counts if **any** number has it. Test `[1, 3]` → 6 and a single element (`[5]` → 5).

</details>

<details><summary>Solution 11 · Find Original Array From Doubled Array</summary>

**Idea.** Process values from the smallest. The smallest unused value can't be the double of anything still left (its half would be smaller), so it must be an original, and it must use up one copy of `2x`. Sort, keep counts in a hash map, and for each unused `x` take one `x` and one `2x`. If `2x` has run out, there is no answer.

```go
func findOriginalArray(changed []int) []int {
	if len(changed)%2 == 1 {
		return []int{}
	}
	sorted := slices.Clone(changed)
	slices.Sort(sorted)
	count := map[int]int{} // value -> copies not used yet
	for _, x := range sorted {
		count[x]++
	}
	original := []int{}
	for _, x := range sorted { // smallest first: x has no half left, so it's an original
		if count[x] == 0 { // already used up as someone's double
			continue
		}
		count[x]--
		if count[2*x] == 0 { // x has no partner
			return []int{}
		}
		count[2*x]--
		original = append(original, x)
	}
	return original
}
```

**Complexity:** O(n log n) for the sort, O(n) after it. O(n) space.

**Trap:** Zeros pair with zeros: `x = 0` takes one `0`, then needs **another** `0` as its double. That works because we decrement `x` before looking up `2x`. So `[0, 0, 0]` fails (odd length) and `[0, 0]` → `[0]`. Without sorting, the order goes wrong: in `[2, 1, 4, 8]`, taking `2` first pairs it with `4`, and then `1` finds no `2`, although `[1, 4]` is an answer. Odd lengths fail straight away.

</details>

<details><summary>Solution 12 · Splitting a String Into Descending Consecutive Values</summary>

**Idea.** Try every length for the first piece. Once the first value is fixed, every later piece must be exactly one less than the piece before it. So recursively read digits until the value equals `prev − 1`, then continue from there. The piece's value only grows as you read more digits, so stop as soon as it reaches `prev`.

```go
func splitString(s string) bool {
	first := 0
	for i := 0; i < len(s)-1; i++ { // the first piece is s[:i+1]; at least one piece must follow
		first = first*10 + int(s[i]-'0')
		if first >= 10_000_000_000 { // first - 1 would need 10+ more digits: too long (and int stays safe)
			break
		}
		if canFinish(s[i+1:], first) { // the first piece fixes every later one
			return true
		}
	}
	return false
}

// Can s be split into pieces worth prev - 1, prev - 2, ...?
func canFinish(s string, prev int) bool {
	if s == "" {
		return true
	}
	value := 0
	for i := 0; i < len(s); i++ {
		value = value*10 + int(s[i]-'0')
		if value >= prev { // the piece only grows from here
			break
		}
		if value == prev-1 && canFinish(s[i+1:], value) {
			return true
		}
	}
	return false
}
```

**Complexity:** O(n²) per first piece in the worst case (leading zeros allow several piece lengths), so about O(n³) overall with n ≤ 20. That's tiny. O(n) recursion depth.

**Trap:** Twenty digits don't fit in an `int` (max ≈ 9.2·10¹⁸). The first piece can be cut off early: if it's `≥ 10¹⁰`, it has at least 11 significant digits and `first − 1` at least 10 more, more than 20 in total. Inside `canFinish`, the `value ≥ prev` break keeps every value below `prev`. Leading zeros are allowed (`"050043"` → 50, 43 → true), and there must be **at least two** pieces: the outer loop stops before the last character.

</details>

<details><summary>Solution 13 · Count Numbers with Unique Digits</summary>

**Idea.** Count by length, using the rule of product. A `len`-digit number has 9 choices for its first digit (not 0), then 9 for the second (0 is now allowed, but not the first digit), then 8, 7, and so on. So length 1 gives 9, length 2 gives 9·9, length 3 gives 9·9·8. Add these for every length up to `n`, plus 1 for the number 0.

```go
func countNumbersWithUniqueDigits(n int) int {
	total := 1 // the number 0
	ways := 9  // 1-digit numbers without a leading zero: 1..9
	for digits := 1; digits <= n; digits++ {
		total += ways       // numbers with exactly this many digits, all different
		ways *= 10 - digits // the next digit has 10 - digits unused choices: 9, 8, 7, ...
	}
	return total
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The first digit has 9 choices, not 10 (no leading zero), and the **second** also has 9 (zero comes back in). Don't forget the number 0 itself: `n = 0` → 1 (only 0 is below 10⁰ = 1). For `n ≥ 10` the count stops growing, because an 11-digit number must repeat a digit; the problem limits n to 8.

</details>

<details><summary>Solution 14 · Smallest Subarrays With Maximum Bitwise OR</summary>

**Idea.** The maximum OR starting at `i` is the OR of the whole suffix. It contains bit `b` exactly when some index `≥ i` has bit `b`, and the shortest subarray must reach the **nearest** such index. So the right end is the furthest of these nearest indices, over all 31 bits. Scanning from right to left, update "nearest index with bit `b`" from each new number.

```go
func smallestSubarrays(nums []int) []int {
	n := len(nums)
	var nextWithBit [31]int // nearest index >= i whose value has bit b (0 = none: never beats i)
	answer := make([]int, n)
	for i := n - 1; i >= 0; i-- { // right to left, so "nearest to the right" is easy to update
		reach := i // the subarray contains at least nums[i]
		for b := range nextWithBit {
			if nums[i]>>b&1 == 1 {
				nextWithBit[b] = i
			}
			reach = max(reach, nextWithBit[b]) // to collect bit b we must reach its nearest holder
		}
		answer[i] = reach - i + 1
	}
	return answer
}
```

**Complexity:** O(31 · n) time, O(31) extra space.

**Trap:** The answer is at least 1, even when `nums[i] = 0` and the suffix OR is 0. Starting `reach` at `i` handles that, and `-1` (no holder) never wins the `max`. Test `[0, 0]` → `[1, 1]` and `[1, 2]` → `[2, 1]`.

</details>

<details><summary>Solution 15 · Number of Ways to Split a String</summary>

**Idea.** Each part needs exactly a third of the ones. The first cut can go right after any position whose prefix holds exactly `ones/3` ones: after the `(ones/3)`-th one, or after any of the zeros that follow it. The second cut is the same with `2·ones/3`. The two choices are independent, so multiply them. With no ones at all, any 2 of the `n − 1` gaps work: C(n − 1, 2).

```go
func numWays(s string) int {
	const mod = 1_000_000_007
	n, ones := len(s), strings.Count(s, "1")
	if ones%3 != 0 {
		return 0
	}
	if ones == 0 { // choose 2 of the n - 1 gaps
		return (n - 1) * (n - 2) / 2 % mod
	}
	target := ones / 3
	firstCuts, secondCuts := 0, 0 // places where each cut can go
	seen := 0                     // ones in s[:i+1]
	for i := 0; i < n; i++ {
		if s[i] == '1' {
			seen++
		}
		if seen == target { // cutting right after here leaves `target` ones in part 1
			firstCuts++
		} else if seen == 2*target { // ... and `target` ones in part 2
			secondCuts++
		}
	}
	return firstCuts * secondCuts % mod // the two cuts are chosen independently
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The all-zeros case is separate: the counting loop would treat `seen == 0 == target` wrongly. Test `"0000"` → 3, `"1001"` → 0 and `"10101"` → 4.

</details>

<details><summary>Solution 16 · The Number of Beautiful Subsets</summary>

**Idea.** With at most 20 numbers, backtracking over take/skip is fine. Keep a count of every value chosen so far. `nums[i]` may join only if neither `x − k` nor `x + k` has been chosen. Count every complete path, then subtract 1 for the empty subset, which the problem doesn't count.

```go
func beautifulSubsets(nums []int, k int) int {
	chosen := map[int]int{} // chosen[v] = copies of v taken so far

	// The number of beautiful subsets of nums[i:] that can join the values already chosen.
	var count func(i int) int
	count = func(i int) int {
		if i == len(nums) {
			return 1
		}
		total := count(i + 1) // skip nums[i]
		if x := nums[i]; chosen[x-k] == 0 && chosen[x+k] == 0 {
			chosen[x]++ // take nums[i]
			total += count(i + 1)
			chosen[x]-- // undo
		}
		return total
	}
	return count(0) - 1 // minus the empty subset
}
```

**Complexity:** O(2ⁿ) time in the worst case (about 10⁶ for n = 20), O(n) recursion depth plus a map of at most n values.

**Trap:** Use **counts**, not a boolean set: with duplicates such as `[2, 2]`, undoing one `2` must not erase the other. Check both `x − k` and `x + k`, because the order of the array is arbitrary. Keep the indices inside `1..1000`. Test `[1]`, `k = 1` → 1 and `[2, 4, 6]`, `k = 2` → 4.

</details>

<details><summary>Solution 17 · Minimum Number of Operations to Make Array XOR Equal to K</summary>

**Idea.** Flipping any bit of any element flips that same bit of the array's XOR, and nothing else. So which element you flip doesn't matter: only the XOR does. Compute the XOR of everything; the bits that differ from `k` are `total ^ k`, and each needs exactly one flip. The answer is the number of set bits.

```go
func minOperations(nums []int, k int) int {
	total := 0
	for _, x := range nums {
		total ^= x
	}
	return bits.OnesCount(uint(total ^ k)) // each bit where total and k differ needs exactly one flip
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Don't try to choose elements: every element works the same. Leading zeros can be flipped too, so bits of `k` above every element's highest bit still cost one each. Test `[2, 0, 2, 0]`, `k = 0` → 0 and `[0]`, `k = 7` → 3.

</details>

<details><summary>Solution 18 · Mirror Reflection</summary>

**Idea.** Instead of bouncing the ray, unfold the room: every reflection continues the ray straight into a mirrored copy of the room. The ray rises `q` for every width it crosses, so it first meets a corner at the first height that is a multiple of both `p` and `q`: `lcm(p, q)`. By then it has crossed `lcm/q` widths and climbed `lcm/p` rooms. An even number of crossings means it's on the left wall (receptor 2). Otherwise it's on the right wall, at the top (receptor 1) if it climbed an odd number of rooms, and at the bottom (receptor 0) if even.

```go
func mirrorReflection(p int, q int) int {
	lcm := p / gcd(p, q) * q // the unfolded ray first hits a corner at height lcm
	rooms := lcm / p         // room copies stacked upwards
	crossings := lcm / q     // times the ray crosses the room's width
	if crossings%2 == 0 {    // an even number of crossings ends on the left wall
		return 2
	}
	return rooms % 2 // right wall: an odd stack ends at the top (1), even at the bottom (0)
}

func gcd(a, b int) int {
	if b == 0 {
		return a
	}
	return gcd(b, a%b)
}
```

**Complexity:** O(log min(p, q)) time for the gcd, O(1) space.

**Trap:** Divide before multiplying (`p / gcd * q`) to keep the lcm small. Both counts can't be even at once: dividing by the gcd leaves them coprime. Test `p = q` (straight to receptor 1), `p = 2, q = 1` → 2 and `p = 3, q = 1` → 1.

</details>

<details><summary>Solution 19 · Minimum Array End</summary>

**Idea.** The AND of all elements is `x`, so every element must contain all of `x`'s bits; only the 0-positions of `x` are free. The numbers with that property, in increasing order, are exactly `x` with 0, 1, 2, 3, … written into the free positions (lowest free bit = lowest bit of the counter). The array must be strictly increasing, so the smallest last element is the `(n − 1)`-th of them: spread the bits of `n − 1` into the zero positions of `x`.

```go
func minEnd(n int, x int) int64 {
	result := x   // every element must keep all of x's bits
	rest := n - 1 // the last element is the (n-1)-th number after x with x's bits
	for bit := 1; rest > 0; bit <<= 1 {
		if result&bit == 0 { // a free position (a 0 in x)
			if rest&1 == 1 { // write the next bit of n - 1 here
				result |= bit
			}
			rest >>= 1
		}
	}
	return int64(result)
}
```

**Complexity:** O(log n + log x) time, O(1) space.

**Trap:** With `n` and `x` up to 10⁸, the free bits run past bit 31, which is why the signature returns an `int64`. Use `n − 1`, not `n`: the first element is `x` itself (counter 0). Test `n = 1` → `x`, and `n = 2, x = 7` → 15.

</details>

<details><summary>Solution 20 · Maximum Score Words Formed by Letters</summary>

**Idea.** There are at most 14 words, so trying every subset (2¹⁴ ≈ 16,000) is cheap. Backtrack over the words: skip each one, or take it by spending its letters from the counts. A taken word is allowed only if no count went negative. Undo the spending before returning, so the caller sees the counts unchanged.

```go
func maxScoreWords(words []string, letters []byte, score []int) int {
	var available [26]int
	for _, c := range letters {
		available[c-'a']++
	}
	return best(words, available, score)
}

// The best score from `words` using the letters in `left` (an array, so each call has its own copy).
func best(words []string, left [26]int, score []int) int {
	if len(words) == 0 {
		return 0
	}
	result := best(words[1:], left, score) // skip words[0]
	gain := 0
	for _, c := range words[0] { // take words[0]: spend its letters
		left[c-'a']--
		if left[c-'a'] < 0 { // not enough letters
			return result
		}
		gain += score[c-'a']
	}
	return max(result, gain+best(words[1:], left, score))
}
```

**Complexity:** O(2ʷ · L) time, with w ≤ 14 words and L the total word length. O(w) recursion depth.

**Trap:** Undo the letters **even when the word didn't fit**. The counts went down while checking it, so restore them on every path. A word can use one letter several times (`"dad"` needs two `d`s), which is why we use counts and not a set. Test a case where no word fits (answer 0).

</details>

<details><summary>Solution 21 · Kth Smallest Instructions</summary>

**Idea.** Build the answer one move at a time. `'H'` comes before `'V'`, so all paths that start with `'H'` come first, and with `h` H's and `v` V's left there are C(h − 1 + v, v) of them. If `k` is within that count, the next move is `'H'`. Otherwise it's `'V'`, and we skip those paths by subtracting their count from `k`. Repeat until no moves are left.

```go
func kthSmallestPath(destination []int, k int) string {
	v, h := destination[0], destination[1] // V and H moves still to place
	path := []byte{}
	for h > 0 || v > 0 {
		withH := 0 // paths whose next move is 'H' ('H' < 'V')
		if h > 0 {
			withH = choose(h-1+v, v)
		}
		if k <= withH {
			path = append(path, 'H')
			h--
		} else {
			k -= withH // skip all of those
			path = append(path, 'V')
			v--
		}
	}
	return string(path)
}

func choose(n, r int) int {
	c := 1
	for i := 1; i <= r; i++ {
		c = c * (n - r + i) / i // after this step c == C(n - r + i, i): exact
	}
	return c
}
```

**Complexity:** O((h + v) · v) time with this binomial, which is tiny for h, v ≤ 15. O(h + v) space.

**Trap:** When `h` reaches 0, only `'V'` is possible, so skip the count entirely (C(−1 + v, v) makes no sense). Build the binomial one factor at a time, multiplying before dividing. Test `k = 1` (all H first) and `k` = the total count (all V first).

</details>

<details><summary>Solution 22 · Number of Sets of K Non-Overlapping Line Segments</summary>

**Idea.** Write the segments' endpoints in order: `a₀ < b₀ ≤ a₁ < b₁ ≤ … ≤ aₖ₋₁ < bₖ₋₁`, all in `0 … n − 1`. Segments may share an endpoint, which is what the `≤` allows. Add `i` to both endpoints of segment `i`. Now all `2k` values are **strictly** increasing and lie in `0 … n + k − 2`, which has `n + k − 1` values. Every strictly increasing choice maps back to exactly one set of segments, so the answer is C(n + k − 1, 2k).

```go
func numberOfSets(n int, k int) int {
	const mod = 1_000_000_007
	top, pick := n+k-1, 2*k // the answer is C(n + k - 1, 2k)
	fact := make([]int, top+1)
	fact[0] = 1
	for i := 1; i <= top; i++ {
		fact[i] = fact[i-1] * i % mod
	}
	denominator := fact[pick] * fact[top-pick] % mod
	return fact[top] * power(denominator, mod-2, mod) % mod // Fermat: dividing = multiplying by x^(p-2)
}

func power(base, exp, mod int) int {
	result := 1 % mod
	base %= mod
	for exp > 0 {
		if exp&1 == 1 {
			result = result * base % mod
		}
		base = base * base % mod
		exp >>= 1
	}
	return result
}
```

**Complexity:** O(n + k + log mod) time, O(n + k) space.

**Trap:** The shift is what turns "may touch" into "strictly apart". Without it, counting C(n, 2k) misses every set where two segments share a point. Divide with Fermat's inverse, not `/`: the factorials are already reduced mod 10⁹ + 7. Test `n = 4, k = 2` → 5, `n = 3, k = 1` → 3 and `n = 30, k = 7` → 796297179.

</details>

<details><summary>Solution 23 · Minimum Number of Swaps to Make the String Balanced</summary>

**Idea.** Match brackets as in Valid Parentheses, but the stack only ever holds `'['`, so a counter is enough. Count the `']'` that find nothing to match: call it `m`. Swapping the first unmatched `']'` with the last unmatched `'['` fixes two of them at once (`"]]][[["` → `"[]][]["` → balanced). So the answer is ⌈m / 2⌉.

```go
func minSwaps(s string) int {
	open, unmatched := 0, 0 // open = unmatched '[' so far: a stack that only needs its size
	for _, c := range s {
		if c == '[' {
			open++
		} else if open > 0 { // this ']' matches an earlier '['
			open--
		} else { // a ']' with nothing to match
			unmatched++
		}
	}
	return (unmatched + 1) / 2 // one swap fixes two unmatched ']'
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** It's ⌈m / 2⌉, not `m`: one swap turns two mismatches into matches. `(m + 1) / 2` rounds up in integer arithmetic. Test `"[]"` → 0, `"]["` → 1 and `"]]][[["` → 2.

</details>

<details><summary>Solution 24 · Maximum Number of Removable Characters</summary>

**Idea.** If `p` survives removing the first `k` indices, it also survives removing fewer, because fewer removals only leave more characters. So the answers go T … T F … F, and we binary search for the last T. Checking one `k` takes O(n): mark the removed positions, then run the two-pointer subsequence check.

```go
func maximumRemovals(s string, p string, removable []int) int {
	lo := 0                  // removing 0 characters works: p starts as a subsequence
	hi := len(removable) + 1 // a virtual "removing too many": certainly false
	for hi-lo > 1 {
		mid := lo + (hi-lo)/2
		if stillSubsequence(s, p, removable[:mid]) {
			lo = mid
		} else {
			hi = mid
		}
	}
	return lo // the largest k that still works
}

// Is p still a subsequence of s after removing the characters at these indices?
func stillSubsequence(s, p string, indices []int) bool {
	removed := make([]bool, len(s))
	for _, i := range indices {
		removed[i] = true
	}
	j := 0 // next character of p to match
	for i := 0; i < len(s) && j < len(p); i++ {
		if !removed[i] && s[i] == p[j] {
			j++
		}
	}
	return j == len(p)
}
```

**Complexity:** O((n + r) log r) time, with r = `len(removable)`. O(n) space.

**Trap:** It's the mirror template: `ok(lo)` is true and `ok(hi)` false, and you return `lo`. `hi` must start at `len(removable) + 1`, because removing **all** of them might still work. Rebuild `removed` from scratch for every `mid`. Test a case where nothing can be removed (answer 0) and one where everything can.

</details>

<details><summary>Solution 25 · Number of Substrings Containing All Three Characters</summary>

**Idea.** "Contains a, b and c" is Kind B: if `[l, r]` qualifies, so does every longer window containing it. For each right end `r`, shrink `l` while the window still has all three letters. When the loop stops, `l` is one past the last left end that worked, so the left ends `0, 1, …, l − 1` all give valid substrings ending at `r`. Add `l` for every `r`.

```go
func numberOfSubstrings(s string) int {
	var count [3]int // counts of 'a', 'b', 'c' in the window
	total, l := 0, 0
	for r := 0; r < len(s); r++ {
		count[s[r]-'a']++
		for count[0] > 0 && count[1] > 0 && count[2] > 0 {
			count[s[l]-'a']-- // shrink while [l, r] still has all three
			l++
		}
		total += l // every left end 0 .. l-1 gives a valid substring ending at r
	}
	return total
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** Add `l`, not `l + 1` and not `r − l + 1`. After shrinking, `[l, r]` is the first window that is **missing** a letter, so exactly `l` left ends work. If the window never had all three, `l` is still 0 and nothing is added. Test `"abc"` → 1 and `"aaacb"` → 3.

</details>
