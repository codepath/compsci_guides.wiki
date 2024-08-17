*[[TIP102 Unit 6 Session 1 Advanced]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Medium
* ⏰ **Time to complete**: 20-30 mins
* 🛠️ **Topics**: Linked Lists, Cycle Detection, Slow and Fast Pointer Technique
    
## 1: U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- What does the problem ask for?
    - The problem asks to find the starting point of a loop (cycle) in a linked list. If no loop exists, return `None`.
- What approach can be used?
    - The slow and fast pointer technique can be used to detect a cycle and then determine the start of the cycle.

~~~
HAPPY CASE
Input: path_start = Node('Start', Node('Point 1', Node('Point 2', Node('Point 3')))), with Point 3 pointing back to Point 1
Output: "Point 1"
Explanation: The linked list has a cycle that starts at "Point 1".

EDGE CASE
Input: path_start = None
Output: None
Explanation: An empty linked list has no cycle.

EDGE CASE
Input: path_start = Node('Start')
Output: None
Explanation: A single-node list with no cycle should return None.
~~~
    
## 2: M-atch

> **Match** what this problem looks like to known categories of problems, e.g. Linked List or Dynamic Programming, and strategies or patterns in those categories.

For **Linked List** problems involving **Cycle Detection and Cycle Start Determination**, we want to consider the following approaches:

- **Two Pointers (Slow and Fast Pointer Technique)**: Use two pointers to first detect the cycle and then determine the start of the cycle.

## 3: P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** We will use the slow and fast pointer technique to first detect if a cycle exists. If a cycle is detected, we will then reset one pointer to the start of the list and move both pointers one step at a time until they meet, which will be the start of the cycle.

~~~
1) Initialize two pointers, slow and fast, both pointing to the head of the list.
2) Traverse the list with the following steps:
    a) Move the slow pointer by one step.
    b) Move the fast pointer by two steps.
    c) If slow and fast pointers meet, a cycle is detected.
3) If a cycle is detected:
    a) Reset one pointer (slow) to the start of the list.
    b) Move both pointers one step at a time until they meet; this meeting point is the start of the cycle.
4) If no cycle is detected, return None.
~~~

**⚠️ Common Mistakes**

- Failing to handle cases where the list is empty or contains only one node.
- Incorrectly updating pointers during the second traversal, leading to incorrect results.

## 4: I-mplement

> **Implement** the code to solve the algorithm.

~~~python
class Node:
    def __init__(self, value, next=None):
        self.value = value
        self.next = next

# Function to find the start of the cycle in the linked list
def cycle_start(path_start):
    if not path_start or not path_start.next:
        return None

    slow = path_start
    fast = path_start

    # Step 1: Detect cycle using slow and fast pointers
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

        if slow == fast:
            break
    else:
        return None  # No cycle detected

    # Step 2: Find the start of the cycle
    slow = path_start
    while slow != fast:
        slow = slow.next
        fast = fast.next

    return slow.value
~~~

## 5: R-eview

> **Review** the code by running specific example(s) and recording values (watchlist) of your code's variables along the way.

- **Example**: Use the provided `path_start` linked list to verify that the function correctly identifies the start of the cycle.

## 6: E-valuate

> **Evaluate** the performance of your algorithm and state any strong/weak or future potential work.

Assume `N` represents the number of nodes in the linked list.

- **Time Complexity**: `O(N)` because each node is visited at most twice.
- **Space Complexity**: `O(1)` because the algorithm uses a constant amount of extra space for pointers.