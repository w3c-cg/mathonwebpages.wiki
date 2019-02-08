As per minutes to the TF meeting on 2018-08-28, the TF wants to gather examples of ambiguous notation.

> although a definition cannot be false it may be improper; and the impropriety may arise either from its inducing ambiguity or from its offending against received principles.
> 
> \- Charles Babbage in <cite>[The Edinburgh Encyclopedia, Vol. 14, 1832](https://books.google.co.uk/books?id=kQ8bAQAAMAAJ&pg=PA527&lpg=PA527&dq=%22although+a+definition+cannot+be+false+it+may+be+improper%22&source=bl&ots=sUZWWIK67O&sig=MbfxfgGf2LrMYLEgg340SjW8t-Y&hl=en&sa=X&ved=2ahUKEwjx1pK0hqHdAhWCW8AKHfDDCR8Q6AEwAHoECAAQAQ#v=onepage&q=%22although%20a%20definition%20cannot%20be%20false%20it%20may%20be%20improper%22&f=false)</cite>

## Fraction-like notations

Fraction-like notation look similar to a vertically stacked fraction notation. They are usually created in equation authoring systems using constructs based off of fraction. A typical example is MathML's `mfrac` element and TeX's `\over`, although tables might be used for stacking the elements in some of the notations shown.

### Fraction
Example: ![x + y over 2](https://latex.codecogs.com/gif.latex?\frac{x+y}{2})

The numerator and denominator can be any expression and can nest.

Note: fractions might be spoken in many different ways, particularly for numeric fractions such as ![one half](https://latex.codecogs.com/gif.latex?\frac{1}{2}). Another special case is rates, such as ![kilometers per second](https://latex.codecogs.com/gif.latex?\frac{\rm{km}}{\rm{s}}) ("kilometers per second").

### Continued fraction

Example:  ![continued fraction a_0 + fraction with numerator 1 and denominator a_1 + fraction ... till a_n in denominator](https://wikimedia.org/api/rest_v1/media/math/render/svg/247535cef4b9b94eabeb16908cf72436cd01d0c9)

Technically, this is very similar to the meaning for a fraction but the diagonal ellipsis is what makes it technically not a regular fraction.

There are a number of alternative notations as well.


### Binomial coefficient
Example: ![binomial coef image of n choose k](https://latex.codecogs.com/gif.latex?\binom{n}{k})

The top and bottom can be any expression and can nest, but nesting is very rare. Typically, they are relatively simple expressions.

These typically are generated as either a fraction with a zero-width fraction line enclosed in parens that stretch or as a 2x1 table/ 2 column vector (enclosed in parens that stretch)

Note that it appears that Euler denoted coefficients of a binomial with parenthesis and a fraction line, cf. [Babbage in The Edinburgh Encyclopedia, Vol. 14](https://books.google.de/books?id=xlJXAAAAYAAJ&pg=PA527&q=binomial&f=false#v=snippet&q=binomial&f=false), i.e., like the Legendre Symbol.

### Legendre symbol
Example: ![legengdre symbol a over p -- fraction notation enclosed in parens](https://wikimedia.org/api/rest_v1/media/math/render/svg/c05e22ae34d0c7c2f60d3a02839b42a60b4ba28c)

The denominator should be a prime, which means typically it is either a prime integer or a variable (possibly subscripted) that represents a prime. Potentially, it could be an expression, but that would be very rare.

Note that because the Legendre symbol is an expression, it can be raised to a power as shown in the Jacobi symbol example below.

### Jacobi symbol
Example: ![Jacobi symbol a over n defined in terms of Legendre symbols factorization of n](https://wikimedia.org/api/rest_v1/media/math/render/svg/c1e48012fdbbf29bbfee8086963aca393764e1b7)

The example includes Legendre symbols on the right, which represents the prime factorization of _n_. Hence, knowing which is the Jacobi symbol and which is the Legendre symbol requires knowing with a number is prime and/or with a symbol represents a prime.

### Derivative
Examples:
* ![dx by dy](https://latex.codecogs.com/gif.latex?\frac{d{y}}{d{x}}), 
* ![d squared x by d y squared equals d by dy of d y by d x](https://wikimedia.org/api/rest_v1/media/math/render/svg/7282b638a49e7b5c53740dcbbc36a7e89128ba95),
* ![partial y by partial x](https://latex.codecogs.com/gif.latex?\frac{\partial{y}}{\partial{x}}), 
* ![i+j+k th partial with respect to x to the i, y to the j, z to the k followed by other notations for the same partial derivative](https://wikimedia.org/api/rest_v1/media/math/render/svg/99b9c3b030fa8e121ae3044b84871b529a052b3a)

Total and partial derivatives can be written in several different notations. The Leibniz notation uses the fraction notation shown above. The function/variable being differentiated can be in the numerator or can appear after the fraction (second example). Higher order derivatives use superscripts on the 'd'/'∂' and on the variables of differentiation (second and fourth examples).

Because the differential _d_ operator can be confused with a variable named _d_, the Unicode value U+2146 (ⅆ) might be used instead of _d_.

### 2-Dimensional vector notation

Example: ![2 by 1 column vector](https://latex.codecogs.com/gif.latex?\begin{pmatrix}&space;x\\\\&space;y&space;\end{pmatrix})

2 row vectors/2x1 matrices may use parens or brackets to surround the fraction like notation. As noted above, with parens, these are identical notation to the binomial notation.

### Logical deduction

Example: ![inference rule for A and B](https://wikimedia.org/api/rest_v1/media/math/render/svg/7433e4ee6d79116779ad25b401ccfc82ca7337aa)

More examples and an explanation of this notation: [Wikipedia](https://en.wikipedia.org/wiki/Natural_deduction)

## Roots vs radical sign

Authors usually do not differentiate between square roots, generic roots and the radical sign. Usually, they will use notation for square roots, e.g., check the notation used near "radical sign" at https://en.wikipedia.org/wiki/Nth_root.

## Implicit operations

Equational content often omits implict operations which are supposed to be derived from the context. While Unicode provides such tools as invisible times or invisible function operation, these are often missing in real life content.

* multiplication
  * e.g., ab + c vs id + c
* function application
  * e.g., (f+g)(x) vs (f+g)(h)
* mixed fractions
  * 4(1/2), 4+1/2 vs 4·(1/2)

## Variables

Even when dealing with variables some ambiguities exist:

* Measure units can be easily confused by variables. km is kilometer or "k times m"
* φ is the letter "phi" or the constant "Euler phi"
* Multiple letter variables: _velocity_ is "velocity" or "v times e times t times o ..." This issue appears both in poorly written LaTeX or MathML.

## Decimal numbers

* 4,5 decimal point in French, Spanish and other Romanic cultures.
* 4E10 scientific notation

## Precedence

* `sin x^2` it is not well defined whether it is `sin(x^2)` or `(sin x)^2`
* `sin^{-1} x` is not well defined. It usually means `asin(x)` (arcsine, the inverse function) and is frequently confused with `(sin x)^{-1}` (the inverse of the value, cf. the reciprocal function  cosecant usually denoted by `csc x`).
* a∧b∨c it is not clear the order precedence. Usually ∧ has precedence over ∨, but not always.
* Typically bracketing operators/fences have distinct open/close symbols, but `|` is an exception. That leads to ambiguities like `|a|b|c|` - is this `(|a|) b (|c|)` or `|a (|b|) c|`?
* `|` also has issues with bra-ket notation: `<ϕ|Ψ>`, `<ϕ|`, `|Ψ>` in that `|` need to be a separator or fence.

## Multiplication
* ab
* a*b
* a x b
* a(b)
* a &bull; b

## less / greater signs and relationships

Various fields will interpret less and greater relationships differently. Some examples:

* ≪ and ≫ commonly means much-less/greater-than but it can also refer to big-O notation [cf. this asciimath discussion](https://github.com/asciimath/asciimathml/issues/96).
* related: programming code re-purposes (combinations of) less/greater signs which can lead to confusion, cf. https://en.wikipedia.org/wiki/Less-than_sign, https://en.wikipedia.org/wiki/Greater-than_sign
  * yet different: there are fonts (e.g., [fira code](https://github.com/tonsky/FiraCode)) that include "programming ligatures" which replace e.g. `=>` with a glyph for a suitable arrow.

## numbers, in particular decimial markers

Decimal markers vary greatly across the world, cf. https://en.wikipedia.org/wiki/Decimal_separator#Examples_of_use. Voicing numbers with decimal markers requires the context  (i.e., 10 million one hundred and seventeen).

In some cases, it is not desired that AT users receive a simplified voicing of a number (e.g., in testing situations when learning number systems).

## custom characters / glyphs

Equation layout can include custom characters that do not have a corresponding Unicode point; they can be represented as PUA codepoints in a custom font (cf. Wiley Chemistry fonts, St Mary Rd fonts), as an image (e.g., knots cf mglyph examples in MathML) or as a layout "hack" (e.g., `\raise{2pt}{\rlap{\scriptstyle\nabla}}\nabla` to create a faux blackboard bold nabla [found in a published paper]).

Such characters have no obvious meaning.

## vertical bars

Equation layout will often use vertical bars to denote a variety of concepts. 

* absolute value 
* norm 
* determinant
* calculation of definite integrals
* BraKet notation

Pairs of vertical bars are predominantly used to describe absolute values as well as generalized concepts such as magnitude, distance and norms.


Commonly used heuristics will often be used on pairs of vertical bars. While these cases often work individually they quicky fail when combining them, e.g., see this equation from the [Wikipedia entry for the Determinant](https://en.wikipedia.org/wiki/Determinant):

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/5b2e40d390e1d26039aabee44c7d1d86c8755232)

where heuristics usually guess the left-hand side of the equation to be an absolute value whereas the middle part is guessed to be a determinant.


## Literature

* [A history of mathematical notations, Florian Cajori](http://read.somethingorotherwhatever.com/entry/CajoriNotations)
* [The Edinburgh Encyclopedia, Vol. 14](https://books.google.de/books?id=xlJXAAAAYAAJ&pg=PA527&q=binomial&f=false#v=snippet&q=binomial&f=false)