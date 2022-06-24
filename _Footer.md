# Python Notes

Python Oops programming:

# Class and Object:
what is class:
    class is nothing but an abstraction of some entity which contain common set of properties and matters.
What is Object:
    Object is nothing but a specific instance of a class for 

# Inheritance:
Inheritance allows us to define a class that inherits all the methods and properties from another class. 
Parent class is the class being inherited from, also called base class. 
Child class is the class that inherits from another class, also called derived class.
# Benefits of Inheritance:
* Code Reuse
* Extensibility
* Readability

# Multiple Inheritance:
A class can be derived from more than one base class in Python.
This is called multiple inheritance. In multiple inheritance, the features of all the base classes are inherited into the derived class.

# Raise Exception and Finally
If an exception occurs in any of the clauses and is not handled, the exception is temporarily saved.
The finally clause is executed. If there is a saved exception it is re-raised at the end of the finally clause

# Iterators:
These elements one by one and that process of going through elements one by one called iterating through a loop internally it uses the build-in function called ITER. An iterator is an object that contains a countable number of values.

# Generators:
Generator is a simply way of creating iterators.
All the work we mentioned above are automatically handled by generators in Python. 

# classmethods and staticmethods:
A class method can access or modify the class state while a static method can't access or modify it.

# Special Method using classes:
Python - Magic or Dunder Methods.
Magic methods in Python are the special methods that start and end with the double underscores.

# Property Decorators - Getters, Setters, and Deleters
If no arguments are given, property() returns a base property attribute that doesn't contain any getter, setter or deleter.
If doc isn't provided, property() takes the docstring of the getter function.

# Unit Testing
Testing your coding is thing to do but the companies and teams require code to be thoroughly tested. 