```python
def move_zeroes(nums):
    result = []
    for num in nums:
	    if num != 0:
		    result.append(num)
		
		zero_count = nums.count(0)
		for num in range(1, zero_count + 1):
			result.append(0)

    return result
```