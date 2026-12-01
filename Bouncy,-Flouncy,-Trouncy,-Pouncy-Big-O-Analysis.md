*[[DSA for TIP Unit 4 Problem Set 1]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Easy
* ⏰ **Time to complete**: 10-15 mins
* 🛠️ **Topics**: Complexity Analysis, Iteration, Dictionaries

## 1: U-nderstand

> **Understand** what the interviewer is asking for by analyzing the behavior and efficiency of the function `bouncy_flouncy_trouncy_pouncy()`.

**Questions:**
1. What is the **time complexity** of processing the `operations` list in the worst-case scenario?
2. What is the **space complexity** of the function?
3. How does using a dictionary to map operations to functions affect the function's efficiency?

---

## 2: M-atch

> **Match** this problem to known complexity analysis concepts and scenarios.

### Key Observations:
1. **Iteration over a List**:
   - The function processes each operation in the `operations` list sequentially.
   - Time complexity depends on the number of elements in the list.

2. **Space Usage**:
   - The function uses a single integer variable to track the value of `tigger`.

3. **Dictionary-Based Function Mapping**:
   - Using a dictionary for operation mapping introduces \(O(1)\) lookups for each operation.
   - This does not change the overall complexity, as the iteration through the list dominates.

---

## 3: P-lan

> **Plan** the analysis by breaking down the function's behavior step by step.

### Time Complexity:
1. Analyze how many times the function iterates through the `operations` list.
2. Evaluate the cost of individual operations (e.g., comparison, increment).

### Space Complexity:
1. Identify all variables and additional data structures used.
2. Evaluate if any space grows with the size of the input.

### Dictionary Comparison:
1. Compare the performance of dictionary lookups to direct comparisons.
2. Identify scenarios where dictionary-based mapping may be beneficial.

---

## 4: I-mplement

> **Implement** the analysis with clear justifications.

### 1. Time Complexity
The time complexity of `bouncy_flouncy_trouncy_pouncy()` is **O(n)**, where \(n\) is the length of the `operations` list.

- **Reasoning**:
  - The function iterates through the list once, processing each operation.
  - Each operation involves a comparison and an increment or decrement, both of which are \(O(1)\).
  - The overall complexity is proportional to the size of the list.

---

### 2. Space Complexity
The space complexity of `bouncy_flouncy_trouncy_pouncy()` is **O(1)**.

- **Reasoning**:
  - The function uses a single variable `tigger` to store the current value.
  - No additional data structures (e.g., lists, dictionaries) are created.
  - The input list is not modified or copied, so no extra memory is required.

---

### 3. Efficiency Comparison
#### Using a Dictionary:
- **Time Complexity**:
  - Dictionary lookups for operation names (e.g., `"bouncy"`) occur in \(O(1)\).
  - The loop iterates through the `operations` list, resulting in \(O(n)\) complexity overall.
- **Advantages**:
  - Improves readability and maintainability by consolidating operation definitions.
  - Simplifies extending the function for new operations.
- **Disadvantages**:
  - Slight overhead for dictionary initialization (negligible for overall complexity).

---

## 5: R-eview

> **Review** the scenarios and validate with test cases.

1. Input: `operations = ["bouncy", "flouncy", "trouncy", "bouncy"]`
   - Expected Output: Updated `tigger` value based on the operations.
   - Observed Output: Matches expected output with \(O(n)\) runtime.

2. Input: Empty list (`operations = []`)
   - Expected Output: Initial `tigger` value (1).
   - Observed Output: Matches expected output with no iterations.

3. Input: Very large list of operations (`operations = ["bouncy"] * 10**6`)
   - Expected Output: Linear runtime scaling with \(n\).
   - Observed Output: Matches expected runtime scaling.

---

## 6: E-valuate

> **Evaluate** the performance of `bouncy_flouncy_trouncy_pouncy()` and trade-offs of using a dictionary for function mapping.

### Summary of Complexity:
1. **Time Complexity**:
   - `bouncy_flouncy_trouncy_pouncy()`: \(O(n)\) for list iteration.
   - With dictionary mapping: Still \(O(n)\), as iteration dominates.

2. **Space Complexity**:
   - Both approaches: \(O(1)\), as no additional data structures are used.

### Trade-offs:
1. **Direct Comparisons**:
   - Simpler for small, fixed sets of operations.
   - Easier to debug and maintain for straightforward cases.

2. **Dictionary Mapping**:
   - Better for extensibility and scalability (e.g., adding new operations).
   - Introduces slight overhead for dictionary setup but improves clarity.