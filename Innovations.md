- New Modulus enum, which enables all of the existing functions to still work (by replacing an integer by a Modulus instance every time a modulus is used), while expanding the functionality for GF(2^k) fields.

- Field arithmetic (especially cmul), by using Algorithm 1 in [[http://www.sandeepkumar.org/my/papers/2006_ActaApplMath_EfficientSoftFiniteF.pdf](http://www.sandeepkumar.org/my/papers/2006_ActaApplMath_EfficientSoftFiniteF.pdf)].
Line 3 & 4 are switched because we think that is a mistake in the algorithm, and our code works as expected.

- New algorithm to reduce a polynomial in a field GF(2<sup>k</sup>) with irreducible polynomial p<sub>k</sub>, for any k & p<sub>k</sub>.

- Created benchmarks with TCP connections and overhead reports