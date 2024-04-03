```python
def halve_list(lst): # Function signature
	result = [] # Create a list to store halved values
	for number in lst: # Loop through numbers in input list
		halved = number / 2 # Divide number by two
		result.append(halved) # Append halved number to end of input list
	return result # return result list

halve_list([2,4,6,8]) # Call the function
```