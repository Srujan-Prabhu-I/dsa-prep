# DSA Handbook in Go

Data structures, algorithms and interview problem solving in Go, from the basics to advanced topics. 40 chapters plus a warm-up.

Put together with the help of AI tools, as my own study material.

---

## 📌 Philosophy: Derivation over Memorization

Most DSA resources show you an algorithm and ask you to practice variations. This handbook takes the opposite approach: **every single algorithm is derived from first principles**:
1. **Attempt First:** Experience the friction of the problem directly.
2. **Brute Force Baseline:** Write down the naive solution and compute its exact search space.
3. **Bottleneck Isolation:** Locate the exact step that wastes time or repeats work.
4. **Key Structural Invariant & Proof:** Mathematically prove why the optimal insight works (exchange argument, stays-ahead, induction, dominance).
5. **Algorithm & Go Implementation:** Idiomatic, clean Go code with strict overflow reasoning.
6. **Where It Breaks:** Counterexamples, false friends, and edge cases where naive adaptations fail.
7. **Recognition & Traps:** Systematic signals to recognize the pattern in unfamiliar interview problems.
8. **Practice with Progressive Nudges:** Practice problems from LeetCode and CSES with hidden hints, explanations, and edge cases.

---

## 🗺️ Curriculum Overview

The handbook is divided into **40 chapters**, plus a **Warm-Up**, **6 Mixed Practice Sets** and four appendices:

* **Part 0 — Foundations**
  * [00: Curriculum Map](00_curriculum.md) | [Problem Plan](00_problem_plan.md)
  * [01: Introduction: Data Structures, Algorithms and ADTs](01_introduction.md)
  * [02: Complexity](02_complexity.md)
  * [03: Go for DSA: Essentials and Traps](03_go_for_dsa.md)
  * [04: Go Collections for DSA](04_go_collections.md)
  * [Warm-Up: The Basic Programs Behind Every Solution](04b_basic_programs.md) (do this before Ch 5)

* **Part I — Building Blocks: Arrays & Strings, Recursion**
  * [05: Arrays, Strings & Implementation](05_arrays_strings_implementation.md)
  * [06: Recursion & Backtracking](06_recursion_and_backtracking.md)

* **Part II — Linear Structures & Pointers**
  * [07: Hashing: Remembering the Past](07_hashing.md)
  * [08: Prefix Sums & Prefix-State Counting](08_prefix_sums.md)
  * [09: Sorting: Order as Leverage](09_sorting.md)
  * [10: Binary Search: Monotonicity](10_binary_search.md)
  * [11: Two Pointers & Sliding Windows](11_two_pointers_and_windows.md)
  * [12: Stacks, Queues & Monotonic Sequences](12_stacks_queues_dominance.md)
  * [13: Linked Lists: In-Place Pointer Surgery](13_linked_lists.md)
  * [14: Intervals & Sweep-Line](14_intervals_and_sweep.md)
  * [15: Heaps & Priority Queues](15_heaps_and_ordered_sets.md)
  * [16: Designing Custom Data Structures](16_designing_data_structures.md)
  * [17: Bit Manipulation: The Hidden Register](17_bit_manipulation.md)
  * [18: Mathematics & Number Theory for DSA](18_math.md)

* **Part III — Trees & Graphs**
  * [19: Binary Trees: Recursive Decomposition](19_binary_trees.md)
  * [20: BSTs, Tries & Ordered Traversal](20_bsts_and_tries.md)
  * [21: Graphs I: BFS, DFS & Cycles](21_graphs_bfs_dfs.md)
  * [22: Graphs II: DAGs & Topological Order](22_dags_topological_order.md)
  * [23: Shortest Paths: Dijkstra & Bellman-Ford](23_shortest_paths.md)
  * [24: Disjoint Set Union (DSU) & Minimum Spanning Trees](24_union_find_mst.md)
  * [25: Advanced Graph Connectivity & Eulerian Paths](25_connectivity_euler.md)

* **Part IV — Greedy & Dynamic Programming Mastery**
  * [26: The Greedy Paradigm](26_greedy.md)
  * [27: Dynamic Programming I: The Core Method](27_dp1_method.md)
  * [28: Dynamic Programming II: Grids, Knapsacks & Counting](28_dp2_grids_knapsack_counting.md)
  * [29: Dynamic Programming III: Subsequences & Strings](29_dp3_sequences_strings.md)
  * [30: Dynamic Programming IV: Intervals & State Machines](30_dp4_intervals_state_machines.md)
  * [31: Dynamic Programming V: Trees & DAGs](31_dp5_trees_dags_rerooting.md)
  * [32: Dynamic Programming VI: Bitmasks & Digits](32_dp6_bitmask_digit.md)
  * [33: Dynamic Programming VII: State Optimizations](33_dp7_faster_transitions.md)

* **Part V — Advanced Range Queries & String Algorithms**
  * [34: Range Queries: Segment Trees & Fenwick Trees](34_range_queries.md)
  * [35: String Algorithms: KMP, Z-Algorithm & Rolling Hashes](35_string_algorithms.md)
  * [36: Advanced Tree Techniques: LCA & Binary Lifting](36_tree_techniques.md)
  * [37: Synthesis & Problem Solving Taxonomy](37_synthesis_and_out_of_scope.md)

* **Part VI — Placement & Interview Playbooks**
  * [38: The Recognition Map](38_recognition_map.md)
  * [39: The OA Playbook: Conquering Filtering Rounds](39_oa_playbook.md)
  * [40: The Interview Playbook: Live Whiteboarding & Communication](40_interview_playbook.md)

* **Mixed Sets & Reference**
  * [Mixed Set 2](16b_mixed_set_2.md) | [Mixed Set 3](18b_mixed_set_3.md) | [Mixed Set 4](20b_mixed_set_4.md) | [Mixed Set 5](25b_mixed_set_5.md) | [Mixed Set 6](33b_mixed_set_6.md) | [Mixed Set 7](37b_mixed_set_7.md)
  * [Appendix A: Production Ready Go Templates](appendix_a_templates.md)
  * [Appendix B: Practice Log](appendix_b_practice_log.md)
  * [Appendix C: The Problem-Solving Method](appendix_c_problem_solving_method.md) (read after Ch 16, before Mixed Set II)
  * [Appendix D: Proving and Breaking Ideas](appendix_d_proofs_and_counterexamples.md) (read before Ch 26)

---

## ⚡ Direct Problem Links
Every worked example, practice problem, self-test, and mixed set includes direct clickable links to **LeetCode**, **CSES**, and **Codeforces** (1,378 verified problem mappings).

## Related

- [Go Handbook](https://github.com/Srujan-Prabhu-I/go-prep)
- [Backend Engineering Handbook](https://github.com/Srujan-Prabhu-I/backend-prep)
