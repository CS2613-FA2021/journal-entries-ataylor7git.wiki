## Introduction
Layout:
1. Syntax & Semantics
1. Object Oriented Programming
1. Data Structures
1. Conditional Statements & Loops
1. Asynchronicity
1. Paradigms
1. Under The Hood
1. Extra Notes

## Syntax & Semantics
**Similarities to Python:**
* Don't have to declare variable type
* Interpreted language
* Dynamically typed
* Can do Object-Oriented programming

**Similarities to Java:**
* Blocks of code separated by { curly braces }
* Comments declared in identical fashion
```JavaScript
//Single line comment

/*
Multi
line
comment
*/
```
* All statements must end with a semi colon
```JavaScript
var x = 0;
console.log("Output");
```
* Can do Object-Oriented programming
---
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
### _Main_
Much like Python, JavaScript is a script language. This means that There does not need to be a main method in the code. Running a file, will just run through the file from the start to the bottom. This differs from Java since Java is not a scripting language and does require a main method to say what to run.
```JavaScript
```
---
### _Number Formatting_
In order to format numbers, you have to make a formatter object and can do a fair amount of customization.
```JavaScript
const formatter = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
});

formatter.format(cost)
```
---
### References
<sub>

[JavaScript Const](https://www.w3schools.com/js/js_const.asp)

[Why JavaScript Doesn't Need a Main Method](https://stackoverflow.com/questions/9015836/why-doesnt-javascript-need-a-main-function)

[How To Format Numbers as Currency Strings](https://stackoverflow.com/questions/149055/how-to-format-numbers-as-currency-strings)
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
class Test
{
  constructor()
  {}
}
Module.export = Test;
```
```JavaScript
const Test = require("./Test.js");

const t = Test();
```
#### Super
Using the super prefix will allow children to call their parent function very similar to how it works in Java and Python.
```JavaScript
const x = super.inheritedClass();
```
---
### References
<sub>

[JavaScript Classes](https://www.w3schools.com/js/js_classes.asp)

[How Can I Inherit a JS Class From Another JS Class Which are Separate Files?](https://stackoverflow.com/questions/59325349/how-can-i-inherit-a-js-class-from-another-js-class-which-are-separate-files)

[How to Instantiate a JavaScript Class in Another JS File?](https://stackoverflow.com/questions/12812757/how-to-instantiate-a-javascript-class-in-another-js-file)

[How to Call a Parent Method From Child Class in JavaScript?](https://stackoverflow.com/questions/11854958/how-to-call-a-parent-method-from-child-class-in-javascript)
</sub>

## Data Structures
### _Arrays_
To create a new array, use the []. You can populate the array or you can leave it empty.
```JavaScript
let emptyArray = [];
let popArray = ["John", "Dan", "Sarah"];
```
#### Removing Items
Removing items requires the use of .splice() method. It's an interesting way to do it since .splice() can also add elements into the array. For removing, the first parameter is the starting index and the second index is the amount of elements to remove. If you add more parameters of elements you want to add and make the elements you want to remove to 0, you can add elements.
```JavaScript
const array = ['a', 'b', 'c'];
array.splice(1,1);           //['a', 'c']
array.splice(2,0,'d','e');   //['a', 'c', 'd', 'e']
array.splice(2,1,'f','g');   //['a', 'f', 'g', 'd', 'e']
```
#### ForEach
Unlike Java and Python, JavaScript requires a call to the Array prototype in order to do a foreach loop.
```JavaScript
const array = ['a', 'b', 'c'];
array.forEach( element => console.log(element));
```
---
### _Strings_
Creating a String is similar to Java
```JavaScript
const str = "Hello World";
```
#### .split()
In order to split a string into a separated array you need to use the .split() method, which is similar to Java. Passing a delimiter to the method will split the string based on that delimiter. Passing a an empty string as the delimiter will split the entire string into individual characters.
```JavaScript
const str = "Hello World";
sArray = str.split(" ");   //["Hello", "World"]
sArray = str.split("");    //['H', 'e', 'l', 'l', 'o', 'W', 'o', 'r', 'l', 'd']
```
#### Casting
In order to cast a String to a float, int, etc. you must call a parse function specific to that type. This differs from Java and Python since those both just need to put the type before the variable you want to cast.
```JavaScript
const xFloat = parseFloat(x);
const yInt = parseInt(y);
```
---
### References
<sub>

[JavaScript Arrays](https://www.w3schools.com/js/js_arrays.asp)

[For-Each Over an Array in JavaScript](https://stackoverflow.com/questions/9329446/for-each-over-an-array-in-javascript)

[How Can I Remove a Specific Item From an Array?](https://stackoverflow.com/questions/5767325/how-can-i-remove-a-specific-item-from-an-array)

[JavaScript String split()](https://www.w3schools.com/jsref/jsref_split.asp)

[JavaScript parseFloat() Function](https://www.w3schools.com/jsref/jsref_parsefloat.asp#:~:text=The%20parseFloat()%20function%20parses,number%2C%20not%20as%20a%20string.)

[Array.prototype.forEach()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)

[JavaScript String substring()](https://www.w3schools.com/jsref/jsref_substring.asp)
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

## Asynchronicity
### _Async methods_
Declaring a method to be async will allow it to be called asynchronously. This does not create another thread and it still works on the original single thread it was called on. Awaiting a Promise will wait for all promises to be done and then anything in a subsequent .then will run once all promises finish.
```JavaScript
async function calcSumAsync(matrixIn){
	let sums = 0;
	await Promise.all(matrixIn.map(async (row) => {
		let sum = 0;
		row.forEach(col => 
			sum += col
		)
		sums += sum;
		
	  })).then(console.log(sums));

}
```
---
### References
<sub>

[Using async/await With a forEach Loop](https://stackoverflow.com/questions/37576685/using-async-await-with-a-foreach-loop)

[Why is my Asynchronous Function Returning Promise { <pending> } Instead of a Value?](https://stackoverflow.com/questions/38884522/why-is-my-asynchronous-function-returning-promise-pending-instead-of-a-val)
</sub>

## Paradigms
### _Object-Oriented Programming_
JavaScript supports object oriented programming. Defining classes/Objects are very similar to how one would do it in Java and Python (More similar to Java) with defining a name and at least defining a constructor so that the object can be made.
```JavaScript
//JavaScript
class Test
{
    constructor(nameIn)
    {
        this.name = nameIn;
    }
}
```
```Java
//Java
public class Test
{
    private String name;
    public Test(String nameIn)
    {
        name = nameIn;
    }
}
```
```Python
//Python
class Test:
    def __init__(self, name):
        self.name = name
```
---
### _Functional Programming_
JavaScript also supports Functional Programming which is possible in Python but not in Java. this uses functions instead of Objects to get the job done. 
```JavaScript
//Example
function multiply(a, b)
{
   return a * b;
}
```
---
### References
<sub>

[Paradigms In JavaScript](https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31#:~:text=Javascript%20is%20a%20multi%2Dparadigm,%2C%20procedural%2C%20and%20prototypal%20programming.)
</sub>

## Under The Hood
### _Interpreted Language_
<p>
JavaScript is an interpreted language like Python, meaning that it is interpreted at runtime within your browser unlike Java that has to be compiled beforehand in order to run the program.
</p>

---
### _Weakly Typed_
JavaScript is a weakly typed programming language, meaning that the programmer does not have to define what type a variable will be. The language figures out what type the variable will be at runtime.
```JavaScript
var x = 0;
let y = 0;
const z = 0;

int a = 0; //ERROR

```
---
### References
<sub>

[Is Javascript Compiled or an Interpreted Language?](https://stackoverflow.com/questions/9623813/is-javascript-compiled-or-an-interpreted-language)

[A Weakly Typed Language Means That JavaScript Is Smart](https://www.oreilly.com/library/view/javascript-design/0735711674/0735711674_ch02lev1sec3.html)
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
### _Time_
There are multiple ways to get the time in JavaScript but the easiest is to call console.time(). console.time() takes an input of some string and will need to have console.timeEnd() with the same parameter in order to stop timing. Automatically outputs a time with a name of parameter.
```JavaScript
let start = console.time('someMethod');
    
someMethod(input);
    
let end = console.timeEnd('someMethod');
// => someMethod: 4.352ms
```
---
### _Unit Testing_
Very similar to how Python unit testing works
```JavaScript
test("Does a thing", () => {
    expect(method(input)).toBe(expectedResult);
});
```
---
### References
<sub>

[JavaScript Style Guide](https://www.w3schools.com/js/js_conventions.asp)

[How to Measure Time Taken By a Function to Execute](https://stackoverflow.com/questions/313893/how-to-measure-time-taken-by-a-function-to-execute)

[XMLHttpRequest Module Not Defined/Found](https://stackoverflow.com/questions/32604460/xmlhttprequest-module-not-defined-found)

[How to Start Unit Testing Your JavaScript Code](https://www.freecodecamp.org/news/how-to-start-unit-testing-javascript/)
</sub>