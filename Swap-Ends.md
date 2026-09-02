*[[TIP101 Unit 3 Session 1]] (Click for link to problem statements)*

## U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.

- Will the string ever be empty?
  - Potentially, yes. Your code should allow for this.

## P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Slice the input string into three components and then combine them at the end.

```markdown
1) If the string has fewer than two characters, return it unchanged (there are no distinct ends to swap)
2) Slice the last character from the input string
3) Slice the middle (excluding the first and last) characters from the input string
4) Slice the first character from the input string
5) Return these three components added together in the order: last, middle, first
```

## I-mplement

```python
def swap_ends(my_str):
    # A string with fewer than two characters has no distinct ends to swap
    if len(my_str) <= 1:
        return my_str
    return my_str[-1:] + my_str[1:-1] + my_str[:1]
```
