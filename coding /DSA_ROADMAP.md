# DSA Coding Roadmap for Senior Product-Company Interviews

This roadmap is a pattern-first practice sequence for experienced engineers targeting senior software engineering interviews at top-paying product companies (including roles advertised at 75 LPA+). Compensation varies by company, level, location, and offer structure; completing this list is preparation, not a guarantee of an interview or offer.

Work through **Easy → Medium → Hard**. Learn to recognize the pattern, explain the invariant or state, implement a clean solution, and analyze time and space complexity. For each problem, first attempt it without hints; revisit missed problems after a few days and again after a week. Move to the next level when you can solve most problems in a pattern reliably and explain your choices.

The scope here is **DSA coding patterns only**: no system design, behavioral interview preparation, language tutorials, or compensation advice. Problem numbers and titles refer to LeetCode.

## Level 1 — Easy: Build pattern fluency

### Arrays and hash maps

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 1 | Two Sum | Use a hash map to find a complement in one pass. |
| 217 | Contains Duplicate | Detect repeated values with a set. |
| 242 | Valid Anagram | Compare character frequencies. |
| 169 | Majority Element | Track a frequent candidate in a single pass. |
| 349 | Intersection of Two Arrays | Find unique common values using sets. |

### Two pointers

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 125 | Valid Palindrome | Compare inward while skipping non-alphanumeric characters. |
| 283 | Move Zeroes | Compact nonzero values in place while preserving order. |
| 344 | Reverse String | Swap characters from both ends in place. |
| 26 | Remove Duplicates from Sorted Array | Keep one copy of each value with read/write pointers. |
| 392 | Is Subsequence | Match a shorter sequence while scanning the longer one. |

### Prefix sums and running state

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 1480 | Running Sum of 1d Array | Accumulate prefix totals in one pass. |
| 724 | Find Pivot Index | Compare left and right sums at each position. |
| 303 | Range Sum Query - Immutable | Answer range-sum queries from a prefix-sum array. |
| 1732 | Find the Highest Altitude | Track the maximum cumulative change. |
| 1991 | Find the Middle Index in Array | Locate an index whose left and right sums match. |

### Stack and queue basics

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 20 | Valid Parentheses | Match opening and closing brackets with a stack. |
| 682 | Baseball Game | Maintain undoable scores with a stack. |
| 1047 | Remove All Adjacent Duplicates In String | Remove newly adjacent equal characters with a stack. |
| 844 | Backspace String Compare | Compare strings after applying backspaces. |
| 232 | Implement Queue using Stacks | Implement FIFO behavior using two stacks. |

### Binary search basics

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 704 | Binary Search | Find a target in a sorted array. |
| 35 | Search Insert Position | Find the lower-bound insertion point. |
| 278 | First Bad Version | Find the first true value in a monotonic predicate. |
| 69 | Sqrt(x) | Search for the integer square root without multiplication overflow. |
| 367 | Valid Perfect Square | Determine whether an integer square root exists. |

### Linked-list basics

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 21 | Merge Two Sorted Lists | Merge sorted nodes with a dummy head. |
| 141 | Linked List Cycle | Detect a cycle with slow and fast pointers. |
| 206 | Reverse Linked List | Reverse links iteratively. |
| 876 | Middle of the Linked List | Find the midpoint with fast and slow pointers. |
| 234 | Palindrome Linked List | Compare the two halves of a list. |

### Tree traversal basics

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 104 | Maximum Depth of Binary Tree | Compute tree height with DFS. |
| 100 | Same Tree | Compare corresponding nodes recursively. |
| 226 | Invert Binary Tree | Swap left and right subtrees recursively. |
| 101 | Symmetric Tree | Compare mirrored subtrees. |
| 112 | Path Sum | Search root-to-leaf paths for a target total. |

