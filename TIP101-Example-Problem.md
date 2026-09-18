This page is a worked example of how to solve a problem in TIP101 using the [[UMPIRE Interview Strategy]]: **U**nderstand, **M**atch, **P**lan, **I**mplement, **R**eview, **E**valuate. The example problem is Happy Number, an easy problem that exercises the loops, sets, and math skills covered early in the course.

## Problem Highlights

* 🔗 **Leetcode Link:** [Happy Number](https://leetcode.com/problems/happy-number/)
* 💡 **Problem Difficulty:** Easy
* ⏰ **Time to complete**: 20 mins
* 🛠️ **Topics**: Hash Table, Math
* 🗒️ **Similar Questions**: [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/), [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/), [Add Digits](https://leetcode.com/problems/add-digits/)

Write an algorithm to determine if a number `n` is happy. A **happy number** is a number defined by the following process:

- Starting with any positive integer, replace the number by the sum of the squares of its digits.
- Repeat the process until the number equals 1 (where it will stay), or it **loops endlessly in a cycle** which does not include 1.
- Those numbers for which this process **ends in 1** are happy.

Return `true` if `n` is a happy number, and `false` if not.

## 1: U-nderstand

> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
>
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- What happens if `n` never reaches 1?
  - It gets stuck in a repeating cycle. In base 10, every unhappy number eventually enters the cycle 4 → 16 → 37 → 58 → 89 → 145 → 42 → 20 → 4, so seeing any value a second time is enough to answer `false`.
- What are the constraints on `n`?
  - `1 <= n <= 2^31 - 1`, so `n` is always a positive integer — no zero or negative handling is needed.
- Is 1 itself a happy number?
  - Yes. The process is already at 1, so the answer is `true` without any iteration.

```markdown
HAPPY CASE
Input: n = 19
Output: true
Explanation:
1^2 + 9^2 = 82
8^2 + 2^2 = 68
6^2 + 8^2 = 100
1^2 + 0^2 + 0^2 = 1

EDGE CASE
Input: n = 2
Output: false
Explanation: 2 never reaches 1; it enters the cycle
2 -> 4 -> 16 -> 37 -> 58 -> 89 -> 145 -> 42 -> 20 -> 4 -> ...
```

## 2: M-atch

> **Match** what this problem looks like to known categories of problems, e.g. Linked List or Dynamic Programming, and strategies or patterns in those categories.

For repeated-transformation problems like this, we want a way to detect when the process starts repeating:

- Use a Hash Set to remember every value already seen
  - Membership checks and inserts are O(1) on average, so detecting "we have been here before" costs almost nothing per step. This is the same seen-set pattern used for duplicate detection.
- Recognize the sequence as an implicit linked list
  - Each value "points" to its successor (the sum of squared digits), so cycle-detection techniques for linked lists also apply — Floyd's fast & slow pointers (see [[Linked List Cycle]]) solve this without storing any seen values.
- Use math to bound the values
  - The sum of squared digits shrinks large numbers quickly (a 10-digit number maps to at most 810), so the process can only visit a small range of values before it must repeat.

## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Repeatedly replace `n` with the sum of the squares of its digits, remembering each value in a set. Stop when `n` becomes 1 (happy) or when a value repeats (stuck in a cycle, not happy).

```markdown
1. Create an empty set to remember the values we have already seen
2. While n is not 1 and n has not been seen before:
    a. Add n to the seen set
    b. Replace n with the sum of the squares of its digits
3. Return whether n equals 1
```

**⚠️ Common Mistakes**

* Looping only on `while n != 1` with no cycle check — an unhappy input like `n = 2` never reaches 1, so the loop runs forever.
* Checking `n not in seen` but forgetting to add each value to the set, which also loops forever.
* Summing the digits instead of the **squares** of the digits — `19` would give `1 + 9 = 10` instead of `1 + 81 = 82`, and the algorithm answers the wrong question.

## 4: I-mplement

> **Implement** the code to solve the algorithm.

```python
def sum_of_squared_digits(n):
    # Sum the square of each digit of n
    total = 0
    while n > 0:
        digit = n % 10
        total += digit * digit
        n //= 10
    return total

def is_happy(n):
    # 1. Create an empty set to remember the values we have already seen
    seen = set()
    # 2. While n is not 1 and n has not been seen before
    while n != 1 and n not in seen:
        # 2a. Add n to the seen set
        seen.add(n)
        # 2b. Replace n with the sum of the squares of its digits
        n = sum_of_squared_digits(n)
    # 3. Return whether n equals 1
    return n == 1

print(is_happy(19))
# Output: True
print(is_happy(2))
# Output: False
print(is_happy(1))
# Output: True
```

## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

- Trace through your code with an input to check for the expected output
- Catch possible edge cases and off-by-one errors

Tracing `is_happy(19)`: the loop computes 19 → 82 → 68 → 100 → 1, adding 19, 82, 68, and 100 to `seen`; the loop exits because `n == 1` and the function returns `True`. Tracing `is_happy(2)`: the values run 2 → 4 → 16 → 37 → 58 → 89 → 145 → 42 → 20 → 4; when 4 comes around a second time it is already in `seen`, the loop exits with `n == 4`, and the function returns `False`.

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

Assume `n` represents the input number.

* **Time Complexity**: O(log n). Computing the sum of squared digits costs one loop iteration per digit, i.e. O(log n) for the first step. Any value with at most 10 digits maps to at most 10 × 9² = 810, so after the first step every value lies in the range 1 to 810, and each further step costs a constant amount of work. Because only 810 distinct values are possible in that range, the loop makes at most a constant number of further steps before reaching 1 or repeating a value.
* **Space Complexity**: O(1) auxiliary space in terms of `n` — the `seen` set holds the starting value plus values from the bounded range 1 to 810, so its size never grows with `n`. Floyd's fast & slow pointer variant (see [[Linked List Cycle]]) avoids even this bounded set.
