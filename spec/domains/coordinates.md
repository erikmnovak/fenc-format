# Exact coordinates

[Number grammar](../fenc.ebnf) · [Intervals](product.md) · [Axis tests](../classifiers/cuts.md) · [Example](../../examples/product/roots.fenc)

For a real parameter, write finite interval endpoints, cut thresholds, range starts and range steps as [rationals](../fenc.md#names-and-fields) or roots of integer polynomials. These constants are exactly the real algebraic numbers. The rule applies to `fenc` and `fenc product`. The parameter itself still ranges over every real number in its interval.

## Specifying a root

The token `root[2](-2,0,1)` denotes $\sqrt{2}$. The three integers are the coefficients of $-2+0t+t^2$ in order of increasing degree. Its two real roots are $-\sqrt{2}$ and $\sqrt{2}$, so index 2 selects the positive root.

In general, write `root[i](c0,c1,...,cd)` without whitespace. The coefficients are signed integers. Require $d\ge 1$ and $c_d\ne 0$. List the **distinct real roots** of

```math
c_0+c_1t+\cdots+c_dt^d
```

in increasing numerical order, starting at 1. The positive index `i` must select a root in that list. Ignore multiplicities and nonreal roots. The polynomial need not be irreducible. Its root order is independent of the direction of the parameter.

For example, `root[2](4,0,-4,0,1)` selects the same number as `root[2](-2,0,1)` since the first polynomial is $(t^2-2)^2$. Index 3 would be invalid.

## Comparing values

Use exact values for order and equality, including equality between two roots of different polynomials or between a root and a rational. For example, `root[1](-1,2)` equals `1/2`. In [roots.fenc](../../examples/product/roots.fenc), two tests at $\sqrt{2}$ isolate that point. The next threshold is a rational strictly greater than $\sqrt{2}$. Rounding the two thresholds to the same value would erase a cell.

On integer parameters use integer tokens throughout, even if a root or fraction has an integer value. Root tokens occur only in real coordinate data. The [coefficient field](../fenc.md#names-and-fields) and the [polynomial case language](../classifiers/regions.md) retain their own number rules.
