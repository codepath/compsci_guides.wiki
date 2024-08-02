*[[TIP102 Unit 1 Session 2 Advanced]] (Click for link to problem statements)*

## Problem Highlights

* 💡 **Difficulty:** Easy
* ⏰ **Time to complete**: 10 mins
* 🛠️ **Topics**: Matrix, 2D Array Manipulation
    
## U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.
> - Established a set (2-3) of test cases to verify their own solution later.
> - Established a set (1-2) of edge cases to verify their solution handles complexities.
> - Have fully understood the problem and have no clarifying questions.
> - Have you verified any Time/Space Constraints for this problem?

- The function transpose() should return the transpose of a given 2D matrix.
The transpose of a matrix is obtained by swapping rows and columns.

```
HAPPY CASE
Input: 
[    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
Expected Output: 
[    [1, 4, 7],
    [2, 5, 8],
    [3, 6, 9]
]

Input: 
[    [1, 2, 3],
    [4, 5, 6]
]
Expected Output: 
[    [1, 4],
    [2, 5],
    [3, 6]
]

EDGE CASE
Input: [[]]
Expected Output: []

Input: []
Expected Output: []
```

## P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Create a new matrix where the rows are swapped with the columns of the original matrix.

```
1. If the input matrix is empty or the first row is empty, return an empty list.
2. Determine the number of rows and columns in the input matrix.
3. Initialize a new matrix with dimensions swapped (columns become rows and rows become columns).
4. Iterate through the input matrix, and for each element, place it in the corresponding position in the transposed matrix.
5. Return the transposed matrix.
```

**⚠️ Common Mistakes**

- Forgetting to handle edge cases where the matrix is empty.
- Incorrectly initializing the dimensions of the transposed matrix.

## I-mplement

> **Implement** the code to solve the algorithm.

```
def transpose(matrix):
    if not matrix or not matrix[0]:
        return []

    rows = len(matrix)
    cols = len(matrix[0])
    
    # Initialize the transposed matrix with the flipped dimensions
    transposed_matrix = [[0] * rows for _ in range(cols)]
    
    for i in range(rows):
        for j in range(cols):
            transposed_matrix[j][i] = matrix[i][j]
    
    return transposed_matrix
```