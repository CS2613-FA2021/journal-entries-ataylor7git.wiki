Thank you, Connor
## Introduction
Layout:
1. Syntax & Semantics
1. Paradigms
1. Data Structures and Libraries
1. Under The Hood
1. Extra References

## Syntax & Semantics
Unlike all of the other languages we have seen, MATLAB, uses % as the comment character.
```Matlab
%This line is a comment
```
Unlike Racket, and JavaScript, MATLAB does not use curly braces {} to denote a block of code for conditional statements or loops. MATLAB does not use any sort of bracket or brace to denote blocks sort of like Python, but unlike Python, MATLAB does not use tabs or whitespace to denote them either. MATLAB uses the word 'end' at the end of the conditional or loop block.
```Matlab
for i = 1:5
    %do something
end

if(x < 4)
    %do something
end
```
Like Python, MATLAB does not need a semicolon (;) at the end of every line. A semicolon is only needed when constructing arrays, suppressing output from a MATLAB command or to seperate commands on a single line.
```Matlab
disp(x) %this works fine
```
Unlike all other languages we have looked at, MATLAB indexing starts with 1 instead of 0.
```Matlab
a(0) %Will not work
a(1) %Gets the first index
```
---
### References
<sub>

[Matrices and Arrays](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)

</sub>

## Paradigms

Through the use of external Toolbox's, MATLAB also supports other paradigms such as:
* Concurrent
* Constraints
* Distributed

| Language    | Functional  |Concurrent  |Object Oriented  |Imperative  |Reflection  |Metaprogramming  |Dataflow     |Generic     |Visual     |
| ----------- | ----------- |----------- |-----------      |----------- |----------- |-----------      |-----------  |----------- |-----------|
| MATLAB      | No          |No          |Yes              |No          |Yes         |Yes              |Yes          |Yes         |Yes        |
| Racket      | Yes         |Yes         |Yes              |Yes         |Yes         |Yes              |Yes          |No          |No         |
| JavaScript  | Yes         |No          |Yes              |Yes         |Yes         |No               |No           |No          |No         |
| Python      | No          |No          |Yes              |Yes         |Yes         |Yes              |No           |Yes         |No         |
| Java        | Yes         |Yes         |Yes              |Yes         |Yes         |No               |No           |Yes         |No         |
---
### References
<sub>

