## Syntax and Semantics

https://www.tutorialspoint.com/matlab/matlab_syntax.htm

https://www.mathworks.com/help/matlab/ref/function.html

Syntax resembles Java or Javascript with some key differences

* The end of functions, loops, conditionals, etc are marked by keyword `end`

* % denotes a comment

* Matlab is case-sensitive

* Elements of a matrix are extracted by `matrixName(row, col)`

* A colon is used to represent an entire row or column of a matrix

```matlab
A = [1 2 3; 4 5 6];
A(1, :); % entire first row, [1 2 3]
```
* Use curly braces to define a cell array and extract values from those cells

```matlab
A = {'tofu', 'tvp', 'seitan'};
A(1); % returns cell containing 'tofu'
A{1}; % returns 'tofu'
```

* Functions can go in function-only files or at the end of script files

```matlab
z = 1:99;
ave = average(z) % ave = 50

function ave = average(x)
    ave = sum(x(:))/numel(x); 
end
```

## Data Structures and Libraries

https://www.mathworks.com/help/matlab/structures.html

https://www.mathworks.com/help/matlab/matlab_prog/cell-vs-struct-arrays.html

https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html

### Matrices/Arrays

An array/matrix is the most fundamental data type in MATLAB. Arrays/matrices are a collection of several values of the same type.

```matlab
a = [1 2 3 4]; % 1x4 array

a = [1 2 3; 4 5 6; 7 8 9]; % 3x3 matrix
```

### Structures

A structure array is a data type that groups related data using data containers called fields. Each field can contain any type of data. These work much like an object in other languages. You can access fields of a structure by using dot notation. You can turn a cell array into a matrix by using the `cell2mat(cellArray)`

```matlab
dog.name = "Fluffy";
dog.age = 3;
dog.favoriteToys = {'ball', 'rope', 'stuffed bear'};

% dog = struct with fields:
   % name: "Fluffy"
   % age: 3
   % favoriteToys: {'ball'  'rope'  'stuffed bear'}
```

### Cell Arrays

Like structures, cell arrays can also be used to stored multiple kinds of data in one array. Unlike structures, you can't access data fields by name, you have to use indexing. Cell arrays are good for storing things like spreadsheets that have multiple kinds of data. 

```matlab
temperature(1,:) = {'2009-12-31', [45, 49, 0]};
temperature(2,:) = {'2010-04-03', [54, 68, 21]};
temperature(3,:) = {'2010-06-20', [72, 85, 53]};
temperature(4,:) = {'2010-09-15', [63, 81, 56]};
temperature(5,:) = {'2010-12-09', [38, 54, 18]};
```

### Tables

Tables store column-oriented data. They can store multiple kinds of data like a cell array, but all the data in one column must be the same type. This data structure is good for storing data from spreadsheets/text files/etc that is column oriented. 

## Supported Paradigms

https://en.wikipedia.org/wiki/MATLAB

https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html#:~:text=Approaches%20to%20Writing%20MATLAB%20Programs,-Creating%20software%20applications&text=Procedural%20programs%20pass%20data%20to,other%20via%20the%20object's%20interface.

Matlab is a multi-paradigm scripting language. Historically, it leaned towards procedural and functional programming, but newer versions allow for more object-oriented approaches. 

Procedural programming focuses on the steps that must execute to achieve a desired state.

Functional programming strives for pure functions. A pure function returns a result that is dependent only on the input parameters, and has no impact on anything outside the function. 

The MathWorks website explains when you should use object-oriented approaches over procedural or functional programs: "As functions become too large, you can break them into smaller functions and pass data from one to function to another. However, as the number of functions becomes large, designing, and managing the data passed to functions becomes difficult and error prone. At this point, consider moving your MATLAB programming tasks to object-oriented designs."

## Under-the-hood

https://www.mathworks.com/products/compiler.html

https://en.wikipedia.org/wiki/MATLAB

https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html

Matlab was built by professor Cleve Moler as a tool for his students to use, and it was built using Fortran. In the 80s, he and the founder of MathWorks reprogrammed Matlab in C.

Matlab is primarily a scripting language but it can also be compiled using the Matlab Compiler. 

Matlab has dynamic memory allocation. If more space is needed for a structure, the reference to a structure is updated to a spot that is big enough to store it. Matlab also has garbage collection, so programmers don't need to worry about deallocating unused memory.