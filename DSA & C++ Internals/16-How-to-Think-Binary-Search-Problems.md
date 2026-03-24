# How to think for any Binary Search Problem

To master **Binary Search**, you must understand the "Search Space" before writing a single line of code. Whenever you encounter a problem, ask yourself the following diagnostic questions. Answering these will help you visualize the optimized solution instantly.

---

## Pattern 1: Standard Binary Search (Searching in Input)

This pattern is used when you need to find a specific value or property within a sorted array or structured data.

**Ask yourself these 4 questions:**

1.  **Sorted Property:** Is the input array sorted? If not, will sorting it simplify the problem without losing essential index information?
2.  **The Elimination Rule:** Based on what condition can I discard exactly half of the search space after calculating `mid`?
    * *Diagnostic Question:* "If `nums[mid]` is greater than the target, is it guaranteed that the target lies only on the left side?"
3.  **Boundary Conditions:** Do I need an exact match, the "First Occurrence," or the "Last Occurrence"?
    * *Diagnostic Question:* "When `nums[mid] == target`, should I terminate the search, or do I need to continue checking the left/right neighbors?"
4.  **Neighbor Comparison:** Does the potential answer depend solely on `mid`, or does it also depend on its neighbors (`mid-1`, `mid+1`)? (As seen in "Peak Element" problems).

---

## Pattern 2: Binary Search on Answer (Optimization Problems)

This is used for "Minimize the Maximum" or "Maximize the Minimum" problems. In this case, the search space is not the input array itself, but the **Range of Possible Answers**.

**Ask yourself these 5 questions:**

1.  **Range Identification:** What are the **Minimum** ($low$) and **Maximum** ($high$) possible values my answer can take?
    * *Example:* If you are calculating "minimum time," $low$ might be $0$, and $high$ might be the sum of all time durations.
2.  **Monotonicity (The Core Principle):** If a value $X$ is "Possible," does that imply that $X+1$ or $X-1$ will also be "Possible"?
    * *Logic:* If the answer function yields a "Yes/No" pattern (e.g., `TTTTTFFFFF`), Binary Search is applicable.
3.  **The `isPossible(mid)` Function:** Can I implement a helper function that determines if a specific `mid` value satisfies all the given constraints?
    * *Diagnostic Question:* "Is it feasible to complete $K$ tasks within a limit of `mid`?"
4.  **Direction of Movement:** * If `isPossible(mid)` is **True** and I am looking for the "Minimum" answer, should I attempt to find a smaller valid value by setting `high = mid - 1`?
    * If it is **False**, do I need to increase the limit by setting `low = mid + 1`?
5.  **Data Constraints:** Are the constraints significantly large ($10^5$ or $10^9$)? If a linear search would result in a Time Limit Exceeded (TLE), Binary Search is likely the solution.

---

### Summary Table for Quick Analysis

| Question Type | Primary Focus | Search Space |
| :--- | :--- | :--- |
| **Standard BS** | "Where is it?" | Input Array Indices ($0$ to $n-1$) |
| **BS on Answer** | "How much is it?" | Possible Answer Range ($min\_ans$ to $max\_ans$) |



---

### Mental Exercise

The next time you analyze problems like **Leetcode 875 (Koko Eating Bananas)** or **Leetcode 1011 (Capacity To Ship Packages Within D Days)**, simply ask: 
*"Does my answer lie within a range of 1 to max_value? And if a speed of K works, wouldn't a speed of K+1 definitely work as well?"*

If the answer is "**Yes**," you should immediately implement **Binary Search on Answer**.

---