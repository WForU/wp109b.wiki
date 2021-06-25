<h1>JavaScript String Methods<h/1>
<p>~String Methods and Properties
<p>Primitive values, like "John Doe", cannot have properties or methods (because they are not objects).

But with JavaScript, methods and properties are also available to primitive values, because JavaScript treats primitive values as objects when executing methods and properties.

<p>~Extracting String Parts
<p>There are 3 methods for extracting a part of a string:
<p>slice(start, end)
<p>substring(start, end)
<p>substr(start, length)

<p>~The slice() Method
<p>slice() extracts a part of a string and returns the extracted part in a new string.

The method takes 2 parameters: the start position, and the end position (end not included).
<p>Example
<p> let str = "Apple, Banana, Kiwi";
str.slice(7, 13)     // Returns Banana 

<p>~The substring() Method
<p>substring() is similar to slice().

The difference is that substring() cannot accept negative indexes.
<p>Example
<p> let str = "Apple, Banana, Kiwi";
substring(7, 13)    // Returns Banana 

<p>~The substr() Method
<p>substr() is similar to slice().

The difference is that the second parameter specifies the length of the extracted part.
<p>Example
<p> let str = "Apple, Banana, Kiwi";
str.substr(7, 6)    // Returns Banana 