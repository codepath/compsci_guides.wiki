```python
# Example Input: nums = [3,0,1]
# Expected Output: 2

def find_missing(nums):
	nums.sort()
	missing = 0
	for num in nums:
		if num == missing:
			missing += 1 
	return missing
```