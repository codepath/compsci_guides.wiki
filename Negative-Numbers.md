```python
def print_negatives(lst):
	for number in lst:
		if number < 0:
			print(number)
	
	
print_negatives([1,-2, 4, 3, -5]) 
# Output: 
# -2 
***

# -5

print_negatives([1,2,3,4,5]) # No output
```