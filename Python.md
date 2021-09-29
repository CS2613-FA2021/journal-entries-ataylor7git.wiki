## Introduction
Layout:
1. Syntax & Semantics
1. Object Oriented Programming
1. Data Structures
1. Conditional Statements & Loops
1. I/O
1. Unit Testing
1. Extra Notes

## Syntax & Semantics
### Boolean Logic
Boolean logic for and, or, and not use the actual words instead of the commonly used &&, ||, and !
```Python
if True and True or not False:
```
### Main Method
Much like Java, Python needs to call its main method.
```Python
def main():
   print("Hello World!")

if __name__ == "__main__":
   main()
```
### Number Formatting
In order to set a certain output of decimal places in a float, one must call a format function on a string that declares the number should be formatted.
```Python
print('{:.2f}'.format(3.45714))
# -> 3.46
```
### References
[Negation in Python](https://stackoverflow.com/questions/6117733/negation-in-python)

[Python Main Function & Method Example: Understand __main__](https://www.guru99.com/learn-python-main-function-with-examples-understand-main.html#:~:text=Python%20main%20function%20is%20a,it%20imported%20as%20a%20module.)

[Python Number Formatting Examples](https://queirozf.com/entries/python-number-formatting-examples)

## Object Oriented Programming
### References
[Object Oriented Programming in Python 3](https://realpython.com/python3-object-oriented-programming/)

[Supercharge Your Classes With Python super()](https://realpython.com/python-super/)

[How to Inherit Class From Different File](https://stackoverflow.com/questions/40237354/how-to-inherit-class-from-different-file)

[TypeError: method() takes 0 positional arguments but 1 was given](https://stackoverflow.com/questions/18884782/typeerror-worker-takes-0-positional-arguments-but-1-was-given)

## Data Structures
### Lists
For creating a new list empty list, it must be instantiated. The list can be populated at creation as well
```Python
empty_list = list()
pop_list = [1,3,2,5]
```
## Adding to Lists
To add to a list, you can use .append(), .insert(), or .extend(). Append adds an element to the end of the list, insert inserts an element into a certain index of the list, extend gives the ability to add an iterable to the end of the list
```Python
pop_list.append(3)
pop_list.insert(1, 2)
pop_list.extend([2,5,3])
```
### References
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

## Conditional Statements & Loops
### References
[Python If... Else](https://www.w3schools.com/python/python_conditions.asp)

[Loops](https://www.learnpython.org/en/Loops)

[Replacements for Switch Statement in Python](https://stackoverflow.com/questions/60208/replacements-for-switch-statement-in-python)

## I/O
### References
[Your Guide to the Python print() Function](https://realpython.com/python-print/)

[Python User Input](https://www.w3schools.com/python/python_user_input.asp)

[How Can I Read Inputs as Numbers?](https://stackoverflow.com/questions/20449427/how-can-i-read-inputs-as-numbers)

[Why is This printing 'None' in the Output?](https://stackoverflow.com/questions/28812851/why-is-this-printing-none-in-the-output)

[csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html)

[Python File Write](https://www.w3schools.com/python/python_file_write.asp)

## Unit Testing
### References
[Getting Started Unit Testing with Pytest](https://towardsdatascience.com/getting-started-unit-testing-with-pytest-9cba6d366d61)

## Extra Notes
Python uses a style guide that differs slightly from familiar languages such as Java or C. In Python, the generally accepted style guide names variables and functions by using lowercase and using underscores between words.

Ex:
```Python
def function_name():
    variable_name = 0
```
### References
[PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)