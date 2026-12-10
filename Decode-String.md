## Problem Highlights

* 🔗 **Leetcode Link:** [Decode String](https://leetcode.com/problems/decode-string/)
* 💡 **Difficulty:** Medium
* ⏰ **Time to complete**: 15 mins
* 🛠️ **Topics**: Stack, Array, Recursion
* 🗒️ **Similar Questions**: [Number of Atoms](https://leetcode.com/problems/number-of-atoms/)

## 1: U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
> 
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- Can there be a nested encoded string?
  - Yes, there can be nested encoded strings like k[string k[string]].
- Is the input always valid?
  - Yes, the input is always valid. 
- How does the pattern start?
  - The pattern begins with a number k, followed by an opening bracket [, followed by a string

   
```markdown
HAPPY CASE
Input: s = "3[a]2[bc]"
Output: "aaabcbc"

Input: s = "3[a2[c]]"
Output: "accaccacc"

Input: s = "2[abc]3[cd]ef"
Output: "abcabccdcdcdef"
```   
    
## 2: M-atch

<!-- See https://docs.google.com/document/d/1hYT1hoOJ6pFIt8A5q-PIZmYP7pB4WqlzyUJgFx9x2mY/edit#heading=h.ya2de4n4zsds for list of algorithms based on question type-->

> **Match** what this problem looks like to known categories of problems, e.g. Linked List or Dynamic Programming, and strategies or patterns in those categories.

For Array problems, we want to consider the following approaches:

- Utilize a Stack (Common Data Structure for Parenthesis Problems)
   - This problem follows the standard pattern for postfix notation. Moreover, to get the output, the expression is evaluated to have basic math with Parentheses like this example: ((2 + 1) * 3) = 9
If you have solved similar problem such as [Evaluate Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) or [Simplify Path](https://leetcode.com/problems/simplify-path/), it is clear that stack is best suited to implement such problems. We could implement a stack data structure or recursively build the solution by using an internal call stack.
- Queue: Queues fall into the same category as Stacks, do we need to maintain any sense of ordering to solve this problem?
- HashMap: HashMaps allow us to store data for quick access. What could we store in a HashMap to make this problem easier?
- Heap: Do we need some sort of ordering to our data that a Heap could provide?

## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** The stack follows the Last In First Out (LIFO) Principle, the top of the stack would have the data we must decode.

```markdown
1. Start decoding the last traversed string by popping the string decodedString and number k from the top of the stack.
2. Pop from the stack while the next character is not an opening bracket [ and append each character (a-z) to the decodedString.
3. Pop opening bracket [ from the stack.
4. Pop from the stack while the next character is a digit (0-9) and build the number k.
```

⚠️ **Common Mistakes**

* Treating `k` as a single digit. `k` can have multiple digits (e.g. `10[a]`), so the count must be accumulated as `num = num * 10 + int(char)` while consecutive digits are read.
* Forgetting to reset the accumulated number and the current string buffer after pushing them onto the stack at an opening bracket `[`, which corrupts the state of the enclosing level.
* Combining the popped state in the wrong order at a closing bracket `]`: the previously saved string comes first, followed by `k` copies of the just-decoded segment (`previous + k * current`).


## 4: I-mplement

> **Implement** the code to solve the algorithm.

```python
def decodeString(self, s: str) -> str:
        stack = []
        cur_level = []
        num = 0
        
        for char in s:
            if char.isdigit():
                num = num * 10 + int(char)
            
            elif char.isalpha():
                cur_level.append(char)
            
            elif char == '[':
                stack.append((num, [*cur_level]))
                cur_level = []
                num = 0
            
            elif char == ']':
                prev_level_num, prev_level = stack.pop()
                cur_level_string = "".join(cur_level)
                cur_level = [*prev_level, prev_level_num * cur_level_string] 
            
        return "".join(cur_level)
        
```

```java
class Solution {
    public String decodeString(String s) {
        Stack<Character> stack = new Stack<>();
        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) == ']') {
                List<Character> decodedString = new ArrayList<>();
                // get the encoded string
                while (stack.peek() != '[') {
                    decodedString.add(stack.pop());
                }
                // pop [ from the stack
                stack.pop();
                int base = 1;
                int k = 0;
                // get the number k
                while (!stack.isEmpty() && Character.isDigit(stack.peek())) {
                    k = k + (stack.pop() - '0') * base;
                    base *= 10;
                }
                // decode k[decodedString], by pushing decodedString k times into stack
                while (k != 0) {
                    for (int j = decodedString.size() - 1; j >= 0; j--) {
                        stack.push(decodedString.get(j));
                    }
                    k--;
                }
            }
            // push the current character to stack
            else {
                stack.push(s.charAt(i));
            }
        }      
        // get the result from stack
        char[] result = new char[stack.size()];
        for (int i = result.length - 1; i >= 0; i--) {
            result[i] = stack.pop();
        }
        return new String(result);
    }
}

```

## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

- Trace through your code with an input to check for the expected output
- Catch possible edge cases and off-by-one errors

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

Assume `N` is the length of the input `s`, `M` is the length of the decoded output, and `D` is the deepest bracket nesting. Every repeat count `k` is a positive integer, so each bracket's expansion appears at least once in the output, and the brackets at any one depth expand to at most `M` characters in total.

* **Time Complexity**: Neither fence is linear in the input or the output, because text decoded inside nested brackets is copied again at every enclosing bracket.
  * Java: each input character is pushed once, and each `]` pops its bracket's decoded content and pushes `k` copies of it, so the stack work is `O(N + M * D)`. For `s = "1[a" * D + "]" * D` (`N = 4D`, `M = D`), the bracket `i` levels from the inside pops and pushes `i` characters, about `D^2` operations in total.
  * Python: each `]` joins the current level and builds `k` copies of it, which is `O(M * D)` in total, as in Java. Each `[` and `]` also copies a whole level list (`[*cur_level]` or `[*prev_level, ...]`), and a level can hold up to `N` items, which adds `O(N^2)`. For `s = "1[a]" * m` (`N = 4m`), the top-level list gains one item per repetition and is copied twice per repetition, about `m^2` copied items. Overall the Python fence runs in `O(N^2 + M * D)`.
* **Space Complexity**: `O(N + M)`. The Java stack holds input characters that are not yet decoded plus decoded characters, and `decodedString` and `result` hold at most `M` characters each. In Python, the saved level lists hold at most one item per input character or closed bracket, and each joined or repeated string is at most `M` characters long.
