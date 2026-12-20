# Real grades

[Source grammar](source.ebnf) · [Core](../fenc.md) · [Interval example](../../examples/basic/interval.fenc)

Write `fenc` alone, the [field](../fenc.md#names-and-fields), then `parameters` with a nonempty list of distinct names. The list may be [parenthesized](../fenc.md#lines-and-lists). For example,

```text
fenc
field Fp 5
parameters x y
```

With $d$ names the source is all of $\mathbb R^d$ in parameter order. Compare points coordinatewise. Thus $(1,0)$ and $(0,1)$ are incomparable. The coefficient field above has five elements, while both parameters range over the reals.

Use [cuts](../classifiers/cuts.md) for a rectangular subdivision or [regions](../classifiers/regions.md) for polynomial tests. In dimension two the [planar classifiers](../classifiers/planar.md) can share a grid with a quotient diagram. Axis thresholds can be [rational or algebraic](coordinates.md). Every classifier must include the boundary points and the unbounded parts of the domain.

Use [`fenc product`](product.md) to restrict a coordinate to an interval, reverse its order or include integer parameters.
