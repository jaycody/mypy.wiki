> unit test discovery and test execution framework
_______________________

#####install nose
```
$ pip install nose
```

#####deploy test runner 
```
$ nosetests foo.py
```

#####simple assertion test
```python
# test_b.py
def test_b():
  assert 'b' == 'b'
```
```
$ nosetests test_b.py
```
- nose test requires far less boiler plate vs unittest framework test runner.
```python
# converted the above nose test example test_b.py into standard unittest format
import unittest

class unitTestClass(unittest.TestCase):
  def test_b(self):
    self.assert 'b' == 'b'

if __name__ == '__main__':
  unittest.main()
```
```
$ python -m unittest -v test_b.py
```
