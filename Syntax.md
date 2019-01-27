[[Home Page]](https://github.com/telecomp/Python3/wiki "Home Page")  
[[Previous Page]](https://github.com/telecomp/Python3/wiki/Installation "Installation")

Let us execute the programs in different modes of programming.

**Interactive Mode:**  
Type "python" in terminal.
```
$ python

Python 3.3.2 (default, Dec 10 2013, 11:35:01)
[GCC 4.6.3] on Linux
Type "help", "copyright", "credits", or "license" for more information.
```
**Example:**
```python3
print ("Hello, World!")
```
**Result:**
```
Hello, World!
```

**Script Mode:**  
Create a .py script and write your code in it. Then run it using your IDE's interpreter.

# Reserved Words
There are some reserved words and you cannot use them as constants or variables or any other identifier names. All the Python keywords contain lowercase letters only.

# Lines and Indentation
Python does not use braces({}) to indicate blocks of code for class and function definitions or flow control. Blocks of code are denoted by line indentation, which is rigidly enforced.

**Example:**
```python3
if True:
   print ("True")
else:
   print ("False")
```

# Multi-Line Statements
Statements in Python typically end with a new line. Python, however, allows the use of the line continuation character (\) to denote that the line should continue.

**Example:**
```python3
total = item_one + \
   item_two + \
   item_three
```

The statements contained within the [], {}, or () brackets do not need to use the line continuation character.

**Example:**
```python3
days = ['Monday', 'Tuesday',
   'Wednesday', 'Thursday', 'Friday']
```

# Quotation
Python accepts single ('), double (") and triple (''' or """) quotes to denote string literals, as long as the same type of quote starts and ends the string.

**Example:**
```python3
word = 'word'
sentence = "This is a sentence."
paragraph = """This is a paragraph. It is
made up of multiple lines and sentences."""
```

# Comments
A hash sign (#) that is not inside a string literal is the beginning of a comment. All characters after the #, up to the end of the physical line, are part of the comment and the Python interpreter ignores them.

**Example:**
```python3
#!/usr/bin/python3

# First comment
print ("Hello, Python!") # second comment
```

You can comment multiple lines as follows:
```python3
'''
This is a multiline
comment.
'''
```

# Blank Lines
A line containing only whitespace, possibly with a comment, is known as a blank line and Python totally ignores it.

In an interactive interpreter session, you must enter an empty physical line to terminate a multiline statement.

# Multiple Statements on a Single Line
The semicolon ( ; ) allows multiple statements on a single line given that no statement starts a new code block. 

**Example:**
```python3
import sys; x = 'foo'; sys.stdout.write(x + '\n')
```

[[Next Page]](https://github.com/telecomp/Python3/wiki/Variable-Types "Variable Types")