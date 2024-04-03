```python
def calculate_tip(bill, service_quality):
	if service_quality == "poor":
		return bill * .1
	elif service_quality == "average":
		return bill * .15
	elif service_quality == "excellent":
		return bill * .2
	else:
		return None
```