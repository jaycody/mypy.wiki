##pyhelp
>quick reference for standard syntax
____________________


- [strings]
- [lists]
- [dicts]
- [tuples]
- [search and iterate]
- [file objects]

________________________________



###strings:
#####create empty string:
```
s = ""
```
#####string funcitons:  (strip, split, replace, upper, lower)
- s.strip() 
	- **returns new string** with the whitespace stripped from beginning and end of the string
- s.split() OR s.split("splitter")
	- **returns a new list**
	- splits a string at argument
	- either at empty spaces when calling empty set or splits at specified arguments
	- eg. split a string of words at the commas
	```
	s.split(",")
	```
- s.replace('old string' , 'with new string')   # **returns new string**
- s.lower()
- s.upper()
	- **returns new string** but does not alter actual string (unlike list.reverse())

#####search within a string
- s.find('foo')  
	- **returns index** locating the first letter of sub string
    - returns -1 if not found
- if "foo" in s:
	- **returns boolean**

#####slice syntax
>a handy way to refer to sub-parts of sequences -- typically strings and lists.

```
s[start:end]   # up to but NOT including the end.
```
- s[0:len(s)]
- s[0:-1]  # 
	- from zero to +n (ascends index from first letter to last letter
	- from -1 to -n (descends index from last letter to first)
- s[:]  # all
- s[5:] # from index 5 on

#####merge sliced strings
- newString = string[5:9] + otherString[0:2]

#####reverse string via slice
- s[::-1]   # **returns a new string** reversed  (puts last index first)



------------------------------------


###lists:
```
list = []
```

#####query a list:
```
getElement = list[index]           # returns element from specified index

getElement = list.pop(index)       # returns element AND removes element

getIndex = list.index(element)     # returns index of item

getSliceOfList = list[0:10]        # returns list sliced from range

```

#####replace elements in list:
```
list[index] = element    # replaces single element at specified location in list  

list[0:5] = element      # replaces all elements in index range with values from iterated element.
				      
```

#####add elements to list (insert, extend, append):
```
list.insert(index, element) # Inserts element.  Changes the list by adding item to specific spot
 							# Does not replace element.  Does not return list

list1.extend(list2)         # Extends list1 by list2.  Does not return list
    				        # same as l1 = l1 + l2

list.append(element)        # Adds element to end of list.  Does not return a list
```

#####remove elements from list:
```
list.remove(element)        # Removes FIRST instance of element.  does not return

element = list.pop(index)   # FINDS, REMOVES, and RETURNS item at index foo  returns items
```

#####reverse list:
```
list.reverse()              # Permanently reverses list.  Does NOT return new list.
```


#####join ==> glues together the elements of a list into a single string
```
stringedElements = " ".join(list)      # returns a string made by joining the string elements together with whatever's in quotes
```

#####split ==> splits a single string into elements of a list, returns a list of the individual parts
```
listOfElements = stringFoo.split(":")  # splits a string and returns a list of individual items from that string

listOfWords = stringBar.split()        # empty set splits at blank spaces returns list
```

#####sort list
- sort alphanumerically  (ascending or reversed)
```
sortedList = sorted(listToSort)                         # returns new list

reveresSortedList = sorted(listToSort, reverse = True)  # returns new list
```

- sort by python function (eg len())
```
sortedList = sorted(listToSort, key=len)                # returns new list sorted according to python functions
```

- custom sort list:
```
# 1) Define a function that specifies a custom sort order starting with specified key

def myFunction(x):
	firstNum = str(x) #passed in from search function
	return firstNum

# 2) Call the custom sort inside the list(sort) function

customSortedList = sorted(listToSort, key = myFunction(10))
```

#####iteratate through list:
```
for element in list:
	# do this to each
```

#####search through list:
```
if element in list: 
	# then do this
```


----------------------------------------

###dicts:
```
d = {}
# or
d = dict(key1=1, key2=2)
```

#####list keys, values or key/value pairs:
```
listKeys = d.keys()        # returns list of keys

listValues = d.values()    # returns list of values

listPairs = d.items()      # returns list of key/value tuples
```

#####assign value to key:
```
d['key'] = value           # Creates new key or overwrites existing key
```

#####query key's value:
```
value = d['key']           # retuns value for specified key
```

#####iterate through dict:
- Iterates through dict, prints all keys  
```
for key in d.keys():  
	print key
```

- Iterates through dict, prints keys in sorted order  
```
for key in sorted(d.keys()): 
	print "key = ", key
```

- Iterates through sorted key/value tuples.  Prints tuple as key/value pair  
```
for pair in sorted(d.items()): 
	print "key = %s  :: value = %s" % (pair) 	# where type(pair) = a tuple
```

- Iterates through sorted keys.  Prints key and value  
```
for key in sorted(d.keys()):  
	print "key: ", key, "--> ", d[key]

	# simpler print statment
	print key, d[key]
```

- Iterate through key/value tuple pairs
```
for k, v in d.items():
	print k, '>', v
```
 
#####query to avoid 'KeyError' in abscence of key
- Regular query throws 'KeyError:' when key is missing
```
value = d['z'] 				# Triggers KeyError

Traceback (most recent call last):
	File "<stdin>", line 1, in <module>
KeyError: 'c'
```

- Conditional avoids KeyError by first checking for key's presence 
```
if 'z' in d: 				# Checks for key first
	value = dict['z']
```

- Dot-get syntax avoids KeyError AND Returns 'None' when key is missing
```
value = d.get('z')  		# Returns 'None'	  
```


#####Loop over the keys in sorted order,
## accessing each key/value
ex--> for key in sorted(dict.keys()):
		 print key, dict[key]

 --------Looping thru dicts:
 ##This loop syntax accesses the whole dict by looping
  ## over the .items() tuple list, accessing one (key, value)
  ## pair on each iteration.
 ex --> for k, v in dict.items(): print k, '>', v
  				a > alpha    o > omega     g > gamma

 ---------DEL:  Deleting parts of lists and dicts:
  var = 6
  del var  # var no more!
  
  list = ['a', 'b', 'c', 'd']
  del list[0]     ## Delete first element
  del list[-2:]   ## Delete last two elements
  print list      ## ['b']

  dict = {'a':1, 'b':2, 'c':3}
  del dict['b']   ## Delete 'b' entry
  print dict      ## {'a':1, 'c':3}

-----------file objects:
fileObject = open("filename.txt", 'r' <or 'w'> ) 
fileOjbect.close()
f = open('filename.txt', 'r')
for line in f:  print line

f.readlines() # returns a list of lines where \n (newline) is used as the split
	- as opposed to split up a string by individual parts, this splits a file by each line on then newline '\n'
	- returns the ENTIRE file into memory as a 'python list of lines' where each element in the list is a single line
f.read() # returns the file as one long string (read 'all')

f = open('myLog.txt', 'r')
for line in f:
	f.readlines()   [or] f.read()   [or] print line
--------------------------------

--------Search and Iterate:
for item in list:
     print item

val in list   # returns boolean (no paran needed)

if item in list:
	print item

'string' in stringS  #returns boolean (ex. 'j' in mystring)
		- is 'j' in mystring
-----------------------------


#!/usr/bin/env python
-----------To Make Python Script Executable from anywhere:
	1. make script executable: chmod +x myscript.py;
	2. add to scripts first line: octothorpe  -aka "'#'" + ! + path to python;
		- whereis python + env + space + python;
        - como esto:	"#!/usr/bin/env python";


