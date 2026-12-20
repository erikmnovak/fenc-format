# Matrices and constant diagrams

[Grammar](diagram.ebnf) · [Core](../fenc.md) · [Diamond example](../../examples/plane/diamond.fenc)

## 1. Spaces and covers

After `diagram matrices` write `dimensions` with a list of nonnegative integers in target declaration order. For numbered vertices use increasing index, including the [cell numbers](../classifiers/cuts.md#2-cell-indices) of `target cells`. A dimension $d$ gives $k^d$ in its standard ordered basis. Repeat an entry with a positive multiplicity, as in `dimensions 1 2*3`. Parentheses allow continuation. Write `dimensions ()` for the empty target only.

A strict pair $a<b$ is a **cover** when no label lies strictly between them. Compute covers in the target order, after closing the relation generators. An edge listed in `relations` need not be a cover.

Write `maps` and the number of map blocks. For each cover with both dimensions positive give exactly one block in any order. Start it with `map a b` from the lower label to the upper label, then give a matrix. Require a block even for the zero map between positive dimensions. Omit a cover with a zero space at either end since its map is forced. Any block for an omitted cover, a noncover, an identity or an incomparable pair is invalid.

Thus `maps 0` in [interval.fenc](../../examples/basic/interval.fenc) says that no cover matrix needs writing. The middle label still has its identity.

## 2. Matrix entries

For `map a b` with dimensions $n$ at $a$ and $m$ at $b$, supply $m$ rows and $n$ columns. Act on column vectors from the left. Use the [file field](../fenc.md#names-and-fields) and these forms, shared with [Fringe](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/fringe.md#matrices).

| Record | Data |
| --- | --- |
| `matrix dense` | Exactly $m$ further records of $n$ scalars each, one per row |
| `matrix sparse` *s* | Exactly $s$ further records of row index, column index and nonzero coefficient. Unlisted entries are zero |
| `matrix identity` | Require $m=n$. No further records |
| `matrix diagonal` | Exactly $\min(m,n)$ scalars, in order on one or more further lines. Other entries are zero |
| `matrix constant` *c* | Fill all entries with $c$. No further records |

Sparse indices start at 1 and must lie in bounds. Require distinct positions and nonzero values after reduction in the field. The order of triples does not matter. Each block ends as soon as its prescribed entries have been read.

## 3. Composition

Use the identity at each label, including the unique map on $k^0$. For $a<b$, choose a chain of covers. Along $a\to b\to c$ the composite is $N_{bc}N_{ab}$. A path through a zero space gives the zero map of the required shape.

All paths between the same endpoints must give the same matrix. To check this on a finite diagram, fix a start label and visit its successors in a topological order. Assign the start its identity. For each subsequent vertex multiply the matrix on each incoming cover from a reachable predecessor by the matrix already found for that predecessor. Require all candidate products to agree. Repeating at every start checks all paths by induction on their length. [Two longer paths](../../guide/paths.md#why-diamonds-alone-do-not-suffice) can disagree even when there are no diamonds of covers.

## 4. Constant diagrams

`diagram constant` *d* gives $k^d$ at every label and the identity on every comparison, for a nonnegative integer $d$. There are no further records. This differs from `matrix constant 1`, which fills **one** matrix with ones. The [large grid](../../examples/large/grid.fenc) has a constant diagram of dimension 1.