### Graph fundamentals

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 733 | Flood Fill | Traverse and recolor all connected cells from a starting point. |
| 1971 | Find if Path Exists in Graph | Determine whether two vertices are connected. |
| 997 | Find the Town Judge | Identify a vertex with the required in-degree and out-degree. |
| 1791 | Find Center of Star Graph | Find the shared center vertex from two edges. |
| 463 | Island Perimeter | Count exposed boundaries while scanning a grid. |

### Sorting and greedy basics

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 455 | Assign Cookies | Match sorted resources to sorted needs greedily. |
| 561 | Array Partition | Sort values to maximize the sum of pair minima. |
| 976 | Largest Perimeter Triangle | Find the largest valid triangle from sorted sides. |
| 506 | Relative Ranks | Rank scores while retaining original indices. |
| 1710 | Maximum Units on a Truck | Take box types in descending unit value. |

### Bit manipulation basics

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 136 | Single Number | Find the unpaired value using XOR. |
| 191 | Number of 1 Bits | Count set bits in an integer. |
| 190 | Reverse Bits | Reverse the bit order of a 32-bit value. |
| 338 | Counting Bits | Build bit counts for all values up to n. |
| 268 | Missing Number | Find the absent value using arithmetic or XOR. |

## Level 2 — Medium: Apply patterns under interview constraints

### Hashing, frequency maps, and grouping

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 49 | Group Anagrams | Group strings by a normalized character signature. |
| 347 | Top K Frequent Elements | Count values and select the most frequent. |
| 560 | Subarray Sum Equals K | Count prefix-sum pairs using a frequency map. |
| 451 | Sort Characters By Frequency | Sort or bucket characters by occurrence count. |
| 187 | Repeated DNA Sequences | Find repeated fixed-length sequences efficiently. |

### Two pointers and sorted-array scans

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 15 | 3Sum | Sort, fix one value, then scan with two pointers. |
| 11 | Container With Most Water | Discard the shorter boundary while maximizing area. |
| 16 | 3Sum Closest | Move pointers according to the current sum. |
| 18 | 4Sum | Reduce k-sum with sorting, pruning, and two pointers. |
| 75 | Sort Colors | Partition three values in one pass. |

### Sliding window

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 3 | Longest Substring Without Repeating Characters | Maintain a valid window with unique characters. |
| 424 | Longest Repeating Character Replacement | Track the most frequent character in a replaceable window. |
| 567 | Permutation in String | Check fixed-window character-count equality. |
| 438 | Find All Anagrams in a String | Slide a frequency-count window across a string. |
| 209 | Minimum Size Subarray Sum | Shrink a positive-number window when its sum is sufficient. |

### Binary search variations and answer-space search

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 33 | Search in Rotated Sorted Array | Identify the sorted half before choosing a search direction. |
| 153 | Find Minimum in Rotated Sorted Array | Locate the rotation boundary in logarithmic time. |
| 74 | Search a 2D Matrix | Treat a row-sorted matrix as one sorted array. |
| 875 | Koko Eating Bananas | Binary-search the minimum feasible eating speed. |
| 1011 | Capacity To Ship Packages Within D Days | Binary-search the minimum capacity that meets a deadline. |

### Monotonic stack

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 739 | Daily Temperatures | Find the next warmer day using a decreasing stack. |
| 503 | Next Greater Element II | Handle circular next-greater queries with a stack. |
| 901 | Online Stock Span | Maintain compressed previous prices in a monotonic stack. |
| 853 | Car Fleet | Sort by position and compare arrival times. |
| 316 | Remove Duplicate Letters | Build the smallest unique-character subsequence greedily. |

### Linked-list transformations

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 2 | Add Two Numbers | Add reversed digit lists while carrying between nodes. |
| 19 | Remove Nth Node From End of List | Use a fixed gap between two pointers. |
| 143 | Reorder List | Split, reverse, and interleave list halves. |
| 138 | Copy List with Random Pointer | Deep-copy nodes while preserving random references. |
| 148 | Sort List | Sort a linked list with merge sort. |

