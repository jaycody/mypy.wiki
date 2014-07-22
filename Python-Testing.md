>methods and frameworks
______________________

- [doctest](https://github.com/jayjaycody/mypy/wiki/Python-Testing#doctest)
- [unittest](https://github.com/jayjaycody/mypy/wiki/Python-Testing#unittest)
- [nose](https://github.com/jayjaycody/mypy/wiki/Python-Testing#nose)
- [pytest](https://github.com/jayjaycody/mypy/wiki/Python-Testing#pytest)
- [lettuce](https://github.com/jayjaycody/mypy/wiki/Python-Testing#lettuce)
- [robot](https://github.com/jayjaycody/mypy/wiki/Python-Testing#robot-framework)

_______________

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
- Unit Testing Framework
    - test fixture - represents prep needed to perform one or more tests
    - test case - smallest unit of testing
    - test suite - implmented with TestSuite class
    - test runner - executes the test and provides the feedback
    - to list all command line options:
```python
python -m unittest -h
```
________________

###nose

_______________

###pytest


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