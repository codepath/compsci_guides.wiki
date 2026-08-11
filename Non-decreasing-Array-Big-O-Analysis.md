*[[DSA for TIP Unit 4 Problem Set 1]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Medium
* ⏰ **Time to complete**: 15-20 mins
* 🛠️ **Topics**: Complexity Analysis, In-Place Operations, Edge Cases

## 1: U-nderstand

> **Understand** what the interviewer is asking for by analyzing the behavior and efficiency of the function `non_decreasing()`.

**Questions:**
1. What is the worst-case **time complexity** of `non_decreasing()`?
2. What is the **space complexity** of the function? Does it use additional memory?
3. How does the function behave for specific edge cases, such as arrays requiring no modifications or exactly one modification?

---

## 2: M-atch

> **Match** this problem to known complexity analysis concepts and scenarios.

### Key Observations:
1. **Iterative Array Traversal**:
   - The function processes each element of the array sequentially to check the non-decreasing property.
   - Adjustments are made in constant time for each violation.

2. **In-Place Modification**:
   - The function operates directly on the input array without creating additional data structures.

---

## 3: P-lan

> **Plan** the analysis by breaking down the function's behavior step by step.

### Time Complexity:
1. Analyze how many times the array is traversed.
2. Evaluate the cost of checking and modifying elements during the traversal.

### Space Complexity:
1. Identify auxiliary memory usage, such as additional variables or data structures.
2. Determine if operations are performed in-place.

### Edge Case Analysis:
1. Determine the behavior when no modifications are required.
2. Compare this to scenarios where exactly one modification is necessary.

---

## 4: I-mplement

> **Implement** the analysis with clear justifications.

### 1. Time Complexity of `non_decreasing()`
- **Overall Complexity**: The time complexity of `non_decreasing()` is **O(n)**, where \(n\) is the length of the array `nums`.
- **Reasoning**:
  - The function iterates through the array once, performing \(O(1)\) operations for each element.
  - When a violation of the non-decreasing property is detected, the function checks and potentially modifies one element in constant time.
  - Since no additional passes or nested loops are involved, the overall complexity is \(O(n)\).

---

### 2. Space Complexity of `non_decreasing()`
- **Overall Complexity**: The space complexity of `non_decreasing()` is **O(1)**.
- **Reasoning**:
  - The function uses a constant amount of space to store variables (e.g., a counter for modifications).
  - No new data structures or copies of the input array are created, as modifications are made in-place.

---

### 3. Edge Case Analysis
- **Already Non-decreasing**:
  - If the array is already non-decreasing, the function completes a single traversal without making any modifications.
  - The time complexity remains \(O(n)\), as the array is fully traversed.

- **One Modification Needed**:
  - If one modification is required, the function identifies and adjusts the element during the traversal.
  - This adjustment involves constant-time operations, keeping the time complexity at \(O(n)\).

- **Comparison**:
  - Both cases result in the same time complexity of \(O(n)\).
  - In practice, an already non-decreasing array may result in a slightly faster runtime due to the absence of modifications, but this does not affect the asymptotic complexity.

---

## 5: R-eview

> **Review** the scenarios and validate with test cases.

1. Input: `nums = [1, 2, 3, 4, 5]`
   - Expected Output: True (already non-decreasing).
   - Observed Complexity: \(O(n)\), with no modifications.

2. Input: `nums = [4, 2, 3]`
   - Expected Output: True (modify `4` to `2`).
   - Observed Complexity: \(O(n)\), with one modification.

3. Input: `nums = [4, 2, 1]`
   - Expected Output: False (more than one modification needed).
   - Observed Complexity: \(O(n)\).

---

## 6: E-valuate

> **Evaluate** the performance of `non_decreasing()` and its behavior in different scenarios.

### Summary of Complexity:
1. **Time Complexity**:
   - Worst-case: \(O(n)\), as the array is traversed once.
   - Best-case: \(O(n)\), even if no modifications are made.

2. **Space Complexity**:
   - \(O(1)\), as no additional data structures are used.

### Trade-offs:
1. **Advantages**:
   - Efficient for large arrays due to linear time complexity.
   - Minimal memory usage with in-place modifications.

2. **Disadvantages**:
   - Handles only single-pass solutions; complex scenarios may require additional logic or multiple passes.