# Pseudocode & code to solve Standard Binary Search Problem.

Here we divide all the standard problem in Three category/pattern.

## Pattern 1: The Boundary Search (Lower Bound / First Occurrence)

**Covers:** `Lower_Bound`, `Search Insert Position`, `Count the Zeros` (finding the first 0), and `Kth Missing Positive Number`.

This is the most versatile binary search pattern. It is used when you need to find the **first element** that satisfies a specific condition (like finding the boundary where `condition(x)` switches from False to True).

```text
Function findLowerBound(arr, target):
    left = 0
    right = length of arr - 1
    ans = -1 // Default value if no element satisfies the condition
    
    While left <= right:
        mid = left + (right - left) / 2
        
        // Check if mid satisfies the required condition
        If isValidCondition(arr[mid], target):
            ans = mid            // Record potential answer
            right = mid - 1      // Continue searching in the left half for an earlier occurrence
        Else:
            left = mid + 1       // Target must be in the right half
            
    Return ans
```

---

## Pattern 2: Peak / Pivot Search (Neighbor Comparison)

**Covers:** `Peak Index in Mountain Array`, `Find Peak Element`.

This pattern is used when the array is not entirely sorted, but has a monotonic property (e.g., increases then decreases). Instead of comparing `arr[mid]` to a target, you compare it to its immediate neighbors to determine the slope or direction.

```text
Function findPeakElement(arr):
    left = 0
    right = length of arr - 1
    
    // Note: We use left < right here to avoid out-of-bounds when checking mid + 1
    While left < right:
        mid = left + (right - left) / 2
        
        // Compare mid with the next element to find the slope
        If arr[mid] < arr[mid + 1]:
            // We are on the rising slope, the peak must be to the right
            left = mid + 1
        Else:
            // We are on the falling slope (or at the peak)
            // The peak is at mid or to the left of mid
            right = mid 
            
    // When left == right, we have found the peak
    Return left 
```

---

## Pattern 3: Exact Target Search with Complex Conditions

**Covers:** `Search in Rotated Sorted Array`, Standard Binary Search.

This is a variation of the standard binary search you provided, but designed for arrays that are partially sorted. The core idea is to first identify which half of the array is properly sorted, and then check if the target lies within that sorted half.

```text
Function searchRotatedArray(arr, target):
    left = 0
    right = length of arr - 1
    
    While left <= right:
        mid = left + (right - left) / 2
        
        If arr[mid] == target:
            Return mid
            
        // Check if the Left half is strictly sorted
        If arr[left] <= arr[mid]:
            // Check if the target lies within this sorted left half
            If target >= arr[left] AND target < arr[mid]:
                right = mid - 1   // Target is in the left half
            Else:
                left = mid + 1    // Target is in the right half
                
        // Otherwise, the Right half must be strictly sorted
        Else:
            // Check if the target lies within this sorted right half
            If target > arr[mid] AND target <= arr[right]:
                left = mid + 1    // Target is in the right half
            Else:
                right = mid - 1   // Target is in the left half
                
    Return -1 // Element not found
```

---

## Important Complexity Metrics to Mention:

Regardless of which template you use, always communicate these constraints to your interviewer:
* **Time Complexity:** **$\mathcal{O}(\log n)$** because the search space is halved in every iteration.
* **Space Complexity:** **$\mathcal{O}(1)$** auxiliary space, as we are only using a few pointer variables (`left`, `right`, `mid`).

---