***
_This class represents a Polynom which composed from collection of Monoms_
***

**Polynom class**

This class represents a simple "Polynom" of shape  p(x)=a{n}x^{n}+a{n-1}x^{n-1}+...+a{1}x+a{0} , where a is a real number and n is an integer ,(asummed a none negative).

init a Polynom from a String as following:
* We are not support in Polynoms that contains � ( ) { } [ ] < > * / "(2x^2-4)*(-1.2x-7.1)", "(3-3.4x+1)*((3.1x-1.2)-(3X^2-3.1))"
* For example "5x^5-4x^4-3.0x^3+2", "x", "3+1.4X^3-34x" are polynoms that we support.

function that returns f(x) - the value of the polynom in a giving point
* Adds two polynoms (one is given as argument).
* Adds two monoms (one is given as argument).
* Substract two polynoms (one is given as argument).
* Multiply two polynoms (one is given as argument).
* provide a String representation of this polynom.
