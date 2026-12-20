# Radius and density

[File format manual](../FORMAT.md#source-and-field) · [Products of intervals](../spec/domains/product.md) · [Complete file](../examples/product/radius.fenc)

Suppose we connect two points when their distance is at most a chosen radius, and keep only points whose density is at least a chosen threshold. Increasing the radius allows more edges. Lowering the density threshold admits more points. Both changes enlarge the graph.

Write $r$ for the radius and $d$ for the density threshold. Suppose $r$ can be any nonnegative real number and $d$ any integer from 0 through 100. The comparisons we want are

```math
(r,d)\le_Q(r',d')\quad\Longleftrightarrow\quad r\le r'\ \text{and}\ d\ge d'.
```

Here is [an encoding](../examples/product/radius.fenc) on this source. Its two cuts give four cells.

```text
fenc product
field Fp 2
parameter radius real [0,inf)
parameter density integer [0,100] descending

target cells
classifier cuts
axis radius >= root[2](-2,0,1)
axis density <= 50

diagram matrices
dimensions 0 1 1 2
maps 2
map 2 4
matrix dense
  1
  0
map 3 4
matrix dense
  0
  1
```

## Where do the labels change?

The token `root[2](-2,0,1)` selects the second real root of $-2+t^2$, namely $\sqrt{2}$. For instance, two points at $(0,0)$ and $(1,1)$ are exactly that far apart. The test `>=` includes the radius at which the edge first appears. The density test `<= 50` includes 50 in the second cell on that axis.

Number the cells with the last parameter changing fastest. Each entry below gives a label and the dimension of its space.

| Radius | Density 51 through 100 | Density 0 through 50 |
| --- | --- | --- |
| $0\le r<\sqrt{2}$ | Label 1, dimension 0 | Label 2, dimension 1 |
| $r\ge\sqrt{2}$ | Label 3, dimension 1 | Label 4, dimension 2 |

The grade $(1,75)$ has a zero space. At $(-1,75)$ there is no grade in the source, so the file gives no space there. The same holds for a density threshold of $101$ or $99/2$.

## Which map do we use?

From $(1,50)$ to $(\sqrt{2},50)$ the radius increases and the density threshold stays fixed. Read `map 2 4`. It sends $1$ to $(1,0)$ over the field with two elements. Starting instead at $(\sqrt{2},75)$ and decreasing the threshold to 50 uses `map 3 4`, which sends $1$ to $(0,1)$.

There is no map from $(1,50)$ to $(\sqrt{2},75)$. The radius increases, but so does the density threshold. Even two grades in the same cell can be incomparable. For example, $(2,25)$ and $(3,50)$ both have label 4, yet neither precedes the other. Check the source comparison before looking up the target map.
