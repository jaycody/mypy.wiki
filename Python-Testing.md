>methods and frameworks
______________________

- [exceptions](https://github.com/jayjaycody/mypy/wiki/Python-Testing#exceptions)
- [doctest](https://github.com/jayjaycody/mypy/wiki/Python-Testing#doctest)
- [unittest](https://github.com/jayjaycody/mypy/wiki/Python-Testing#unittest)
- [nose](https://github.com/jayjaycody/mypy/wiki/Python-Testing#nose)
- [pytest](https://github.com/jayjaycody/mypy/wiki/Python-Testing#pytest)
- [lettuce](https://github.com/jayjaycody/mypy/wiki/Python-Testing#lettuce)
- [robot](https://github.com/jayjaycody/mypy/wiki/Python-Testing#robot-framework)

_______________

###Exceptions
- when the unexpected happens

#####exception types
- **SyntaxError** - Python can't parse program
- **NameError** - local or global variable name not found
- **AttributeError** - attribute reference fails
- **TypeError** - operand doesn't have correct type
- **ValueError** - operand type okay, but value is illegal
- **IOError** - IO system reports malfunction (e.g. file not found)

#####'try' **HANDLERS** for **ANY** exception
```python
try:
  f = open('numbers.txt')
except:
  raise Exception ("Can't open this file")
```

#####Handling Specific Exceptions
- usually handlers are meant to deal with a specific type of exception
- Handling IO Errors:
```python
# Handling IO Errors
try:
  f = open('numbers.txt')

except IOError, e:
  print "Can't open file: " + str(e)

```

#####str(e)
- prints out Python's error code

#####Other Extensions:
- **else:**  
  - body of this clause executes when **try** body completes with NO error
- **finally:**
  - body of this clause is **ALWAYS** executed after **try**, **else**, and **except** clauses (even if they raised another error or execute a __break__, __continue__ or __return__
  - useful for clean-up code that should be run no matter what

```python
def divide(x, y):
  try:
    result = x/y
  except ZeroDivisionError, e:
    print "Can't divide by ZERO!!" + str(e)
  else:
    print "result is", result
  finally:
    print "executing the **finally** clause
```

```python
try:
  # attempt this code

except HandlerName, e:
  # is this type of error is raised, do this code here....
  # also print the python error
  print str(e)

except otherHandlerName, e:
  # if this error, then do this....
  # print str(e)

else:
  # if try: works, then do this....

finally:
  # no matter what, do this


"""
try:

except FooError, e:

except BazError, e:

else:

finally:
"""
```


_____________________________________

###Assert Type
- ask whether a variable is of a certain type before letting the show go on  

#####use:  assert type()
```python
#########example CODE HERE#########
Assert
```
#####use:  assert isinstance()
- example from [Stack Overflow](http://stackoverflow.com/questions/2589522/proper-way-to-assert-type-of-variable-in-python)
```python
def my_print(text, begin, end):
    "Print text in UPPER between 'begin' and 'end' in lower."
    for obj in (text, begin, end):
        assert isinstance(obj, str), 'Argument of wrong type!'
    print begin.lower() + begin.upper() + end.lower()
# This also lets the function work just fine on Unicode strings
```
#####use:  try accept raise
```python
def my_print(text, begin, end):
    "Print 'text' in UPPER between 'begin' and 'end' in lower"
    try:
      print begin.lower() + text.upper() + end.lower()
    except (AttributeError, TypeError):
      raise AssertionError('Input variables should be strings')
```
________________________

###doctest
- the doctest module searches for pieces of text that look like interactive Python sessions, and then executes those sessions to verify that they work exactly as shows.... - from, [python.org](http://python.org)
- tests in the form of examples within a [[docstring]].
- further reading: 
  - [doctest -- Testing through Documentation](http://pymotw.com/2/doctest/)
  - [python testing:  doctest introduction](http://pythontesting.net/framework/doctest/doctest-introduction/)
```python
def doctestExample(intA, intB):
  """Add two integers and return the results
  >>>doctestExample(5, 10)
  15
  """
```
- Some schools of thought encourage writing tests for code before writing the code itself; the doctest module is well suited for this approach, because it allows you to write "examples" that define how you expect your program to behave.   - from, [Python tips/Docstrings](http://tovid.wikia.com/wiki/Python_tips/Docstrings)

####doctests in Test Driven Development (TDD):
- conceptual model of python doctest (from [pythontesting.net](http://pythontesting.net/framework/doctest/doctest-introduction/))
```text
1. write some doctests
2. run the doctests to see if they fail
3. write some code that should make it pass
4. it if still fails, examine the failure
5. if it's a false failure, and the doctest is too picky, then modify the doctest, possibly with doctest flags, then return to step 2.
6. if it's a real failure, then fix the code, then go to step 2. 
```

####doctest example:
- from [pythontesting.net](http://pythontesting.net/framework/doctest/doctest-introduction/)
```python
"""
Module demonstrating doctest structure and use.
Each '>>>' line is run as if in a python shell and counts as a test.
The line, if not '>>>' is the expected output of the previous line.
If anything doesn't match, the test fails
"""

def doctestExampleMultiply(a, b):
  """
  >>> doctestExampleMultiply(5, 10)
  50
  >>> doctestExampleMultiply('Yo', 4)
  'YoYoYoYo'
  """
  return a * b
```

####running doctest
- from command line
```python
$ python -m doctest <file>
```
- or with VERBOSE flag
```python
$ python -m doctest -v <file>
```

####doctests as a text file
- separate the tests from the code by writing doctests in a text file
- treat as if interacting with python shell
- example of doctest as a text file
```text
This is a doctest based regression suite for drawShapes.py
Each '>>>' line is run as if in a python shell
The next line if not '>>>' is the expected results

>>> from drawShapes import drawPolygon
>>> drawPolygon(5, 9)

----->Drawing a polygon of 5 sides
Type: Pentagon
Side length = 50

```
####running the doctest in a separate file:
```cli
$ python -m doctest doctest-drawShapes.txt
```
- or with VERBOSE active
```cli
$ pyton -m doctest doctest-drawShapes.txt
```



####run doctests with NOSE and py.test
- **nose** and **py.test** is a 3rd party test runner with doctest support






__________________


###unittest
- the Python unit testing framework (sometimes referred to as 'PyUnit', is a Python version of JUnit, by Kent Beck and Erich Gamma.  JUnit is, in turn, a Java version of Kent's Smalltalk testing framework.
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

    
________________

###nose
- Third-party unit test framework (like py.test) with a lighter-weight syntax for writing tests.
_______________

###pytest
- Third-party unit test framework (like nose) with a lighter-weight syntax for writing tests.

_______________

###lettuce
- python's version of Ruby's Cucumber
- Behavior Driven Development (BDD) done as Test Driven Development (TDD) in **Gherkin**
- uses *Gherkin* - "business readable, domain specific language"
```
Given I have the input foo
When I compute the bar of foo
Then I see the expected number bus
```

###[robot framework]
- [RIDE] - the test data editor for Robot Framework test data
- acceptance testing framework
- **keyword** driven
- selenium plugins
- installation:
  - pip install robotframeworks
- good at separating test cases from the test code.
- simple test case
  - user can create an account and login.  ACTION: create valid user.  
- data drive the tests:
  - Test Cases:  passwordsTooLong..  passwordsTooShort
- Jenkins integration with Jenkins Plugins
- [robot + selenium video tutorials]
- rebot plugin aggregates all reporting feedback


####[multi-mechanize] - performance test framework
- scripts written similar to Martin's padospeed.  
- only way to test scalalbitity and stability before your users do
- what does it provide?
  - report genration
  - graphs
  - aggregrates statistics
  - easily scalable
  - pure python
- setup the config.cfg file
  - run_time, rampup, results_ts_interval, progress_bar, xml_report
- performance trend feedback from JENKINS

____________________________
###MISC
####benefits of test execution from the source tree
- supports continuos integration (CI)
- thoughtless execution (automated)
- pinpoint broken commit
- **shorten the feedback loop**
- saves money

_____________________

####[The Cost of (Not) Testing Software]


####[Good to Great Python Reads] - a list by jesse noller



[Good to Great Python Reads]:http://jessenoller.com/good-to-great-python-reads/
[The Cost of (Not) Testing Software]:http://jessenoller.com/blog/2008/09/17/the-cost-of-not-testing-software

[robot framework]:https://github.com/robotframework/robotframework
[RIDE]:https://github.com/robotframework/RIDE/wiki
[robot + selenium video tutorials]:http://robotframework.org/#documentation
[multi-mechanize]:http://testutils.org/multi-mechanize/
[unittest]:https://docs.python.org/2/library/unittest.html