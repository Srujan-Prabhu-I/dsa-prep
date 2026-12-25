# Chapter 13 — Linked Lists: Pointer Surgery

> **Part II** · Prerequisites: Ch 1–12 (especially Ch 6 recursion)
> **Problems:** 6 worked (1 ★) · 8 practice · 2 stretch

Linked lists show up in interviews far more often than in real code, for one reason: they test whether you can **change references without losing anything**. The algorithms are short. The difficulty is purely in the order of assignments, the empty and one-node cases, and the head of the list. This chapter gives you three habits that remove almost all of those bugs (draw it, save before you overwrite, use a dummy node), and two genuinely clever ideas: fast/slow pointers, with their proof, and weaving a copy into the original.

---

## 0. From zero: what a linked list is

A **linked list** stores elements in separate **nodes**, scattered anywhere in memory. Each node holds a value and a **pointer to the next node**; the last node's pointer is `nil`. You hold on to the list through its first node, the **head**.

```go
type ListNode struct { // LeetCode's definition
	Val  int
	Next *ListNode
}
```

```text
head
 │
 ▼
[3 | •]──▶[8 | •]──▶[5 | nil]
```

Walking the list: `for cur := head; cur != nil; cur = cur.Next { … }`.

**For testing** (including the stress harness, Ch 5 §6), convert between arrays and lists:

```go
func build(values ...int) *ListNode { // 3, 8, 5 -> the list 3 -> 8 -> 5
	dummy := &ListNode{}
	tail := dummy
	for _, v := range values {
		tail.Next = &ListNode{Val: v}
		tail = tail.Next
	}
	return dummy.Next
}

func toSlice(head *ListNode) []int { // 3 -> 8 -> 5 -> [3 8 5], easy to compare with slices.Equal
	out := []int{}
	for cur := head; cur != nil; cur = cur.Next {
		out = append(out, cur.Val)
	}
	return out
}
```

**Where the nodes really are.** Unlike an array, the nodes are separate objects at unrelated addresses. Only the `next` references put them in order:

```text
address 5200: [3 | next = 7400]     address 7400: [8 | next = 1100]     address 1100: [5 | next = nil]
```

So there's no formula for "the address of element i": reaching it means following i references.

**Inserting after a node you hold** (insert 6 after the node `p` holding 8) changes two references, **in this order**:

```text
before:     [3]──▶[8]──▶[5]──▶nil
                   p

step 1:     node.next = p.next               [6]──▶[5]        the new node points at 8's old successor
step 2:     p.next = node             [3]──▶[8]──▶[6]──▶[5]──▶nil
```

Do step 2 first, and `p.next` no longer leads to `[5]`: the rest of the list is lost. **Deleting the node after `p`** is one assignment, `p.next = p.next.next`, which makes the list skip it:

```text
before:  [3]──▶[8]──▶[6]──▶[5]──▶nil           after:  [3]──▶[8]─────────▶[5]──▶nil
                p     victim                                 p     [6] is unreachable: garbage-collected
```

Both are O(1), but notice they need the node **before** the position. In a singly linked list you can't go backwards, which is why so many algorithms track `prev`.

**Costs, compared with an array:**

| Operation | Array | Linked list | Why |
| :--- | :-: | :-: | :--- |
| Read element i | O(1) | **O(i)** | No addresses to compute; you must walk |
| Insert or delete **at a node you already hold** | O(n) (shifting) | **O(1)** | Change one or two references |
| Insert or delete at the front | O(n) | O(1) | — |
| Memory per element | 8 bytes (`[]int`) | 16 bytes | Each node also stores an 8-byte pointer, and is allocated separately |
| Scanning speed | fast | slower | Nodes are scattered, so the CPU cache helps less (Ch 5 §0.1) |

So a linked list wins only when you hold references to nodes and insert or delete *at* them. LRU caches (Ch 16) are the classic case. A **doubly linked list** adds a `prev` reference to each node, so a node can be removed knowing only the node itself, without walking to its predecessor:

```text
 nil◀──[3]⇄[8]⇄[5]──▶nil           remove [8]:   node.prev.next = node.next;   node.next.prev = node.prev;
                                     result:       nil◀──[3]⇄[5]──▶nil
```

**Common misconceptions:**

| Belief | Reality |
| :--- | :--- |
| "Linked-list insertion is O(1)" | Only at a node you already hold. Finding position i first costs O(i) |
| "`container/list` is a good default list" | Almost never: a slice is faster for nearly everything. Its one real use is moving or removing nodes you already hold, as in an LRU cache (Ch 16) |
| "`cur = cur.next` changes the list" | It only moves your local reference. The list changes only when you assign to some node's `.next` |
| "Removing a node deletes it" | It becomes unreachable, and the garbage collector frees it; any reference you kept still works |
| "`a == b` for nodes compares values" | It compares identity: the same node object. Compare `a.val == b.val` for values |

