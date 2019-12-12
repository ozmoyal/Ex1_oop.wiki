***
_The Class ComplexFunction is implementing complex_function interface which extends function_
***

**ComplexFunction**

ComplexFunction can contain:
* **Operation**
* **function left**
* **function right**

This class represents a complex function of type f(x) = g(f1(x) , f2(x)) , where both (f1, f2) are functions (or ComplexFunction )

 x is real number and g is one of the following operations: plus, mul, div, max, min, comp , none.

For example if g represents "Plus" and f1 = (-1.0x^4 +2.4x^2 +3.1) , f2 = (0.1x^5 -1.2999999999999998x +5.0)
then the represetion of this function in this class will be : plus(-1.0x^4 +2.4x^2 +3.1 , 0.1x^5 -1.2999999999999998x +5.0)

**Constructors**
***

**ComplexFunction(Operation op,function left,function right)** - Receiving a ENUM Operation, function left and function right, if the operation is not NONE, both left and right should not be NULL, if its NONE, right can be NULL. left can never be NULL.

**ComplexFunction(String op,function left,function right)** - Receiving a String as the Operation can have any and only of the following operations : "plus","mul" , "div", "max", "min", "comp", "none" . if the operation is not NONE, both left and right should not be NULL, if its NONE, right can be NULL. left can never be NULL.

**ComplexFunction(function left)** - receiving only function left,which mean sets the Operation to None.
Other methods that can be used in the ComplexFunction object

**Methods** 
***

* **f(double x)** - returns the Y value of ComplexFunction with the given X.
* **initFromString(String s)** - returns a function created from the given String.
* **function copy()** - returns a function that is a deep copy of the current ComplexFunction.
* **plus(function f1)**- setting the current Complex function as the left function,setting f1 as the right function and setting the Operation as Plus.
* **mul(function f1)** - setting the current Complex function as the left function,setting f1 as the right function and setting the Operation as Times.
* **div(function f1)** - setting the current Complex function as the left function,setting f1 as the right function and setting the Operation as Divid.
* **max(function f1)** - setting the current Complex function as the left function,setting f1 as the right function and setting the Operation as Max.
* **min(function f1)** - setting the current Complex function as the left function,setting f1 as the right function and setting the Operation as Min.
* **comp(function f1)** - setting the current Complex function as the left function,setting f1 as the right function and setting the Operation as Comp.
* **left()** - returns the left function.
* **right()** - returns the right function.
* **getOp()** - returns the Operation.
* **toString()** - returns the String value that represent the current ComplexFunction.
* **equals(Object other)** - returns a boolean value if the current Polynom is equal logically to the Other object,must be a Function.