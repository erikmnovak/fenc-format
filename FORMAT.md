# The Fenc file format

A `.fenc` file gives a finite encoding of a persistence module. Read four parts in order. The **source** gives the grades and field. The **target** gives a finite poset of labels. The **classifier** assigns a label to each grade. The **diagram** gives the vector spaces and maps on the target.

[Conventions](#file-conventions) · [Source](#source-and-field) · [Target](#target) · [Classifier](#classifier) · [Diagram](#diagram) · [Large files](#large-posets) · [Validity](#validity-and-evaluation) · [Specifications and grammars](spec/README.md)

## A complete file

In [bridge.fenc](examples/finite/bridge.fenc) the source has two disjoint chains. The assignment sends `p q r s` to `a b b c` in that order.

```text
fenc finite
field Q
vertices p q r s
relations 2
  p q
  r s

target
vertices a b c
relations generated

classifier table
labels a b b c

diagram matrices
dimensions 1 1 1
maps 2
map a b
matrix constant 2
map b c
matrix constant 3
```

The comparison `p < q` gives `a < b` and `r < s` gives `b < c`. Transitivity gives `a < c`. Its matrix is the product $[3][2]=[6]$. There is no source comparison between `p` and `s`.

![The two source chains give successive arrows of the target chain. The composite multiplies by six.](diagrams/bridge.svg)

## File conventions

- Use UTF-8 and LF or CRLF. A `#` begins a comment. Ignore blank lines and indentation. Use spaces or tabs between fields. Names and keywords are case sensitive.
- Give one record per line. A list such as `labels (a b b c)` can continue on further lines while the parentheses are open. Use spaces between items. Counts delimit blocks. The file ends with the diagram.
- Start indices at 1. In label lists `2..5` expands to `2 3 4 5` and `a*3` to `a a a`. In dimension lists `2*3` gives three spaces of dimension two. An empty list is `()`.
- Write integers in decimal digits and fractions with a positive denominator, as in `-2/3`. Real coordinates also admit [algebraic roots](spec/domains/coordinates.md). Use integer coefficients over a prime field. See [names, numbers and comments](spec/fenc.md#lines-and-lists).

## Source and field

| First line | Original grades | After the field |
| --- | --- | --- |
| `fenc` | All real tuples, ascending on every axis | `parameters` and one or more distinct names |
| `fenc lattice` | All integer tuples, ascending on every axis | `parameters` and one or more distinct names |
| [`fenc product`](spec/domains/product.md) | A product of real or integer intervals | One `parameter` record per coordinate |
| `fenc finite` | Vertices of a finite poset | `vertices` and `relations` as below |

The second line is `field Q` for rational coefficients or `field Fp` followed by a prime for coefficients modulo that prime. The field does not change the grade coordinates.

### Intervals and directions

Use `fenc product` to restrict a coordinate, mix types or change the direction of comparison. For each parameter give a distinct name, `real` or `integer`, an optional interval and an optional direction. The defaults are the whole line of that type and `ascending`.

```text
fenc product
field Fp 2
parameter radius real [0,inf)
parameter density integer [0,100] descending
```

Write bounds in numerical order, with no spaces. Use brackets to include an endpoint and parentheses to exclude it. Infinite bounds, written `-inf` and `inf`, must be open. Each interval must contain a value of the declared type. In a tuple, follow declaration order. Compare coordinates by $\le$ for `ascending` and $\ge$ for `descending`. Here $(1,75)$ precedes $(2,50)$. A point outside the declared intervals has no label. See [radius and density](guide/grades.md).

### Exact coordinates

For real bounds, thresholds, range starts and steps, use rationals or [indexed roots](spec/domains/coordinates.md). In `root[2](-2,0,1)` the coefficients in increasing degree give $t^2-2$. Number the distinct real roots in increasing numerical order from 1. The second is $\sqrt{2}$. On integer parameters use integer tokens for all four quantities.

## Target

For an explicit list of labels, write `target` alone. Give `vertices` followed by distinct names or a count. For example, `vertices 6` declares the labels 1 through 6. Declaration order determines list positions. The following record specifies which labels are comparable.

| Record | Meaning |
| --- | --- |
| `relations 0` | Discrete order |
| `relations 2` | Two generator records follow. Each pair `a b` asserts `a < b`. |
| `relations chain` | Numbered vertices in increasing order |
| `relations grid 2 3` | Six numbered vertices in a product of chains. The last index varies fastest. |
| `relations generated` | Least order making the classifier monotone. Available only on the target. |

For numbered vertices a generator record may also be `chain 1..3` or `pairs 1..3 4..6`. These give successive steps within a span or pair corresponding indices across two spans. Take reflexive and transitive closure. Reject cycles among distinct vertices. See [finite orders](spec/target.md).

Three shorter forms supply both vertices and order. They take no `vertices` or `relations` records.

| Target record | Classifier | Labels |
| --- | --- | --- |
| `target source` | `identity` | The finite source vertices |
| `target cells` | `cuts` without a label list | All cells in grid order |
| `target image` | `joins` or `collapse` | Pairs of indices representing classes of cells in a plane |

## Classifier

Write `classifier` followed by a language name.

| Form | Source | Following records |
| --- | --- | --- |
| [`identity`](spec/classifiers/table.md#identity) | `fenc finite` | None |
| [`table`](spec/classifiers/table.md#table) | `fenc finite` | `labels` in source declaration order |
| [`cuts`](spec/classifiers/cuts.md) | Any parameters | One `axis` per parameter. With a separate target add `labels` in cell order. |
| [`regions`](spec/classifiers/regions.md) | Only real parameters | `cases` and a count, then one `case` per polynomial condition. Require exactly one match at each grade in the source. |
| [`joins`](spec/classifiers/planar.md#1-joins) | Two parameters | Two axes. Use the generator and relation grades in the diagram to compute each label. |
| [`collapse`](spec/classifiers/planar.md#2-collapse) | Two parameters | Two axes, then `contracts` and a count of rectangles specifying steps to contract |

### Axes and label lists

Use `>=` and `>` on ascending axes, `<=` and `<` on descending axes. For a grade in the source, add 1 to the number of successful tests to find the cell index. On the real line `axis t >= 0 > 2` gives $t<0$, $0\le t\le 2$ and $t>2$, respectively. On the density axis above, `axis density <= 50` gives 51 through 100 in cell 1 and 0 through 50 in cell 2.

Each test must imply the preceding one strictly on the declared interval. Every cell must be nonempty, including the first and last. With no tests the axis has one cell.

For several parameters take the product of the axis chains, with the last index changing fastest. In [diamond.fenc](examples/plane/diamond.fenc) the first two items have negative $x$ and the last two have nonnegative $x$.

```text
classifier cuts
axis x >= 0
axis y >= 0
labels (
  s    north
  east top
)
```

Before a final `labels` record, `through` followed by a count and a label list gives an [intermediate assignment](spec/classifiers/table.md#composition). The next list acts on those numbered labels. Only the final target needs a diagram.

## Diagram

### Dimensions and matrices

Write `diagram matrices`, then `dimensions` in target declaration order and `maps` with a count of map blocks. A cover $a<b$ has no label strictly between its endpoints. Give one block for each cover whose endpoint dimensions are both positive. Omit all other pairs. Even a zero map needs a block when both dimensions are positive.

Write `map a b` for a map from `a` to `b`. With dimensions $n$ at `a` and $m$ at `b`, its matrix has $m$ rows and $n$ columns. The matrix acts on column vectors from the left.

| Matrix record | Entries |
| --- | --- |
| `matrix dense` | One record of $n$ entries per row |
| `matrix sparse` and a count | That many triples giving row, column and nonzero value. Other entries are zero. |
| `matrix identity` | Identity, for equal dimensions |
| `matrix diagonal` | The next $\min(m,n)$ scalars give the diagonal |
| `matrix constant` and a scalar | Every entry equals the scalar |

Use identities at the labels and compose maps along chains of covers. Require all paths with the same endpoints to give the same matrix. [Matrices](spec/diagrams/matrices.md) gives the full rules.

### Other diagram forms

- [`diagram constant 2`](spec/diagrams/matrices.md#4-constant-diagrams) gives dimension two everywhere and the identity on every comparison. Any nonnegative dimension is allowed.
- [`diagram fringe`](spec/diagrams/fringe.md) takes the body of a finite Fringe presentation. Use the field and target already declared. The spaces are images and the maps are projections.
- [`diagram quotient`](spec/diagrams/quotient.md) gives generator births followed by relations on a planar grid. At a cell take the generators born there or below, modulo the relations born there or below. A relation starts with two cell indices and a term count. Each term gives a generator index and a coefficient.

Use `quotient` for `target image`. With `target cells` and two parameters, all four diagram forms are available. All remaining targets allow `matrices`, `constant` and `fringe`. See [allowed combinations](spec/fenc.md#allowed-combinations).

## Large posets

In [chain.fenc](examples/large/chain.fenc), `vertices 20000` and `relations chain` give a finite source. The single list `labels 1*10000 2*10000` assigns the first half to 1 and the rest to 2.

The following complete file [grid.fenc](examples/large/grid.fenc) has a million cells on the first axis and 200,000 on the second.

```text
fenc lattice
field Q
parameters x y

target cells
classifier cuts
axis x range 1 1 999999
axis y range 1 1 199999

diagram constant 1
```

After `range` give the first threshold, the positive step and the number of tests. On an ascending axis add the step and use `>=`. On a descending axis subtract the step and use `<=`. For example, `range 4 2 2` on a descending axis means `<= 4 <= 2`. A count of $m$ gives $m+1$ cells. [Ranges, joins and contractions](guide/large.md) shows how to compute individual maps when dimensions also change.

## Validity and evaluation

The classifier must assign exactly one label to each source grade and preserve order. The target may have unused labels. Every label must have a space, and every comparison a map, including comparisons that arise only by transitivity. A contraction must respect the spaces and maps in the [quotient diagram](spec/diagrams/quotient.md#3-transport-and-maps).

To evaluate the module at a grade, take the space at its label. For two ordered grades, use the map between their labels. Equal labels give the identity. Incomparable grades have no structure map between them. The [core](spec/fenc.md) specifies the pullback, equality and validation. The [conformance data](conformance/README.md) give concrete queries and answers.
