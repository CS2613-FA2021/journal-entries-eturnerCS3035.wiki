## Syntax and Semantics

https://docs.racket-lang.org/quick/index.html

https://learnxinyminutes.com/docs/racket/

### Some quick Racket syntax facts

* The types in Racket look very similar to those in Java or Javascript (ie. `4` is an int, `"this"` is a string)

* Racket doesn't use curly braces or semicolons for the start and end of functions/definitions/etc., it uses parentheses

* Indentation does not matter, unlike in Python

* Comments are denoted with a semi-colon

* When writing an arithmetic expression, the operator comes first
```racket
(- 5 4)
; 1

(* 10 2)
; 20
```

* Define a variable or function using `define`

```racket
(define var1 10)

(define (basic-function x)
    (+ x 5))

; function call
(basic-function var1)
; result is 15
```

* True and false are denoted by `#t` and `#f`

* You can write a for loop with conditions by doing the following:

```racket
(for ([i 100]
   #:when (> i 2)
   #:unless (odd? i))
   (printf i))
; prints 4, 6, 8 ...
```

### The problem with Racket syntax

One problem with Racket syntax is that it uses a LOT of parentheses. The amount of parentheses needed can quickly become overwhelming in a complex program, and it's easy to forget how many you need at the end of a line. On the bright side, Racket programs tend to be very concise compared to other languages like Java or Python.

## Data Structures and Libraries

https://beautifulracket.com/explainer/data-structures.html

https://beautifulracket.com/explainer/pairs.html

https://github.com/avelino/awesome-racket

### Pairs

As the name implies, this data structure is good for holding two values. You can declare a pair using `cons` and access the values using `car` and `cdr'. Pairs are immutable.

```racket
(car (cons 42 43)) ; 42
(cdr (cons 42 43)) ; 43
```

### Lists

Lists are immutable lists of values of any type. They hold a list of values and each value is access sequentially. If a list is short enough, values can be randomly accessed efficiently enough. If you need to randomly access a long list, it would be more efficient to make a vector. 

```racket
(define list1 (list 1 2 3))
(define list2 '(1 2 3))
(equal? list1 list2) ; #t
```

### Vectors

Vectors are like lists but they are indexed by location, meaning you can randomly access values without having to look through the whole list sequentially. Vectors can also be mutable, meaning you can change the values after you create it. 

```racket
(define vec (vector 1 2 3))
(vector-ref vec 0) ; 1
```

### Hash tables

Hash tables are like maps in JavaScript. They represent a list of key-value pairs and they are mutable. This data structure is good for certain applications, like making a dictionary, but a vector is a faster choice for a sequential list. 

```racket
(define ht (hash
            2613 "Prog Languages Lab"
            3035 "Building User Interfaces"
            4725 "Intro to AI"))

(hash-ref ht 3035) ; Building User Interfaces
```

### Libraries

Like the other languages we've learned, there are many libraries available for Racket development, including some for game development, GUI development, music creation, machine learning, and more. 

## Supported Paradigms

https://beautifulracket.com/funstacker/

https://en.wikipedia.org/wiki/Racket_(programming_language)

https://www.infoworld.com/article/3613715/what-is-functional-programming-a-practical-guide.html

Racket is said to be a programming-language programming language or a language-oriented programming language, ie. you use Racket to write other programming languages. Language-oriented programming uses different versions of a language to achieve the desired function. For example, racket/gui is a version of the Racket language used to create GUIs. It is a multi-paradigm language; functional, imperative, object-oriented, and more. It may be most known as a functional programming language though.

### Functional Programming

Functional programming strives for pure functions. A pure function returns a result that is dependent only on the input parameters, and has no impact on anything outside the function. For example, a function that mutates elements of a list would not return that same list with different values, it would return a whole new list. Immutability is one of the tenants of functional programming. As I mentioned before, some data structures can be mutable in Racket, so it's not _only_ a functional programming language. Functional programming is especially good for researchers who want to test the true ability of a function without it being affected by external factors because expressions are self-contained.

## Under-the-hood

https://docs.racket-lang.org/inside/im_memoryalloc.html

https://docs.racket-lang.org/reference/compiler.html

https://docs.racket-lang.org/guide/performance.html

https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/racket-java.html

Racket was originally created as a version of Scheme, which is part of the Lisp family of programming languages.

Unlike a pure scripting language, Racket is compiled by default. It does have an interpreter mode if you prefer to use it like a scripting language. DrRacket is a good environment for running the interpreter mode.

Racketeers don't have to worry about allocating and deallocating memory themselves, the Racket garbage collector does it automatically. You can use foreign-function and embedding/extension C code, which allows you to allocate and deallocate memory manually if memory management is a concern. 

In terms of performance, it is not consistently faster or slower compared to other languages. In the [Benchmarks Game](https://benchmarksgame-team.pages.debian.net/benchmarksgame/fastest/racket-java.html) which compares the performance of Java and Racket, it doesn't beat Java in any category. However, when comparing it to Python, it beats Python in most (but not all) categories. So, if your program has a lot of binary trees, it may be wiser to use Racket over Python, but maybe wiser still to use Java over Racket.