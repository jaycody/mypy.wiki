> unit test discovery and test execution framework
tagline:  'nose extends unittest to make testing easier'
_______________________

#####notes from: 
- Titus Brown's [Introduction to Nose](http://ivory.idyll.org/articles/nose-intro.html)
- Brian Okken's [nose introduction](http://pythontesting.net/framework/nose/nose-introduction/)
____________

#####install nose
```
$ pip install nose
```

#####deploy test runner from command line 
```
$ nosetests -v foo.py
```

#####single test function
- no boilerplate! no api (until you get to fixtures)
```python
# test_b.py
def test_b():
  assert 'b' == 'b'
```
- then run nose test from command line:
```
$ nosetests -v test_b.py
```
- another simple example test function
```python
from unnecessary_math import multiply

def test_numbers_3_4():
  assert multiply(3,4) == 12

def test_strings_a_3():
  assert multiply('a',3) == 'aaa'
```

#####class containing multiple test functions
```python
# nose test class with test functions

class TestExampleClass:
  
  def test_a_of_TestClass(self):
    assert 'a' == 'a'            # no 'self.assert' (as with unittest)
  
  def test_b_of_TestClass(self):
    assert 'b' == 'b'            # no 'self.assert'

# nose framework obviates the need for boilerplate
# no boiler plate name == main
# no unittest.main()
```

#####compared to unittest framework:
- requires far less boiler plate
- unittest version of previous nose test example
```python
# converted the above nose test example test_b.py into standard unittest format
import unittest

class unitTestClass(unittest.TestCase):
  def test_b(self):
    self.assert 'b' == 'b'

if __name__ == '__main__':
  unittest.main()
```
- then run the unittest from the command line
```
$ python -m unittest -v test_b.py
```
________________________

####Test Fixtures in NOSE
- Nose extends the unittest fixture model of setup/teardown
- establish the necessary preconditions for the test (create objects, open dbs, find files, etc)
- then cleanup the test moop in prep for the next test
- add nose code to run:
  - at the beginning and end of a **module of test code**
    - **setup_module/teardown_module**
  - at the beginning and end of a class of test methods
    - **setup_class/teardown_class**
    - requires the correct naming tools AND the **@classmethod** decorator
  - before and after a test function call 
    - **setup_function/teardown_function**
    - use any name, but requires the **@with_setup** decorator
  - before and after a test method call
    - **setup/teardown**
    - requires using the correct name

#####easiest fixtures to add ==> functions:
- **setup_module()** function: runs before anything else in the file
- **teardown_module()** function: runs after everything else in the file

#####fixtures with classes:
- **setup()** method: runs before every test method
- **teardown()** method: runs after every test method

#####@with_setup for non-class based test functions to use setup/teardown
- requires importing 'with_setup' decorator
```python
from nose import with_setup  #optional

def my_setup_function():
  pass

def my_teardown_fucntion():
  pass

@with_setup(my_setup_function, my_teardown_function)
def test_numbers_3_4():
  assert multiply(3,4) == 12

@with_setup(my_setup_function, my_teardown_function)
def test_strings_a_3():
  assert multiply('a',3) == 'aaa'
```

#####@classmethod decorator for class use of setup/teardown
- make sure the methods are class methods
```python
# fixtures for classes

class TestUM:

  @classmethod
  def setup_class(cls):
    print ("setup_class() before any methods in this class")

  @classmethod
  def teardown_class(cls):
    print ("teardown_class() after any methods in this class")
```
- combined example of function, class, and module nosetest syntax:
  - run with **-s** option to turn off output capture, which will show the order of the fixture calls
```python

from nose import with_setup # optional

from unnecessary_math import multiply

def setup_module(module):
    print ("") # this is to get a newline after the dots
    print ("setup_module before anything in this file")

def teardown_module(module):
    print ("teardown_module after everything in this file")

def my_setup_function():
    print ("my_setup_function")

def my_teardown_function():
    print ("my_teardown_function")

@with_setup(my_setup_function, my_teardown_function)
def test_numbers_3_4():
    print 'test_numbers_3_4  <============================ actual test code'
    assert multiply(3,4) == 12

@with_setup(my_setup_function, my_teardown_function)
def test_strings_a_3():
    print 'test_strings_a_3  <============================ actual test code'
    assert multiply('a',3) == 'aaa'


class TestUM:

    def setup(self):
        print ("TestUM:setup() before each test method")

    def teardown(self):
        print ("TestUM:teardown() after each test method")

    @classmethod
    def setup_class(cls):
        print ("setup_class() before any methods in this class")

    @classmethod
    def teardown_class(cls):
        print ("teardown_class() after any methods in this class")

    def test_numbers_5_6(self):
        print 'test_numbers_5_6()  <============================ actual test code'
        assert multiply(5,6) == 30

    def test_strings_b_2(self):
        print 'test_strings_b_2()  <============================ actual test code'
        assert multiply('b',2) == 'bb'
```

 
_______________________

