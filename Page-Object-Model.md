> flexible and maintainable
_______________________

####What is POM?
- an abstraction layer that models the attributes and actions that comprise each page of a web app
- then runs tests that perform those actions and verifies the results

####Why Page Object Model?
- allows tests to adapt to changing web app
- reduces repetition
- allows tests to run on multiple browsers simultaneously
- separate test logic from page structure

####Base Class vs Unique_Page Objects:
- each Unique_Page object relies on a base class parent for fundamental structure and behavior
- for each Unique_Page of a website, there is a unique Class that builds an object model of that page:
- each Unique_Page object contains 3 standard pieces of info about the webpage which it models:
  - **the url for that page**  - e.g. '/login_page/'
  - **the locators**  
    - Selectors of all web elements which enable user interaction.
    - Where complex XPath info for a submit button becomes 'unique_page.submitButton'
  - **the actions**  - where multi-step use cases become 'unique_page.login'

####Acquire Full URL (base_url + current page)
- how does base class and page object combine the **base_url** from parent AND remainder of URL from specific page location?
>
```python
# base class:  URL handling
url = 'www.baseclass.com'

def _open(self, url):             # Called from within base class
  self.url = self.base_url + url  #  to add page object url extension to base url
  self.driver.get(url)

def open(self, url):              # Used by page object children
  self._open(url)                 #  to pass the url extension e.g. '/specific_page/'

# unique_page class:  URL Handling
url = '/unique_page/'

def open(self, url):      # Sends it's unique page url extension to base class
  self._open(url)         #  where it gets added to base url then opened.

# THUS:  no individual page object has the ability to open a web page.  
#  Opening a specific webpage is the job of the base class
```

