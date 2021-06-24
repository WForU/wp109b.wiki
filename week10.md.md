<h1>JavaScript Variables<h/1>
<p>There are 3 ways to declare a JavaScript variable:

    Using var
    Using let
    Using const
<p>~Variables
<p>Variables are containers for storing data (values).

In this example, x, y, and z, are variables, declared with the var keyword:
<p>Example
<p>var x = 5;
<p>var y = 6;
<p>var z = x + y
<p>From the example above, you can expect:

    x stores the value 5
    y stores the value 6
    z stores the value 11

<h1>JavaScript Identifiers<h/1>
<p>All JavaScript variables must be identified with unique names.

These unique names are called identifiers.

Identifiers can be short names (like x and y) or more descriptive names (age, sum, totalVolume).

The general rules for constructing names for variables (unique identifiers) are:

    Names can contain letters, digits, underscores, and dollar signs.
    Names must begin with a letter
    Names can also begin with $ and _ (but we will not use it in this tutorial)
    Names are case sensitive (y and Y are different variables)
    Reserved words (like JavaScript keywords) cannot be used as names

<h1>JavaScript Const<h/1>
<p>Variables defined with const cannot be Redeclared.

Variables defined with const cannot be Reassigned.

Variables defined with const have Block Scope.

<p>~Constant Object and Arrays
<p>The keyword const is a little misleading.

It does not define a constant value. It defines a constant reference to a value.

Because of this you can NOT:

    Reassign a constant value
    Reassign a constant array
    Reassign a constant object

    But you CAN:
    Change a constant array
    Change a constant object

