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
l = []
```

#####query:
```
element = l[0]  # returns element at specified index

listSlice = l[0:10]  # returns slice of list
```

#####assign:
```
l[index] = element    # assigns element to specified location in list  

l[0:5] = element      # assigns to each index of list the value of index iterated in element.  must be an iterable variable
				      # changes list to ==> ['s', 't', 'r', 'i', 'n', 'g']
				      # does not return list
```

#####list functions:
- l.reverse() # **Does NOT return new list.**  Permanently the list
- l1.extend(l2)  # changes the first list by extending list1 by list2
    - same as l1 = l1 + l2
- l.insert(index, item) # changes the list by adding item to specific spot
- l.append(element)  #changes the list by adding item to the end
- l.index(element)  # **returns index** of item
- l.remove(element)  # Removes the first instance of itemFoo it finds.  **does not return**
- l.pop(index)  # FINDS, REMOVES, and RETRIEVES item at index foo  **returns items**


#####join ==> glues together the elements of a list
```
s = " ".join(list) # **returns a string** made by joining the string elements together with whatever's in quotes
```

#####split ==> splits a string along specified clevage, **returns a list** of the individual parts
```
l = stringFoo.split(":")   # splits a string and **returns a list** of individual items from that string
l = stringBar.split()      # empty set splits at blank spaces **returns list**
```

#####sort
- alphanumeric sort (ascending or reversed)
```
sortedList = sorted(listToSort) 

reveresSortedList = sorted(listToSort, reverse = True) 
```

- sort by python function (eg len())
```
sortedList = sorted(listToSort, key=len)
```

- custom sort:
```
# 1) Define a function that specifies a custom sort order starting with specified key
def myFunction(x):
	firstNum = str(x) #passed in from search function
	return firstNum
# 2) Call the custom sort inside the list(sort) function
customSortedList = sorted(listToSort, key = myFunction(10))
```

#####iteratation
```
for element in list:
	# do this to each
```

#####search
```
if element in list: 
	# then do this
```


----------------------------------------

###dicts:
- creating dictionaries
```
d = {}
# OR
d = dict(key1=1, key2=2)
```

- query keys, values or key/value pairs
```
d.items()  #list key / value pairs

d.keys()  #list the keys

d.values() #list the values only
```

- assign value to key
```
d['key'] = 'value for key'
```

- return key's value
```
keyValue = d['key']
```

for key in d.keys():  print key
for key in sorted(d.keys()): print "key = ", key
d['newKey'] = 'create new key with syntax'
for key in sorted(d.items()): print "key = %s  :: value = %s" % (key) # where type(key) = a tuple
for key in sorted(d.keys()):  print "key: ", key, "--> ", d[key]

 -------------printing dicts: 
 ex1 --> print dict['z']                  ## Throws KeyError if key 'z' is not present
 ex2 --> if 'z' in dict: print dict['z']  ## Avoids KeyError
 ex3 --> print dict.get('z')  			  ## returns 'None' (instead of throwing KeyError)

 ---------Loop over the keys in sorted order,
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


