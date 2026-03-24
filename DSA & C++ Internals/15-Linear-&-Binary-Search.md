# 📘 Difference Between Linear and Binary Search

> A comprehensive comparison of Linear Search and Binary Search — their core logic, complexity analysis, and when to use each one.

---

## 📑 Table of Contents

- [Q1: How do Linear Search and Binary Search work?](#q1-how-do-linear-search-and-binary-search-work)
- [Q2: What is the Time & Space Complexity of each?](#q2-what-is-the-time--space-complexity-of-each)
- [Q3: When should you use each algorithm?](#q3-when-should-you-use-each-algorithm)
- [Q4: In specific situations, which one is the best choice?](#q4-in-specific-situations-which-one-is-the-best-choice)

---

## Q1: How do Linear Search and Binary Search work?

**Answer:**

Searching algorithms form the most basic and important part of arrays and data structures. Every programmer should have the difference between Linear Search and Binary Search at their fingertips.

| Feature               | Linear Search                                                                                                                                                          | Binary Search                                                                                                                                                                                                             |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Real-life Analogy** | Searching for a particular topic in a book by reading line-by-line from Page 1 all the way to the last page.                                                           | Searching for a word in an English Dictionary. You open the book to the middle and then decide alphabetically whether to go left or right.                                                                                |
| **Core Idea**         | Start from the first element of the array and compare each element one by one with the target value, until the target is found or the entire array has been traversed. | **Divide and Conquer:** Compare the middle element with the target. If the target is smaller, search the left half. If the target is larger, search the right half. At each step, the search area is reduced by **half**. |
| **Prerequisite**      | No prerequisite. The array can be unsorted (in any random order).                                                                                                      | **Strictly Sorted Array:** The array must be sorted in ascending or descending order beforehand.                                                                                                                          |

---

## Q2: What is the Time & Space Complexity of each?

**Answer:**

In terms of performance, there is a monumental difference between these two, especially on large datasets:

| Complexity             | Linear Search                                                  | Binary Search                                                                                   |
| ---------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Best Case TC**       | $O(1)$ (If the element is found at the very first index)       | $O(1)$ (If the element is found exactly at the middle)                                          |
| **Average/Worst Case** | $O(N)$ (If the element is at the end or does not exist at all) | $O(\log N)$ (Because the array is halved at every step)                                         |
| **Space Complexity**   | $O(1)$                                                         | $O(1)$ (for the iterative method) or $O(\log N)$ (for the recursive method, due to stack space) |

**How fast is $O(\log N)$?** If you have a sorted array of 1 million (10 lakh) elements, Linear Search would require up to 1 million checks in the worst case. In contrast, Binary Search would give you the answer in just **~20 checks**!

---

## Q3: When should you use each algorithm?

**Answer:**

- **Linear Search:**
  - When your dataset is small (e.g., $N < 100$).
  - When the array or list is **unsorted** and you only need to search it once.
  - When you are using **Linked Lists**. (In a linked list, there is no way to directly access the middle element, so Binary Search does not work there.)

- **Binary Search:**
  - When your data is **already sorted**.
  - When the dataset is very large and you need to perform multiple searches.
  - In **"Binary Search on Answers"** patterns: When you know that your possible answer lies within a specific range (e.g., 1 to $N$) and there exists a point beyond which all conditions transition from 'True' to 'False'.

---

## Q4: In specific situations, which one is the best choice?

**Answer:**

1. **If you have an Unsorted Array and need to search only ONCE:**
   - **Winner: Linear Search.**
   - **Reason:** If you first sort the array, it would take $O(N \log N)$ time, and then searching would take $O(\log N)$. The total time would far exceed Linear Search's $O(N)$.

2. **If you have an Unsorted Array and need to search 10,000 different elements:**
   - **Winner: Binary Search (sort first).**
   - **Reason:** Spend $O(N \log N)$ time once to sort the array. After that, each search takes only $O(\log N)$ time. Using Linear Search for every query would cost $O(N)$ per search, which would be extremely time-consuming.

3. **If the data is non-contiguous (e.g., Linked List):**
   - **Winner: Linear Search.**
   - **Reason:** Binary Search does not work on data structures where random access (e.g., `arr[mid]`) cannot be done in $O(1)$ time.

**Summary:** If the data is small or unsorted, Linear Search is adequate. But if the data is large and sorted, go with **Binary Search** without hesitation — it is the optimal approach.

---
