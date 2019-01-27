[[Home Page]](https://github.com/telecomp/Python3/wiki "Home Page")  
[[Previous Page]](https://github.com/telecomp/Python3/wiki/Files "Files and I/O")

Python provides two very important features to handle any unexpected error in your Python programs and to add debugging capabilities in them:

# Exception Handling

**Example:**
```python3
#!/usr/bin/python3

try:
   fh = open("testfile", "w")
   fh.write("This is my test file for exception handling!!")
except IOError:
   print ("Error: can\'t find file or read data")
else:
   print ("Written content in the file successfully")
   fh.close()
```

**Result:**
```
Written content in the file successfully
```

# Assertions

**Example:**
```python3
#!/usr/bin/python3

def KelvinToFahrenheit(Temperature):
   assert (Temperature >= 0),"Colder than absolute zero!"
   return ((Temperature-273)*1.8)+32

print (KelvinToFahrenheit(273))
print (int(KelvinToFahrenheit(505.78)))
print (KelvinToFahrenheit(-5))
```

**Result:**
```
32.0
451
Traceback (most recent call last):
File "test.py", line 9, in <module>
print KelvinToFahrenheit(-5)
File "test.py", line 4, in KelvinToFahrenheit
assert (Temperature >= 0),"Colder than absolute zero!"
AssertionError: Colder than absolute zero!
```

[[Next Page]](https://github.com/telecomp/Python3/wiki/Classes "Classes")