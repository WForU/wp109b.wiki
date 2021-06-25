<h1>JavaScript Type Conversion<h/1>

<p>~Converting Strings to Numbers
<p>The global method Number() can convert strings to numbers.

Strings containing numbers (like "3.14") convert to numbers (like 3.14).

Empty strings convert to 0.

Anything else converts to NaN (Not a Number).

<p>~Converting Numbers to Strings
<p>The global method String() can convert numbers to strings.

It can be used on any type of numbers, literals, variables, or expressions:
<p>Example
<p>String(x)         // returns a string from a number variable x
<p>String(123)       // returns a string from a number literal 123
<p>String(100 + 23)  // returns a string from a number from an expression 

<h1>JavaScript Use Strict<h/1>
<p>"use strict"; Defines that JavaScript code should be executed in "strict mode".
<p>The "use strict" directive was new in ECMAScript version 5.

It is not a statement, but a literal expression, ignored by earlier versions of JavaScript.

The purpose of "use strict" is to indicate that the code should be executed in "strict mode".

With strict mode, you can not, for example, use undeclared variables.

<p>Strict mode is declared by adding "use strict"; to the beginning of a script or a function.

Declared at the beginning of a script, it has global scope (all code in the script will execute in strict mode):
<p>Example
<p>"use strict";
x = 3.14;       // This will cause an error because x is not declared

<p>~The "use strict"; Syntax
<p>The syntax, for declaring strict mode, was designed to be compatible with older versions of JavaScript.

Compiling a numeric literal (4 + 5;) or a string literal ("John Doe";) in a JavaScript program has no side effects. It simply compiles to a non existing variable and dies.

So "use strict"; only matters to new compilers that "understand" the meaning of it.

<p>~Why Strict Mode?
<p>Strict mode makes it easier to write "secure" JavaScript.

Strict mode changes previously accepted "bad syntax" into real errors.

As an example, in normal JavaScript, mistyping a variable name creates a new global variable. In strict mode, this will throw an error, making it impossible to accidentally create a global variable.

In normal JavaScript, a developer will not receive any error feedback assigning values to non-writable properties.

In strict mode, any assignment to a non-writable property, a getter-only property, a non-existing property, a non-existing variable, or a non-existing object, will throw an error.