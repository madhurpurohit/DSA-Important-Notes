# 📘 How to Determine Time & Space Complexity Based on Input Size

> A practical guide to the "10⁸ Rule" — how to instantly identify the expected algorithm and complexity from the input constraints, plus a complete worst-to-best complexity ranking.

---

## 📑 Table of Contents

- [Q1: How can you determine the expected Time Complexity just from the input size?](#q1-how-can-you-determine-the-expected-time-complexity-just-from-the-input-size)
  - [The Science Behind It: "The 10⁸ Rule"](#the-science-behind-it-the-108-rule)
  - [Constraint to Time Complexity Mapping Table](#constraint-to-time-complexity-mapping-table)
- [Q2: How do you determine Space Complexity from the constraints?](#q2-how-do-you-determine-space-complexity-from-the-constraints)
- [Q3: Does this rule work 100% of the time?](#q3-does-this-rule-work-100-of-the-time)
- [Q4: What is the complete ranking of Time Complexities from worst to best?](#q4-what-is-the-complete-ranking-of-time-complexities-from-worst-to-best)

---

## Q1: How can you determine the expected Time Complexity just from the input size?

**Answer:**

In Competitive Programming (CP) and DSA, there is a very famous and powerful "cheat code" that experienced coders always use. After reading a problem, the very first thing to look at is the **constraints**, because they directly tell you which type of solution to think about.

Behind this lies a simple logic known as **"The 10⁸ Rule."**

---

### The Science Behind It: "The 10⁸ Rule"

Any modern online judge (such as LeetCode, GeeksforGeeks, or Codeforces) can execute approximately **10⁸ (100 million) basic operations** within 1 second in C++ or Java.

If a problem's Time Limit is 1 second, then your worst-case Time Complexity should be such that substituting the input value $N$ into it yields a result that is less than or around 10⁸.

---

### Constraint to Time Complexity Mapping Table

Here is a detailed table that works perfectly in practically 95% of all questions:

| Input Size (Constraints) | Target Time Complexity | Expected Algorithm / Approach |
| --- | --- | --- |
| $N \le 10 \text{ to } 12$ | $O(N!)$, $O(N^6)$ | Backtracking, Generating all Permutations (e.g., N-Queens, TSP). |
| $N \le 15 \text{ to } 20$ | $O(2^N)$, $O(2^N \cdot N)$ | Recursion, Subsets, Bitmasking DP. |
| $N \le 100$ | $O(N^4)$, $O(N^3)$ | 3D/4D Dynamic Programming, Floyd-Warshall (All-Pairs Shortest Path). |
| $N \le 1000$ | $O(N^2)$ | Nested Loops, 2D Array Traversal, 2D DP. |
| $N \le 10^4 \text{ to } 10^5$ | $O(N \sqrt{N})$ | **Square Root Decomposition**, Mo's Algorithm (Offline query processing). |
| $N \le 10^5$ | $O(N \log N)$ | Sorting, Divide & Conquer (Merge/Quick Sort), Binary Search, Sets/Maps. |
| $N, M \le 10^5$ | $O(N \log M)$ or $O(M \log N)$ | Iterate over one array and perform Binary Search or use `lower_bound` on the other array. |
| $V, E \le 10^5$ | $O(V + E)$, $O(E \log V)$ | **Graph Algorithms:** BFS/DFS ($O(V+E)$), Dijkstra or Kruskal ($O(E \log V)$). Here, the input consists of Vertices and Edges. |
| $N, M \le 10^6 \text{ to } 10^7$ | $O(N)$, $O(N + M)$ | **Strictly Linear:** Traversing a 1D array/string, Sliding Window, Two Pointers (traversing two arrays/strings simultaneously), Hashing (Unordered Map). |
| $N \le 10^{9} \text{ to } 10^{12}$ | $O(\sqrt{N})$ | Find prime factors, check for divisors, or check for primality. |
| $N \ge 10^{14} \text{ to } 10^{18}$ | $O(\log N)$, $O(1)$ | Binary Search on Answer space, Mathematical formulas (e.g., sum of AP/GP), Bit Manipulation. |

---

## Q2: How do you determine Space Complexity from the constraints?

**Answer:**

The space limit is usually **256 MB**. Here is the mathematical breakdown:

- In C++, a single `int` is **4 bytes**.
- An array containing **10⁷ integers** will consume approximately **40 MB** of space.
- This means you can safely create a maximum-size `10⁷` 1D array (provided it is either globally declared or allocated on the heap).
- If N = 10⁵, you **cannot** allocate $O(N^2)$ space — i.e., a 100,000 × 100,000 2D matrix — because it will result in an **Out of Memory (MLE)** error. You would need to limit the matrix to at most 1000 × 1000.

---

## Q3: Does this rule work 100% of the time?

**Answer:**

The honest answer is: **No, this is not a 100% strict law — it is a ~95% accurate heuristic (rule of thumb).** There are occasional exceptions:

1. **Constant Factors:** If your algorithm is $O(N)$, but inside the loop you are performing heavy string manipulations or numerous `unordered_map` operations, it can still receive a **TLE (Time Limit Exceeded)** even when N = 10⁵.

2. **Compiler Optimizations:** At N = 10⁴, an $O(N^2)$ solution ideally results in 10⁸ operations, which should pass. However, if the operations are complex, strict judges may reject it and expect an $O(N \log N)$ solution instead.

3. **Language Difference:** C++ is very fast, so the rule above applies perfectly to it. Python is slower, which is why on strict platforms, the same logic written in Python can sometimes receive TLE even at N = 10⁵ if the constant factor is high.

> **Pro Tip:** This trick will save you a tremendous amount of time. The moment you see N = 10⁵, you should stop thinking about nested loops ($O(N^2)$) and instead focus directly on Binary Search or Two Pointers ($O(N \log N)$).

---

## Q4: What is the complete ranking of Time Complexities from worst to best?

**Answer:**

In CP and real-world problems, complexities involving multiple variables are quite common. Here is an important clarification before the ranking:

> **Fact Check:** In Big-O notation, we always consider only the **largest (dominant) term** and ignore the smaller terms. Therefore, $O(N + \log N)$ is mathematically and practically treated as simply $O(N)$. This is because when $N$ is very large (e.g., 1 million), the value of $\log N$ (approximately 20) becomes negligible in comparison.
>
> However, $O(N + M)$ is a completely valid and distinct time complexity, because $N$ and $M$ are two **separate and independent** inputs (such as two arrays of different sizes, or vertices and edges in a graph).

---

### Worst to Best Time Complexity Ranking

- **$O(N!)$ (Factorial) — Worst:** Traveling Salesman Problem (Brute Force) or generating all permutations. Systems start to hang beyond $N = 11$.

- **$O(2^N)$ (Exponential):** Recursion where each step creates two branches (e.g., Fibonacci without DP).

- **$O(N^3)$ (Cubic):** Three nested loops (e.g., Matrix Multiplication). Only passes for constraints up to $N \le 100$.

- **$O(N^2)$ (Quadratic):** Two nested loops (e.g., Bubble Sort or Insertion Sort). Passes for constraints up to $N \le 10^4$.

- **$O(N \log N)$ (Linearithmic):** Merge Sort, Heap Sort, or applying Binary Search after sorting. This is the most commonly expected TC for $N = 10^5$ constraints.

- **$O(N \log M)$ / $O(M \log N)$:** When you iterate over one array and apply Binary Search on another array of a different size.

- **$O(N + M)$ (Multi-variable Linear):** When you traverse two separate arrays or strings once each. The most common example in graphs is BFS/DFS, where the Time Complexity is $O(V + E)$ (Vertices + Edges). This is very important, as sliding window problems, string matching, and graph algorithms are incomplete without it.

- **$O(N)$ (Linear):** Traversing the entire array once from start to end. (Note: $O(N + \log N)$ effectively falls into this category.)

- **$O(\sqrt{N})$ (Square Root):** Checking whether a number is prime or finding all factors of a number.

- **$O(\log N)$ (Logarithmic):** Binary Search. The search space is strictly halved at every step.

- **$O(1)$ (Constant) — Best:** Accessing an element by index in an array (e.g., `arr[5]`) or applying a direct mathematical formula (e.g., sum of first N natural numbers: $N(N+1)/2$). Whether the input is 10 or 100 million, the time taken remains the same.

---
