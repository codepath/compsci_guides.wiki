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

- What is a postorder traversal in a binary tree?
    - Postorder traversal visits the left subtree, then the right subtree, and finally the root node.
- How should the function behave if the tree is empty?
    - The function should return an empty list if the tree is empty.

~~~
HAPPY CASE
Input: Binary tree with nodes ["Leaf1", "Node1", "Leaf2", "Leaf3", "Node2", "Root"]
Output: ["Leaf1", "Node1", "Leaf2", "Leaf3", "Node2", "Root"]
Explanation: The postorder traversal visits the nodes in the correct order.

EDGE CASE
Input: Binary tree with only one node
Output: ["Root"]
Explanation: The single node is the root and is returned as the only element.
~~~
    
## 2: M-atch

> **Match** what this problem looks like to known categories of problems, e.g. Linked List or Dynamic Programming, and strategies or patterns in those categories.

For Tree Traversal problems, we want to consider the following approaches:

- **Binary Tree Traversal**: Perform a postorder traversal to collect the node values in the correct order.
- **Recursion**: Use recursion to traverse the tree in postorder.

## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Traverse the tree using postorder traversal and collect the node values.

~~~
1) If the current node is None, return an empty list.
2) Recursively traverse the left subtree and collect its values.
3) Recursively traverse the right subtree and collect its values.
4) Add the current node's value after traversing both subtrees.
5) Return the concatenation of the left subtree values, right subtree values, and the current node's value.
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

def survey_tree(root):
    if root is None:
        return []
    
    # Perform postorder traversal: left, right, root
    left_subtree = survey_tree(root.left)
    right_subtree = survey_tree(root.right)
    
    return left_subtree + right_subtree + [root.val]
~~~
 
## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

- Test with the example given:
    - Input: Binary tree with nodes ["Leaf1", "Node1", "Leaf2", "Leaf3", "Node2", "Root"]
    - Expected Output: ["Leaf1", "Node1", "Leaf2", "Leaf3", "Node2", "Root"]
    - Verify that the output matches the expected result.

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

Assume `N` represents the number of nodes in the binary tree.

* **Time Complexity**: `O(N log N)` on balanced trees, `O(N^2)` worst case. Each node is visited once, but the return `survey_tree(root.left) + survey_tree(root.right) + [root.val]` allocates a new list and copies both sub-results at every frame — Python's `+` on sequences copies elements. Summed across a balanced tree that is `O(N log N)`; on a skewed tree the top call alone copies about `N` elements and recursion adds another `N-1, N-2, ...`, giving `O(N^2)`. Appending into a shared accumulator (or using an iterative-with-stack version) restores linear time.
* **Space Complexity**: `O(N)`. The recursive call stack is only `O(H)` where `H` is the height of the tree, but each frame holds its already-built `left_subtree` copy alive while the right subtree recursion runs, so the copied sublists retained across frames total up to `N` elements even on a balanced tree. The append-into-a-shared-accumulator variant brings auxiliary space down to `O(H)`.
