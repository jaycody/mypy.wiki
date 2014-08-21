> test automation
_______________________

####sources:
- [Building a CI System Using SE-Builder Github, Travis and SauceLabs](http://sauceio.com/index.php/2013/03/building-a-ci-system-using-selenium-builder-github-travis-and-sauce-labs/)
    - The great thing about this setup is that if you put your site code and your tests into the same GitHub repository, then whenever you update the site code, and whenever you update the tests, Travis will rerun your Selenium tests on Sauce OnDemand – and then send you an email about whether or not they still work!

###importing selenium webdriver and basic functionality
```python
import selenium

from selenium import webdriver

from selenium.webdriver.common.keys import Keys
```
___________________

###Locating Element(s):
1. use browser tools to inspect elements and page structure (Firebub)
2. use **findElement** methods to locate an element

####Locating an Individual Element

#####by ID
```python
# locates an element using the ID attribute
driver.find_element_by_id(<elementID>)
```

#####by name
```python
# locates an element using the name attribute
driver.find_element_by_name(<element name>)
```

#####by class name
```python
# locates an element using the class attribute
driver.find_element_by_class_name(<element class>)
```

#####by tag name
```python
# locates an element using the html tag
driver.find_element_by_tag_name(<htmltagname>)
```

#####by link text
```python
# locates link using its text
driver.find_element_by_link_text(<linktext >)
```

#####by partial link text
```python
# locates link using its partial text
driver.find_element_by_partial_link_text(<linktext>)
```

#####by CSS
```python
# locates element using the CSS selector
driver.find_elements_by_css_selector(<css selector>) #[UNKNOWN: if 's' in elements is a mistake]

```

#####by XPATH
```python
# locates elements using XPath Query
driver.find_element_by_xpath(<xpath query expression>)
```

####Locating Multiple Elements

#####find every link on a page
- find mypy example:  2_find_all_links.py at:
```cli
/jayjaycody/mypy/selenium-cookbook/
```
```python
# find search bar
searchbar = driver.find_element_by_name('q')

# enter search term to the search field and hit RETURN
searchbar.send_keys('Automation Engineer')
searchbar.send_keys(Keys.RETURN)

# find every link by looking for 'a' tag and store in to list
listOfLinks = driver.find_elements_by_tag_name('a')

# iterate through the list of links to print every link
for link in listOfLinks:
	linkName = link.get_attribute('href')
	print linkName
```

__________________________



###Selenium API:

#####send_keys()
- **module = selenium.webdriver.common.keys**
- to import send_keys functionality:
```python
from selenium.webdriver.common.keys import Keys
```
- to send specific keys to an element (eg search box)
```python
# find the search box
searchbox = driver.find_element_by_name('q')

# send specific keys to the search box
searchbox.send_keys("search term")

# hit RETURN to enter the search term
searchbox.send_keys(Keys.RETURN)
```
- to list the set of special keys in class Keys:
```
>>> from selenium.webdriver.common.keys import Keys

>>> help(Keys)
```
- a few available keys:
```text
RETURN
SHIFT
SPACE
F1
TAB
UP
NUMPAD8
PAGE_UP
HELP
HOME
INSERT
CLEAR
CANCEL
DELETE
BACKSPACE
```


________________________________




###Controlling Test Flow:


###Data-Driven Testing



###Page Object Model


###Extensions for Selenium


###Testing Mobile Browsers


###Client-Side Performance Testing


###Testing WebApps in HTML5



###Recording Videos of Tests


###Behavior Driven Development


###Non-Selenium Testing Techniques
- urllib2 (like Martin used in padospeed)

###Best Practices 
- (see SauceLabs LeadDeveloper's youTube talk)
1. Don't use selenium unless you have to
2. DRY - do not repeat yourself

