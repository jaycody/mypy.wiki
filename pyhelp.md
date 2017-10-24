## pyhelp
>quick reference for standard syntax
____________________


- [strings](https://github.com/jayjaycody/mypy/wiki/pyhelp#strings)
- [lists](https://github.com/jayjaycody/mypy/wiki/pyhelp#lists)
- [dicts](https://github.com/jayjaycody/mypy/wiki/pyhelp#dicts)
- [[tuples]]
- [file objects](https://github.com/jayjaycody/mypy/wiki/pyhelp#file-objects)

________________________________


### Make Python Script Executable from anywhere:
1. make script executable: 
```cmi
chmod +x myscript.py
```

2. add **OCTOTHORPE** to script's first line
    - '#'' + ! + path to python
    - whereis python + env + space + python;
```python
#! /usr/bin/env python"
```

### strings:
```python
s = ""
```

#### string funcitons:  (strip, split, replace, upper, lower)
- Strips whitespace from begining and end.  **Returns new string**
```python
newString = s.strip() 
```

- Splits string at argument.  **Returns a new list.**
```python
listOfStringElements = s.split()              # Splits on empty space

# OR 

listOfStringElements = s.split("splitter")    # Splits on argument (eg ",")
```

- Swaps parts of strings.  **Returns new string**
```python
s.replace('old string' , 'with new string')   
```

- Changes casing and **returns new string.**  Does NOT alter actual string (unlike list.reverse())
```python
newString = s.lower()

# OR

newString = s.upper()
```

#### search within a string
- **returns index** locating the first letter of sub string 
```python
index = s.find('foo')  						# returns -1 if not found
```

- Conditionals - **Returns boolean**
```python
if "foo" in s:
	# do this
```

#### slice syntax
>a handy way to refer to sub-parts of sequences -- typically strings and lists.

- between index range
```python
newString = s[startIndex:endIndex]   # up to but NOT including final index
```

- slice between indexFoo and the end
```python	
newString= s[index:len(s)]

# or easier to use '-1' as the final index #

newString = s[0:-1]
```

- slice between beginning and end
```python
newString = s[:]  			# all
```

- slice from specific index to the end
```python
newString = s[index:] 		# from index 5 on
```

- slice from the end
```python
# example string is 'Hello'

s[-1]  # newS = 'o' ==> last char

s[-4]  # newS = 'e' ==> fourth char from the end

s[:-3] # newS = 'He' ==> up to but not including last 3

s[-3:] # newS = 'llo' ==> starting with 3rd char from the end and extending to the end
```

- reverse a string
```python
reversedString = s[::-1]  
```

- 'a neat truism of slices for any index'
```python
# for any index n (even negative index numbers of index out-of-bounds)
s[:n] + s[n:] == s

# s[:n] and s[n:] always partition the string into two string parts, 
#   conserving all characters
```

- merge sliced strings with concatination
```python
newString = string[5:9] + otherString[0:2]

# and

originalString = string[:n] + string [n:]
```

#### String Methods Summarized:
- s.lower(), s.upper() -- returns the lowercase or uppercase version of the string
- s.strip() -- returns a string with whitespace removed from the start and end
- s.isalpha()/s.isdigit()/s.isspace()... -- tests if all the string chars are in the various character classes
- s.startswith('other'), s.endswith('other') -- tests if the string starts or ends with the given other string
- s.find('other') -- searches for the given other string (not a regular expression) within s, and returns the first index where it begins or -1 if not found
- s.replace('old', 'new') -- returns a string where all occurrences of 'old' have been replaced by 'new'
- s.split('delim') -- returns a list of substrings separated by the given delimiter. The delimiter is not a regular expression, it's just text. 'aaa,bbb,ccc'.split(',') -> ['aaa', 'bbb', 'ccc']. As a convenient special case 
- s.split() (with no arguments) splits on all whitespace chars.
- s.join(list) -- opposite of split(), joins the elements in the given list together using the string as the delimiter. e.g. '---'.join(['aaa', 'bbb', 'ccc']) -> aaa---bbb---ccc


#### Unicode
- regular python strings are **NOT** unicode, they are just plain bytes.  
- to create a unicode string, use the prefix 'u' on the string literal
```python
uniCodeString = u'A unicode \nu0183 string \xf1'
```
- unicode strings are different types of objects from regular 'str' objects, but the unicode string is compatible (they share the same cuperclass 'basestring'), and the various libraries work correctly if passed a unicode string  (from google's python class)
- convert a unicode string to plain bytes with an enconding such as 'utf-8', call the unicodeString.encode('utf-8') method on the unicode string.
```python
# using unicode String from previous example, convert to unicode string to plain bytes

plainBytesString = unicodeString.encode('utf-8')
```
- to convert plain bytes to a unicode string, use the unicode(s, encoding) function
```python
# using the plain bytes string from previous example, convert to a unicode string

unicodeString = unicode(plainBytesString, 'utf-8')
```
- summary of unicode conversions:
```python
ustring = u"this is now unicode"                   # unstring = u"string becomes unicode"
plainBytes = ustring.encode('utf-8')               # ustring.encode(encoding)
backToUstring = unicode(plainBytes, 'utf-8')       # unicode(s, encoding)
```


------------------------------------


### lists:
```python
list = []
```

##### query a list:
```python
getElement = list[index]           # returns element from specified index

getElement = list.pop(index)       # returns element AND removes element

getIndex = list.index(element)     # returns index of item

getSliceOfList = list[0:10]        # returns list sliced from range

```

##### replace elements in list:
```python
list[index] = element    # replaces single element at specified location in list  

list[0:5] = element      # replaces all elements in index range with values from iterated element.
				      
```

##### add elements to list (insert, extend, append):
```python
list.insert(index, element) # Inserts element.  Changes the list by adding item to specific spot
 							# Does not replace element.  Does not return list

list1.extend(list2)         # Extends list1 by list2.  Does not return list
    				        # same as l1 = l1 + l2

list.append(element)        # Adds element to end of list.  Does not return a list
```

##### remove elements from list:
```python
del list[index]             # Deletes element at specific index

del list[-2:]				# Delete last two elements.  works b/c lists are mutable, unlike strings

list.remove(element)        # Removes FIRST instance of element.  does not return

element = list.pop(index)   # FINDS, REMOVES, and RETURNS item at index foo  returns items
```

##### reverse list:
```python
list.reverse()              # Permanently reverses list.  Does NOT return new list.
```


##### join ==> glues together the elements of a list into a single string
```python
stringedElements = " ".join(list)      # returns a string made by joining the string elements together with whatever's in quotes
```

##### split ==> splits a single string into elements of a list, returns a list of the individual parts
```python
listOfElements = stringFoo.split(":")  # splits a string and returns a list of individual items from that string

listOfWords = stringBar.split()        # empty set splits at blank spaces returns list
```

##### sort list
- sort alphanumerically  (ascending or reversed)
```python
sortedList = sorted(listToSort)                         # returns new list

reveresSortedList = sorted(listToSort, reverse = True)  # returns new list
```

- sort by python function (eg len())
```python
sortedList = sorted(listToSort, key=len)                # returns new list sorted according to python functions
```

- custom sort list:
```python
# 1) Define a function that specifies a custom sort order starting with specified key

def myFunction(x):
	firstNum = str(x) #passed in from search function
	return firstNum

# 2) Call the custom sort inside the list(sort) function

customSortedList = sorted(listToSort, key = myFunction(10))
```

##### iteratate through list:
```python
for element in list:
	# do this to each
```

##### search through list:
```python
if element in list: 
	# then do this
```

----------------------------------------

### dicts:
```python
d = {}
# or
d = dict(key1=1, key2=2)
```

##### list keys, values or key/value pairs:
```python
listKeys = d.keys()        # returns list of keys

listValues = d.values()    # returns list of values

listPairs = d.items()      # returns list of key/value tuples
```

##### assign value to key:
```python
d['key'] = value           # Creates new key or overwrites existing key
```

##### query key's value:
```python
value = d['key']           # retuns value for specified key
```

##### iterate through dict:
- Iterates through keys  
```python
for key in d.keys():  
	print key
```

- Iterates through **sorted** keys
```python
for key in sorted(d.keys()): 
	print "key = ", key
```

- Iterates through sorted key/value tuples.
```python
for pair in sorted(d.items()): 
	print "key = %s  :: value = %s" % (pair) 	# where type(pair) = a tuple
```

- Iterates through **sorted** keys.  Prints key/value pairs from tuple
```python
for key in sorted(d.keys()):  
	print "key: ", key, "--> ", d[key]

	# simpler print statment
	print key, d[key]
```

- Iterate through key/value tuple pairs
```python
for k, v in d.items():
	print k, '>', v
```

##### Sort dict by VALUE!!
```python
for key in sorted(d.keys(), key=d.get):
  print key, '= ', d[key]
```

##### query to avoid 'KeyError' in abscence of key
- Regular query throws 'KeyError:' when key is missing
```python
value = d['z'] 				# Triggers KeyError

Traceback (most recent call last):
	File "<stdin>", line 1, in <module>
KeyError: 'c'
```

- Conditional avoids KeyError by first checking for key's presence 
```python
if 'z' in d: 				# Checks for key first
	value = dict['z']
```

- Dot-get syntax avoids KeyError AND Returns 'None' when key is missing
```python
value = d.get('z')  		# Returns 'None'	  
```

##### Deleting keys
```python
del d['key1']
```

________________________________

### file objects:

##### Create File Object
```python
fileObject = open("filename.txt", 'r' | 'w' ) 
```

##### Read a File
- Reads ALL LINES at once
- **returns a string of all words**
```python
f = open('/path/to/file', 'r+')
stringOfContents = f.read()          # Retuns file as one long string
```

##### Iterate through File Object
- Print Each Line, List all Lines, or String All words
- open file and print each line
```python
f = open('filename.txt', 'r')
for line in f:  
	print line    # Prints each line in the file
```

##### Read EACH LINE of a file
- returns a list of all lines.
```python
f = open('/path/to/file', 'r+')
listOfLines = f.readlines()     # Returns list of lines
```

##### Read Using 'with' Command
- ensures the file is properly closed in all cases
```python
with open('/path/to/file', 'r+') as f:
  contents = f.read()
# do more stuff
```

##### close a file object:
```python
fileOjbect.close()
```

##### Don't Slurp
- UNIX Filters instead
- the elegant way to read a file in python
- from [Don't Slurp: How to Read Files in Python]
- here's the common way of reading files in python:  **SLURPING**
```python
# 'slurping' method of file reading  in python
f = open('path/to/file', 'r+')
contents = f.read()
```
- problems with **SLURPING**:
  1. it is memory inefficient
  2. it's slower than processing the data b/c it waits for everything to be read first before doing anything to it.
- **FILTER** - a better way to **SLURP**
  - a [UNIX filter] is a program that reads from stdin and writes to stdout.  Filters are usually written in such a way that you can either read from stdin, or read from 1 or more files passed on the command line.
  - examples of UNIX filters:  grep, see, awk, cut, cat, wc, and sh
- tutorial [Don't Slurp: How to Read Files in Python]
```unix
# a simple filter that prepends line numbers
import sys
lineno = 0
# this reads in one line at a time from stdin
for line in sys.stdin:
    lineno += 1
    print '{:>6} {}'.format(lineno, line[:-1])
```



--------------------------------

[UNIX filter]:http://en.wikipedia.org/wiki/Filter_(Unix)
[Don't Slurp: How to Read Files in Python]:http://axialcorps.com/2013/09/27/dont-slurp-how-to-read-files-in-python/