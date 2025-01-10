*[[JCSU Unit 4 Problem Set 1]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Medium
* ⏰ **Time to complete**: 20-30 mins
* 🛠️ **Topics**: Complexity Analysis, String Manipulation, Regex Optimization

## 1: U-nderstand

> **Understand** what the interviewer is asking for by analyzing the behavior and efficiency of the function `tiggerfy()`.

**Questions:**
1. What is the worst-case **time complexity** of `tiggerfy()` during iterative substring removal?
2. What is the **space complexity** of `tiggerfy()` when creating new strings during each removal?
3. Would using `re.sub()` to replace substrings in one pass improve the time complexity?

### Notes:
- `tiggerfy()` processes a string `word` and removes specific substrings (`"t"`, `"i"`, `"gg"`, `"er"`) iteratively or in one pass.
- String manipulations such as slicing or replacement typically involve creating new strings, which affects space complexity.

---

## 2: M-atch

> **Match** this problem to known complexity analysis concepts and scenarios.

### Key Observations:
1. **Iterative Substring Removal**:
   - Each iteration involves scanning the string and removing matching substrings.
   - Multiple iterations may be required, leading to potential quadratic complexity in the worst case.

2. **Regex-Based Replacement (`re.sub`)**:
   - Processes the entire string in a single pass using a compiled regex pattern.
   - Optimized for scenarios involving multiple pattern replacements.

---

## 3: P-lan

> **Plan** the analysis by breaking down the function's behavior step by step.

### Time Complexity:
1. Analyze the cost of iterative substring removal.
2. Evaluate the impact of repeated iterations on complexity.

### Space Complexity:
1. Identify auxiliary memory usage and the cost of creating new strings.
2. Compare iterative and regex-based approaches.

---

## 4: I-mplement

> **Implement** the analysis with clear justifications.

### 1. Time Complexity of `tiggerfy()`
- **Iterative Removal**:
  - Each iteration scans the string to find substrings to remove, which takes \(O(m)\), where \(m\) is the current string length.
  - If \(k\) substrings are removed over multiple iterations, the total complexity becomes \(O(m \cdot k)\).
  - In the worst-case scenario, where the string repeatedly matches the substrings (e.g., `"tttttt"` or `"gggggg"`), the process can approach \(O(m^2)\).

- **Regex Replacement (`re.sub`)**:
  - Replacing all substrings in one pass using `re.sub()` involves \(O(m)\), as the regex engine processes the string sequentially.

---

### 2. Space Complexity of `tiggerfy()`
- **Iterative Removal**:
  - Each removal creates a new string, requiring additional memory proportional to the string length.
  - Space complexity is \(O(m)\), where \(m\) is the original string length.

- **Regex Replacement (`re.sub`)**:
  - A new string is created during replacement, resulting in \(O(m)\) space complexity.
  - No significant auxiliary data structures are used.

---

### 3. Efficiency Comparison
#### Using Regex-Based Replacement:
- **Advantages**:
  - Processes the input string in one pass.
  - Time complexity improves to \(O(m)\) compared to \(O(m^2)\) in the worst-case iterative approach.
  - Cleaner and more maintainable code for multiple substring replacements.

- **Disadvantages**:
  - Requires importing and learning regex (`re` module).
  - Slight overhead for compiling the regex pattern.

---

## 5: R-eview

> **Review** the scenarios and validate with examples.

1. Input: `word = "tiggeriggerrr"`
   - Iterative Approach:
     - Remove `"t"` → `"iggeriggerrr"`.
     - Remove `"i"` → `"ggeriggerrr"`.
     - Remove `"gg"` → `"eriggerrr"`.
     - Remove `"er"` → `"iggerrr"`.
     - \(O(m^2)\) if this repeats excessively.
   - Regex Approach:
     - Single pass removes all substrings: \(O(m)\).

2. Input: `word = "nonremovable"`
   - Both approaches process the string once and exit quickly: \(O(m)\).

---

## 6: E-valuate

> **Evaluate** the performance of `tiggerfy()` and the trade-offs between iterative and regex-based implementations.

### Summary of Complexity:
1. **Iterative Approach**:
   - **Time Complexity**: Worst-case \(O(m^2)\) due to repeated substring removals.
   - **Space Complexity**: \(O(m)\) for creating new strings.

2. **Regex-Based Replacement**:
   - **Time Complexity**: \(O(m)\), as all substrings are replaced in one pass.
   - **Space Complexity**: \(O(m)\), as a new string is created.

### Trade-offs:
1. **Iterative Approach**:
   - Simpler for small strings or few substrings.
   - May become inefficient for long strings with repetitive substrings.

2. **Regex Replacement**:
   - More efficient for large strings or complex replacement patterns.
   - Requires understanding and using regex syntax.