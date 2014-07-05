###style guide

_____________

####Docstring Conventions:

- "A universal convention supplies all of maintainability, clarity, consistency, and a foundation for good programming habits too..."
- if a method, function, or class begins with a string literal, it is stored in the object's __doc__ attribute
- a phrase ending in a period that PRESCRIBES the function or method's effect AS A COMMAND
	- eg """Do FOO!  Return Bar!"""
	- write as a PRESCRIPTION, not as a DESCRIPTION!
	- eg not, """Returns a BAR"""  but """Return Bar"""
- multi-line docstrings are one-line summaries followed by blank line then multi-line descriptions
	- eg 
	```python
	"""Multi-Line docstring starts with one-line summary

	Followed by a blank line, then a more general description
	requiring as many lines as required
	"""
	```
	- all lines of the multi-line docstring are indented to same indent as the first quotes

___________________

####**BOOLEANS**
- Do NOT compare boolean values to True or False using ==
```
Yes:    if greeting:
No:     if greeting == True:
Worse:  if greeting is True:
```

- For sequences (strings, lists, tuples) use the fact that empty sequences are false  
```
Yes:    if not seq:
        if seq:
No:     if len(seq):
       	if not len(seq):
```