*[[DSA for TIP Unit 4 Problem Set 1]] (Click for link to problem statements)*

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
   - Each `replace()` call scans the string once and removes every occurrence of its pattern (`str.replace` replaces all occurrences by default).
   - One pass is made per pattern, and the number of patterns (4) is a fixed constant.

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
  - Each `replace()` call scans the string and builds the result in a single pass, which takes \(O(m)\), where \(m\) is the current string length.
  - With \(k\) patterns to remove, the total complexity is \(O(k \cdot m)\); here \(k = 4\) is a fixed constant, so the overall time complexity is \(O(m)\).
  - Even a string made entirely of removable characters (e.g., `"tttttt"`) is cleared in the single `replace('t', '')` pass, since `replace()` removes all occurrences at once.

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
  - Time complexity stays \(O(m)\), matching the four-`replace()` version; the gain is a constant factor (one pass instead of four), not an asymptotic improvement.
  - Cleaner and more maintainable code for multiple substring replacements.

- **Disadvantages**:
  - Requires importing and learning regex (`re` module).
  - Slight overhead for compiling the regex pattern.

---

## 5: R-eview

> **Review** the scenarios and validate with examples.

1. Input: `word = "tiggeriggerrr"`
   - Iterative Approach (each step removes every occurrence of its pattern):
     - Remove `"t"` → `"iggeriggerrr"`.
     - Remove `"i"` → `"ggerggerrr"`.
     - Remove `"gg"` → `"ererrr"`.
     - Remove `"er"` → `"rr"`.
     - Four \(O(m)\) passes: \(O(m)\) overall.
   - Regex Approach:
     - Single pass removes all substrings: \(O(m)\).

2. Input: `word = "nonremovable"`
   - Both approaches process the string once and exit quickly: \(O(m)\).

---

## 6: E-valuate

> **Evaluate** the performance of `tiggerfy()` and the trade-offs between iterative and regex-based implementations.

### Summary of Complexity:
1. **Iterative Approach**:
   - **Time Complexity**: \(O(m)\) — one full-string pass per pattern, with a constant number of patterns.
   - **Space Complexity**: \(O(m)\) for creating new strings.

2. **Regex-Based Replacement**:
   - **Time Complexity**: \(O(m)\), as all substrings are replaced in one pass.
   - **Space Complexity**: \(O(m)\), as a new string is created.

### Trade-offs:
1. **Iterative Approach**:
   - Simpler for small strings or few substrings.
   - Makes one full pass per pattern, so the constant factor grows with the number of patterns.

2. **Regex Replacement**:
   - More efficient for large strings or complex replacement patterns.
   - Requires understanding and using regex syntax.