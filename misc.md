>quick reference for misc Python info
_____________________________

####Big-O Notation
- describes an algorithm's worst case computational needs as it scales relative to the size of the input
- expressed in terms of the size of the input 'n'
```text
O(n^3)
```
- a function in terms of Big-O notation only provides an upper bound on the growth rate of a function:
```text
f(x) is O(n)   

reads as ==> 'f of x is big Oh of n'
means ==> the number of steps to run f(x) is linear with respect to |x|, the size of the input x
```
#####O(1) -- Constant Time
- Constant time is Big-O of 1 --> O(1)
- not dependent on the size of the input
```python
# O(1)  -- Constant Time
def constantTime(x):
    return x

# Constant time is Big-O of 1 --> O(1)
```

```python
# O(3) -- Constant Time
def constantTime(x):
    y = x + 1
    return y
# Constant Time is Big-O of 1 --> O(1)

```

#####O(lg n)  --  Logarithmic Time
- Logarithmic Time is Big-O of log n --> O(lg n)
- fastest time bound for **search**
- faster than linear time.
- base-2 logarithm
```python
# O(lg n)  -- Logarithmic Time

def logTimeSearch(searchTerm, x):
    '''Use Bisection Search to find searchTerm in x (where x is a sorted list)
    Bisection search reduces the search space in x by half at every n step through x
    O(lg n) means the total number of steps n gets reduced by 1/2 at every step,
    thus making it faster than linear time O(n)
    '''

    if len(x) <= 0:
        return False

    midpointIndex = len(x)/2    
    midpointTerm = x[midpointIndex]

    if searchTerm == midpointTerm:
        return True    
    elif searchTerm > midpointTerm:
        return logTimeSearch(searchTerm, x[midpointIndex:])    # new list from midway to end of previous list
    elif searchTerm < midpointTerm:
        return logTimeSearch(searchTerm, x[:midpointIndex])   # new list from start to midway of previous list
    else:
        return False
# Logarithmic Time is Big-O of log n --> O(lg n)
```

#####O(n)  --  Linear Time
- Linear Time is Big-O of n --> O(n)
- steps to complete is directly proportional to size of input        
```python
# O(n)  --  Linear Time

def linearTime(x):
    '''Iterate once through all elements in x'''
    for item in x:
        print item

# Linear Time is Big-O of n --> O(n)
```

#####O(n lg n)  --  Loglinear Time
- LogLinear Time is Big-O of n log n --> O(n lg n)
- fastest time bound for **sorting** a list of elements
- Merge Sort is O(n lg n)
```python
# O(n lg n)  --  Loglinear Time

def logLinearSort(listX):
    '''Sort and return listX.
    Quicksort?  OR  Insertion Sort?  OR  Bubble Sort?
    '''
    
    # Which sort method demonstrates LogLinear Time?

    ## Implement LogLinear Search Method HERE
    ##
    ##

# LogLinear Time is Big-O of n log n --> O(n lg n)
```

#####O(n^2)  --  Quadratic Time
- Quadratic Time is Big-O of n squared --> O(n^2)
- nested for loops of 2-Dimensions
```python
# O(n^2)  --  Quadratic Time

def quadraticTime(x, y):
    '''Use nested for loops to demonstrate Quadratic Time'''
    
    for eachPixel in x:
        for everyPixel in y:
            color = get.pixel  # Hey, that's openFramwork's syntax!!

# Quadratic Time is Big-O of n squared  -->  O(n^2)
```

#####O(2^n)  --  ###Name###????  Exponential Time?
- perhaps the analogy of camera feedback would work where n = number of feedback loops
- ah, so if nested 2-D loops = O(n^2), where exponent defines number of nested loops
- so, n in Exponential Time describes the depth of nested loops, or nested loops of n-dimensions
- this would explain the radical difference between 2 vs 3 mixer feedback loops.
```text
2 Mixer Feedback Loop = nested loop of 2 dimensions --> O(n^2)
    - thus, for each step of outer loop-1, every step of next loop-2

3 Mixer Feedback Loop = nested loop of 3 Dimensions --> O(n^3)
    - for each step of outer loop-1:
        - every step in inner loop-2,
        - for each step in inner loop-2
            -every step in inner loop-3
```
#####Video Mixer Feedback is an O(n^n) operation!
- if the loop includes all other loops, then its Big-O notation is Big-O of n to the n-th
- feedback loops via mixers include all other loops and can thus be described by Big-O Notation
- For Mixer(x), the feedback complexity is O(n^n)
- An analysis of video-feedback complexity as it scales to the size of the Video Mixer Array.
- The following examples are O(n^n) in complexity: 
  - n=1 Mixer is O(1^1) = O(1)  --  Constant Image
  - n=2 Mixers is O(2^2)  -- Quadratic Image
  - n=3 Mixers is O(3^3)  -->>>>

#####Time Complexity of Recursion
- time complexity of a factorial (!n = n*(n-1)) is dependent on the number of times it is called.
- for factorial, there are no nested loops requiring more than one step, so recursively calling factorials is functionally equivalent to a standard for loop O(n), linear time.
- for any function g(x) whose recursive call is on a subproblem x-1, then linear time 
- if however the recursive call starts to branch horizontally within each Dimension, then the time complexity will exceed linear time.
```python
# Recursive Call Exceeding Linear Time

def nonLinearRecursiveCall(x):
    if x < 0:
        break
    elif x % 2 == 0:
        y = x
        y = y*2
        x -= .0001
        return nonLinearRecusiveCall(x)
    else:
        y = x
        drawCircle(x,y)
        return nonLinearRecusriveCall(y)
```
- if recursive function g(x) makes a recursive call to a subproblem of size x/b, the complexity of the function will be be log base-b n.

