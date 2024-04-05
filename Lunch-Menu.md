*[[Unit 1 Session A]]*

## U-nderstand
 
> **Understand** what the interviewer is asking for by using test cases and questions about the problem.

- Should the function always print the same food item?
  - No.  It should print whatever food item was used when the function was called.
- Does it matter which emoji I use?
  - Not really, but the output will make more sense if you use a food emoji.
   
## P-lan

> **Plan** the solution with appropriate visualizations and pseudocode.

**General Idea:** Put the lines of code in order to write and call a function that prints a message.

```markdown
1) Call the provided function, passing in a food item.
```

**⚠️ Common Mistakes**

- Emojis are considered characters by python, and thus need to be put in quote-marks, like strings.

## I-mplement

```python
print_menu("🍕")
```