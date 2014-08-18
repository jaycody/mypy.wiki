> flexible and maintainable
_______________________

####What is POM?
- an abstraction layer that models the attributes and actions that comprise each page of a web app
- then runs tests that perform those actions and verifies the results

####Why Page Object Model?
- allows tests to adapt to changing web app
- reduces repetition
- allows tests to run on multiple browsers simultaneously

####Each Page Object Contains:
- For each page of a website, there is one Class that builds an object model of that page:
- all page classes inherit a fundamental structure from a base class
- all page classes contain info about the uniqueness of the page to model
- for each page, the page's class contains 3 standard pieces of info
  1. **The url of the page.**  - a combination of **base_url** from parent + specific location
>
```python
# url handling:  base class
url = 'www.baseclass.com'

def _open(self, url):             # Called from within base class
  self.url = self.base_url + url  #  to add page object url extension to base url
  self.driver.get(url)

def open(self, url):              # Used by page object children
  self._open(url)                 #  to pass the url extension e.g. '/specific_page/'

# url handling:  specific_page class 
url = '/specific_page/

def open(self, url):      # Sends it's unique page url extension to base class
  self._open(url)         #  where it gets added to base url then opened.

# THUS:  no individual page object has the ability to open a web page.  
#  Opening a specific webpage is the job of the base class
```

  2. **The locators**  - selectors of all web elements which enable user interaction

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

####full ex. includes:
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


_______________________

[AxialCorps test automation tutorials]:http://axialcorps.com/2013/07/11/page-object-model-testing-axial-style-part-2/
[page_object_model.py]:https://gist.github.com/axialmarketsteve/5919625