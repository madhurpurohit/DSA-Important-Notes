# 📘 Cyclic Sort Algorithm

> A complete guide to the Cyclic Sort algorithm — what it is, how it works internally, when to use it, the standard C++ template, and complexity analysis.

---

## 📑 Table of Contents

- [Q1: What is Cyclic Sort?](#q1-what-is-cyclic-sort)
- [Q2: How does Cyclic Sort work?](#q2-how-does-cyclic-sort-work)
- [Q3: When should you use Cyclic Sort?](#q3-when-should-you-use-cyclic-sort)
- [Q4: What is the standard C++ template for Cyclic Sort?](#q4-what-is-the-standard-c-template-for-cyclic-sort)
- [Q5: What is the Time & Space Complexity?](#q5-what-is-the-time--space-complexity)

---

## Q1: What is Cyclic Sort?

**Answer:**

Cyclic Sort is an **in-place sorting algorithm** (meaning it does not require any extra space to sort). It is fundamentally different from regular sorting algorithms (such as Merge Sort or Quick Sort) because it does **not** sort elements by comparing them against each other. Instead, it leverages **indices (positions)** and sorts numbers in **O(N)** time.

---

## Q2: How does Cyclic Sort work?

**Answer:**

Its core logic is straightforward: **"Place every number in its correct seat."**

If you have an array containing numbers from `1` to `N`:

- Number `1` should be at index `0`.
- Number `2` should be at index `1`.
- **General Rule:** Number `val` should be at index `val - 1`.

**Working Steps:**

1. Start traversing the array from index `0`.
2. At each index, check: _Is the current number sitting in its correct seat?_
3. If **not**, pick up that number and **swap** it with the number sitting at its correct seat.
4. Keep swapping until the correct number arrives at the current index. Only then move forward to the next index.

![Cyclic Sort Working](./Images/Cyclic-Sort-Image.png)

---

## Q3: When should you use Cyclic Sort?

**Answer:**

You should immediately recognize that Cyclic Sort is applicable when you spot these **3 hints**:

- **Hint 1: Range.** The problem explicitly states that the array contains numbers in the range `1 to N` or `0 to N`.
- **Hint 2: Keywords.** The problem asks you to find a **"Missing Number"**, **"Duplicate Number"**, or the **"Smallest Positive Missing"** number.
- **Hint 3: Constraints.** The expected Time Complexity is **O(N)** and Space Complexity is **O(1)**.

---

## Q4: What is the standard C++ template for Cyclic Sort?

**Answer:**

This is the standard template that serves as the foundation for nearly every Cyclic Sort problem (for the `1 to N` range):

```cpp
void cyclicSort(vector<int>& arr) {
    int n = arr.size();
    int i = 0;

    while (i < n) {
        // What is the correct index for this number?
        int correctIndex = arr[i] - 1;

        // If the number is within range and not at its correct position, swap it
        if (arr[i] > 0 && arr[i] <= n && arr[i] != arr[correctIndex]) {
            swap(arr[i], arr[correctIndex]);
        }
        // If the number is already at its correct position, move forward
        else {
            i++;
        }
    }
}
```

---

## Q5: What is the Time & Space Complexity?

**Answer:**

| Case             | Time Complexity | Space Complexity | Explanation                                                                                                                                                                                                                    |
| ---------------- | --------------- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Best Case**    | $O(N)$          | $O(1)$           | The array is already sorted. The `while` loop runs exactly `N` times, hitting the `else` block and incrementing `i` each time. Zero swaps are performed.                                                                       |
| **Average Case** | $O(N)$          | $O(1)$           | Elements are mixed. After each swap, one element is permanently placed at its correct position. The total operations (array traversal + total swaps) amount to approximately $\sim 2N$, which is classified as $O(N)$.         |
| **Worst Case**   | $O(N)$          | $O(1)$           | The array is in reverse order or the worst possible jumbled configuration. Even then, placing `N` elements at their correct positions requires a maximum of $N-1$ swaps. Therefore, the time complexity always remains $O(N)$. |

---
