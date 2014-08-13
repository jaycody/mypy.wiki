> unit test discovery and test execution framework
_______________________

#####notes from Titus Brown's [Introduction to Nose](http://ivory.idyll.org/articles/nose-intro.html)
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
```python
# test_b.py
def test_b():
  assert 'b' == 'b'
```
- then run nose test from command line:
```
$ nosetests -v test_b.py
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
- establish the necessary preconditions for the test (create objects, open dbs, find files, etc)
- then cleanup the test moop in prep for the next test
 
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



________________