### Worked P0 · [Design Linked List](https://leetcode.com/problems/design-linked-list/)

> Implement `get(index)`, `addAtHead`, `addAtTail`, `addAtIndex(index, val)` (when `index == size` append; when `index > size` do nothing) and `deleteAtIndex(index)`.

The single most useful habit: put a **dummy node** *before* the first real node. Then every real node, including the first, has a predecessor, and "insert at the front" and "delete the head" stop being special cases:

```text
dummy──▶[3]──▶[8]──▶[5]──▶nil         insert at index 0 = insert after dummy; delete index 0 = skip dummy.next
```

```go
type node struct {
	val  int
	next *node
}

type MyLinkedList struct {
	dummy *node // never removed; dummy.next is the real first node
	size  int
}

func Constructor() MyLinkedList { return MyLinkedList{dummy: &node{}} }

// The node just before position `index` (index in [0, size]). For index 0, the dummy.
func (l *MyLinkedList) before(index int) *node {
	cur := l.dummy
	for range index {
		cur = cur.next
	}
	return cur
}

func (l *MyLinkedList) Get(index int) int {
	if index < 0 || index >= l.size {
		return -1
	}
	return l.before(index).next.val
}

func (l *MyLinkedList) AddAtHead(val int) { l.AddAtIndex(0, val) }
func (l *MyLinkedList) AddAtTail(val int) { l.AddAtIndex(l.size, val) }

func (l *MyLinkedList) AddAtIndex(index int, val int) {
	if index < 0 || index > l.size {
		return
	}
	prev := l.before(index)
	prev.next = &node{val, prev.next} // the new node points at the old successor, then prev points at it
	l.size++
}

func (l *MyLinkedList) DeleteAtIndex(index int) {
	if index < 0 || index >= l.size {
		return
	}
	prev := l.before(index)
	prev.next = prev.next.next // bypass the node; Go's garbage collector frees it
	l.size--
}
```

Everything goes through one helper, `before(index)`, and the dummy makes `before(0)` valid. That's the whole design.

---

## 1. Three habits for pointer surgery

1. **Draw before and after.** Draw boxes and arrows for the "before" state and for the "after" state. Then write one assignment per arrow that changes. Most linked-list bugs are assignments in the wrong order.
2. **Save before you overwrite.** If you're about to change `cur.next`, and you still need the old `cur.next`, save it in a local variable first.
3. **Use a dummy head** whenever the head might change (insertions, deletions, merges, partitions), and return `dummy.next`.

Then **test the four cases** every linked-list function must survive: the empty list (`nil`), one node, two nodes, and the case that touches the head or the tail.

---

## 2. Reversal

### Worked P1a · [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)

**Iteratively.** Walk the list once and turn each arrow around. Three references:

> **Invariant:** `prev` is the head of the already-reversed part, and `cur` is the head of the part not yet reversed.

```go
func reverseList(head *ListNode) *ListNode {
	var prev *ListNode // nil: the reversed part is empty
	cur := head
	for cur != nil {
		next := cur.Next // save it (habit 2): we're about to overwrite cur.Next
		cur.Next = prev  // turn this arrow around
		prev = cur       // the reversed part now starts at cur
		cur = next
	}
	return prev // cur == nil: everything is reversed
}
```

On `1 → 2 → 3`, at the top of each iteration:

```text
         reversed part        not yet reversed
start    prev = nil           cur = [1]──▶[2]──▶[3]──▶nil
iter 1    nil◀──[1]           cur = [2]──▶[3]──▶nil           (save next = 2, point 1 back, advance)
iter 2    nil◀──[1]◀──[2]     cur = [3]──▶nil
iter 3    nil◀──[1]◀──[2]◀──[3]   cur = nil: return prev = [3]
```

**Recursively, with the contract from Ch 6:** "`reverseList(head)` reverses the list starting at `head` and returns the new head".

```go
func reverseList(head *ListNode) *ListNode {
	if head == nil || head.Next == nil { // 0 or 1 nodes: already reversed
		return head
	}
	newHead := reverseList(head.Next) // trust it: the rest is reversed, ending at head.Next
	head.Next.Next = head             // that last node now points back at head
	head.Next = nil                   // head becomes the new tail
	return newHead
}
```

