## Syntax and Semantics

https://docs.racket-lang.org/quick/index.html
The hyphen in the name hc-append is just a part of the identifier; it’s not hc minus append. The function name starts with h because it combines pictures horizontally, and the next letter is c because the pictures are centered vertically.

Define a circle

```
(define c (circle 10))
```


; semi colon starts a comment


A function definition uses define, just like our shape definitions, but with an open parenthesis before the function name, and names for the function arguments before the matching close parenthesis:

```
(define (square n)
  ; A semi-colon starts a line comment.
  ; The expression below is the function body.
  (filled-rectangle n n))
```

if we call this function with >(square 10) it draws a 10x10 filled square

A define form for a function is really a shorthand for a simple define using lambda as the value. For example, the series definition could be written as

```
(define series
  (lambda (mk)
    (hc-append 4 (mk 5) (mk 10) (mk 20))))
```

Most Racketeers prefer to use the shorthand function form with define instead of expanding to lambda.

## Data Structures and Libraries

## Supported Paradigms

## Under-the-hood
