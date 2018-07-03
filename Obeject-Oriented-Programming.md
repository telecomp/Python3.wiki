Python has been an object-oriented language since the time it existed. Due to this, creating and using classes and objects are downright easy. This section helps you become an expert in using Python's object-oriented programming support.

If you do not have any previous experience with object-oriented (OO) programming, you may want to consult an introductory course on it or at least a tutorial of some sort so that you have a grasp of the basic concepts.However, here is a Object-Oriented Programming (OOP) terminology to help you:
* **Class:**
A user-defined prototype for an object that defines a set of attributes that characterize any object of the class. The attributes are data members (class variables and instance variables) and methods, accessed via dot notation.
* **Class variable:**
A variable that is shared by all instances of a class. Class variables are defined within a class but outside any of the class's methods. Class variables are not used as frequently as instance variables are.
* **Data member:**
A class variable or instance variable that holds data associated with a class and its objects.
* **Function overloading**
The assignment of more than one behavior to a particular function. The operation performed varies by the types of objects or arguments involved.
* **Instance variable:**
A variable that is defined inside a method and belongs only to the current instance of a class.
* **Inheritance:**
The transfer of the characteristics of a class to other classes that are derived from it.
* **Instance:**
An individual object of a certain class. An object obj that belongs to a class Circle, for example, is an instance of the class Circle.
* **Instantiation:**
The creation of an instance of a class.
* **Method:**
A special kind of function that is defined in a class definition.
* **Object:**
A unique instance of a data structure that is defined by its class. An object comprises both data members (class variables and instance variables) and methods.
* **Operator overloading:**
The assignment of more than one function to a particular operator.

# **Object Oriented Programming**
**Object Oriented** means directed towards objects. In other words, it means functionally directed towards modeling objects. This is one of the many techniques used for modeling complex systems by describing a collection of interacting objects via their data and behavior. Object Oriented Analysis(OOA) is the process of examining a problem, system or task and identifying the objects and interactions between them. Major pillars of Object Oriented Programming (OOP) are **Inheritance**, **Polymorphism**, **Abstraction**, and **Encapsulation**.

**Why to Choose Object Oriented Programming?**
Python was designed with an object-oriented approach. OOP offers the following advantages:
* Provides a clear program structure, which makes it easy to map real world problems and their solutions.
* Facilitates easy maintenance and modification of existing code.
* Enhances program modularity because each object exists independently and new features can be added easily without disturbing the existing ones.
* Presents a good framework for code libraries where supplied components can be easily adapted and modified by the programmer.
* Imparts code re-usability.

## Principles of Object Oriented Programming
Object Oriented Programming (OOP) is based on the concept of objects rather than actions, and data rather than logic. In order for a programming language to be object-oriented, it should have a mechanism to enable working with classes and objects as well as the implementation and usage of the fundamental object-oriented principles and concepts namely inheritance, abstraction, encapsulation and polymorphism.
<p align="center">
<img src="https://www.tutorialspoint.com/object_oriented_python/images/oops.jpg">
</p>

Let us understand each of the pillars of object-oriented programming in brief:
* **Encapsulation:**
This property hides unnecessary details and makes it easier to manage the program structure. Each object’s implementation and state are hidden behind well-defined boundaries and that provides a clean and simple interface for working with them. One way to accomplish this is by making the data private.
* **Inheritance:**
Inheritance, also called generalization, allows us to capture a hierarchal relationship between classes and objects. For instance, a ‘fruit’ is a generalization of ‘orange’. Inheritance is very useful from a code reuse perspective.
* **Abstraction**:
This property allows us to hide the details and expose only the essential features of a concept or object. For example, a person driving a scooter knows that on pressing a horn, sound is emitted, but he has no idea about how the sound is actually generated on pressing the horn.
* **Polymorphism:**
Polymorphism means many forms. That is, a thing or action is present in different forms or ways. One good example of polymorphism is constructor overloading in classes.

## Python Object Oriented Programming
The heart of Python programming is **object** and **OOP**, however you need not restrict yourself to use the OOP by organizing your code into classes. OOP adds to the whole design philosophy of Python and encourages a clean and pragmatic way to programming. OOP also enables in writing bigger and complex programs.

### Creating Classes
The class statement creates a new class definition. The name of the class immediately follows the keyword class followed by a colon as follows:
```python
class ClassName:
   'Optional class documentation string'
   class_suite
```
* The class has a documentation string, which can be accessed via `ClassName.__doc__`.
* The **class_suite** consists of all the component statements defining class members, data attributes and functions.


Following is an example of a simple Python class:
```python
class Employee:
   'Common base class for all employees'
   empCount = 0

   def __init__(self, name, salary):
      self.name = name
      self.salary = salary
      Employee.empCount += 1
   
   def displayCount(self):
     print ("Total Employee %d" % Employee.empCount)

   def displayEmployee(self):
      print ("Name : ", self.name,  ", Salary: ", self.salary)
```
* The variable empCount is a class variable whose value is shared among all the instances of a in this class. This can be accessed as Employee.empCount from inside the class or outside the class.
* The first method __init__() is a special method, which is called class constructor or initialization method that Python calls when you create a new instance of this class.
* You declare other class methods like normal functions with the exception that the first argument to each method is self. Python adds the self argument to the list for you; you do not need to include it when you call the methods.

### Creating Instance Objects
To create instances of a class, you call the class using class name and pass in whatever arguments its __init__ method accepts.
```python
# This would create first object of Employee class
emp1 = Employee("Zara", 2000)
# This would create second object of Employee class
emp2 = Employee("Manni", 5000)
```
### Accessing Attributes
You access the object's attributes using the dot operator with object. Class variable would be accessed using class name as follows:
```python
emp1.displayEmployee()
emp2.displayEmployee()
print ("Total Employee %d" % Employee.empCount)
```
Now, putting all the concepts together:
```python
#!/usr/bin/python3

class Employee:
   'Common base class for all employees'
   empCount = 0

   def __init__(self, name, salary):
      self.name = name
      self.salary = salary
      Employee.empCount += 1
   
   def displayCount(self):
     print ("Total Employee %d" % Employee.empCount)

   def displayEmployee(self):
      print ("Name : ", self.name,  ", Salary: ", self.salary)


#This would create first object of Employee class"
emp1 = Employee("Zara", 2000)
#This would create second object of Employee class"
emp2 = Employee("Manni", 5000)
emp1.displayEmployee()
emp2.displayEmployee()
print ("Total Employee %d" % Employee.empCount)
```
When the above code is executed, it produces the following result:
```
Name :  Zara ,Salary:  2000
Name :  Manni ,Salary:  5000
Total Employee 2
```
You can add, remove, or modify attributes of classes and objects at any time:
```python
emp1.age = 27  # Add an 'age' attribute.
emp1.name = 'xyz'  # Modify 'name' attribute.
del emp1.salary  # Delete 'salary' attribute.
```
Instead of using the normal statements to access attributes, you can use the following functions:
* The **getattr(obj, name[, default])** to access the attribute of object.
* The **hasattr(obj,name)** to check if an attribute exists or not.
* The **setattr(obj,name,value)** to set an attribute. If attribute does not exist, then it would be created.
* The **delattr(obj, name)** to delete an attribute.
```python
hasattr(emp1, 'salary')    # Returns true if 'salary' attribute exists
getattr(emp1, 'salary')    # Returns value of 'salary' attribute
setattr(emp1, 'salary', 7000) # Set attribute 'salary' at 7000
delattr(emp1, 'salary')    # Delete attribute 'salary'
```