*[[TIP101 Unit 8 Session 2]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Medium
* ⏰ **Time to complete**: 20 mins
* 🛠️ **Topics**: Trees, Binary Search Trees, Node Deletion
    
## 1: U-nderstand

> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- Question: What strategy should be used to handle deletion when a node has two children?
    - Answer: Use the in-order successor of that node, which is the smallest value in its right subtree, to replace the node.

```
HAPPY CASE
Input: TreeNode(10, left=TreeNode(5), right=TreeNode(15, left=TreeNode(12), right=TreeNode(20))), key = 15
Output: TreeNode structure with TreeNode(20) replacing the deleted node (15); 12 remains as the left child of the new node.
Explanation: Node 15 is replaced by its in-order successor, 20.

EDGE CASE
Input: TreeNode(10, left=TreeNode(5), right=TreeNode(15)), key = 10
Output: TreeNode structure with TreeNode(15) as the new root.
Explanation: Root node is deleted and replaced by its in-order successor, 15.
```

## 2: M-atch

> **Match** what this problem looks like to known categories of problems, e.g. Linked List or Dynamic Programming, and strategies or patterns in those categories.

This problem is a classic node deletion scenario in a binary search tree, which is fundamental for maintaining the integrity of data structures while allowing dynamic data modification.

## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Navigate the tree to locate the node to be deleted, then adjust the tree structure based on the node's number of children.

```
1) If the node to be deleted has no children, simply remove it.
2) If the node has one child, replace the node with its child.
3) If the node has two children, replace the node with its in-order successor and remove the successor from its original position.
4) Maintain the BST properties throughout the process.
```

**⚠️ Common Mistakes**

- Failing to correctly reconnect the children of the in-order successor.

## 4: I-mplement

> **Implement** the code to solve the algorithm.

```python
class TreeNode:
    def __init__(self, key, value=None, left=None, right=None):
        self.key = key
        self.val = value
        self.left = left
        self.right = right

def find_min_node(node):
    """Return the node with the smallest key in this (sub)tree."""
    cur = node
    while cur and cur.left:
        cur = cur.left
    return cur

def remove_bst(root, key):
    if not root:
        return None

    if key < root.key:
        root.left = remove_bst(root.left, key)
    elif key > root.key:
        root.right = remove_bst(root.right, key)
    else:
        # Found the node to delete
        if not root.left:
            return root.right
        if not root.right:
            return root.left

        # Two children: replace with in-order successor (min of right subtree)
        succ = find_min_node(root.right)
        # Copy successor's key/value into current node
        root.key, root.val = succ.key, succ.val
        # Delete the successor node from the right subtree
        root.right = remove_bst(root.right, succ.key)

    return root
```

## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

- Ensure that the tree maintains its BST properties after deletion and that all pointers are correctly updated.

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

* **Time Complexity**: `O(h)` where h is the height of the tree. In the worst case for a skewed tree, this could be `O(n)`.
* **Space Complexity**: `O(h)` due to recursion, which can become `O(n)` in the worst-case scenario.