### Tree DFS, BFS, and BST properties

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 102 | Binary Tree Level Order Traversal | Traverse nodes level by level with a queue. |
| 199 | Binary Tree Right Side View | Record the last node at each level. |
| 98 | Validate Binary Search Tree | Enforce value bounds throughout the tree. |
| 230 | Kth Smallest Element in a BST | Use inorder traversal to find an ordered rank. |
| 236 | Lowest Common Ancestor of a Binary Tree | Combine recursive search results from both subtrees. |

### Graph traversal and connected components

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 200 | Number of Islands | Count connected grid components with DFS or BFS. |
| 994 | Rotting Oranges | Run multi-source BFS over a grid. |
| 133 | Clone Graph | Copy a graph while tracking visited nodes. |
| 547 | Number of Provinces | Count connected components in an adjacency matrix. |
| 2101 | Detonate the Maximum Bombs | Build reachability and search from each starting node. |

### Trie and prefix search

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 208 | Implement Trie (Prefix Tree) | Support word insertion and prefix lookup with trie nodes. |
| 211 | Design Add and Search Words Data Structure | Search trie paths with wildcard characters. |
| 677 | Map Sum Pairs | Store values in a trie and sum values by prefix. |
| 648 | Replace Words | Replace words with their shortest matching dictionary root. |
| 1268 | Search Suggestions System | Return lexicographically ordered suggestions for each prefix. |

### Shortest paths: introductory algorithms

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 743 | Network Delay Time | Apply Dijkstra's algorithm to nonnegative edge weights. |
| 787 | Cheapest Flights Within K Stops | Track minimum costs with a bounded number of edges. |
| 1334 | Find the City With the Smallest Number of Neighbors at a Threshold Distance | Compare each city's reachable nodes within a distance limit. |
| 1514 | Path with Maximum Probability | Find the most-probable path with a max-priority queue. |
| 1631 | Path With Minimum Effort | Minimize the maximum edge cost along a grid path. |

### Topological sorting and dependency graphs

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 207 | Course Schedule | Detect a cycle in a directed graph. |
| 210 | Course Schedule II | Return a valid topological ordering. |
| 802 | Find Eventual Safe States | Identify nodes that cannot reach a cycle. |
| 310 | Minimum Height Trees | Trim leaves until the tree's center remains. |
| 2115 | Find All Possible Recipes from Given Supplies | Resolve dependencies as prerequisites become available. |

### Heaps and priority queues

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 215 | Kth Largest Element in an Array | Select an order statistic with a heap or quickselect. |
| 973 | K Closest Points to Origin | Keep the closest points with a bounded heap. |
| 621 | Task Scheduler | Schedule tasks using frequencies and cooldown constraints. |
| 767 | Reorganize String | Greedily avoid adjacent equal characters with a max-heap. |
| 1845 | Seat Reservation Manager | Support smallest-available-seat allocation and release. |

### Backtracking

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 39 | Combination Sum | Explore reusable candidates while pruning by remaining sum. |
| 46 | Permutations | Generate arrangements by choosing unused values. |
| 78 | Subsets | Enumerate include-or-exclude choices for each value. |
| 17 | Letter Combinations of a Phone Number | Build combinations by branching on each digit's letters. |
| 79 | Word Search | Search a grid while marking the current path. |

### Intervals

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 56 | Merge Intervals | Sort and combine overlapping ranges. |
| 57 | Insert Interval | Insert a range and merge only affected intervals. |
| 435 | Non-overlapping Intervals | Remove the fewest intervals using an earliest-finish greedy choice. |
| 986 | Interval List Intersections | Advance through two sorted interval lists. |
| 452 | Minimum Number of Arrows to Burst Balloons | Greedily cover overlapping intervals with arrows. |

### Dynamic programming: one-dimensional and sequence

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 198 | House Robber | Choose or skip each position with rolling state. |
| 213 | House Robber II | Split the circular case into two linear cases. |
| 322 | Coin Change | Minimize the number of coins for each amount. |
| 300 | Longest Increasing Subsequence | Track subsequence tails with binary search. |
| 139 | Word Break | Determine whether prefixes can be segmented into dictionary words. |

