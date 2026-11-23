## Problem Highlights

* 🔗 **Leetcode Link:** N/A
* 💡 **Difficulty:** Easy
* ⏰ **Time to complete**: 10 mins
* 🛠️ **Topics**: Array, Hash, Sliding Window 
* 🗒️  **Similar Questions**: [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/), [Word Frequency](https://leetcode.com/problems/word-frequency/), [Most Frequent Even Element](https://leetcode.com/problems/most-frequent-even-element/)
    
## 1: U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
> 
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- Are there memory constraints?
  - Yes, O(n)
- What’s the required time complexity?
  - Yes, O(n)
- What should we return if there is more than one element of K frequency?
  - Return either number
- What should we return if there are no numbers of K frequency?
  - Return Null
   
```markdown
HAPPY CASE
Input: [1, 2, 3, 2, 1, 2, 3, 2, 1], k = 2 
Output: 3

Input: [1, 2, 3], k = 3
Output: null

EDGE CASE
Input: [1, 2, 2, 1, 4, 5], k = 2
Output: 1 or 2 

```   
    
## 2: M-atch

<!-- See https://docs.google.com/document/d/1hYT1hoOJ6pFIt8A5q-PIZmYP7pB4WqlzyUJgFx9x2mY/edit#heading=h.ya2de4n4zsds for list of algorithms based on question type-->

> **Match** what this problem looks like to known categories of problems, e.g. Linked List or Dynamic Programming, and strategies or patterns in those categories.

For Array problems, we want to consider the following approaches:

- Sorting the array could help us group together the same elements making it easy to count the number of occurrences the element k appears.
- Two pointer solutions (left and right pointer variables) could work in determining when the element value changes, but would be dependent on a sorted array
- Storing the elements of the array in a HashMap or a Set, we could use a HashMap to keep track of a counter for each element k as we traverse the array for the first time.
- Traversing the array with a sliding window, a solution may not be two adjacent numbers, so a fixed sliding window won’t solve the problem in all cases.


## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Approach #1 Sort the array and find the number 

```markdown
1. Sort the array so that equal elements form contiguous runs
2. Walk the sorted array one run at a time:
    a. Let i mark the start of the current run; advance j until nums[j] != nums[i]
    b. The run length is j - i; if it equals k, return nums[i]
    c. Otherwise continue at i = j
3. If no run has length k, return None
```

**General Idea:** Approach #2 Use a hash map to find number. 

```markdown
1. Create a hashmap
2. Loop through the array 
3. Count number times seen using hashmap
4. Loop through hashmap to check if seen is equal to k
5. Return number if seen is equal to k 
6. If seen never equals k then return None
```

**⚠️ Common Mistakes**

* If there is a runtime constraint of O(n) and space constraint of O(n), use the second solution. If there is a runtime constraint of O(nlogn) and memory constraint of O(1), use the first solution with a truly in-place sort such as heapsort, since Python's `list.sort` can allocate up to O(n) auxiliary space (see the Evaluate section below).

## 4: I-mplement

> **Implement** the code to solve the algorithm.

```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> int:
        # Sort the array so equal elements form contiguous runs
        nums.sort()

        # Walk runs of equal elements; the run starting at i has length j - i
        i = 0
        while i < len(nums):
            j = i
            while j < len(nums) and nums[j] == nums[i]:
                j += 1
            # If this run has length exactly k, return its value
            if j - i == k:
                return nums[i]
            i = j

        # If no run has length k, return None
        return None
```
```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> int:
        # Create a hashmap
        hashmap = dict()
        
        # Loop through the array
        for i in range(len(nums)):
            # Count number times seen using hashmap
            if nums[i] in hashmap:
                hashmap[nums[i]] += 1
            else:
                hashmap[nums[i]] = 1
        
        # Loop through hashmap to check if seen is equal to k
        for num, seen in hashmap.items():
            # Return number if found
            if seen == k:
                return num
        
        # If seen never equals k then return None
        return None
```
    
## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

- Trace through your code with an input to check for the expected output
- Catch possible edge cases and off-by-one errors

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

Assume `N` represents the number of items in array.

Approach #1 (sort + walk runs):

* **Time Complexity**: `O(N log N)` because sorting dominates; the run-walk is `O(N)`.
* **Space Complexity**: `O(N)` auxiliary space — Python's `list.sort` (Timsort) allocates a temporary array up to the input size. A truly in-place sort (e.g., heapsort) would be `O(1)` extra, but the snippet above uses `list.sort`.

Approach #2 (hashmap):

* **Time Complexity**: `O(N)` because we loop through the array once to build the map and once over the map.
* **Space Complexity**: `O(N)` because in the worst case each number is distinct and is stored as its own key.