The recursive version uses O(n) stack. Go's stack grows to fit (Ch 3 §16), but in Java or Python a 10⁵-node list can overflow it, so prefer the iterative one: it needs O(1) extra space in every language.

### Worked P1b · [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/)

> Reverse every consecutive group of k nodes. A final group shorter than k stays as it is. O(1) extra space.

It's the same three-pointer reversal, applied to one group at a time, plus the bookkeeping to reconnect each group. For each group:
1. Find its k-th node. If there aren't k nodes left, stop.
2. Reverse the group, starting with `prev = groupNext` (the node after the group). The group's first node, which becomes its *last* after reversal, then points onward automatically.
3. Connect the node before the group to the group's new first node, and move on.

```go
func reverseKGroup(head *ListNode, k int) *ListNode {
	dummy := &ListNode{Next: head}
	groupPrev := dummy // the node just before the next group
	for {
		kth := groupPrev
		for i := 0; i < k && kth != nil; i++ {
			kth = kth.Next
		}
		if kth == nil { // fewer than k nodes left: leave them
			return dummy.Next
		}
		groupNext := kth.Next
		prev, cur := groupNext, groupPrev.Next
		for cur != groupNext { // reverse exactly this group
			next := cur.Next
			cur.Next = prev
			prev = cur
			cur = next
		}
		oldFirst := groupPrev.Next // was the group's first node; now its last
		groupPrev.Next = kth       // kth is now the group's first node
		groupPrev = oldFirst
	}
}
```

Each node is visited a constant number of times: O(n) time, O(1) space. Draw a 5-node list with k = 2 and trace the first group by hand. That's the fastest way to make this code yours.

---

## 3. Fast and slow pointers

Two pointers walk the same list at different speeds: `slow` one step at a time, `fast` two steps.

* **The middle:** when `fast` reaches the end, `slow` is halfway. Loop while `fast != nil && fast.Next != nil`. For an even length this stops `slow` at the *second* middle node; start `fast` at `head.Next` to get the first one.
* **The k-th node from the end:** move `fast` k steps ahead first, then move both at the same speed. When `fast` reaches the end, `slow` is k from the end (Remove Nth Node From End, practice).

### Worked P2 · [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) ★

> **Attempt first (25 minutes).** A list may have a cycle: some node's `Next` points back to an earlier node. Return the node where the cycle begins, or `nil`, using **O(1) extra space**.

A set of visited nodes (`map[*ListNode]bool`) finds the entry immediately, but uses O(n) space. **Floyd's algorithm** uses two pointers.

**Step 1: detect.** If there's no cycle, `fast` reaches `nil`. If there is one, both pointers eventually enter it. From then on, `fast` gains exactly one node on `slow` every step, so the distance between them (measured around the cycle) shrinks by one each step. It hits zero within one lap: **they meet.**

**Step 2: find the entry.** Let
* `a` = the distance from the head to the cycle's entry,
* `b` = the distance from the entry to the meeting point (along the cycle),
* `c` = the cycle's length.

When they meet, `slow` has walked `a + b`, and `fast` has walked twice as far, `2(a + b)`. The extra distance `a + b` consists of whole laps of the cycle: **`a + b = k·c`** for some whole number k ≥ 1. So **`a = k·c − b`**. In words: walking `a` steps from the meeting point goes `c − b` steps to reach the entry, then `(k − 1)` whole laps, and ends **exactly at the entry**.

So put one pointer back at the head and leave the other at the meeting point, then move both one step at a time. After `a` steps, both are at the entry, so **they meet there**.

```go
func detectCycle(head *ListNode) *ListNode {
	slow, fast := head, head
	for fast != nil && fast.Next != nil {
		slow = slow.Next
		fast = fast.Next.Next
		if slow == fast { // they've met inside the cycle
			p := head
			for p != slow { // both walk `a` steps and meet at the entry
				p = p.Next
				slow = slow.Next
			}
			return p
		}
	}
	return nil // fast fell off the end: there's no cycle
}
```

**The same idea on an array.** Ch 10 found the duplicate in an array of n + 1 values in `[1, n]` in O(n log n). Treat each index `i` as a node pointing to index `nums[i]`. Index 0 is the head, since no value points to it. The duplicate value has two indices pointing at it, so it's where the path *enters* a cycle. Floyd finds it in **O(n) time and O(1) space**:

```go
func findDuplicate(nums []int) int {
	slow, fast := nums[0], nums[nums[0]]
	for slow != fast {
		slow, fast = nums[slow], nums[nums[fast]]
	}
	p := 0
	for p != slow {
		p, slow = nums[p], nums[slow]
	}
	return p
}
```

