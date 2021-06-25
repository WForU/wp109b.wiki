<h1>JavaScript Classes<h/1>
<p>~The Constructor Method
<p>The constructor method is a special method:

<p>-It has to have the exact name "constructor"
<p>-It is executed automatically when a new object is created
<p>-It is used to initialize object properties

If you do not define a constructor method, JavaScript will add an empty constructor method. 

<p>Class Methods
<p>Class methods are created with the same syntax as object methods.

Use the keyword class to create a class.

Always add a constructor() method.

Then add any number of methods.

<p>~JavaScript Mistakes
<p>Accidentally Using the Assignment Operator

JavaScript programs may generate unexpected results if a programmer accidentally uses an assignment operator (=), instead of a comparison operator (==) in an if statement. 

<h1>Confusing Addition & Concatenation<h/1>
<p>Addition is about adding numbers.

Concatenation is about adding strings.

In JavaScript both operations use the same + operator.

<p>~Misunderstanding Floats 
<p>All numbers in JavaScript are stored as 64-bits Floating point numbers (Floats).

All programming languages, including JavaScript, have difficulties with precise floating point values:
<p>Example
<p> let x = 0.1;
<p>let y = 0.2;
<p>let z = x + y            // the result in z will not be 0.3 

<h1>JavaScript Performance<h/1>
<p>~Reduce Activity in Loops
<p>Loops are often used in programming.

Each statement in a loop, including the for statement, is executed for each iteration of the loop.

Statements or assignments that can be placed outside the loop will make the loop run faster. 

<p>~Reduce DOM Access
<p>Accessing the HTML DOM is very slow, compared to other JavaScript statements.

<p>~Reduce DOM Size
<p>Keep the number of elements in the HTML DOM small.

This will always improve page loading, and speed up rendering (page display), especially on smaller devices.

Every attempt to search the DOM (like getElementsByTagName) will benefit from a smaller DOM.

<p>~Delay JavaScript Loading
<p>Putting your scripts at the bottom of the page body lets the browser load the page first.

While a script is downloading, the browser will not start any other downloads. In addition all parsing and rendering activity might be blocked.
<p>An alternative is to use defer="true" in the script tag. The defer attribute specifies that the script should be executed after the page has finished parsing, but it only works for external scripts.