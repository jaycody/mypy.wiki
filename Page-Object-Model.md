> flexible and maintainable
_______________________

####What is POM?
- an abstraction layer that models the attributes and actions that comprise each page of a web app
- then runs tests that perform those actions and verifies the results

####example - model a login page:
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




####Why Page Object Model?
- allows tests to adapt to changing web app
- reduces repetition
- allows tests to run on multiple browsers simultaneously



[AxialCorps test automation tutorials]:http://axialcorps.com/2013/07/11/page-object-model-testing-axial-style-part-2/
[page_object_model.py]:https://gist.github.com/axialmarketsteve/5919625