Structures where every node has exactly one outgoing arrow are called *functional graphs*. Ch 25 treats them in general.

---

## 4. Merging and splicing with a dummy node

### Worked P3 · [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

> Merge two sorted lists into one sorted list by relinking their nodes.

This is the merge step of merge sort (Ch 9 §1), on nodes instead of an array. Keep a `tail` pointer to the last node of the merged list. Its dummy start means the first append isn't a special case.

```go
func mergeTwoLists(a *ListNode, b *ListNode) *ListNode {
	dummy := &ListNode{}
	tail := dummy // tail = last node of the merged list so far
	for a != nil && b != nil {
		if b.Val < a.Val {
			tail.Next = b
			b = b.Next
		} else { // ties take a: stable
			tail.Next = a
			a = a.Next
		}
		tail = tail.Next
	}
	if a != nil { // attach whatever remains, in one step
		tail.Next = a
	} else {
		tail.Next = b
	}
	return dummy.Next
}
```

O(n + m) time and O(1) extra space: no new nodes are created. With this and "find the middle" (§3), **merge sort works directly on a linked list** in O(n log n) (Sort List, practice). Splitting at the middle replaces array indexing. Partition List (practice) uses *two* dummies, one per output list, and joins them at the end.

---

## 5. Cloning a structure that points into itself

### Worked P4 · [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/)

> Each node has `Next` and also `Random`, which points to any node in the list or to `nil`. Make a deep copy.

**The obstacle:** when you create the copy of node A, the copy of `A.random` might not exist yet.
* **With a map** (old node → its copy): first create every copy, then set each copy's `next` and `random` by looking them up. That's O(n) time and O(n) extra space, and perfectly fine in an interview.
* **Follow-up, O(1) extra space:** *weave* each copy directly after its original, `A → A′ → B → B′ → …`. Now "the copy of X" is simply `X.next`, so the map isn't needed:

```go
// LeetCode provides Node (Val, Next, Random)
func copyRandomList(head *Node) *Node {
	// 1. Weave: insert each node's copy right after it.
	for cur := head; cur != nil; cur = cur.Next.Next {
		cur.Next = &Node{Val: cur.Val, Next: cur.Next}
	}
	// 2. The copy of cur.Random is cur.Random.Next.
	for cur := head; cur != nil; cur = cur.Next.Next {
		if cur.Random != nil {
			cur.Next.Random = cur.Random.Next
		}
	}
	// 3. Unweave the copies into their own list, restoring the original.
	dummy := &Node{}
	copyTail := dummy
	for cur := head; cur != nil; cur = cur.Next {
		copied := cur.Next
		cur.Next = copied.Next // restore the original link
		copyTail.Next = copied
		copyTail = copied
	}
	return dummy.Next
}
```

**The reusable idea:** when you need a mapping from old to new, see whether **the structure itself can store it temporarily**. It's the in-place encoding of Ch 5 §5 and Ch 7 §4, applied to references.

---

## 6. Where linked lists break

| Situation | Problem | Instead |
| :--- | :--- | :--- |
| Index access, binary search | O(i) to reach position i | An array / slice |
| Scanning speed matters | Scattered nodes defeat the CPU cache | An array |
| A recursive algorithm on a long list | O(n) stack; Java and Python crash near 10⁵ nodes, Go only uses more memory | Iterative pointer loops |
| `container/list` as a general list | Reaching position i is O(i), and every element costs a node | A slice, also for queues |

---

## 7. Variations *(previews)*

| Change | Adaptation |
| :--- | :--- |
| Reverse only positions `left..right` | Walk to the node before `left`, reverse that segment, reconnect (stretch) |
| Merge k sorted lists | A heap of the k list heads (Ch 15) |
| Remove a node given only that node (not the last one) | Copy the next node's value into it, then bypass the next node |
| A doubly linked list with O(1) removal | The core of the LRU cache (Ch 16) |
| Detect a cycle in a sequence defined by a function | Floyd works on any `x → f(x)` sequence (§3) |

---

## 8. Recognition

**Signals:**
* The input *is* a linked list. Then think: dummy node? reversal? fast/slow? merge?
* "In O(1) extra space" on a list → pointer manipulation instead of copying to an array.
* "Cycle", "loop", "the starting point of a repetition", including in arrays that define a function `i → a[i]` → Floyd.
* "The middle", "the k-th from the end", "palindrome list" → fast/slow (plus reversal of the second half).
* "Deep copy" of a structure with extra references → a map, or weaving.

**False friends:** a problem that merely *stores* data in a sequence. If it needs index access or sorting, copy the values into an array.

---

