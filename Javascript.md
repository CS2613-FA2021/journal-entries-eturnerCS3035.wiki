## Syntax and Semantics

https://eloquentjavascript.net/01_values.html

https://eloquentjavascript.net/02_program_structure.html

https://eloquentjavascript.net/06_object.html

### Some quick syntax facts

* The types in JS look very similar to those in Java

* JS uses both semicolons and curly braces, like Java

* Declare a variable by using the keyword `let`, `var`, or `const`

* Indentation does not matter in terms of code execution, unlike Python

* If/Else blocks look the same as in Java

* JavaScript provides a binary operator called `instanceof`
```javascript
console.log(new SymmetricMatrix(2) instanceof SymmetricMatrix); // true
```
* Comments are denoted with //comment here or /* comment here */

* Arrays are declared using square brackets and comma separated values. There are many methods built into JavaScript to help manipulate them easily!
```javascript
var fruit = ["Banana", "Apple", "Pear"];
```

### Inheritance

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Inheritance

JavaScript is not a class-based object-oriented language but it still has ways of using object oriented programming

#### Parent function

```javascript
class Person(first, last, age, gender, interests) {
  this.name = {
    first,
    last
  };
  this.age = age;
  this.gender = gender;
  this.interests = interests;
};
```

#### Child function

```javascript
class Teacher(first, last, age, gender, interests, subject) extends Person{
  Person.call(this, first, last, age, gender, interests);
  this.subject = subject;
}
```

In order to import a class into another file, the keyword `export` is needed. For example:
```javascript
export class Teacher(...) {
  // code goes here
}
```

Then you'll can import that class into the file of your choice. If the file is located in the same folder as your class to be imported, you can write the file path as './YourClassFile.js'. If it is located elsewhere, you'll need to give your file path more details as to where to find the class to be imported.

```javascript
import Teacher from './Teacher.js'
```

## Data Structures and Libraries

https://adrianmejia.com/data-structures-time-complexity-for-beginners-arrays-hashmaps-linked-lists-stacks-queues-tutorial/

https://www.30secondsofcode.org/articles/s/js-native-data-structures

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map

https://www.smashingmagazine.com/2011/05/10-oddities-and-secrets-about-javascript/

#### Some data facts about JS

* An Array with no values == false

```javascript
alert(new Array() == false); //true
```

* Functions can be passed as arguments to other functions just like a variable. While this is not unique to JavaScript, it is uncommon to see in languages like Java and Python.

* There is no dedicated type to represent integers in JavaScript. All numbers are represented as Number objects.

* While other languages usually represent an uninitialized value with “null”, JavaScript has both “undefined” and “null”

* Speaking of null, null is actually an object in JS

```javascript
alert(typeof null) //alerts object
```

I've already written about arrays a little bit and they work very similarly in JS as they do in Java. Some other JS data structures include:

#### Sets

Sets are a linear data structure, like arrays, but for storing _unique_ values. When adding a new value to a Set, it checks whether that value already exists in the set first.

```javascript
const nums = new Set([1, 2, 3]);

nums.add(4);
nums.add(1); //will not add, 1 already exists in Set
nums.add(5);
nums.add(4); //will not add, 4 already exists in Set

nums.size; // 5
nums.has(4); // true
```

#### Maps 

Maps are a data structure that stores key-value pairs. Each key is unique, and keys can be of any type. They can even be functions!
```javascript
const map1 = new Map();

map1.set('a', 1);
map1.set('b', 2);
map1.set('c', 3);

console.log(map1.get('a'));
// expected output: 1
```

Javascript also supports linked lists, queues, stacks, hashmaps, and more.

As for libraries, Javascript has tons. One very popular library right now is React, which was created by Facebook. React is a library of UI components like widgets, modals and buttons that make web development clean and easy. Many web development companies have adopted React into their frontend applications in recent years.

## Supported Paradigms

https://ageek.dev/js-paradigms

https://www.freecodecamp.org/news/how-javascript-implements-oop/

https://academind.com/tutorials/functional-vs-oop-vs-procedural

Javascript is know as a multi-paradigm language. It is very rare to see a language that is 100% one paradigm. Javascript has 3 main paradigms:

#### Object Oriented

Most object oriented languages are class based. JS is not class based, it is prototype-based language. According to Mozilla's documentation: _"A prototype-based language has the notion of a prototypical object, an object used as a template from which to get the initial properties for a new object."_ Here is a great example from FreeCodeCamp:

```javascript
let names = {
    fname: "Dillion",
    lname: "Megida"
}
console.log(names.fname);
console.log(names.hasOwnProperty("mname"));
```
names does not have any functions, so how can we call .hasOwnProperty() on it? .hasOwnProperty comes from the Object prototype. All objects have access to the Object's prototype. They do not possess these properties, but are granted access to them from the prototype.

I already gave an example of inheritance in the syntax section of this journal.

#### Functional

The star of functional programming is, of course, functions. Pure functions will always return the same output regardless of the number of times the function is called. Functions are first-class objects in JS, which means it can appear in an expression, be assigned to a variable, be used as an argument and be returned by a function call. 

#### Procedural 

With procedural programming, it's all about writing procedures. You don't need classes in JS, you can just write each function, function call, variable declaration, etc in the order that you want them to execute. 

## Under-the-hood

https://computer.howstuffworks.com/javascript.htm

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management

https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop

https://blog.sessionstack.com/how-javascript-works-event-loop-and-the-rise-of-async-programming-5-ways-to-better-coding-with-2f077c4438b5

Javascript is a scripting language (the name gives it away)! Specifically, it's a client-side scripting language, meaning it runs in a browser. 

Memory management in Javascript is automatic, unlike C where it is done manually. When an object is created, the space to store that object is allocated. When it is no longer used, the garbage collector frees that memory. You can not directly access memory. This is common in high-level languages.

Javascript is most commonly used alongside HTML to add scripts to webpages. It is used for frontend development. It is quite common at tech companies to have a Javascript frontend and then a backend written in a different language like Java or C#. Both the frontend and backend work together to create a webpage. 

Javascript has a call stack that put each subtask on it in order of being called. Javascript also has an event loop, which is responsible for executing the code, collecting and processing events, and executing queued sub-tasks. This can keep your program running smoothly even if some tasks take longer than others. JS supports callback functions. For example, if you make a fetch request, and it takes a while to execute, the JS engine can suspend execution and wait for the function to _call back_ when it gets the data needed. The event loop basically monitors the call stack and callback queue, if the call stack is empty it will push a subtask from the callback queue on it, which is called a tick. 