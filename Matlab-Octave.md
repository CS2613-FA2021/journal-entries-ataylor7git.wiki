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
In MATLAB, every data structure is just a matrix. For instance, an array is just a 1D matrix
```Matlab

```
### Matrix
### Array
### Cell Array
Cell array is a datatype indexed with cells. These cells do not have to be of the same type.
```Matlab
c = {42, "abcd"}
c{1} %
```
### Table
### Structure
---
### References
<sub>

[Cell Arrays](https://www.mathworks.com/help/matlab/cell-arrays.html?searchHighlight=array&s_tid=srchtitle_array_4)


</sub>

## Under The Hood

---
### References
<sub>


</sub>

## Extra Notes
---
### References
<sub>

[How To Import csv File in MATLAB](https://www.mathworks.com/matlabcentral/answers/72545-how-to-import-csv-file-in-matlab)

[Access Data in Tables](https://www.mathworks.com/help/matlab/matlab_prog/access-data-in-a-table.html)

[Length of Largest Array Dimension](https://www.mathworks.com/help/matlab/ref/length.html#:~:text=L%20%3D%20length(%20X%20)%20returns,an%20empty%20array%20is%20zero.)

[height](https://www.mathworks.com/help/matlab/ref/height.html)

[Add Single Element to Array](https://www.mathworks.com/matlabcentral/answers/283821-add-single-element-to-array-or-vector)

[Preallocation](https://www.mathworks.com/help/matlab/matlab_prog/preallocating-arrays.html)

[strcmp](https://www.mathworks.com/help/matlab/ref/strcmp.html)

[scatter](https://www.mathworks.com/help/matlab/ref/scatter.html)

[Curve Fitting MATLAB](https://www.educba.com/curve-fitting-matlab/)

[2-D Line Plot](https://www.mathworks.com/help/matlab/ref/plot.html?searchHighlight=plot&s_tid=srchtitle_plot_1#btzitot_sep_mw_3a76f056-2882-44d7-8e73-c695c0c54ca8)

[Set union of Two Arrays](https://www.mathworks.com/help/matlab/ref/double.union.html)

[Figure](https://www.mathworks.com/help/matlab/ref/figure.html)

[Elegant Way to Extract Part of a Structure as an Array](https://www.mathworks.com/matlabcentral/answers/7155-elegant-way-to-extract-part-of-a-structure-as-an-array)

[hold](https://www.mathworks.com/help/matlab/ref/hold.html)

[Add Title and Axis Labels to Chart](https://www.mathworks.com/help/matlab/creating_plots/add-title-axis-labels-and-legend-to-graph.html)

[Get Y values from Curve Fitting Tool](https://www.mathworks.com/matlabcentral/answers/34561-get-y-values-from-curve-fitting-tool)

[Polynomial Curve Fitting](https://www.mathworks.com/help/curvefit/polynomial-curve-fitting.html)

[Convert Strings to Double](https://www.mathworks.com/help/matlab/ref/str2double.html#:~:text=X%20%3D%20str2double(%20str%20)%20converts,X%20is%20a%20numeric%20scalar.)

[split](https://www.mathworks.com/help/matlab/ref/split.html)

[string](https://www.mathworks.com/help/matlab/ref/string.html)

[feof](https://www.mathworks.com/help/matlab/ref/feof.html)

[fscanf](https://www.mathworks.com/help/matlab/ref/fscanf.html#:~:text=Use%20fopen%20to%20open%20the,by%20calling%20fclose(fileID)%20.&text=A%20%3D%20fscanf(%20fileID%20%2C%20formatSpec%20%2C%20sizeA%20)%20reads%20file,after%20the%20last%20value%20read.)

[Delete Element From Vector](https://www.mathworks.com/matlabcentral/answers/48938-delete-element-from-vector)

[rand](https://www.mathworks.com/help/matlab/ref/rand.html)

[Convert double to int](https://www.mathworks.com/matlabcentral/answers/230683-how-can-i-convert-a-variable-whose-value-is-double-to-integer-or-to-float)

[Find n Minimum Values in an Array?](https://www.mathworks.com/matlabcentral/answers/203652-find-n-minimum-values-in-an-array)

</sub>