####Test Discovery and Execution
- before running a test, nose must find the tests
- nose has a set rule for discovering tests
- nose has a fixed protocol for running the found tests
- the rule and protocol for discovery and execution can be modified with plugins, but here are the defaults

#####Discovery
- nose only looks under the working (normally the current) directory unless otherwise specified with '-w' flag in command line
- within the working directory, looks for any directory, file, module. or package that match the test pattern.
- once a test module is found, it is loaded, the setup fixtures are created, and the module is examined for test functions and classes that match the test pattern
- test fixtures on test modules are only run once
- all tests will run even if some of theme fail
- to make sure that nose is finding a test, add simple asserts to module
```
assert 0
```
- nose only run tests that are properly named AND are within directory or package hierarchies that nose is transversing.
- use -vv for verbose output of nose's test discovery output
```
$ nosetesst -vv test_example.py
```

#####naming conventions for discovery
- test modules:  start with 'test_'
- test functions: start with 'test_'
- test classes start with 'Test'
- test methods start with 'test_'
- all packages with test code have an init.py file

_________________________

###nose command line
#####-w: specify the working directory
- to run a test in **./location/
```
$ nosetests -w location/
```
- specify multiple working directories
```
$ nosetests -w location/ -w otherlocation/
```

#####-s:  Not capturing stdout
- by default, nose captures **all** output and only presents failed tests

#####-v: verbose

#####-vv: verbose AND test discovery info

#####--logging-level=DEFAULT
- set the log level to capture

#####-V, --version
- output nose version and exit

#####-P, --plugins

#####-c=FILES, --config=FILES
- load configuration from  config files.  May be specified multiple times; in that case, all config files will be loaded and combined

#####-w=WHERE, --where=WHERE
- look for tests in this directory

_______________________________________________

####Specify a list of tests to run:
- specify specific tests from command line
- the following only runs test_b found in simple/tests/test_stuff.py
```
$ nosetests -w simple tests/test_stuff.py:test_b
```
- run specific test functions from nose-test.py from outside the working directory
```cli
# nosetests [-vv verbose] [-w directory] [specific test]:[specific function]

$ nosetests -vv -w python-testing nose-tests.py:test_b

$ nosetests -vv -w /jayjaycody/mypy/python-testing nose-tests.py:test_b

$ nosetests -vv -w /jayjaycody/mypy/python-testing nose-tests.py:testExampleTwo.test_example2
```

_____________________

###Running doctests in nose
- the doctest plug-in for nose adds doctes discovery into nose -- all non-test packages are scanned for doctests
- to use doctest plug-in
```
$ nosetests --with-doctest
```
- running doctests from mypy directory: google-py/basic 
```
$ nosetests -w /jayjaycody/mypy/google-py/basic/ list1.py --with-doctest -vv
```
- by default, nose only looks for doctests in non-test code.  to search for doctests in test code as well, add:

#####--doctest-tests:  search for doctests in test code as well
```
$ nosetests -w /jayjaycody/mypy/google-py/basic/ list1.py --doctest-tests -vv
```

____________________

###Running unittests from nose:
- nose finds and runs unittests with no problem
```cli
$ nosetests test_um_unittest.py
```

###Running Nose Programmatically
- run nose inside Python code using **nose.run()**
```python
import nose

### configure paths, etc

nose.run()

### do other stuff
```
- by default, nose picks up on sys.argv
- to pass in arguments, use:
```python
nose.run(argv=args)
```
_____________

###Plug-ins
- one of the key features.  If you want nose to do something, look for its plug-in
- to verify plug-in installation:
```
$ nosetests -vv --plugins
```

___________________________

####Nose assert_equals
- more precise than what I've used in most previous examples:
```python
assert 'b' == 'b'

# more precise feedback upon failure =
assert_equals('b', 'b')
```



________________