####ex - class to model a login page:
- from [AxialCorps test automation tutorials](http://axialcorps.com/2013/07/11/page-object-model-testing-axial-style-part-2/)
- for full example including base class page object [page_object_model.py]

```python
class loginPage(Page):
  """Model the login page"""

  url = '/login/'

  # Locators
  _email_loc = (By.ID, 'id_email')
  _password_loc = (By.ID, 'id_password')
  _submit_loc = (By.CSS_SELECTOR, '#sign_in_bttn')

  # Actions
  def open(self):
    self._open(self.url)

  def type_email(self, email):
    self.find_element(*self._email_loc).send_keys(email)

  def type_password(self, password):
    self.find_element(*self._password_loc).send_keys(password)

  def submit(self):
    self.find_element(*self._submit_loc).click()
```

####ex. full login test

#####includes:
- **Base Class** from which all page models can inherit
- **LoginPage Class** to model the login page
- **test method** can user login?
- **main()**
```python
from selenium import webdriver
from selenium.webdriver.common.by import By

class Page(object):
  """Base class from which all page models can inherit"""

  def __init__(self, selenium_driver, base_url='https://test.axial.net', parent=None):
    self.base_url = base_url
    self.driver = selenium_driver
    self.timeout = 30
    self.parent = parent
    self.tabs = {}

  def _open(self, url):
    url = self.base_url + url
    self.driver.get(url)
    assert self.on_page(), 'Did not land on %s' % url
  
  def find_element(self, *loc):
    return self.driver.find_element(*loc)

  def open(self):
    self._open(self.url)

  def on_page(self):
    return self.driver.current_url == (self.base_url + self.url)

  def script(self, src):
    return self.driver.execute_script(src)

  def send_keys(self, loc, value, clear_first=True, click_first=True):
    try:
      loc = getattr(self, '_%s' % loc)
      if click_first:
        self.find_element(*loc).click()
      if clear_first:
        self.find_element(*loc).clear()
      self.find_element(*loc).send_keys(value)
    except AttributeError:
      print '%s page does not have "%s" locator' % (self, loc)

class LoginPage(Page):
  """Model the login page"""

  url = '/login/'

  # Locators
  _email_loc = (By.ID, 'id_email')
  _password_loc = (By.ID, 'id_password')
  _submit_loc = (By.CSS_SELECTOR, '#sign_in_button')

  # Actions
  def open(self):
    self._open(self.url)

  def type_email(self, email):
    self.find_element(*self._email_loc).send_keys(email)

  def type_password(self, password):
    self.find_element(*self._password_loc).send_keys(password)

  def submit(self):
    self.find_element(*self._submit_loc).click()

# tests
def test_that_user_can_login(driver, username, password):
  """
  Test that user identified by the given credentials can login
  """
  login_page = LoginPage(driver)

  login_page.open()
  login_page.type_email(username)
  login_page.type_password(password)
  login_page.submit()

  # Verify successful login.  Are we beyond the login page?
  assert not login_page.on_page(), "Couldn't get past the login page"

def main():
  try:
    # Selenium
    driver = driver.webdriver.Firefox()
    username = 'scuba.steve@axial.net'
    password = 'wouldntyouliketoknow'
    test_that_user_can_login(driver, username, password)
  finally:
    # close the browser window
    driver.close()

if __name__ == '__main__':
  main()

```   

####Test Logic + Page Object
- test user login.  Assume:
  - if user with valid credentials submits form and does not proceed, then login is broken.
    - reasons for failure are numerous but are not connected to the test logic itself.
```python
driver = webdriver.Firefox()

# create an instance of the LoginPage Class by passing the active webdriver object
login_page = LoginPage(driver)

login_page.open     # call upon the base class
login_page.type_email('jay.party@argos.com')
login_page.type_password('8675309')
login_page.submit()

# test that we've progressed beyond the login page
assert not login_page.on_page(), 'Coundn't get past the login page!'

# alternatively, these parameters can be passed in from main() to test_login method
```

####ReUse Base Class Functionality
- login_page used it, now let download_page object use it too
```python
# create an instance of the DownloadFilePage Class
download_page = DownloadFilePage(driver)

# Call upon the base class
download_page.open() 

# Call a unique Page Object action
download_page.download()
```

####pytest:  Implicitly Include Common Test Logic (i.e. login)
- each test may require successful login before proceeding, but successful login **does not require** each test case to explicitly instantiate, open and submit the login page!!!
- **how can a test case implicitly include common test logic?**
- ans:  use **pytest** to automatically log users in before executing each test case

####Sizzle:  Add jQuery Selectors to Selenium
- Sizzle:  a pure-JavaScript CSS selector engine desgined to be easily dropped into a host library
- use the Sizzle Library: Select Web Elements with JQuery and CSS3 selectors
- [Sizzle Tutorial](http://germanrumm.eu/how-to-add-jquery-sizzle-selectors-to-selenium/)
- [Download Sizzle](http://sizzlejs.com)

___________________________

####Sources:

#####Page Object Model:
- [Martin Fowler's article](http://martinfowler.com/bliki/PageObject.html)
  - A page object wraps an HTML page, or fragment, with an application-specific API, allowing you to manipulate page elements without digging around in the HTML.
- [Page Objects on Selenium wiki](https://code.google.com/p/selenium/wiki/PageObjects)

#####From Axial:
- [The Axial Corps of Engineers] - Factum non Verbum
- [Selenium for Automation - Testing Axial-Style pt1]
- [The Page Object Model - Testing Axial-Style pt2]
- [Pytest - Testing Axial-Style pt3] - configuring automated test suites to incorporate page object models!
- [Test Data Generation]
  - 'Testing software is reducible to the Halting Problem.  No software program, no matter how small, can be proven (or tested) to show that it will 'always' work as expected.'
  - **Data-Driven Automation** by Axial Corps
- [The Case for StyleGuides + class spokes for more agile development](http://axialcorps.com/2014/07/16/styleguides_class_spokes_for_agile_development/)

#####Advanced Python    
- [Flask Over Django](http://axialcorps.com/2013/08/06/why-we-build-new-products-in-flask/)
- [Building a Data Pipeline from Scratch](http://www.hakkalabs.co/articles/building-data-pipeline-scratch) - vid and article from Hakka Labs 
- [An Intro to Parallel Programming](http://sebastianraschka.com/Articles/2014_multiprocessing_intro.html?utm_content=buffer94dba&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer) - using Python's **multiprocessing** module
- [Intro to Python for Machine Learning](http://sebastianraschka.com/Articles/2014_scikit_dataprocessing.html?utm_content=buffer06a54&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)

#####Misc
- [For Developers, a Little UX can Go a Long Way](http://uxmag.com/articles/for-developers-a-little-ux-can-go-a-long-way?utm_content=bufferf3d94&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer) - great article about the evolution of software development, the legit rise of UX/UI Designers, and the end of the developer's reign
- [The UX HoneyComb Graphic](http://semanticstudios.com/publications/semantics/images/honeycombbig.jpg)
- [The Evolution of Software Development](http://uxmag.com/sites/default/files/uploads/banerjee-a-little-ux-for-developers/evolution-of-software-development.jpg)



_______________________

#####'Testing software is reducible to the Halting Problem.  No software program, no matter how small, can be proven (or tested) to show that it will 'always' work as expected.'   - The Axial Corps
_______________________


[The Axial Corps of Engineers]:http://axialcorps.com/axialcorps/
[AxialCorps test automation tutorials]:http://axialcorps.com/2013/07/11/page-object-model-testing-axial-style-part-2/
[page_object_model.py]:https://gist.github.com/axialmarketsteve/5919625

[Selenium for Automation - Testing Axial-Style pt1]:http://axialcorps.com/2013/05/21/selenium-for-automation-testing-axial-style-part-1/
[The Page Object Model - Testing Axial-Style pt2]:http://axialcorps.com/tag/selenium/
[Pytest - Testing Axial-Style pt3]:http://axialcorps.com/2014/01/07/pytest-testing-axial-style-part-3/
[Test Data Generation]:http://axialcorps.com/2014/05/28/test-data-generation/
