> flexible and maintainable
_______________________

####What is POM?
- an abstraction layer that models the attributes and actions that comprise each page of a web app
- then runs tests that perform those actions and verifies the results

####Why Page Object Model?
- allows tests to adapt to changing web app
- reduces repetition
- allows tests to run on multiple browsers simultaneously


####ex - model a login page:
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

####Base Class (for the above example) from which all page models can inherit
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
   
#[left off here](https://gist.github.com/axialmarketsteve/5919625)
 

```




[AxialCorps test automation tutorials]:http://axialcorps.com/2013/07/11/page-object-model-testing-axial-style-part-2/
[page_object_model.py]:https://gist.github.com/axialmarketsteve/5919625