## Introduction
Layout:
1. [Syntax & Semantics](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#syntax--semantics)
   1. [Boolean Logic](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#boolean-logic)
   1. [Main Method](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#main-method)
   1. [Number Formatting](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#number-formatting)
1. [Object Oriented Programming](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#object-oriented-programming)
   1. [Classes](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#classes)
1. [Data Structures](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#data-structures)
   1. [String](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#strings)
   1. [List](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#lists)
   1. [Dictionary](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#dictionary)
1. [Conditional Statements & Loops](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python/#conditional-statements--loops)
1. [I/O](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#io)
1. [Unit Testing](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#unit-testing)
1. [Extra Notes](https://github.com/CS2613-FA2021/journal-entries-ataylor7git/wiki/Python#extra-notes)

## Syntax & Semantics
### _Boolean Logic_
Boolean logic for and, or, and not use the actual words instead of the commonly used &&, ||, and !
```Python
if True and True or not False:
```
---
### _Main Method_
Much like Java, Python needs to call its main method.
```Python
def main():
   print("Hello World!")

if __name__ == "__main__":
   main()
```
---
### _Number Formatting_
In order to set a certain output of decimal places in a float, one must call a format function on a string that declares the number should be formatted.
```Python
print('{:.2f}'.format(3.45714))
# -> 3.46
```
---
### References
<sub>

[Negation in Python](https://stackoverflow.com/questions/6117733/negation-in-python)

[Python Main Function & Method Example: Understand __main__](https://www.guru99.com/learn-python-main-function-with-examples-understand-main.html#:~:text=Python%20main%20function%20is%20a,it%20imported%20as%20a%20module.)

[Python Number Formatting Examples](https://queirozf.com/entries/python-number-formatting-examples)
</sub>

## Object Oriented Programming
### _Classes_
Define classes with a name and constructor (called __init__), can inherit from another class if need be. Classes can have methods and variables. When interacting with variables within the class, they must have a prefix of self. so as to say that they are the classes variables. For each method, the method must have a parameter of self which automatically gets passed in when calling these methods.
```Python
class test_class:
    def __init__(self, name, title):
        self.name = name
        self.title = title

    def get_name(self):
        return self.name
```
#### Inheritance
Classes can inherit from another class, doing this will inherit all methods and variables from the super class and will use these unless overridden in the new class. Using "super" can grab methods and variables from the super class.
```Python
class test_class(big_class):
    def __init__(self, new_stuff):
        super()
        self.new_stuff = new_stuff
```
---
### References
<sub>

[Object Oriented Programming in Python 3](https://realpython.com/python3-object-oriented-programming/)

[Supercharge Your Classes With Python super()](https://realpython.com/python-super/)

[How to Inherit Class From Different File](https://stackoverflow.com/questions/40237354/how-to-inherit-class-from-different-file)

[TypeError: method() takes 0 positional arguments but 1 was given](https://stackoverflow.com/questions/18884782/typeerror-worker-takes-0-positional-arguments-but-1-was-given)
</sub>

## Data Structures

### _Strings_
#### Split a String
In order to split a string, one must use the split() method. When not specifying a delimiter, the string will be split using whitespaces and new lines.
```Python
string.split()
string.split(",")
```

#### f-strings
Variables can be placed into strings by using f strings
```Python
x = 1
y = 2
print(f"{x} and {y}")
#-> 1 and 2
```

#### Replacing Characters
The .replace() method can be used to replace characters with a different string.
```Python
string = "abc"
string.replace('a', "ABC")
print(string)
#-> ABCbc
```
---
### _Lists_
For creating a new empty list, it must be instantiated. The list can be populated at creation as well.
```Python
empty_list = list()
pop_list = [1,3,2,5]
```
#### Adding to Lists
To add to a list, you can use .append(), .insert(), or .extend(). Append adds an element to the end of the list, insert inserts an element into a certain index of the list, extend gives the ability to add an iterable to the end of the list.
```Python
list.append("hello")
list.insert(1, "hello")
list.extend(["red","yellow","blue"])
```
#### Removing From Lists
There are two ways to remove an element from a list: removing a specific element and removing a specific index.
```Python
list.remove("hello")
list.pop(3)
```
#### Accessing List Items
Accessing list items is the same as accessing elements in an array in Java, except you can access a range as well as a specific element.
```Python
list[1]
list[:4]
list[2:]
list[2:4]
```

#### Sorting Lists
A list can be sorted by calling a method. The list can be sorted by specifying a function as the key. The list can also be sorted in reverse order.
```Python
list.sort()
list.sort(key=len)
list.sort(key=len, reverse=True)
```

#### Check if Element is in List
Check if an element is in a list by using 'in'.
```Python
list = [1,2,3,4]
if 3 in list:
   print("TRUE")
#->TRUE
```
---
### _Dictionary_
For creating a new empty dictionary, it must be instantiated. The dictionary can be populated at creation as well. Dictionary elements don't have to be of the same types.
```Python
empty_dict = list()
pop_dict = {"red":1, "blue": "water", "yellow": 1.29}
```

#### Adding a New Element to the Dictionary
The .update() method will add a new element to the dictionary if it does not exist, or it will create a new element in the dictionary.
```Python
dict["orange"] = 34
dict.update({"purple": "something"})
```

#### Remove Element in Dictionary
Remove an element by using the .pop() method and passing in the key to be removed.
```Python
dict = {"red":1, "blue": "water", "yellow": 1.29}
dict.pop("red")
```

#### Check if Element is in Dictionary
Check if an element is in a dictionary by using 'in'.
```Python
dict = {"red":1, "blue": "water", "yellow": 1.29}
if "blue" in dict:
   print("TRUE")
#->TRUE
```
---
### References
<sub>

[Python Lists](https://www.w3schools.com/python/python_lists.asp)

[Python - Add List Items](https://www.w3schools.com/python/python_lists_add.asp)

[Python - Remove List Items](https://www.w3schools.com/python/python_lists_remove.asp)

[Python - Access List Items](https://www.w3schools.com/python/python_lists_access.asp)

[Python: How to get first N characters in a string?](https://thispointer.com/python-how-to-get-first-n-characters-in-a-string/#:~:text=Get%20the%20first%20character%20of,in%20the%20%5B%5D%20operator%20i.e.&text=It%20returned%20a%20copy%20of,content%20or%20print%20it%20etc.)

[Python String split() Method](https://www.w3schools.com/python/ref_string_split.asp)

[How to Replace Characters in a String in Python](https://www.kite.com/python/answers/how-to-replace-characters-in-a-string-in-python)

[Inserting Values Into Strings](https://matthew-brett.github.io/teaching/string_formatting.html)

[How to Get the Indices of All Occurrences of an Element in a List in Python](https://www.kite.com/python/answers/how-to-get-the-indices-of-all-occurrences-of-an-element-in-a-list-in-python)

[Python - Add Dictionary Items](https://www.w3schools.com/python/python_dictionaries_add.asp)

[How to Iterate Through a Dictionary in Python](https://realpython.com/iterate-through-dictionary-python/)

[How to Use len(dictionary) Inside a For Loop in Python?](https://stackoverflow.com/questions/52718289/how-to-use-lendictionary-inside-a-for-loop-in-python)

[Python : How to Check if an item exists in list ? | Search by Value or Condition](https://thispointer.com/python-how-to-check-if-an-item-exists-in-list-search-by-value-or-condition/)

[Python String Append Example](https://www.javacodegeeks.com/2019/04/python-string-append-example.html#:~:text=In%20Python%2C%20string%20is%20an,appending%20the%20strings%20with%20space.)

[Delete an Element From a Dictionary](https://stackoverflow.com/questions/5844672/delete-an-element-from-a-dictionary)

[Python Count Items in Dict Value That is a List](https://stackoverflow.com/questions/16864941/python-count-items-in-dict-value-that-is-a-list)

[Remove the First Character of a String](https://stackoverflow.com/questions/4945548/remove-the-first-character-of-a-string)

[Split strings in Python (delimiter, line break, regex, etc.)](https://note.nkmk.me/en/python-split-rsplit-splitlines-re/)

[Check if a Given Key Already Exists in a Dictionary](https://stackoverflow.com/questions/1602934/check-if-a-given-key-already-exists-in-a-dictionary)

[Python List sort()](https://www.programiz.com/python-programming/methods/list/sort)
</sub>

## Conditional Statements & Loops
### _If_
If statements require a colon at the end of the conditional statement. Every line within the if statement must have whitespace proceeding it in order to clarify that they are within the if statement. The else if statement is denoted by "elif" in Python.
```Python
if x > 1:
   return 4
elif x < -1:
   return 5
else:
   return 6
```
#### Switch statement
The easiest replacement for a switch statement is just to use a series of if else's.
```Python
if x == 'A':
   return 1
elif x == 'B':
   return 2
else:
   return 3
```
### References
<sub>

[Python If... Else](https://www.w3schools.com/python/python_conditions.asp)

[Loops](https://www.learnpython.org/en/Loops)

[Replacements for Switch Statement in Python](https://stackoverflow.com/questions/60208/replacements-for-switch-statement-in-python)
</sub>

## I/O
### References
<sub>

[Your Guide to the Python print() Function](https://realpython.com/python-print/)

[Python User Input](https://www.w3schools.com/python/python_user_input.asp)

[How Can I Read Inputs as Numbers?](https://stackoverflow.com/questions/20449427/how-can-i-read-inputs-as-numbers)

[Why is This printing 'None' in the Output?](https://stackoverflow.com/questions/28812851/why-is-this-printing-none-in-the-output)

[csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html)

[Python File Write](https://www.w3schools.com/python/python_file_write.asp)
</sub>

## Unit Testing
### References
<sub>

[Getting Started Unit Testing with Pytest](https://towardsdatascience.com/getting-started-unit-testing-with-pytest-9cba6d366d61)
</sub>

## Extra Notes
Python uses a style guide that differs slightly from familiar languages such as Java or C. In Python, the generally accepted style guide names variables and functions by using lowercase and using underscores between words.

Ex:
```Python
def function_name():
    variable_name = 0
```
### References
<sub>

[PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)
</sub>