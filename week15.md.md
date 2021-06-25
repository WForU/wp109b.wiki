<h/1>JavaScript Number and Methods<h/1>
<p>Primitive values (like 3.14 or 2014), cannot have properties and methods (because they are not objects).

But with JavaScript, methods and properties are also available to primitive values, because JavaScript treats primitive values as objects when executing methods and properties.

<p>~The toString() Method
<p>The toString() method returns a number as a string.

All number methods can be used on any type of numbers (literals, variables, or expressions):
<p>Example
<p> let x = 123;
<p>x.toString();            // returns 123 from variable x
<p>(123).toString();        // returns 123 from literal 123
<p>(100 + 23).toString();   // returns 123 from expression 100 + 23 

<p>~The toExponential() Method
<p>toExponential() returns a string, with a number rounded and written using exponential notation.

A parameter defines the number of characters behind the decimal point:
<p>Example
<p> let x = 9.656;
<p>x.toExponential(2);     // returns 9.66e+0
<p>x.toExponential(4);     // returns 9.6560e+0
<p>x.toExponential(6);     // returns 9.656000e+0 

<p>~The toFixed() Method
<p>toFixed() returns a string, with the number written with a specified number of decimals:
<p>Example
<p>let x = 9.656;
<p>x.toFixed(0);           // returns 10
<p>x.toFixed(2);           // returns 9.66
<p>x.toFixed(4);           // returns 9.6560
<p>x.toFixed(6);           // returns 9.656000

<p>~The toPrecision() Method
<p>toPrecision() returns a string, with a number written with a specified length:
<p>Example
<p>let x = 9.656;
<p>x.toPrecision();        // returns 9.656
<p>x.toPrecision(2);       // returns 9.7
<p>x.toPrecision(4);       // returns 9.656
<p>x.toPrecision(6);       // returns 9.65600

<p>~The valueOf() Method
<p>valueOf() returns a number as a number.
<p>Example
<p> let x = 123;
<p>x.valueOf();            // returns 123 from variable x
<p>(123).valueOf();        // returns 123 from literal 123
<p>(100 + 23).valueOf();   // returns 123 from expression 100 + 23 