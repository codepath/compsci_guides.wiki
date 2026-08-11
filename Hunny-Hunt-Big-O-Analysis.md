*[[DSA for TIP Unit 4 Problem Set 1]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Medium
* ⏰ **Time to complete**: 15-20 mins
* 🛠️ **Topics**: Complexity Analysis, Linear Search, Binary Search

## 1: U-nderstand

> **Understand** what the interviewer is asking for by breaking down the questions and analyzing the behavior of the given function `hunt()`.

**Questions:**
1. What is the **time complexity** of `hunt()` in the worst-case scenario?
2. What is the **space complexity** of `hunt()`?
3. How does `hunt()` compare to a binary search in terms of efficiency for sorted lists?

### Notes:
- `hunt()` is a linear search function that examines elements in the list sequentially.
- A binary search requires a sorted list and uses a divide-and-conquer approach to locate the target.

## 2: M-atch

> **Match** this problem to known complexity analysis concepts and strategies.

### Time Complexity:
- Linear Search (`hunt()`): Sequentially examines elements; time complexity is \(O(n)\).
- Binary Search: Operates on sorted data; time complexity is \(O(\log n)\).

### Space Complexity:
- Both algorithms do not create additional data structures; their space complexity is \(O(1)\).

### Key Points for Comparison:
1. **Efficiency of Linear Search**:
    - Linear search does not require sorting but is slower for large datasets.
2. **Efficiency of Binary Search**:
    - Binary search is faster for sorted data but incurs a sorting cost if the list is unsorted.

## 3: P-lan

> **Plan** the analysis by breaking down the questions and providing justifications.

1. Determine the worst-case time complexity of `hunt()`:
    - Analyze the number of comparisons in the worst case (last element or not found).
2. Determine the space complexity of `hunt()`:
    - Analyze variable usage.
3. Compare the efficiency of binary search:
    - Account for sorting costs and scenarios where repeated searches occur.

## 4: I-mplement

> **Implement** the explanations and analysis.

### 1. Time Complexity of `hunt()`
- The time complexity of `hunt()` is \(O(n)\) in the worst case.
- **Reasoning**: 
    - The function examines every element in the list.
    - If the target is at the last index or not in the list, \(n\) comparisons are required.

### 2. Space Complexity of `hunt()`
- The space complexity of `hunt()` is \(O(1)\).
- **Reasoning**:
    - The function uses only a few variables (e.g., loop index and target), and no additional data structures are created.

### 3. Efficiency Comparison
#### Binary Search:
- **Time Complexity**:
    - Sorting: \(O(n \log n)\)
    - Searching: \(O(\log n)\)
    - Combined: \(O(n \log n)\)
- **Efficiency**:
    - Binary search is faster for **repeated lookups** on sorted data.

#### Linear Search (`hunt()`):
- **Time Complexity**: \(O(n)\)
- **Efficiency**:
    - Linear search is faster for a **single lookup** on unsorted data.

## 5: R-eview

> **Review** the scenarios and validate with test cases.

1. Input: `hunt()` with `items = [4, 2, 1, 3]`, `target = 3`
   - Expected Output: Found at index 3 (or equivalent).
2. Input: `hunt()` with `items = [1, 2, 3, 4]`, `target = 5`
   - Expected Output: Not found; worst-case traversal.

3. Binary Search on sorted list:
   - Input: `items = [1, 2, 3, 4]`, `target = 3`
   - Expected Output: Found at index 2 in \(O(\log n)\).

## 6: E-valuate

> **Evaluate** the performance and trade-offs between `hunt()` and binary search.

### Trade-offs:
1. Linear Search (`hunt()`):
   - Simpler implementation.
   - Better for single lookups on unsorted data.
   - Slower for large datasets.

2. Binary Search:
   - Faster for sorted data or repeated lookups.
   - Requires \(O(n \log n)\) preprocessing time for sorting.

### Final Notes:
- Use `hunt()` for single searches on small or unsorted lists.
- Use binary search for repeated lookups or when the list is pre-sorted.