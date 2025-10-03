### Notes

```python
from selenium import webdriver
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.common.by import By
from selenium.webdriver.support.wait import WebDriverWait
from bs4 import BeautifulSoup

# ———————— retrieve data
driver = webdriver.Chrome()
url = "https://www.bloomberg.com/billionaires/"
driver.get(url)

print('got to end of script')
```

```python
import tkinter as tk

window = tk.Tk()

def handle_keypress(event):
	"""Print the character associated with keypress"""
	print(event.char)

# Bind keypress event to handle_keypress()
window.bind("<Key>", handle_keypress)

window.mainloop()

```