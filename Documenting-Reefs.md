*[[TIP102 Unit 8 Session 1]] (Click for link to problem statements)*

*[[TIP103 Unit 4 Session 2]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Easy
* ⏰ **Time to complete**: 10 mins
* 🛠️ **Topics:** Binary Tree, Tree Traversal, Recursion
    
## 1: U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- What is the preorder traversal in a binary tree?
    - In preorder traversal, you visit the root node first, then recursively visit the left subtree, followed by the right subtree.
- How should the function behave if the tree is empty?
    - The function should return an empty list if the tree is empty.

~~~
HAPPY CASE
Input: Binary tree with nodes ["CoralA", "CoralB", "CoralD", "CoralE", "CoralC"]
Output: ["CoralA", "CoralB", "CoralD", "CoralE", "CoralC"]
Explanation: The preorder traversal visits the nodes in the correct order.

EDGE CASE
Input: Binary tree with only one node ["CoralA"]
Output: ["CoralA"]
Explanation: The tree only has a root, so the output is just the root's value.
~~~
    
## 2: M-atch

> **Match** what this problem looks like to known categories of problems, e.g. Linked List or Dynamic Programming, and strategies or patterns in those categories.

For Tree Traversal problems, we want to consider the following approaches:

- **Binary Tree Traversal:** Perform a preorder traversal to collect the node values in the correct order.
- **Recursion:** Use recursion to traverse the tree in preorder.

## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Traverse the tree using preorder traversal and collect the node values.

~~~
1) If the current node is None, return an empty list.
2) Start by visiting the root node and store its value.
3) Recursively traverse the left subtree and collect its values.
4) Recursively traverse the right subtree and collect its values.
5) Return the list of node values from the traversal.
~~~

**⚠️ Common Mistakes**

- Not properly handling the base case where the tree is empty.
- Incorrectly ordering the traversal steps, which could lead to incorrect results.

## 4: I-mplement

> **Implement** the code to solve the algorithm.

~~~python
class TreeNode:
    def __init__(self, value, left=None, right=None):
        self.val = value
        self.left = left
        self.right = right

def explore_reef(root):
    # Base case: if the current node is None, return an empty list
    if root is None:
        return []
    
    # Preorder traversal: visit root, left subtree, then right subtree
    result = [root.val]  # Visit the current node
    result += explore_reef(root.left)  # Traverse the left subtree
    result += explore_reef(root.right)  # Traverse the right subtree
    
    return result
~~~
 
## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

- Test with the example given:
    - Input: Binary tree with nodes ["CoralA", "CoralB", "CoralD", "CoralE", "CoralC"]
    - Expected Output: ["CoralA", "CoralB", "CoralD", "CoralE", "CoralC"]
    - Verify that the output matches the expected result.

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

Assume `N` represents the number of nodes in the binary tree.

* **Time Complexity:** `O(N * H)` where `H` is the height of the tree, counted in levels (so a single-node tree has `H = 1`). Each node is visited once, but `result += explore_reef(...)` extends `result` with every value returned from the subtree, which costs time proportional to the size of that subtree. Each value is therefore copied once for every ancestor above it, so the total work is the sum of all node depths: `O(N log N)` for a balanced tree and `O(N^2)` for a skewed tree.
* **Space Complexity:** `O(H)` where `H` is the height of the tree, due to the recursive call stack.