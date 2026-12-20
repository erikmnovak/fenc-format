# Integer lattice

[Source grammar](source.ebnf) · [Core](../fenc.md) · [Lattice example](../../examples/basic/lattice.fenc)

Write `fenc lattice` on one line, the [field](../fenc.md#names-and-fields), then `parameters` with a nonempty list of distinct names. The list may be [parenthesized](../fenc.md#lines-and-lists).

```text
fenc lattice
field Fp 3
parameters z
```

With $d$ names the source is all of $\mathbb Z^d$ in parameter order. Compare grades coordinatewise, including negative coordinates. Use [cuts](../classifiers/cuts.md) or, in dimension two, a [planar classifier](../classifiers/planar.md). Every threshold, range start and range step must be an integer token.

On the integer line, `axis z >= -1 > 2` gives the three sets $z\le -2$, $-1\le z\le 2$ and $z\ge 3$. The two tests `> 2` and `>= 3` are identical on this domain. Using both in one axis would leave an empty cell and is invalid.

Use [`fenc product`](product.md) to restrict a coordinate to an interval, reverse its order or include real parameters.
