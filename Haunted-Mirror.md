*[[TIP102 Unit 9 Session 2]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Hard
* ⏰ **Time to complete**: 30-35 mins
* 🛠️ **Topics**: Trees, Recursion, Tree Transformation
    
## 1: U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- What is the structure of the tree?
    - The tree is a binary tree where each node represents an object the vampire is trying to see in the mirror.
- What operation needs to be performed?
    - The function needs to mirror the tree: at every node, the left and right children are swapped, so the tree becomes its own reflection.
- What should be returned?
    - The function should return the root of the mirrored tree. The examples below show that tree in level order.
- What if the tree is empty?
    - Return `None`, since there is nothing to mirror.

~~~
HAPPY CASE
Input: 
    body_parts = ["🧛‍♂️", "💪🏼", "🤳", "👟", None, None, "👞"]
    vampire = build_tree(body_parts)
Output: 
    ['🧛‍♂️', '🤳', '💪🏼', '👞', None, None, '👟']
Explanation: 
    The tree is mirrored by swapping the left and right children of all nodes.

EDGE CASE
Input: 
    spooky_objects = ["🎃", "😈", "🕸️", None, None, "🧟‍♂️", "👻"]
    spooky_tree = build_tree(spooky_objects)
Output: 
    ['🎃', '🕸️', '😈', '👻', '🧟‍♂️']
Explanation: 
    The tree is mirrored by swapping the left and right children of all nodes.
~~~
    
## 2: M-atch

> **Match** what this problem looks like to known categories of problems, e.g., Linked List or Dynamic Programming, and strategies or patterns in those categories.

For **Tree Transformation** problems, we want to consider the following approaches:

- **Recursion**: Recursion is a natural fit for tree problems. Mirroring a tree means mirroring its left subtree, mirroring its right subtree, and then swapping the two.
- **Tree Traversal**: Every node must be visited once so that its children can be swapped. Any traversal order works, including a level-order (BFS) traversal that swaps the children of each node it dequeues.

## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Recursively mirror the left and right subtrees of each node, then swap them, so that every node in the tree has its children reversed.

~~~
1) Define a recursive function `mirror_tree(root)`:
    - If `root` is `None`, return `None` (an empty tree is its own mirror).
    - Recursively mirror the left subtree and the right subtree.
    - Swap them: the mirrored right subtree becomes `root.left`, and the mirrored left subtree becomes `root.right`.
    - Return `root`.
~~~

**⚠️ Common Mistakes**

- Swapping only the root's children and forgetting to mirror the subtrees below them.
- Writing `root.left = mirror_tree(root.right)` and then `root.right = mirror_tree(root.left)`: the second line reads the `root.left` the first line just replaced, so the original left subtree is lost. Mirror both subtrees into temporary variables first, or swap with a single tuple assignment.

## 4: I-mplement

> **Implement** the code to solve the algorithm.

~~~python
class TreeNode():
    def __init__(self, value, left=None, right=None):
        self.val = value
        self.left = left
        self.right = right

def mirror_tree(root):
    # Base case: an empty tree is its own mirror
    if not root:
        return None
    
    # Mirror both subtrees first, then swap them
    left = mirror_tree(root.left)
    right = mirror_tree(root.right)
    root.left = right
    root.right = left
    
    return root
    
# Example Usage:
body_parts = ["🧛‍♂️", "💪🏼", "🤳", "👟", None, None, "👞"]
vampire = build_tree(body_parts)
print_tree(mirror_tree(vampire))  # ['🧛‍♂️', '🤳', '💪🏼', '👞', None, None, '👟']

spooky_objects = ["🎃", "😈", "🕸️", None, None, "🧟‍♂️", "👻"]
spooky_tree = build_tree(spooky_objects)
print_tree(mirror_tree(spooky_tree))  # ['🎃', '🕸️', '😈', '👻', '🧟‍♂️']
~~~
 
## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

~~~
- Example 1:
    - Input: 
        `body_parts = ["🧛‍♂️", "💪🏼", "🤳", "👟", None, None, "👞"]`
        `vampire = build_tree(body_parts)`
    - Execution: 
        - Mirror the left subtree rooted at "💪🏼": its only child "👟" moves from the left to the right.
        - Mirror the right subtree rooted at "🤳": its only child "👞" moves from the right to the left.
        - Swap the root's children: "🤳" becomes the left child and "💪🏼" the right child.
    - Output: 
        ['🧛‍♂️', '🤳', '💪🏼', '👞', None, None, '👟']
~~~

~~~
- Example 2:
    - Input: 
        `spooky_objects = ["🎃", "😈", "🕸️", None, None, "🧟‍♂️", "👻"]`
        `spooky_tree = build_tree(spooky_objects)`
    - Execution: 
        - "😈" is a leaf, so mirroring it changes nothing.
        - Mirror the subtree rooted at "🕸️": its children "🧟‍♂️" and "👻" swap.
        - Swap the root's children: "🕸️" becomes the left child and "😈" the right child.
    - Output: 
        ['🎃', '🕸️', '😈', '👻', '🧟‍♂️']
~~~

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

### Time Complexity:

- **Time Complexity**: `O(N)` where `N` is the number of nodes in the tree.
  - **Explanation**: Each node is visited once, and swapping its children takes constant time.

### Space Complexity:

- **Space Complexity**: `O(H)` where `H` is the height of the tree.
  - **Explanation**: The recursion stack holds one frame per level of the current path. This is `O(log N)` for a balanced tree and `O(N)` in the worst case, for a skewed tree. The tree is mirrored in place, so no other extra space is used.
