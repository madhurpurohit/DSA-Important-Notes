# 📘 Working of Insertion Sort — In-Depth Breakdown

> A step-by-step breakdown of how Insertion Sort actually works, how the "sorted part" grows, a complete dry run with duplicates, and a clear comparison with Selection Sort and Bubble Sort.

![Working of Insertion-Sort](./Images/Insertion-Sort.png)

---

## 📑 Table of Contents

- [Q1: How does the "sorted part on the left side" work in Insertion Sort?](#q1-how-does-the-sorted-part-on-the-left-side-work-in-insertion-sort)
  - [The Concept of the Imaginary Boundary](#the-concept-of-the-imaginary-boundary)
  - [Dry Run Example (With Duplicates)](#dry-run-example-with-duplicates)
- [Q2: Are we finding the smallest element just like in Selection Sort?](#q2-are-we-finding-the-smallest-element-just-like-in-selection-sort)
- [Q3: Isn't comparing with neighbors the same thing Bubble Sort does?](#q3-isnt-comparing-with-neighbors-the-same-thing-bubble-sort-does)
- [Short Summary](#short-summary)

---

## Q1: How does the "sorted part on the left side" work in Insertion Sort?

**Answer:**

This confusion is completely natural, and most beginners get stuck right here. All three algorithms (Selection, Insertion, Bubble) involve comparisons and swaps, which makes it feel like "they're all doing the same thing."

Let's first understand this "left side sorted" concept. From an algorithm visualization standpoint, looking at it step-by-step is the best approach.

---

### The Concept of the Imaginary Boundary

Insertion Sort divides the entire array into **two portions (an imaginary boundary)** from the very beginning:

1. **Sorted Part:** Initially, only the **first element** (index 0) is considered sorted. (After all, a single element is always sorted by definition.)
2. **Unsorted Part:** All remaining elements are considered unsorted.

The loop starts from **index 1**. We pick the element at that index and insert it into the left side (the growing sorted portion) by comparing backward until we find its correct position.

---

### Dry Run Example (With Duplicates)

Consider the array: `[4, 3, 4, 1, 2]`

_(A `|` (pipe) is used to visually separate the sorted and unsorted parts)_

**Initial State:** `[4 | 3, 4, 1, 2]`
_(On the left, `4` is sorted; the right portion is unsorted)_

- **Step 1 (Pick 3):** We pick `3` from the unsorted part and send it into the sorted part on the left. `3` is smaller than `4`, so `4` shifts right and `3` takes its position.
  - Array becomes: `[3, 4 | 4, 1, 2]` _(Now the left 2 elements are sorted)_

- **Step 2 (Pick 4 — Duplicate):** We pick the new `4` from the unsorted part. Looking left, the first element we encounter is `4`. Insertion Sort is **stable** — its rule is: if the current element is **equal to or greater than** its neighbor, stop right there and do not move further back!
  - Array becomes: `[3, 4, 4 | 1, 2]` _(Now the left 3 elements are sorted)_

- **Step 3 (Pick 1):** We pick `1` from the unsorted part. Checking leftward:
  - `1 < 4` → shift `4` right.
  - `1 < 4` (the other one) → shift `4` right.
  - `1 < 3` → shift `3` right.
  - An empty spot is now available at index 0 — insert `1` there.
  - Array becomes: `[1, 3, 4, 4 | 2]`

- **Step 4 (Pick 2):** We pick `2`. Checking leftward:
  - `2 < 4` → shift `4`.
  - `2 < 4` → shift `4`.
  - `2 < 3` → shift `3`.
  - `2 > 1` → **stop here!** Insert `2` right after `1`.
  - Array becomes: `[1, 2, 3, 4, 4 |]`

---

## Q2: Are we finding the smallest element just like in Selection Sort?

**Answer:**

**The key difference lies in the "Direction of Looking."**

- **Selection Sort (Looks RIGHT / Forward):** It stands at the beginning of the array and scans the **entire unsorted portion ahead (right side)** to find the smallest (minimum) element, then brings it to the front. It has no prior knowledge of what the next minimum will be — it must scan the entire remaining array. This is why it always takes O(N²) time.

- **Insertion Sort (Looks LEFT / Backward):** It simply picks up the **next element** from the unsorted part. It does not care what lies ahead in the array (right side) — whether the largest or the smallest element. It just grabs the current element and moves **backward (left side)** through the sorted portion until it finds the correct position.

**Example:** In the array `[5, 4, 3, 2, 1]`, the next element is `4`. Insertion Sort will simply pick up `4` and place it behind `5` → `[4, 5, ...]`. It will **not** go searching for `1` (which is what Selection Sort would do).

---

## Q3: Isn't comparing with neighbors the same thing Bubble Sort does?

**Answer:**

**The difference between Bubble Sort and Insertion Sort lies in when they STOP (break):**

- **Bubble Sort (Blind Swapping):** It compares every adjacent pair from start to end. It keeps doing this until the entire pass is complete. The element "floats" (bubbles up) all the way to the end, like a bubble rising in water.

- **Insertion Sort (Smart Stopping):** It compares the element with its neighbors while moving it backward (left), **BUT** as soon as it encounters an element that is **smaller than or equal to** the current element, it **stops right there (the loop breaks)**.

**This "stopping" behavior creates a magical effect:**

If the array is already sorted (`[1, 2, 3, 4, 5]`), then when Insertion Sort picks up the next element and looks backward, the previous element is already smaller. It compares once and stops immediately (0 shifts). This is why its **Best Case Time Complexity is $O(N)$**. In contrast, Bubble Sort needs an optimized version (with a flag) to achieve O(N) on sorted input — otherwise, it blindly continues checking.

---

## Short Summary

- **Selection Sort:** Find the minimum in the unsorted portion and place it at the front. _(Looks Forward)_
- **Insertion Sort:** Pick up the next element and insert it at the correct position in the sorted portion behind it. _(Looks Backward)_
- **Bubble Sort:** Just compare adjacent elements and push the larger one forward. _(Blindly Pushes Forward)_

---