### Dynamic programming: grids and two sequences

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 62 | Unique Paths | Count paths by combining top and left states. |
| 1143 | Longest Common Subsequence | Compare prefixes of two sequences with a 2D recurrence. |
| 64 | Minimum Path Sum | Minimize accumulated cost across a grid. |
| 221 | Maximal Square | Find the largest all-one square using neighboring states. |
| 416 | Partition Equal Subset Sum | Reduce equal partition to a 0/1 subset-sum decision. |

### Greedy choice and reachability

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 55 | Jump Game | Track the farthest reachable index. |
| 45 | Jump Game II | Expand reachable ranges to minimize jumps. |
| 134 | Gas Station | Find a feasible circular start using cumulative balance. |
| 763 | Partition Labels | Partition a string using each character's last occurrence. |
| 1024 | Video Stitching | Greedily extend coverage with the fewest clips. |

## Level 3 — Hard: Advanced combinations and optimization

### Advanced sliding window and frequency tracking

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 76 | Minimum Window Substring | Find the smallest window covering required character counts. |
| 239 | Sliding Window Maximum | Maintain candidate maxima in a deque. |
| 30 | Substring with Concatenation of All Words | Check aligned windows against a word-frequency map. |
| 480 | Sliding Window Median | Maintain the median as values enter and leave a window. |
| 992 | Subarrays with K Different Integers | Count exact-k windows using a difference of at-most counts. |

### Monotonic stack and range contributions

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 84 | Largest Rectangle in Histogram | Find each bar's maximal span with a monotonic stack. |
| 85 | Maximal Rectangle | Reduce each matrix row to a histogram problem. |
| 42 | Trapping Rain Water | Accumulate trapped water from boundary heights. |
| 321 | Create Maximum Number | Combine monotonic subsequence selection across two arrays. |
| 1944 | Number of Visible People in a Queue | Count visible people using a decreasing stack. |

### Advanced binary search and partitioning

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 4 | Median of Two Sorted Arrays | Partition two sorted arrays in logarithmic time. |
| 154 | Find Minimum in Rotated Sorted Array II | Handle duplicate values while finding the rotation boundary. |
| 410 | Split Array Largest Sum | Binary-search the smallest feasible maximum partition sum. |
| 719 | Find K-th Smallest Pair Distance | Binary-search a distance and count qualifying pairs. |
| 878 | Nth Magical Number | Count multiples with inclusion-exclusion during answer search. |

