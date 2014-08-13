> unit test discovery and test execution framework
_______________________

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
    assert 'a' == 'a'            # notice: no 'self dot assert' as with unittest
  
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