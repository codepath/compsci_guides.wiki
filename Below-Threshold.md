```python
def count_less_than(numbers, threshold):
	count = 0
	for num in numbers:
		if num < threshold:
			count += 1
	return count
```