[Comparison of multi-paradigm programming languages](https://en.wikipedia.org/wiki/Comparison_of_multi-paradigm_programming_languages)

</sub>

## Data Structures & Libraries

In MATLAB, every data structure is just an array/matrix.

### Array
The array, which is also known as a 1D matrix, is a list of like data. Unlike other languages, MATLAB arrays are filled by using square brackets and without the use of commas.
```Matlab
a = [1 2 3 4]
```
### Matrix
The matrix is a 2D array. Making a matrix is the same as making an array except semicolons are used to differentiate the different rows.
```Matlab
a = [1 2 3; 4 5 6]
% 1 2 3
% 4 5 6
```
### Cell Array
Cell array is a datatype indexed with cells. These cells do not have to be of the same type.
```Matlab
c = {42, "abcd"}
c{1} %Gets 42
c{2} %Gets "abcd"
```
### Table
Tables store column-oriented or tabular data. Information can be read in from a file directly into a table.
```Matlab
LastName = ["Sanchez";"Johnson";"Zhang";"Diaz";"Brown"];
Age = [38;43;38;40;49];
Smoker = [true;false;true;false;true];
Height = [71;69;64;67;64];
Weight = [176;163;131;133;119];
BloodPressure = [124 93; 109 77; 125 83; 117 75; 122 80];

patients = table(LastName,Age,Smoker,Height,Weight,BloodPressure)

%    LastName     Age    Smoker    Height    Weight    BloodPressure
%    _________    ___    ______    ______    ______    _____________

%    "Sanchez"    38     true        71       176       124     93  
%    "Johnson"    43     false       69       163       109     77  
%    "Zhang"      38     true        64       131       125     83  
%    "Diaz"       40     false       67       133       117     75  
%    "Brown"      49     true        64       119       122     80 
```
### Structure
Structure is a data structure that groups data together. The data does not have to be the same type. The data within the structure can be accessed using dot notation.
```Matlab
person.name = "Alex Taylor"
person.age = 21
person.faculty = "CS"

disp(person.name) % "Alex Taylor"
```

### Add-ons
MATLAB provides many add-ons, known as Toolboxes, that can add functionality such as curve fitting, deep learning, parallel computing and more.

---
### References
<sub>

[Cell Arrays](https://www.mathworks.com/help/matlab/cell-arrays.html?searchHighlight=array&s_tid=srchtitle_array_4)

[Matrices and Arrays](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)

[Table](https://www.mathworks.com/help/matlab/ref/table.html?searchHighlight=table&s_tid=srchtitle_table_1)

[Create Tables and Assign Data to Them](https://www.mathworks.com/help/matlab/matlab_prog/create-a-table.html)

[Structures](https://www.mathworks.com/help/matlab/structures.html?searchHighlight=structure&s_tid=srchtitle_structure_1)

[Toolboxes](https://www.mathworks.com/support/search.html?q=toolbox&page=1)

[Delete Element From Vector](https://www.mathworks.com/matlabcentral/answers/48938-delete-element-from-vector)

[Access Data in Tables](https://www.mathworks.com/help/matlab/matlab_prog/access-data-in-a-table.html)

[Add Single Element to Array](https://www.mathworks.com/matlabcentral/answers/283821-add-single-element-to-array-or-vector)

[Elegant Way to Extract Part of a Structure as an Array](https://www.mathworks.com/matlabcentral/answers/7155-elegant-way-to-extract-part-of-a-structure-as-an-array)

</sub>

## Under The Hood

As discussed earlier, MATLAB is a matrix-based language, meaning all the data in MATLAB are made of matrices.

Originally, the language was simply an interactive matrix calculator which would explain why MATLAB is essentially just a dynamic calculator.

MATLAB was originally, built off of Fortran, but was later rebuilt in C/C++ for enhanced speed.

MATLAB is a scripting language so it is compile at run time but MATLAB also has a separate compiler available to compile a program beforehand much like Java.

MATLAB is a weakly/loosely typed language as well as being dynamically typed. This means that you do not have to declare what type the variable will be, the language figures that out at runtime.

When assigning data to a variable, MATLAB will allocate a contiguous block of memory and stores the array data in the block. Adding data to an array will cause MATLAB to find another block of memory that is now big enough for the newly expanded array. This can take up some time especially if you are continuously expanding an array but preallocating memory will avoid that problem since MATLAB will not have to find a new memory block. Alternatively when removing data from an array, MATLAB will simply compact the memory block in the original location.

When passing variables into a function it will initially pass the variable as a reference. MATLAB will then make a copy of it if the variable is modified in any way. This is different than Java or python that pass solely by reference, or JavaScript that passes by value.

---
### References
<sub>

[What is MATLAB?](https://www.mathworks.com/discovery/what-is-matlab.html)

[MATLAB](https://en.wikipedia.org/wiki/MATLAB)

[On What Programming Language  is MATLAB Built](https://www.quora.com/On-what-programming-language-is-MATLAB-built)

[Compiler](https://www.mathworks.com/help/compiler/)

[MATLAB Programming](https://cvw.cac.cornell.edu/matlab/tips#:~:text=MATLAB%20is%20a%20loosely%20or,of%20the%20variables%20you%20use.)

[Memory Allocation](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html)

</sub>

## Extra References
<sub>

[How To Import csv File in MATLAB](https://www.mathworks.com/matlabcentral/answers/72545-how-to-import-csv-file-in-matlab)

[Length of Largest Array Dimension](https://www.mathworks.com/help/matlab/ref/length.html#:~:text=L%20%3D%20length(%20X%20)%20returns,an%20empty%20array%20is%20zero.)

[height](https://www.mathworks.com/help/matlab/ref/height.html)

[Preallocation](https://www.mathworks.com/help/matlab/matlab_prog/preallocating-arrays.html)

[strcmp](https://www.mathworks.com/help/matlab/ref/strcmp.html)

[scatter](https://www.mathworks.com/help/matlab/ref/scatter.html)

[Curve Fitting MATLAB](https://www.educba.com/curve-fitting-matlab/)

[2-D Line Plot](https://www.mathworks.com/help/matlab/ref/plot.html?searchHighlight=plot&s_tid=srchtitle_plot_1#btzitot_sep_mw_3a76f056-2882-44d7-8e73-c695c0c54ca8)

[Set union of Two Arrays](https://www.mathworks.com/help/matlab/ref/double.union.html)

[Figure](https://www.mathworks.com/help/matlab/ref/figure.html)

[hold](https://www.mathworks.com/help/matlab/ref/hold.html)

[Add Title and Axis Labels to Chart](https://www.mathworks.com/help/matlab/creating_plots/add-title-axis-labels-and-legend-to-graph.html)

[Get Y values from Curve Fitting Tool](https://www.mathworks.com/matlabcentral/answers/34561-get-y-values-from-curve-fitting-tool)

[Polynomial Curve Fitting](https://www.mathworks.com/help/curvefit/polynomial-curve-fitting.html)

[Convert Strings to Double](https://www.mathworks.com/help/matlab/ref/str2double.html#:~:text=X%20%3D%20str2double(%20str%20)%20converts,X%20is%20a%20numeric%20scalar.)

[split](https://www.mathworks.com/help/matlab/ref/split.html)

[string](https://www.mathworks.com/help/matlab/ref/string.html)

[feof](https://www.mathworks.com/help/matlab/ref/feof.html)

[fscanf](https://www.mathworks.com/help/matlab/ref/fscanf.html#:~:text=Use%20fopen%20to%20open%20the,by%20calling%20fclose(fileID)%20.&text=A%20%3D%20fscanf(%20fileID%20%2C%20formatSpec%20%2C%20sizeA%20)%20reads%20file,after%20the%20last%20value%20read.)

[rand](https://www.mathworks.com/help/matlab/ref/rand.html)

[Convert double to int](https://www.mathworks.com/matlabcentral/answers/230683-how-can-i-convert-a-variable-whose-value-is-double-to-integer-or-to-float)

[Find n Minimum Values in an Array?](https://www.mathworks.com/matlabcentral/answers/203652-find-n-minimum-values-in-an-array)

</sub>