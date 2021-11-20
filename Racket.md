## Introduction
Layout:
1. Syntax & Semantics
1. Paradigms
1. Data Structures and Libraries
1. Under The Hood
1. Extra References

## Syntax & Semantics
The syntax of racket is quite dissimilar to any of the other programming languages we have seen in this class. Unlike the other languages, Racket is based completely around the use of parentheses, (). For defining functions and variables, you have to use the keyword "define".
```Racket
;Define a variable x with a value of 0
(define x 0)

;Define a function called multiply-by-2 with an input of x
(define multiply-by-2 x
   (* x 2)
 )
```
In order to perform arithmetic, you have to essentially call a function with two parameters.
```Racket
;1 + 1
(+ 1 1)

;2 - 1
(- 2 1)

;3 * 4
(* 3 4)

;4 / 2
(/ 4 2)
```
For comments, you can use a semicolon in order to do a single line comment or #| and |# to make a block comment.
```Racket
;Single line comment

#|
Multi
Line
Comment
|#
```
Racket is the most dissimilar of all the languages we have seen so far. There is essentially nothing in common for the syntax between Racket and Java, Python, or JavaScript.
---
### References
<sub>

[Modules](https://docs.racket-lang.org/guide/module-require.html)

</sub>

## Paradigms
Racket is very reliant on functional programming, consisting of a collection of functions in order to perform tasks. Recursion is a very important part in functional programming because it avoids the mutation of values. Racket focuses a lot on recursion since it is mainly functional programming.

Racket also includes some object oriented programming. OOP is available but is used much less frequently. 

Racket is described as a language oriented programming language. LOP is about using different language in order to achieve different functions. Some base racket languages are "racket" and "slideshow". There are also languages to help with GUIs such as "racket/gui".
```Racket
#lang racket
```
```Racket
#lang slideshow
```
Racket also supports other paradigms such as:
* Concurrent
* Constraints
* Logic
* Distributed
* Metaprogramming
* Imperative
* Reflection
* Dataflow

| Language    | Functional  |Concurrent  |Object Oriented  |Imperative  |Reflection  |Metaprogramming  |Generic     |
| ----------- | ----------- |----------- |-----------      |----------- |----------- |-----------      |----------- |
| Racket      | Yes         |Yes         |Yes              |Yes         |Yes         |Yes              |No          |
| JavaScript  | Yes         |No          |Yes              |Yes         |Yes         |No               |No          |
| Python      | No          |No          |Yes              |Yes         |Yes         |Yes              |Yes         |
| Java        | Yes         |Yes         |Yes              |Yes         |Yes         |No               |Yes         |
---
### References
<sub>

[Recursion](https://beautifulracket.com/explainer/recursion.html#:~:text=Recursion%20is%20a%20favored%20technique,variable%20product%20on%20each%20pass.)

[What is Language-Oriented Programming?](https://searchsoftwarequality.techtarget.com/definition/language-oriented-programming-LOP)

</sub>

## Data Structures & Libraries
In racket, the list is essentially equivalent to the average dynamic array in most languages. 
```Racket
(define tList '( 1 2 3))
tList
;'(1 2 3)
```
Filtering a list will return a list with all the elements that return true to a function.
```Racket
(define (is-divisible-by-3 x)
  (cond [(= (remainder x 3) 0) #t]
      [else #f])
  )

(filter is-divisible-by-3 '(1 2 3 4 5 6))
;'(3 6)
```
Mapping a list will return a list with all the elements after they have gone through a calculation of a certain function.
```Racket
(define (multiply-by-3-add-1 x)
  (define a (* x 3))
  (+ 1 a)
  )

(map multiply-by-3-add-1 '(1 2 3 4 5 6))
;'(3 5 7 9 11 13)
```
Libraries included with Racket include xml. This helps parse XML files so that you can get information from them.
```Racket
(require xml)
(require xml/path)
```
---
### References
<sub>

[How to Append a Procedure Argument to Your List - Racket](https://stackoverflow.com/questions/60731885/how-to-append-a-procedure-argument-to-your-list-racket)

[Lists, Iteration, and Recursion](https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html)

[Strings](https://docs.racket-lang.org/reference/strings.html)

[Turn String Into Number](https://stackoverflow.com/questions/8956789/turn-string-into-number-in-racket)

</sub>

## Under The Hood
<p>

Racket is a multi-paradigm programming language based upon Scheme and Lisp.
</p>


---
### References
<sub>

[Racket (Programming Language)](https://en.wikipedia.org/wiki/Racket_(programming_language))

[Racket](https://racket-lang.org/)

</sub>

## Extra References

<sub>

[Scheme/Racket filter/map multiple arguments](https://stackoverflow.com/questions/32728131/scheme-racket-filter-map-multiple-arguments)

[remove*](https://docs.racket-lang.org/reference/pairs.html)

[Racket Intersect Two Lists](https://stackoverflow.com/questions/28550377/racket-intersect-two-lists/28750451)

[apply](https://docs.racket-lang.org/reference/procedures.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._apply%29%29)

[sort](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Flist..rkt%29._sort%29%29)

[filled-rectangle](https://docs.racket-lang.org/pict/Basic_Pict_Constructors.html#%28def._%28%28lib._pict%2Fmain..rkt%29._filled-rectangle%29%29)

[exact-floor](https://stackoverflow.com/questions/35381053/how-to-convert-real-to-exact-integer-in-racket)

[XML](https://docs.racket-lang.org/xml/index.html)

</sub>