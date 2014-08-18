> test collection and execution - fixtures and hooks - advanced reporting - oh my!
_______________________________

####Why pytest?
- bc Selenium and the Page Object Model serve as mere building blocks for the real testing suite

####pytest demo: sharing resources among test cases
- ignore selenium momentarily 
- write a pytest plugin for a hypothetical testing suite where the majority of test cases connect to an API (Axial's Messaging Service for the demo).
- objective:  get all test cases to use the same **session key** and **API connection**

#####1st step of pytest demo:  get an (Axial) session key that can be shared among all tests.
- left off here:  [pytest testing on axial](http://axialcorps.com/2014/01/07/pytest-testing-axial-style-part-3/)


####pytest hooks:
- [pytest hooks] - full list of pytest hooks, tutorials, etc
- pytest implements all aspects of configuration, collection, running and reporting by calling well specified hooks.
- virtually any Python module can be registered as a plugin that can implement any number of hook functions
- the **pytest_** prefix distinguishes the hook functions
- 3 basic location type
  - **builtin plugins** - loaded from pytest's internal _pytest directory
  - **external plugins** - modules discovered through setup tools entry points
  - **conftest.py plugins** - modules auto-discovered in test directories

####pytest fixtures:
- purpose of the **fixture**:  to provide a fixed baseline upon which tests can reliably and repeatedly execute


####pytest plugins:
- by defining a plugin, I can get pytest to be aware of my custom built fixtures and hooks

####pytest collection and execution:
- use the **py.test** command
- tests are collected by recursively searching the specified directory for: 
  - modules that begin with **test_***
  - classes that begin with **Test**
  - functions that begin with **test_***
- to see which tests pytest will collect without having to actually run the tests, use the **-collectonly** argument

________________________________

####Sources:
- [pytest] - the pytest website
- [pytest: usage and examples]
- [Python Failure Reports with pytest]
- [Pytest - Testing Axial-Style Part 3] - Selenium and Page Object Model are just the building blocks

__________________________________

[Python Failure Reports with pytest]:http://pytest.org/latest/example/reportingdemo.html
[pytest: usage and examples]:http://pytest.org/latest/example/index.html
[pytest]:http://pytest.org/latest/
[pytest hooks]:http://pytest.org/latest/plugins.html#py-test-hook-reference
[Pytest - Testing Axial-Style Part 3]:http://axialcorps.com/2014/01/07/pytest-testing-axial-style-part-3/