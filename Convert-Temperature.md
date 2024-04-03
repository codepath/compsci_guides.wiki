```python
def convertTemp(celsius):
	output = []
	kelvin = celsius + 273.15
	farenheit = celsius * 1.8 + 32.0
	
	output.append(kelvin)
	output.append(farenheit)
	return output
```