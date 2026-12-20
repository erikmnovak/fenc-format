# Products of intervals

[Source grammar](source.ebnf) · [Exact coordinates](coordinates.md) · [Cuts and cells](../classifiers/cuts.md) · [Worked example](../../guide/grades.md)

Write `fenc product`, the [field](../fenc.md#names-and-fields) and one `parameter` record per coordinate. For example, the source in [radius.fenc](../../examples/product/radius.fenc) has a nonnegative real radius and an integer density from 0 through 100. Moving forward in the source order can increase the radius and decrease the density.

```text
fenc product
field Fp 2
parameter radius real [0,inf)
parameter density integer [0,100] descending
```

## 1. Parameters and intervals

Give at least one parameter. Each record gives a distinct [name](../fenc.md#names-and-fields), the type `real` or `integer`, an optional interval and an optional direction. The order of the records is the order of the coordinates in a grade. Omitting the interval gives the whole real or integer line. Omitting the direction gives `ascending`.

Write the interval in **numerical order**, even for `descending`. Use one token with a comma between the endpoints. Square brackets include the endpoint and round brackets exclude it. The only infinite bounds are `-inf` on the left and `inf` on the right. Both must be open.

| Declaration | Permitted values |
| --- | --- |
| `parameter x real` | All real numbers |
| `parameter t real (0,4] descending` | Real numbers $0<t\le 4$ |
| `parameter k integer (-inf,5] descending` | Integers $k\le 5$ |
| `parameter n integer (0,3]` | 1, 2 and 3 |
| `parameter r real [0,root[2](-2,0,1))` | Real numbers $0\le r<\sqrt{2}$ |

Use [exact coordinates](coordinates.md) for finite bounds on real parameters. On integer parameters use integer tokens and intersect the interval with the integers. Each factor must be nonempty. For example, `[2,2]` gives one value, while `(1,2)` on an integer parameter gives none. Use [`fenc finite`](finite.md) for the empty source.

## 2. Grades and comparisons

A grade is a tuple with one value in each declared factor. For $x\le_Q y$, require $x_i\le y_i$ on every ascending parameter and $x_i\ge y_i$ on every descending parameter. The direction changes only the comparison. Write bounds, tests and queries in the original coordinates.

In the example, $(1,75)\le_Q(2,50)$. The points $(1,50)$ and $(2,75)$ are incomparable. The pair $(-1,50)$ lies outside the source. The file assigns it no label or space. The classifier must be total on the declared product, including every endpoint that belongs to it.

## 3. Classifiers

Use [cuts](../classifiers/cuts.md) on any product. With exactly two parameters, [joins and collapse](../classifiers/planar.md) can use the same axes, even when one parameter is real and the other is integer. Use [regions](../classifiers/regions.md) only when every parameter is real. Check each predicate on the declared product and use its order for comparisons.

The short forms [`fenc`](real.md) and [`fenc lattice`](lattice.md) describe products of entire ascending real lines and entire ascending integer lines respectively. For a product of finite integer intervals the grades are still tuples. The `table` and `identity` classifiers require a source declared with `fenc finite`.