### Advanced data structures and design

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 460 | LFU Cache | Track frequency buckets and recency to evict in constant time. |
| 432 | All O\`one Data Structure | Maintain keys by count with constant-time updates and extrema. |
| 295 | Find Median from Data Stream | Balance two heaps to maintain a running median. |
| 1206 | Design Skiplist | Implement ordered search, insertion, and deletion with skip levels. |
| 895 | Maximum Frequency Stack | Pop the most frequent value while preserving recency for ties. |

### Shortest paths and weighted graph search

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 882 | Reachable Nodes In Subdivided Graph | Combine shortest paths with partially traversable edges. |
| 407 | Trapping Rain Water II | Expand inward from the boundary using a min-heap. |
| 1368 | Minimum Cost to Make at Least One Valid Path in a Grid | Find the minimum edge-change cost with 0-1 BFS. |
| 1928 | Minimum Cost to Reach Destination in Time | Optimize travel cost under a time constraint. |
| 2577 | Minimum Time to Visit a Cell In a Grid | Find the earliest feasible arrival time in a time-constrained grid. |

### Union-find and minimum spanning trees

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 1584 | Min Cost to Connect All Points | Build a minimum spanning tree over a complete graph. |
| 1489 | Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree | Re-run Kruskal's algorithm to classify edges. |
| 1579 | Remove Max Number of Edges to Keep Graph Fully Traversable | Share edges across two connectivity structures. |
| 1697 | Checking Existence of Edge Length Limited Paths | Sort queries and edges to answer connectivity thresholds. |
| 1202 | Smallest String With Swaps | Group swappable indices and sort values within components. |

### Advanced graph traversal and connectivity

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 1192 | Critical Connections in a Network | Find bridges with discovery times and low-link values. |
| 332 | Reconstruct Itinerary | Build an Eulerian path while respecting lexical order. |
| 685 | Redundant Connection II | Handle a directed tree with one extra edge. |
| 924 | Minimize Malware Spread | Compare connected-component impact when removing a source. |
| 269 | Alien Dictionary | Infer character order and detect invalid or cyclic constraints. |

### Dynamic programming: strings and interval states

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 72 | Edit Distance | Minimize insertions, deletions, and replacements between prefixes. |
| 115 | Distinct Subsequences | Count ways one string appears as a subsequence of another. |
| 312 | Burst Balloons | Choose the last balloon in each interval subproblem. |
| 10 | Regular Expression Matching | Match strings with `.` and `*` using DP states. |
| 44 | Wildcard Matching | Match `?` and `*` patterns using dynamic programming. |

### Dynamic programming: state machines and advanced optimization

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 123 | Best Time to Buy and Sell Stock III | Optimize at most two transactions with transaction states. |
| 188 | Best Time to Buy and Sell Stock IV | Generalize transaction-state DP to at most k trades. |
| 546 | Remove Boxes | Optimize interval DP with a carried count of matching boxes. |
| 664 | Strange Printer | Minimize turns with interval DP over matching characters. |
| 887 | Super Egg Drop | Minimize worst-case drops across floors and eggs. |

### Bitmask and subset dynamic programming

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 847 | Shortest Path Visiting All Nodes | Search graph states represented by node and visited-node mask. |
| 943 | Find the Shortest Superstring | Combine overlap costs with subset DP. |
| 1125 | Smallest Sufficient Team | Cover required skills with a minimum-size bitmask DP. |
| 1349 | Maximum Students Taking Exam | Optimize compatible seating row by row with bitmasks. |
| 1799 | Maximize Score After N Operations | Pair values recursively while memoizing the used-index mask. |

### Advanced backtracking and constraint search

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 51 | N-Queens | Place queens while tracking occupied columns and diagonals. |
| 37 | Sudoku Solver | Search valid assignments with constraint checks and backtracking. |
| 126 | Word Ladder II | Find every shortest transformation sequence. |
| 140 | Word Break II | Enumerate valid sentences with memoized suffix states. |
| 282 | Expression Add Operators | Insert operators while tracking precedence and running value. |

### Advanced tree algorithms

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 124 | Binary Tree Maximum Path Sum | Combine the best downward paths through each node. |
| 297 | Serialize and Deserialize Binary Tree | Encode and reconstruct a tree with an unambiguous traversal format. |
| 968 | Binary Tree Cameras | Place cameras optimally by tracking subtree coverage states. |
| 834 | Sum of Distances in Tree | Use rerooting DP to compute all nodes' distance totals. |
| 1373 | Maximum Sum BST in Binary Tree | Aggregate BST validity, bounds, and sum bottom-up. |

### Divide and conquer with counting

| LeetCode # | Problem | Practice focus |
|---:|---|---|
| 23 | Merge k Sorted Lists | Merge sorted lists efficiently with divide and conquer or a heap. |
| 315 | Count of Smaller Numbers After Self | Count smaller right-side values with merge sort or a tree structure. |
| 327 | Count of Range Sum | Count prefix-sum pairs in a bounded range using merge sort. |
| 493 | Reverse Pairs | Count qualifying cross-half pairs during merge sort. |
| 1649 | Create Sorted Array through Instructions | Maintain rank counts to compute insertion costs efficiently. |

## Suggested completion sequence

Finish every Easy pattern before moving on; then complete Medium patterns in the order shown, followed by Hard. Keep a log of the pattern, the key invariant/state, complexity, and the reason for any failed attempt. Re-solve missed problems from a blank editor rather than memorizing code. In mock interview practice, state assumptions, discuss brute force before optimization, and explain correctness and complexity while coding.
