```python
def count_evens(lst):
	count = 0
	for num in lst:
		if num % 2 == 0:
			count += 1
	return count
```