#####Complexity of Fibonacci
- seems initially to be linear but each sub level is a branching factor of 2
- every call to fib generates two more calls.
- thus Big-O of fib is O(2^n)
```text
# Recursive Call to Fibonacci

fib(n) = fib(n-1) + fib(n-2)

fib(6) = 
         fib(5) + fib(4)
                        + fib(4) + fib(3) + fib(3) + fib(2)
                                                           + fib(3) + fib(2) + fib(2) + fib(1) + fib(1) + fib(0)        
```  
- a bound tighter than O(2^n) exists for Fibonacci involving the Golden Ratio.  
  - See: Fibonacci Complexity     

                                              
___________

####Development Plan, Generic
1. Start by writing a small program with no function definitions
2. Once the program is working, **encapsulate** it in a function and give it a name
3. **Generalize** the function by giving it appropriate parameters
4. Repeat steps 1-3 until you have a set of working functions
5. Refactor

___________________

####sys.exit for Incremental Dev
```python
sys.exit(0)  # Exit code 0 = clean exit without errors or problems
```
```python
sys.exit(1)  # Exit code 1 = means program exits due to some issue/error/problem
```
- don't do it!  Don't write the entire script all at once!
- instead, develop incrementally:
	1. identify **milestones**
	2. print the data structures at **that** point
	3. use sys.exit(0) so the program doesn't run beyond that milestone
- once the milestone code is working, move on to the next milestone by advancing the sys.exit(0)

___________________

####The '-tt' Flag
- detects issues betweens tabs and spaces
- placed in the #! /usr/bin/env python  -tt
- '-tt' will hault the program if detects combination of tabs and spaces

_____________________________

####Run as SCRIPT or MODULE ==> a self-check
- the following tests whether the code is running on it's own or if it's being imported.  
- if running as a script, then the code in the conditional (the test code) will run.
- if imported, then the test script remains dormant  

>
```python
if __name__ == '__main__':
	"""test whether code is running as script or as import.
	Remains silent if being imported.  Instanciates the following code if running as script
	"""
	world = NasWorld()
	nas = rapper()
	nas.delay = 0.0001
	numSided = 5
	wait_for_user()
```
______________________

####Accessing the Doc String with **help()** AND **.__doc__**
1. the help utility ==> **help()**

```python
help(moduleFoo.functionFoo)
```

2. the **.__doc__** attribute

```python
import moduleFoo
print moduleFoo.functionFoo.__doc__
```

- the .__doc__ attribute is what python scripts use to access functions in other modules 
- it is an attribute because everything in python is an object
- functions and attributes become available once the module is imported
- **import the search path** to import all the functions and attributes in the python path.  Do so by importing the sys module

```python
import sys
sys.path
```


______________________

####Using _typ_, _str_, _dir_, and other built in functions
- **type**  => returns data type
```python
type(1)
<type 'int'>
```

- **str**  => coerces data into a string
```python
str(1)
'1'
```

- **dir** ==> returns a list of the attributes and methods of any object:  modules, functions, strings, lists, dictionaries
- calling did() without an argument returns the list of names in the current local scope.
```python
dir()
```

- calling dir on a module returns all the attributes, including __doc__ and __name__
```python
li = []
dir(li)

d = {}
dir(d)

import moduleFoo
dir(moduleFoo)
```
- **callable** ==> this function takes any object and returns true if the object is callable or false if not
```python
import drawShape
callable (drawShape.getShapeType)
True
```
________________________

####the **__builtin__** function
- all python's built in functions are stored in this module
  - str, dir, __name__, callable(), help(), etc
- use in conjunction with the **info** function
```python
import __builtin__
dir(__builtin__)
```

________________________

####get object attributes with **getattr(object, "attribute")**
- from [Dive Into Python](http://www.diveintopython.net/power_of_introspection/getattr.html)
- Get **attributes** from objects and modules
- **getattr** is an incredibly useful built-in function that returns any attribute of any object or modules
- get attribute method from an object instance
```python
getattr(object, "attribute")
# is functionally equivalent to:
object.attribute
```
- if the object is a module, then 'attribute' can be anything defined by the module (function, class, or global variable)
```python
getattr(moduleFoo, "functionBar")
getattr(moduleFoo, "globalVariableBar")
getattr(moduleFoo, "classBar")
```
- example
```python
# in textReader.py exists globabl variable
attrTestVariable = 109.0

# import the textReader module, then use getattr to extract variable info
import textReader
getattr(textReader, "attrTestVariable")

109.0
```






_______________________

####Adding Command Line Arguments with argv
- ex1

```python
# gets argv from command line  
import sys  
# helps loops through argvs  
import fileinput  
 
def getDimension(argvIndex):  
	'''takes commnad line arg for number of sides of polygon.  
	When no input present, uses default num of sides  
	'''  
  
	if argvIndex+1 > len(sys.argv):  
		return 25  
		
	else:  
		dimension = int(sys.argv[argvIndex])  
		#print dimension  
		return dimension  
  
d = getDimension(1)  
print d  
print "variable type = ", type(d)  

#check the range  
for i in range(len(sys.argv)):
	print sys.argv[i]
lengthArgsArray = len(sys.argv)
print lengthArgsArray

```

- ex2
```python
def main():
  if len(sys.argv) != 3:
    print 'usage: ./wordcount.py {--count | --topcount} file'
    sys.exit(1)    # where exit code 1 = exit caused by error

  option = sys.argv[1]
  filename = sys.argv[2]
  if option == '--count':
    print_words(filename)
  elif option == '--topcount':
    print_top(filename)
  else:
    print 'unknown option: ' + option
    sys.exit(1)   # where exit code 1 = exit caused by error

if __name__ == '__main__':
  main()
```
______________________

###Definitions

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