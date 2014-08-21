> the unittest test framework is Python's xUnit / JUnit style framework
_____________________

#####sources: 
- Brian Okken's [unittest introduction](http://pythontesting.net/framework/unittest/unittest-introduction/)
- [Python Testing Fundamentals](https://www.youtube.com/watch?v=jTJHQ-zQMk4) - basics of unittest, assert, and doctest

#####unittest?
- the Python unit testing framework (sometimes referred to as 'PyUnit', is a Python version of JUnit, by Kent Beck and Erich Gamma.  JUnit is, in turn, a Java version of Kent's Smalltalk testing framework.
- formerly knowns as **PyUnit**
- features:
  - supports test automation
  - sharing of setup and shutdown code for tests
  - aggregation of tests into collections
  - independence of the tests from the reporting framework.
  - the **unittest** module provides classes that make it easy to support these features for a set of tests.
- the **unittest** module supports the following test related concepts:
  - **test fixture** - represents prep needed to perform one or more tests, or any associated cleanup actions.  this may include creating temporary databases or starting a server process.
  - **test case** - smallest unit of testing.  it checks a specific response to a particular set of inputs.  **unittest** provides a base class, **TestCase**, which can be used to create new test cases.
  - **test suite** - a collection of test cases, test suites or both.  Used to aggregates tests that should be executed together.  Implemented with TestSuite class
  - **test runner** - the component which executes the test and provides the feedback.  May be a GUI or text interface.

#####workflow:
1. Define my own class derived from unittest.TestCase
2. Fill in the class with functions that start with 'test_'
3. Run the tests by using **unittest.main()

#####TestCase and FunctionTestCase classes
- support the test case and test fixture concepts
- use **TestCase** when creating a new test case
- use **FunctionTestCase** when integrating existing code with a unittest-driven framework.

#####TestSuite class
- used to implement test suites.
- allows for aggregation of tests

#####TestRunner object
- the TestRunner object provides a single function:  **run()**
- **run()** accepts a TestCase or a TestSuite object as a parameter
- returns an object

#####unittest examples:
```python
# short script to test three functions from the random module

import random
import unittest

class TestSequenceFunctions(unittest.TestCase):

  def setUp(self):
    """Generate Test Fixture:  a list containing a sequence of numbers 0-9"""
    self.seq = range(10)

  def test_shuffle(self):
    """verify shuffled sequence still contains all elements"""
    random.shuffle(self.seq)
    self.seq.sort()
    self.assertEqual(self.seq, range(10))

    # Raise an exception for an immutable sequence
    self.assertRaises(TypeError, random.shuffle, (1,2,3))

  def test_choice(self):
    """verify that a randomly chosen element from the sequence exists in the sequence"""
    element = random.choice(self.seq)
    self.assertTrue(element in self.seq)

  def test_sample(self):
    """Not entirely sure how or what this is testing"""
    with self.assertRaises(ValueError):
      random.sample(self.seq, 20)
    for element in random.sample(self.seq, 5):
      self.assertTrue(element in self.seq)

if __name__ == '__main__':
  unittest.main()
```

#####notes on the above example:
- a testcase is created by subclassing unittest.TestCase
- individual tests are defined with methods whose names start with 'test'
- the naming convention informs the test runner about which methods represent tests
- the crux of each test is a call to the following assertions:
    - **assertEqual()** to check for an expected result
    - **assertTrue()** to verify a condition
    - **assertRaises()** to verify that an expected exception gets raised.
    - these methods are used INSTEAD of the standard **assert** statement so the test runner can accumulate all the test results and produce a report.
- when a **setup()** method is defined, the test runner with run that method prior to each test.
- **tearDown()** method defines what the test runner will invoke at the end of each test.
- in the above example, **setup()** was used to generate a new sequence of range 10 for every test
- the final block shows a simple way to run the tests:   
    - **unittest.main()** provides a command-line interface to the test script.  When run from the command line, the above script creates this report:
```cli
***
-------------------------------------------------------------
Ran 3 tests in 0.0000s

OK
```

#####running the tests with finer control
- instead of unittest.main(), use the following methods for finer control and more precise output
```python
# replace the last two lines of the above example code with the following:

suite = unittest.TestLoader().loadTestsFromTestCase(TestSequenceFunctions)
unittest.TextTestRunner(verbosity=2).run(suite)
```
- the amended example code returns the following
```python
test_choice (__main__.TestSequenceFunctions) ... ok
test_sample (__main__.TestSequenceFunctions) ... ok
test_shuffle (__main__.TestSequenceFunctions) ... ok

--------------------------------------------------------------------------------
Ran 3 tests in 0.110s

OK
```
- another example
```python
import unittest 
from unnecessary_math import multiply

class TestUM(unittest.TestCase):

  def setup(self):
    pass

  def test_numbers_3_4(self):
    self.assertEqual( multiply(3,4), 12)

  def test_strings_a_3(self):
    self.assertEqual( multiply('a',3), 'aaa')

if __name__ == '__main__':
  unittest.main()
```

#####Command-Line Interface
- to list unittest command line options:
```python
python -m unittest -h
```
- use the **unittest** module (with -v for verbosity) directly in command line to run tests on other **modules, classes, or individual test methods**
```python
# run test module
python -m unittest -v test_moduleFoo1 test_module2
```
```python
# run test class
python -m unittest -v test_moduleFoo.TestClass
```
```python
# run test method
python -m unittest -v test_module.TestClass.test_method_bar
```

#####Command-Line Options
```cli
-b, --buffer     # only echo failed tests

-c, --catch      #control-c during the test waits for the current test to end

-f, --failfast   #stop the test run on the first error
```

####Assert Methods
- [reference for assert functions](http://docs.python.org/2/library/unittest.html#unittest.TestCase)
- TestCase class provides methods to check for and report failures
- all the assert methods (except assertRaises() and assertRaisesRegexp()) accept a msg argument that is used as the error message on failure.
```python

# Assert Methods          | Checks That

assertEqual(a, b)         # a == b
assertIsNotEqual(a, b)    # a != b

assertTrue(x)             # bool(x) is True
assertFalse(x)            # bool(x) is False

assertIs(a, b)            # a is b
assertIsNot(a, b)         # a is not be

assertIsNone(x)           # x is None
assertIsNotNone(x)        # x is not None

assertIn(a, b)            # a in b
assertNotIn(a, b)         # a not in b

assertIsInstance(a, b)    # isinstance(a, b)
assertNotIsInstance(a, b) # not isinstance(a, b)

assertRaises(exception)
assertRaises(exception, callable function, arguments, keyword argument)   
                          # function(*argument, keyword) raises exception
```
#####assertRaises(exception, callable function, argument, keyword argument)
- checks that callable function raises the specified error when passed a specified set of parameters
```python
from unittest import TestCase, main

class int_tester(unittest.TestCase):
  def test_int_from_string(self):
    self.assertRaises(ValueError, int, '8ca2', base = 16)

if __name__ == '__main__'
  unittest.main()
```

#####FAIL
- when all else fails, call fail()
- when the code calls fail(), the test fails
```python
from unittest import TestCase, main

class failTester(unittest.TestCase):
  def test_fail(self):
    if not (2 < 100):
      self.fail('generic message expressing why this condition failed')

if __name__ == '__main__':
  unittest.main()
```

####Test Discovery:
- with more than one test files, instead of running each separately, use test discovery
- to run ALL unit tests in a single module 'simple_example.py'
```cli
$ python -m unittest discover -v simple_example
```
___________

###fixture syntax
- notes from Brian Okken's post [unittest fixture syntax and flow reference]

#####fixtures for **test methods**
```python
def setUp():
  # prepare for test

def tearDown():
  # clean up after test
```

#####fixtures for a **class of tests**
```python
class TestFixtures(unittest.TestCase):

  @classmethod
  def setUpClass(cls):
    """Called once before any test in this class of tests (suite)"""

  @classmethod
  def tearDownClass(cls):
    """Called once after all tests have run"""

  def setUp(self):
    """Called before each test for all tests in this class"""

  def tearDown(self):
    """Called after each test for all tests in this class"""

  def test_a(self):
    """Run this test once"""
```

#####fixtures for a **module of tests**
```python
def setUpModule():
  """Called once, before anything else in the module"""

def tearDownModule():
  """Called once, after everything else in the module"""
```

####common case examples
- the most common fixture methods are setUp and tearDown
- **setUp()** runs before every test
- **tearDown()** runs after every test
```python
import unittest
import inspect

class TestExample(unittest.TestCase):

  def setUp(self):
    print('start the test')

  def test_a(self):
    assertEqual('b' == 'b')

  def tearDown(self):
    print('test is over')
```

####mypy test fixture example:
```cli
$ /jayjaycody/mypy/python-testing/fixtures-unittest.py

$ python -m unittest -vv -q fixtures-unittest
```
```python
#!/usr/bin/env python -tt

import unittest 
import inspect

# module level fixtures
def setUpModule():
	print '\nrunning module level setUp fixture'

def tearDownModule():
	print '\nrunning module level tearDown fixture'

class TestExampleClass(unittest.TestCase):

	@classmethod
	def setUpClass(cls):
		print "\nrunning class level setUp fixture ONCE before running a single test from this class."

	@classmethod
	def tearDownClass(cls):
		print "\nrunning class level tearDown fixture ONCE after running all tests from this class."


	def setUp(self):
		print "\nrunning function level setUp fixture for EACH test in this class"
	
	def test_a(self):
		print 'running test_a()'
		self.assertEqual('a', 'a')

	def test_b(self):
		print "running test_b()"
    	assert 'b' == 'b'

	def tearDown(self):
		print "running function level tearDown fixture for EACH test in this class"

if __name__ == '__main__':

	unittest.main()
   
```

-----------

###Tracing Control Flow --> traceFlow()
- a homemade utility method to trace the control flow through a test

####requirements:
- **inspect** module
- **id()** method (part of unittest.TestCase) to get the name of the current test

####example
```python
# flow tracer
# from Brian Okken's logPoint()

import inspect

def traceFlow():
  """Trace control flow through unit tests
  Get name of current test.  split id() into list and use the last element
  Get name of current function (fixture).
  """
  currentTest = self.id().split('.')[-1]   
  callingFunction = inspect.stack()[1][3]
  print "in%s - %s()" % (currentTest, callingFunction)
```
__________________________

###full examples

####test_weather.py
- test case that gets the weather in New York from weather.com
- from Steve at [AxialMarket]
```python
from selenium import webdriver
from selenium.common.exceptions import NoSuchElementException
import unittest

class Weather(unittest.TestCase):
  def setUp(self):
    self.driver = webdriver.Firefox()
    self.driver.implicitly_wait(30)
    self.base_url = "http://www.weather.com/"
    self.verificationErrors = []     # If empty at teardown, then PASS
    self.accept_next_alert = True    # and <----this? 

  def test_weather(self):
    driver = self.driver
    driver.get(self.base_url + "/")  # why add forward slash?
    driver.find_element_by_id("typeheadBox").clear()
    driver.find_element_by_id("typeheadBox").send_keys("New York, New York")
    driver.find_element_by_css_selector("div.wx-searchButton").click()
    # Warning:  assertTextPresent may require manual changes
    self.assertRegexMatches(driver.find_element_by_css_selector("BODY").text, r"^[\s\S]*Forecast for Today[\s\S*$")
    
  def is_element_present(self, how, what):
    try: self.driver.find_element(by=how, value=what)  
    except NoSuchElementException: return False        # <-- NICE! 
    return True

  def close_alert_and_get_its_text(self):
    try:
      alert = self.driver.switch_to_alert()
      if self.accept_next_alert:
        alert.accept()
      else:
        alert.dismiss()
      return alert.text
    finally: self.accept_next_alert = True

  def tearDown(self):
    self.driver.quit()
    self.assertEqual([], self.verificationErrors)

if __name__ == '__main__':
  unittest.main()
```

 

[AxialMarket]:https://gist.github.com/axialmarketsteve/5961128
[unittest fixture syntax and flow reference]:http://pythontesting.net/framework/unittest/unittest-fixtures/