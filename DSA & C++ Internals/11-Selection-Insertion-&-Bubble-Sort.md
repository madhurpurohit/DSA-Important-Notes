# 📘 Difference Between Selection, Insertion, and Bubble Sort

> A comprehensive comparison of three fundamental sorting algorithms — their core logic, complexity analysis, and when to use each one.

- Working of Selection Sort

![Working of Selection Sort](./Images/Selection-Sort.png)

- Working of Bubble Sort

![Working of Bubble Sort](./Images/Bubble-Sort.png)

- Working of Insertion Sort

![Working of Insertion Sort](./Images/Insertion-Sort.png)

---

## 📑 Table of Contents

- [Q1: How do Selection Sort, Bubble Sort, and Insertion Sort work?](#q1-how-do-selection-sort-bubble-sort-and-insertion-sort-work)
- [Q2: What is the Time & Space Complexity of each?](#q2-what-is-the-time--space-complexity-of-each)
- [Q3: When should you use each algorithm?](#q3-when-should-you-use-each-algorithm)
- [Q4: In specific situations, which one is the best choice?](#q4-in-specific-situations-which-one-is-the-best-choice)

---

## Q1: How do Selection Sort, Bubble Sort, and Insertion Sort work?

**Answer:**

| Feature               | Selection Sort                                                                                                              | Bubble Sort                                                                                                                                                | Insertion Sort                                                                                                                                                |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Real-life Analogy** | Finding the shortest person among a group and placing them at the front of the line.                                        | Standing in a line and comparing yourself with your neighbor — if they are shorter than you, you swap places with them.                                    | Sorting playing cards in your hand. You pick up one card and insert it at its correct position among the already-sorted cards.                                |
| **Core Idea**         | Scan the entire unsorted portion of the array, **find the minimum element**, and swap it to the front (the sorted portion). | Repeatedly **compare adjacent (neighboring) elements**. If they are out of order, swap them. After each pass, the largest element "bubbles up" to the end. | Traverse the array from left to right. At each step, pick up an element and **insert it at the correct position** within the sorted portion on its left side. |

---

## Q2: What is the Time & Space Complexity of each?

**Answer:**

These algorithms are basic, but their performance varies across different situations:

| Complexity                | Selection Sort                                                             | Bubble Sort                          | Insertion Sort                         |
| ------------------------- | -------------------------------------------------------------------------- | ------------------------------------ | -------------------------------------- |
| **Best Case TC**          | O(N²)                                                                      | O(N) _(if optimized)_                | O(N)                                   |
| **Average/Worst Case**    | O(N²)                                                                      | O(N²)                                | O(N²)                                  |
| **Space Complexity**      | O(1)                                                                       | O(1)                                 | O(1)                                   |
| **Stability**             | **Unstable** (The original order of elements with equal values may change) | **Stable**                           | **Stable**                             |
| **Swaps (Memory Writes)** | O(N) (Very few swaps are performed)                                        | O(N²) (A very large number of swaps) | O(N²) (A large number of swaps/shifts) |

---

## Q3: When should you use each algorithm?

**Answer:**

- **Selection Sort:** Use it when **"memory writes" (swapping operations) are very expensive** on your system. Since it performs only one swap per pass (at most N swaps across the entire program), it can be advantageous in environments like flash memory, where write operations are costly.

- **Bubble Sort:** In real-world software development, it is **almost never used** because it is the slowest of the three. Its primary use is purely **educational** — to help beginners understand array traversal and swapping logic. However, if the array is already sorted, an optimized Bubble Sort can detect this in O(N) time and stop early.

- **Insertion Sort:** This is the **most practical and useful** algorithm among the three. Use it when data arrives in a continuous stream (such as in online algorithms), because it can immediately insert each new incoming element at its correct position.

---

## Q4: In specific situations, which one is the best choice?

**Answer:**

If you had to choose one of these three, keep these scenarios in mind:

1. **If the array is "Nearly Sorted" (almost sorted):**
   - **Winner: Insertion Sort.** It will deliver the best performance (almost O(N) time), because when the array is nearly sorted, it barely needs to shift any elements. Bubble Sort can also achieve O(N), but it performs more comparisons. Selection Sort will stubbornly take O(N²) time regardless, because it always scans the entire remaining array to find the minimum.

2. **If the array size is very small (e.g., N < 50):**
   - **Winner: Insertion Sort.** On small datasets, it is so fast that Python (Timsort) and C++ (Introsort) built-in sorting functions internally use Insertion Sort in the background to sort small sub-arrays recursively.

3. **If swapping operations are very costly on the hardware:**
   - **Winner: Selection Sort.** It performs a maximum of N total swaps, whereas Bubble and Insertion Sort may perform O(N²) swaps/shifts.

**Summary:** If you need to sort a simple array in a real-world coding scenario where extra space is not allowed and the size is small, go with **Insertion Sort** without hesitation. Bubble Sort and Selection Sort are generally asked in interviews to test your understanding of sorting logic.

---
