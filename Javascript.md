## Syntax and Semantics

https://eloquentjavascript.net/01_values.html

The types in JS look very similar to those in Java


Unlike Python, Javascript boolean values are lowercase

`true || false`


https://eloquentjavascript.net/02_program_structure.html

-JS uses both semicolons and curly braces, like Java

-Declare a variable by using the keyword `let`

-Indentation does not matter in terms of code execution, unlike Python

-If/Else blocks look the same as in Java

### Inheritance Example

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance


Parent function

`function Person(first, last, age, gender, interests) {`
  
  `this.name = {`
   
     `first,`
    
     `last`
  
  `.};`
  
  `. this.age = age;`
 
  `this.gender = gender;`

  `this.interests = interests;`

`};`


Child function

`function Teacher(first, last, age, gender, interests, subject) {`

  `Person.call(this, first, last, age, gender, interests);`

  `this.subject = subject;`

`}`


https://eloquentjavascript.net/06_object.html

JavaScript provides a binary operator called instanceof.
`console.log(`
  `new SymmetricMatrix(2) instanceof SymmetricMatrix);`
`// true`


All methods for this object are defined on the constructor's prototype

Example:


Person.prototype.greeting = function() {
  // method here
};

## Data Structures and Libraries

## Supported Paradigms

## Under-the-hood
