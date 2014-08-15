> test automation
_______________________

###Locating Elements:
1. use browser tools to inspect elements and page structure (Firebub)
2. use **findElement** methods to locate an element

####by ID
```python
# locates an element using the ID attribute
driver.find_element_by_id(<elementID>)
```

####by name
```python
# locates an element using the name attribute
driver.find_element_by_name(<element name>)
```

####by class name
```python
# locates an element using the class attribute
driver.find_element_by_class_name(<element class>)
```

####by tag name
```python
# locates an element using the html tag
driver.find_element_by_tag_name(<htmltagname>)
```

####by link text
```python
# locates link using its text
driver.find_element_by_link_text(<linktext >)
```

####by partial link text
```python
# locates link using its partial text
driver.find_element_by_partial_link_text(<linktext>)
```

####by CSS
```python
# locates element using the CSS selector
driver.find_elements_by_css_selector(<css selector>) #[UNKNOWN: if 's' in elements is a mistake]

```

####by XPATH
```python
# locates elements using XPath Query
driver.find_element_by_xpath(<xpath query expression>)
```




###Selenium API:


###Controlling Test Flow:


###Data-Driven Testing



###Pago Object Model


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

