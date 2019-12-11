**Monom class**
This class represents a simple "Monom" of shape a*x^b, where a is a real number and a is an integer (summed a none negative),
The class implements function and support simple operations as: construction, value at x, derivative, add and multiply.

**Polynom class**
This class represents a simple "Polynom" of shape  p(x)=a_{n}x^{n}+a_{n-1}x^{n-1}+...+a_{1}x+a_{0},where a is a real number and a is an integer   , where a is a real number and a is an integer (summed a none negative),
init a Polynom from a String such as:
* We are not support in Polynoms that contains � ( ) { } [ ] < > * / "(2x^2-4)*(-1.2x-7.1)", "(3-3.4x+1)*((3.1x-1.2)-(3X^2-3.1))" isn't support 
* For example "5x^5-4x^4-3.0x^3+2", "x", "3+1.4X^3-34x" are polynoms that we ae su'
function that returns f(x) - the value of the polynom in a giving point
Adds two polynoms (one is given as argument).
Adds two monoms (one is given as argument).
Substract two polynoms (one is given as argument).
Multiply two polynoms (one is given as argument).
provide a String representation of this polynom.
