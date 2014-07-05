###Definitions
_____________

- **encapsulation**:  wrapping a piece of code in a function
- **generalization**:  adding a parameter to a function
- **keyword arguments**:  for clarity, include name of parameters in argument list when calling function
	- ex   
	```polygon(t=bob ,length=50 ,n=5)```
- **interface of a function**:  summary of how the function is used.  
	- what are the parameters?, what is the return value?, etc.
	- an **interface** is like a contract between a function and a caller.
		- The CALLER agrees to provide certain parameters (PRECONDITIONS)
		- The FUNCTION agrees to do certain work  (POSTCONDITIONS)
- **BOOLEANS**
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