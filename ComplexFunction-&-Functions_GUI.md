***
_The Class ComplexFunction is implementing complex_function interface which extends function._
***

**ComplexFunction**

This class represents a complex function of type y = g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions)
 * y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))).
For example if g represents "Plus" and f1 = -1.0x^4 +2.4x^2 +3.1 , f2 = 0.1x^5 -1.2999999999999998x +5.0
then the represetion of this function in this class will be : plus(-1.0x^4 +2.4x^2 +3.1 , 0.1x^5 -1.2999999999999998x +5.0)
this class knows how to make a difference from the left part of the function and the right part of the function and the operation.