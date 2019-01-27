[[Home Page]](https://github.com/telecomp/Python3/wiki "Home Page")  
[[Previous Page]](https://github.com/telecomp/Python3/wiki/Syntax "Syntax")

Variables are nothing but reserved memory locations to store values. It means that when you create a variable, you reserve some space in the memory.

Based on the data type of a variable, the interpreter allocates memory and decides what can be stored in the reserved memory. Therefore, by assigning different data types to the variables, you can store integers, decimals or characters in these variables.

# Assigning
Python variables do not need explicit declaration to reserve memory space. The declaration happens automatically when you assign a value to a variable. The equal sign (=) is used to assign values to variables.

**Example:**
```python3
#!/usr/bin/python3

counter = 100          # An integer assignment
miles   = 1000.0       # A floating point
name    = "John"       # A string

print (counter)
print (miles)
print (name)
```
**Result:**
```
100
1000.0
John
```

# Multiple Assignment
Python allows you to assign a single value to several variables simultaneously.

**Example:**
```python3
a = b = c = 1
d, e, f = 1, 2, "john"
```

# Python Data Types
Python has five standard data types:
* Numbers
* String
* List
* Tuple
* Dictionary

# Numbers
Number data types store numeric values.

**Example:**
```python3
var1 = 1
var2 = 10
```
You can also delete the reference to a number object by using the del statement.

**Example:**
```python3
del var1
```

Python supports three different numerical types:
* int (signed integers)
* float (floating point real values)
* complex (complex numbers)

All integers in Python3 are represented as long integers. Hence, there is no separate number type as long. A complex number consists of an ordered pair of real floating-point numbers denoted by x + yj, where x and y are real numbers and j is the imaginary unit.

# Strings
Strings in Python are identified as a contiguous set of characters represented in the quotation marks. Python allows either pair of single or double quotes.

The plus (+) sign is the string concatenation operator and the asterisk (*) is the repetition operator.

**Example:**
```python3
#!/usr/bin/python3

str = 'Hello World!'

print (str)          # Prints complete string
print (str[0])       # Prints first character of the string
print (str[2:5])     # Prints characters starting from 3rd to 5th
print (str[2:])      # Prints string starting from 3rd character
print (str * 2)      # Prints string two times
print (str + "TEST") # Prints concatenated string
```
**Result:**
```
Hello World!
H
llo
llo World!
Hello World!Hello World!
Hello World!TEST
```

# Lists
Lists are the most versatile of Python's compound data types. A list contains items separated by commas and enclosed within square brackets ([]).

**Example:**
```python3
#!/usr/bin/python3

list = [ 'abcd', 786 , 2.23, 'john', 70.2 ]
tinylist = [123, 'john']

print (list)          # Prints complete list
print (list[0])       # Prints first element of the list
print (list[1:3])     # Prints elements starting from 2nd till 3rd 
print (list[2:])      # Prints elements starting from 3rd element
print (tinylist * 2)  # Prints list two times
print (list + tinylist) # Prints concatenated lists
```

**Result:**
```
['abcd', 786, 2.23, 'john', 70.200000000000003]
abcd
[786, 2.23]
[2.23, 'john', 70.200000000000003]
[123, 'john', 123, 'john']
['abcd', 786, 2.23, 'john', 70.200000000000003, 123, 'john']
```

# Tuples
A tuple is another sequence data type that is similar to the list. A tuple consists of a number of values separated by commas. Unlike lists, however, tuples are enclosed within parenthesis. Tuples can be thought of as read-only lists.

**Example:**
```python3
#!/usr/bin/python3

tuple = ( 'abcd', 786 , 2.23, 'john', 70.2  )
tinytuple = (123, 'john')

print (tuple)           # Prints complete tuple
print (tuple[0])        # Prints first element of the tuple
print (tuple[1:3])      # Prints elements starting from 2nd till 3rd 
print (tuple[2:])       # Prints elements starting from 3rd element
print (tinytuple * 2)   # Prints tuple two times
print (tuple + tinytuple) # Prints concatenated tuple
```

**Result:**
```
('abcd', 786, 2.23, 'john', 70.200000000000003)
abcd
(786, 2.23)
(2.23, 'john', 70.200000000000003)
(123, 'john', 123, 'john')
('abcd', 786, 2.23, 'john', 70.200000000000003, 123, 'john')
```

# Dictionaries
Python's dictionaries are kind of hash-table type. They work like associative arrays or hashes found in Perl and consist of key-value pairs. A dictionary key can be almost any Python type, but are usually numbers or strings. Values, on the other hand, can be any arbitrary Python object. Dictionaries are enclosed by curly braces ({ }) and values can be assigned and accessed using square braces ([]).

**Example:**
```python3
#!/usr/bin/python3

dict = {}
dict['one'] = "This is one"
dict[2]     = "This is two"

tinydict = {'name': 'john','code':6734, 'dept': 'sales'}

print (dict['one'])       # Prints value for 'one' key
print (dict[2])           # Prints value for 2 key
print (tinydict)          # Prints complete dictionary
print (tinydict.keys())   # Prints all the keys
print (tinydict.values()) # Prints all the values
```

**Result:**
```
This is one
This is two
{'name': 'john', 'dept': 'sales', 'code': 6734}
dict_keys(['name', 'dept', 'code'])
dict_values(['john', 'sales', 6734])
```

# Data Type Conversion
Sometimes, you may need to perform conversions between the built-in types. To convert between types, you simply use the type-names as a function.
```python3
int(x [,base]) # Converts x to an integer. The base specifies the base if x is a string.

float(x) # Converts x to a floating-point number.

complex(real [,imag]) # Creates a complex number.

str(x) # Converts object x to a string representation.

tuple(s) # Converts s to a tuple.

list(s) # Converts s to a list.

set(s) # Converts s to a set.

dict(d) # Creates a dictionary. d must be a sequence of (key,value) tuples.

chr(x) # Converts an integer to a character.

ord(x) # Converts a single character to its integer value.

eval(str) # Evaluates a string and returns an object.

hex(x) # Converts an integer to a hexadecimal string.

oct(x) # Converts an integer to an octal string.
```

[[Next Page]](https://github.com/telecomp/Python3/wiki/Operators "Operators")