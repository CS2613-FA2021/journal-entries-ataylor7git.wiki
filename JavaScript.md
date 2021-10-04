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
### _Subtitle_
A description
```JavaScript
CODE
```
---
### References
<sub>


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