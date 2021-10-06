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
### _Const_
Declares that the variable will be constant and cannot be redeclared or reassigned. Can change the properties of a constant variable. general rule that you should always declare a variable constant if you know it will not need to be redeclared or reassigned.
```JavaScript
const x = 2;
x = 3;       // Error: Redeclared
x = x + 1;   // Error: Reassigned
```
```JavaScript
const paper = {width:"8.5", height:"11", color:"white"};
car.color = "red";     //Good: Changing property
car.width = "10";      //Good: Changing property
car = {width:"13", height:"15", color:"yellow"}; //Error: Redeclared
```
---
### References
<sub>

[JavaScript Const](https://www.w3schools.com/js/js_const.asp)
</sub>

## Object Oriented Programming
### _Classes_
#### Class Syntax
Every class is starts with a declaration that it is a class, a name, and a constructor within the class.
```JavaScript
class Human {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
}
```
#### Class Declaration
A class is declared using a "let" keyword before the name of the class variable.
```JavaScript
let john = new Human("John", 26);
```

#### Inheritance Between Files
In order to inherit from other classes, the class must be exported from the parent file and then imported to the child classes file.
```JavaScript
export class Test
{
  constructor()
  {}
}
```

```JavaScript
import Test from "./Test.js"
class TestChild extends Test
{
  constructor()
  {}
}
```
---
### References
<sub>

[JavaScript Classes](https://www.w3schools.com/js/js_classes.asp)

[How Can I Inherit a JS Class From Another JS Class Which are Separate Files?](https://stackoverflow.com/questions/59325349/how-can-i-inherit-a-js-class-from-another-js-class-which-are-separate-files)
</sub>

## Data Structures
### _Arrays_
To create a new array, use the []. You can populate the array or you can leave it empty.
```JavaScript
let emptyArray = [];
let popArray = ["John", "Dan", "Sarah"];
```
---
### _Strings_
Creating a String is similar to Java
```JavaScript
const str = "Hello World";
```
#### .split()
In order to split a string into a separated array you need to use the .split() method, which is similar to Java. Passing a delimiter to the method will split the string based on that delimiter. Passing a an empty string as the delimiter will split the entire string into individual characters
```JavaScript
const str = "Hello World";
sArray = str.split(" ");   //["Hello", "World"]
sArray = str.split("");    //['H', 'e', 'l', 'l', 'o', 'W', 'o', 'r', 'l', 'd']
```
### References
<sub>

[JavaScript Arrays](https://www.w3schools.com/js/js_arrays.asp)
</sub>


## Conditional Statements and Loops
### _Switch Statement_
The JavaScript switch statement is the same as the Java switch statement.
```JavaScript
switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
```
---
### References
<sub>

[JavaScript Switch Statement](https://www.w3schools.com/js/js_switch.asp)
</sub>

## Extra Notes
### _Style Guide_
Variable and method names should all be camelCase. Suggested to use 2 spaces as the code indentation.
```JavaScript
firstVariable = "Hello";
function getWorld()
{
  return "world";
}
```
---
### References
<sub>

[JavaScript Style Guide](https://www.w3schools.com/js/js_conventions.asp)
</sub>