## 9. Implementation traps

| Trap | Fix |
| :--- | :--- |
| Losing the rest of the list by overwriting `next` too early | Save `next` first (habit 2) |
| Special-casing the head, and getting it wrong | A dummy node (habit 3) |
| `fast.Next.Next` panicking with "nil pointer dereference" | Loop while `fast != nil && fast.Next != nil` |
| Returning `head` after the head has changed | Return `dummy.next` (or the new head) |
| Leaving a cycle in the result (forgetting `tail.Next = nil`) | Draw the after-state; check where the last node points |
| Comparing nodes with `.val` when identity is meant (cycle detection) | Compare references with `==` |
| Recursion on long lists | Iterate |

---

## 10. Practice

1. **[Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)** *(Medium)*
2. **[Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/)** *(Easy)*
3. **[Partition List](https://leetcode.com/problems/partition-list/)** *(Medium)*
4. **[Rotate List](https://leetcode.com/problems/rotate-list/)** *(Medium)*
5. **[Add Two Numbers](https://leetcode.com/problems/add-two-numbers/)** *(Medium)*
6. **[Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/)** *(Easy; O(1) extra space)*
7. **[Reorder List](https://leetcode.com/problems/reorder-list/)** *(Medium)*
8. **[Sort List](https://leetcode.com/problems/sort-list/)** *(Medium; O(n log n))*

**Stretch:** **[Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/)** *(Medium)* · **[Flatten a Multilevel Doubly Linked List](https://leetcode.com/problems/flatten-a-multilevel-doubly-linked-list/)** *(Medium)*

<details><summary>Nudges</summary>

1. Remove Nth: a dummy, plus a `fast` pointer that starts n + 1 nodes ahead of `slow`. When `fast` hits `nil`, `slow` is just before the node to remove.
2. Intersection: walk A then B with one pointer, and B then A with another. Both travel the same total distance, so they meet at the intersection, or both reach `nil` together.
3. Partition: two dummies, for the "less than x" list and the "the rest" list. Join them, and end the second with `nil`.
4. Rotate: find the length L and the tail. k %= L. Make the list circular, then cut it L − k nodes from the start.
5. Add Two Numbers: walk both lists with a carry, building the result after a dummy.
6. Palindrome: find the middle (§3), reverse the second half (§2), compare the halves, and (politely) reverse it back.
7. Reorder: middle + reverse the second half + merge the two halves alternately.
8. Sort List: split at the middle, sort each half (Ch 6 contract), merge (§4).
9. Stretch, Reverse II: a dummy; walk to the node before `left`; reverse `right − left + 1` nodes; reconnect both ends.
10. Stretch, Flatten: when a node has a child, splice the flattened child list between the node and its next. A stack (or recursion) handles nesting.
</details>

<details><summary>Key</summary>

Remove Nth → P2 gap pointers + dummy · Intersection → the equal-total-distance argument · Partition → P3 with two dummies · Rotate → length + re-link · Add Two Numbers → P3 with a carry · Palindrome → P2 middle + P1 reversal · Reorder → P2 + P1 + P3 · Sort List → merge sort with a P2 split · Reverse II → P1 on a segment · Flatten → stack / recursion splicing
</details>

### Solutions

Open a solution only **after** an honest attempt (Easy 15 min, Medium 25 min, Hard 45 min). Then log the problem as `seen` and re-solve it later from a blank file. LeetCode solutions are the function only (plus any type it needs), ready to paste into LeetCode. Every one was compiled with Go 1.27 and checked on random small inputs.

<details><summary>Solution 1 · Remove Nth Node From End of List</summary>

**Idea.** Two pointers with a fixed gap. Start both at a dummy and move `fast` n + 1 steps ahead. Then move both together until `fast` falls off the end. Now `slow` is exactly one node **before** the n-th from the end, which is the node you need to unlink it.

```go
// LeetCode provides ListNode
func removeNthFromEnd(head *ListNode, n int) *ListNode {
	dummy := &ListNode{Next: head} // the head itself may be the one removed
	fast, slow := dummy, dummy
	for i := 0; i <= n; i++ { // n + 1 steps ahead of slow
		fast = fast.Next
	}
	for fast != nil { // keep the gap until fast falls off the end
		fast = fast.Next
		slow = slow.Next
	}
	slow.Next = slow.Next.Next // slow is just before the node to remove
	return dummy.Next
}
```

**Complexity:** O(length) time in one pass, O(1) space.

**Trap:** Removing the head (n equal to the length) is why the dummy is needed: then `slow` stays at the dummy. Test `[1]` with n = 1 → `[]` and `[1, 2]` with n = 2 → `[2]`.

</details>

<details><summary>Solution 2 · Intersection of Two Linked Lists</summary>

**Idea.** Pointer `a` walks list A and then list B; pointer `b` walks B and then A. Both walk `lenA + lenB` nodes in total, so they line up at the end. If the lists share a tail, they reach its first node at the same step. If not, both reach `nil` together, and the loop stops there too.

```go
// LeetCode provides ListNode
func getIntersectionNode(headA, headB *ListNode) *ListNode {
	a, b := headA, headB
	for a != b { // compares nodes (identity), not values
		if a == nil { // walk A, then B
			a = headB
		} else {
			a = a.Next
		}
		if b == nil { // walk B, then A
			b = headA
		} else {
			b = b.Next
		}
	}
	return a // the shared node, or nil if there is none
}
```

**Complexity:** O(lenA + lenB) time, O(1) space.

**Trap:** Compare the pointers with `==`, not the values: the first example has equal values (`1`) before the real meeting node `8`. Switch lists only when the pointer is `nil`, not when `Next` is `nil`, or two lists with no intersection loop forever.

</details>

<details><summary>Solution 3 · Partition List</summary>

**Idea.** P3's dummy-and-tail, twice. Walk the list once and append each node to the "less than x" list or to "the rest", keeping the original order inside each. Then attach the rest after the less list.

```go
// LeetCode provides ListNode
func partition(head *ListNode, x int) *ListNode {
	lessDummy, restDummy := &ListNode{}, &ListNode{}
	less, rest := lessDummy, restDummy // the tails of the two lists
	for cur := head; cur != nil; cur = cur.Next {
		if cur.Val < x {
			less.Next = cur
			less = cur
		} else {
			rest.Next = cur
			rest = cur
		}
	}
	rest.Next = nil            // the last "rest" node may still point at an old successor
	less.Next = restDummy.Next // join: the "less" list, then the rest
	return lessDummy.Next
}
```

**Complexity:** O(n) time, O(1) extra space (the nodes are relinked, not copied).

**Trap:** `rest.Next = nil` is required. The last node of the rest list may still point at a node of the less list, which creates a cycle. Test `[1, 4, 3, 2, 5, 2]` with x = 3 → `[1, 2, 2, 4, 3, 5]`.

</details>

<details><summary>Solution 4 · Rotate List</summary>

**Idea.** Rotating right by k moves the last k nodes to the front. Find the length L and the tail, reduce k modulo L, and join the tail to the head to make a ring. The new tail is node number L − k from the start; cut the ring after it, and the node after it is the new head.

```go
// LeetCode provides ListNode
func rotateRight(head *ListNode, k int) *ListNode {
	if head == nil {
		return nil
	}
	length := 1
	tail := head
	for tail.Next != nil { // find the length and the last node
		tail = tail.Next
		length++
	}
	k %= length // k can be up to 2·10^9
	if k == 0 { // nothing moves
		return head
	}
	tail.Next = head // close the list into a ring
	newTail := head
	for i := 1; i < length-k; i++ { // node number length - k
		newTail = newTail.Next
	}
	newHead := newTail.Next
	newTail.Next = nil // cut the ring there
	return newHead
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** k can be 2·10⁹, so simulating k single rotations is far too slow; take `k % length` first. When `k % length == 0`, return early, before making the ring. Test the empty list and `[0, 1, 2]` with k = 4 → `[2, 0, 1]`.

</details>

<details><summary>Solution 5 · Add Two Numbers</summary>

**Idea.** The digits are stored lowest first, so this is primary-school addition walking forwards. Add the two digits and the carry, append `sum % 10` after a dummy, and carry `sum / 10`. Keep going while either list has digits **or** a carry is left.

```go
// LeetCode provides ListNode
func addTwoNumbers(l1 *ListNode, l2 *ListNode) *ListNode {
	dummy := &ListNode{}
	tail := dummy
	carry := 0
	for l1 != nil || l2 != nil || carry > 0 { // carry > 0: 5 + 5 needs one more node
		sum := carry
		if l1 != nil {
			sum += l1.Val
			l1 = l1.Next
		}
		if l2 != nil {
			sum += l2.Val
			l2 = l2.Next
		}
		tail.Next = &ListNode{Val: sum % 10} // this digit
		tail = tail.Next
		carry = sum / 10 // goes to the next digit
	}
	return dummy.Next
}
```

**Complexity:** O(max(m, n)) time.

**Trap:** The final carry: `5 + 5` is `[0, 1]`, not `[0]`. Don't convert the lists to `int`: a list can have 100 digits.

</details>

<details><summary>Solution 6 · Palindrome Linked List (O(1) space)</summary>

**Idea.** Find the middle with fast/slow pointers (§3), reverse the second half (§2), and compare it node by node with the first half. Then reverse the second half again so the caller gets the list back unchanged.

```go
// LeetCode provides ListNode
func isPalindrome(head *ListNode) bool {
	slow, fast := head, head
	for fast != nil && fast.Next != nil { // slow stops at the middle (the second one if even)
		slow = slow.Next
		fast = fast.Next.Next
	}
	secondHalf := reverse(slow)
	same := true
	for p, q := head, secondHalf; q != nil; p, q = p.Next, q.Next {
		if p.Val != q.Val {
			same = false
			break
		}
	}
	reverse(secondHalf) // put the list back the way we found it
	return same
}

// P1a, iterative.
func reverse(head *ListNode) *ListNode {
	var prev *ListNode
	for cur := head; cur != nil; {
		next := cur.Next
		cur.Next = prev
		prev = cur
		cur = next
	}
	return prev
}
```

**Complexity:** O(n) time, O(1) extra space.

**Trap:** Loop while `q != nil` (the reversed half): for odd lengths the middle node ends both halves, and for even lengths the second half is never longer than the first, so `p` never runs out first. Test `[1, 2, 1]`, `[1, 2, 2, 1]` and a single node.

</details>

<details><summary>Solution 7 · Reorder List</summary>

**Idea.** The answer is L0, Ln, L1, Ln−1, …: the first half in order, woven with the second half **backwards**. So: find the middle (§3), cut there and reverse the second half (§2), then merge the two halves by alternating, as in P3.

```go
// LeetCode provides ListNode
func reorderList(head *ListNode) {
	// 1. Middle: slow stops at the last node of the first half (fast starts one ahead).
	slow, fast := head, head.Next
	for fast != nil && fast.Next != nil {
		slow = slow.Next
		fast = fast.Next.Next
	}
	// 2. Cut after slow, and reverse the second half.
	second := reverse(slow.Next)
	slow.Next = nil
	// 3. Weave: one node from the first half, one from the second, and so on.
	first := head
	for second != nil { // the second half is never longer than the first
		firstNext, secondNext := first.Next, second.Next // save both before relinking
		first.Next = second
		second.Next = firstNext
		first, second = firstNext, secondNext
	}
}

// P1a, iterative.
func reverse(head *ListNode) *ListNode {
	var prev *ListNode
	for cur := head; cur != nil; {
		next := cur.Next
		cur.Next = prev
		prev = cur
		cur = next
	}
	return prev
}
```

**Complexity:** O(n) time, O(1) extra space.

**Trap:** Cut the first half with `slow.Next = nil`, or the last node keeps pointing into the second half and the result has a cycle. Save both `Next` pointers before relinking (habit 2). Test lengths 1, 2, 4 and 5.

</details>

<details><summary>Solution 8 · Sort List</summary>

**Idea.** Merge sort on the list itself. Split at the middle with fast/slow, sort each half with the same function (trust the contract, Ch 6), and merge the two sorted halves with P3. Splitting relinks nodes, so nothing is copied.

```go
// LeetCode provides ListNode
func sortList(head *ListNode) *ListNode {
	if head == nil || head.Next == nil { // 0 or 1 nodes: already sorted
		return head
	}
	// Split: slow stops at the end of the first half (fast starts one ahead).
	slow, fast := head, head.Next
	for fast != nil && fast.Next != nil {
		slow = slow.Next
		fast = fast.Next.Next
	}
	second := slow.Next
	slow.Next = nil                                        // cut, so the halves are separate lists
	return mergeTwoLists(sortList(head), sortList(second)) // trust the contract on each half
}

// P3, unchanged.
func mergeTwoLists(a *ListNode, b *ListNode) *ListNode {
	dummy := &ListNode{}
	tail := dummy
	for a != nil && b != nil {
		if b.Val < a.Val {
			tail.Next = b
			b = b.Next
		} else { // ties take a: stable
			tail.Next = a
			a = a.Next
		}
		tail = tail.Next
	}
	if a != nil {
		tail.Next = a
	} else {
		tail.Next = b
	}
	return dummy.Next
}
```

**Complexity:** O(n log n) time, O(log n) recursion stack.

**Trap:** Start `fast` at `head.Next`. If it starts at `head`, a two-node list splits into 2 + 0 nodes and the recursion never ends. Cut with `slow.Next = nil` before recursing. Test the empty list and two nodes.

</details>

<details><summary>Solution Stretch 1 · Reverse Linked List II</summary>

**Idea.** Walk to the node just before position `left` (a dummy makes this work for `left = 1`). Reverse exactly `right − left + 1` nodes with P1a. Afterwards `prev` is the segment's new first node and `cur` is the node after it, so two assignments reconnect both ends.

```go
// LeetCode provides ListNode
func reverseBetween(head *ListNode, left int, right int) *ListNode {
	dummy := &ListNode{Next: head} // left may be 1: the head changes
	before := dummy                // the node just before position left
	for i := 1; i < left; i++ {
		before = before.Next
	}
	var prev *ListNode
	cur := before.Next
	for i := left; i <= right; i++ { // reverse right - left + 1 nodes (P1a)
		next := cur.Next
		cur.Next = prev
		prev = cur
		cur = next
	}
	// Now prev = the segment's new first node, cur = the node after the segment.
	before.Next.Next = cur // the old first node is now last: link it to the rest
	before.Next = prev     // and link the node before the segment to the new first
	return dummy.Next
}
```

**Complexity:** O(n) time, O(1) space.

**Trap:** The order of the last two lines matters: `before.next` still points at the old first node, so link it onward to `cur` **before** you overwrite `before.next`. Test `left = 1` (the head changes) and `left = right` (nothing changes).

</details>

<details><summary>Solution Stretch 2 · Flatten a Multilevel Doubly Linked List</summary>

**Idea.** Walk the list. When a node has a child, save its `Next` on a stack and splice the child list in right after it. When a child list ends (`Next == nil`) and something is saved, pop it and link it on. The stack makes the deepest level reconnect first, which is the depth-first order the problem wants.

```go
// LeetCode provides Node (Val, Prev, Next, Child)
func flatten(root *Node) *Node {
	pending := []*Node{} // where to continue after each child list ends
	for cur := root; cur != nil; cur = cur.Next {
		if cur.Child != nil {
			if cur.Next != nil {
				pending = append(pending, cur.Next) // come back here later
			}
			cur.Next = cur.Child // splice the child list in after cur
			cur.Child.Prev = cur
			cur.Child = nil // the result must have no child links
		} else if cur.Next == nil && len(pending) > 0 {
			resume := pending[len(pending)-1] // end of a child list: reconnect the saved part
			pending = pending[:len(pending)-1]
			cur.Next = resume
			resume.Prev = cur
		}
	}
	return root
}
```

**Complexity:** O(n) time, O(depth) space for the stack.

**Trap:** Three links per splice: `cur.Next`, `Child.Prev` and `cur.Child = nil`. Forgetting the last one is a wrong answer, because the result may not keep any child links. A node with a child but no `Next` saves nothing. Test the sample `[1,2,3,4,5,6,null,null,null,7,8,9,10,null,null,11,12]` → `[1,2,3,7,8,11,12,9,10,4,5,6]`.

</details>

---

## 11. Self-test

<details><summary>1. Why does a dummy node simplify insertions and deletions?</summary>

Every real node, including the first, then has a predecessor, so changing the head is the same code as changing any other node.
</details>

<details><summary>2. In Floyd's algorithm, why must the two pointers meet if there's a cycle?</summary>

Once both are in the cycle, `fast` gains exactly one node on `slow` per step, so the gap between them drops by one each step and reaches zero within one lap.
</details>

<details><summary>3. Derive why resetting one pointer to the head finds the cycle's entry.</summary>

When they meet, `slow` has walked `a + b` and `fast` `2(a + b)`. The difference `a + b` is a multiple of the cycle length c, so `a = kc − b`. Walking `a` steps from the meeting point reaches the entry, and so does walking `a` steps from the head.
</details>

<details><summary>4. Why might recursive list reversal crash where the iterative one doesn't?</summary>

It makes one nested call per node, so it needs O(n) stack depth. Java's default stack overflows somewhere around 10⁴–10⁵ frames, and Python stops at 1000. Go's stack grows up to 1 GB, so there it only costs extra memory.
</details>

<details><summary>5. In the weaving clone, what does `cur.random.next` refer to after step 1?</summary>

The copy of `cur.random`, because every original node's copy sits immediately after it.
</details>

---

## 12. Exit gate

Move on when you can:

* build `MyLinkedList` with a dummy node from a blank file;
* write iterative reversal, k-group reversal and Merge Two Sorted Lists, each in under 8 minutes, passing the empty, one-node and two-node cases first time;
* prove Floyd's entry-finding step from the `a`, `b`, `c` picture;
* write the weaving copy and explain each of its three phases;
* solve 7 of the 8 practice problems.
