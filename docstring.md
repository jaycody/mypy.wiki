>document functions, classes, modules with purpose, directions, and doctests
_________________________

####[PEP 257 -- Docstring Conventions](http://legacy.python.org/dev/peps/pep-0257/)
__________

###Def:
```
A docstring is a string literal that occurs as the first statement in a module, function, class, or method definition. Such a docstring becomes the __doc__ special attribute of that object.  
- PEP 257
```

###Use:
- functions:
```python
def accessDocstring(function):
  """Print docstring when called by help(function) OR via __doc__ attribute"""
```

- classes

- modules
  - the docstring for a module should be a mini manual for using the module
  - see [PEP 257: Docstring Conventions](http://legacy.python.org/dev/peps/pep-0257/)
```python
#! /usr/bin/env python
# mypyehlp.py

"""This module prints my python notes to the console"""
```
__________________

###Access the docstring
- help() function
```python
help(functionName)
```

- __doc__ attribute
```python
print functionName.__doc__
```

###Multi-Line docstring conventions:
```python
def geodesic(numSides=0.0, lenEdge=0.0):
  """Create a geodesic dome

  Keyword Arguments:
  numSides -- number of dome sides (default 0.0)
  lenEdge  -- length of the edge's on each side (default 0.0)
  """
```

###doctests
- embedding tests within docstrings
- see [doctest](https://github.com/jayjaycody/mypy/wiki/Python-Testing#doctest)

_______________________________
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