# Pseudocode for Binary Search on Answer Pattern

## Problems on which the below pseudocode will apply.

1. [Allocate Minimum Pages](https://www.geeksforgeeks.org/problems/allocate-minimum-number-of-pages0937/1)
2. [The Painters Partition Problem-II](https://www.geeksforgeeks.org/problems/the-painters-partition-problem1535/1)
3. [Capacity to Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/)
4. [Split Array Largest Sum](https://www.geeksforgeeks.org/problems/split-array-largest-sum--141634/1)

---

## Pseudocode

```pseudocode
Function findMinMax(arr, k):
    n = length of arr
    
    // Base Case: If size of array is less than 'k' (partitions/painters/days), 
    // than valid answer/split is not possible.
    If n < k:
        Return -1
        
    // Step 1: For Binary Search define the search spaces (low & high)
    low = maximum element in arr       // Min possible answer
    high = sum of all elements in arr  // Max possible answer
    ans = -1
    
    // Step 2: Start Binary Search
    While low <= high:
        mid = low + (high - low) / 2   // We assumed 'mid' as our current value/answer.
        
        // Step 3: Check how many partitions are made with 'mid' limit.
        count = 1
        current_sum = 0
        
        For each element 'val' in arr:
            current_sum = current_sum + val
            
            // If sum of one partition exceeded out limit 'mid'
            If current_sum > mid:
                count = count + 1      // Assign new partition
                current_sum = val      // The sum of new partition is start from current element value
                
        // Step 4: Update the Binary Search boundaries.
        If count <= k:
            ans = mid                  // In this 'mid' can be a valid answer, so we store it.
            high = mid - 1             // But we want MINIMUM value, so we go to left half.
        Else:
            low = mid + 1              // In this Partitions are greater than 'k', so we go to the right half.
            
    Return ans
```

---

## **During interviews, be sure to focus on the following three key points when explaining:**

1. **Search Space (`low` and `high`):** Clearly explain to the interviewer that we choose `low` as the maximum element in the array because, if even a single element is placed in a partition, the maximum value from the array must be accommodated. The value for `high` is the total sum of the array, which represents the scenario where all elements are grouped into a single partition.
2. **Greedy Check (The For Loop):** Highlight that the array must be split into contiguous subarrays. Therefore, we greedily add elements to the current partition until the sum exceeds `mid`, ensuring each partition meets the required conditions.
3. **Monotonic Search Space:** Emphasize that our search space is sorted or monotonic—if a value `X` is a valid answer, then any value greater than `X` will also be valid. However, since we are interested in the minimum possible answer, this property allows us to employ Binary Search efficiently.

---

## C++ Code

```cpp
int findMinMax(vector<int>& arr, int k) {
        if(arr.size()<k){
            return -1;
        }

        int low=0, high=0, mid, ans, size=arr.size();
        for(int i=0; i<size; i++){
            low=max(low, arr[i]);
            high+=arr[i];
        }

        while(low<=high){
            mid=low+(high-low)/2;

            int count=1, sum=0;
            for(int i=0; i<size; i++){
                sum+=arr[i];

                if(sum>mid){
                    count++;
                    sum=arr[i];
                }
            }

            if(count<=k){
                ans=mid;
                high=mid-1;
            }else{
                low=mid+1;
            }
        }

        return ans;
    }
```

---

## Problem on which the below pseudocode will apply.

1. [Aggressive Cows](https://www.geeksforgeeks.org/problems/aggressive-cows/0)
2. [Magnetic Force Between Two Balls](https://leetcode.com/problems/magnetic-force-between-two-balls/)

---

## Pseudocode

```pseudocode
// Helper function to check if we can place 'k' items with at least 'min_dist' gap
Function canPlaceItems(arr, k, min_dist):
    count = 1                          // Place the first item...
    last_placed_position = arr[0]      // ...at the very first available position
    
    For i from 1 to length of arr - 1:
        // Check if the current position is far enough from the last placed item
        If (arr[i] - last_placed_position) >= min_dist:
            count = count + 1          // Place the next item
            last_placed_position = arr[i] // Update the last placed position
            
        // If we have successfully placed all 'k' items, return true early
        If count == k:
            Return True
            
    // If the loop finishes and we couldn't place all 'k' items, return false
    Return False


// Main Binary Search Function
Function maximizeMinimumDistance(arr, k):
    Sort(arr)  // CRUCIAL STEP: Positions must be sorted first
    
    n = length of arr
    low = 1                           // The smallest possible distance between two items
    high = arr[n - 1] - arr[0]        // The largest possible distance (first to last element)
    ans = -1
    
    While low <= high:
        mid = low + (high - low) / 2  // 'mid' is our current guessed minimum distance
        
        // If it's possible to place all items with at least 'mid' distance
        If canPlaceItems(arr, k, mid) is True:
            ans = mid                 // Record this as a valid answer
            low = mid + 1             // But try to find an even LARGER minimum distance
        Else:
            high = mid - 1            // The distance was too large, shrink the search space
            
    Return ans
```

---

## C++ Code

```cpp
int findMaxMin(vector<int> &arr, int k) {
        sort(arr.begin(), arr.end());
        
        int start=1, end=arr[arr.size()-1]-arr[0], mid, ans;
        while(start<=end){
            mid=start+(end-start)/2;
            
            int pos=arr[0], count=1, distance;
            for(int i=1; i<arr.size(); i++){
                distance=arr[i]-pos;
                
                if(distance>=mid){
                    count++;
                    pos=arr[i];
                }
            }
            
            if(count<k){
                end=mid-1;
            }else{
                ans=mid;
                start=mid+1;
            }
        }
        
        return ans;
    }
```

---

## Problem on which the below pseudocode will apply.

1. [KoKo Eating Banana]()

---

## Pseudocode

```pseudocode
// Helper function to calculate total hours needed at a specific speed
Function calculateTotalHours(piles, speed):
    total_hours = 0
    For each pile in piles:
        // Divide bananas by speed and round up (because if 1 banana is left, than it will take 1 hour)
        total_hours = total_hours + ceil(pile / speed) 
    Return total_hours


// Main Binary Search Function
Function minEatingSpeed(piles, h):
    // Define Search Space
    low = 1                           // Minimum possible speed (KoKo is eating at least 1Banana/Hour)
    high = maximum element in piles   // Maximum speed (Eat the largest pile in 1 Hour)
    ans = -1
    
    While low <= high:
        mid = low + (high - low) / 2  // We assumed 'mid' as our eating speed
        
        // If KoKo can finish eating all the bananas within 'h' hours at the 'mid' speed
        If calculateTotalHours(piles, mid) <= h:
            ans = mid                 // This is a valid speed, so store it
            high = mid - 1            // But we want the MINIMUM possible speed, so move to the left half
        Else:
            low = mid + 1             // KoKo is taking too much time, so we need to increase the speed
            
    Return ans
```

---

## Summary

Here is a concise table designed for quick revision and interview preparation. You can use it as your personal cheat sheet:

| Problem Type         | Example Questions                                                      | Condition to Save Answer                                                    | Next Step (Direction)                                         |
| :------------------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------ |
| **Minimize the Maximum** (MinMax) | Allocate Pages, Split Array Largest Sum, Painter's Partition, Capacity to Ship Packages   | When `isValid(mid)` returns **True** (i.e., the task can be completed within the current 'mid' limit).       | **Move Left** (`high = mid - 1`).<br><br>*Because we are trying to further decrease the limit.* |
| **Maximize the Minimum** (MaxMin) | Aggressive Cows, Magnetic Force Between Two Balls, Maximum Tastiness of Candy Basket      | When `isValid(mid)` returns **True** (i.e., all placements are possible with the current 'mid' gap/distance). | **Move Right** (`low = mid + 1`).<br><br>*Because we are trying to further increase the distance/gap.*      |

**Pro Tip for Quick Revision:** Whenever a problem involves reducing a limit, capacity, or maximum burden, it is a **MinMax** type problem (always move left when a valid value is found). Conversely, when the problem is about increasing a gap, distance, or profit, it is a **MaxMin** type problem (always move right when a valid value is found).

---