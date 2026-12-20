# Fenc examples

Every link below opens a complete file. The [manual](../FORMAT.md) describes the records. The [conformance data](../conformance/README.md) give target sizes, labels, dimensions and matrices for selected queries.

## One parameter

| File | What to check |
| --- | --- |
| [interval.fenc](basic/interval.fenc) | The space at 0 is rational and the space at 2 is zero. |
| [closed.fenc](basic/closed.fenc) | Changing one test includes 2. |
| [singleton.fenc](basic/singleton.fenc) | Two cuts at the same threshold isolate $1/2$. |
| [fringe.fenc](basic/fringe.fenc) | A finite Fringe presentation gives the same diagram as the interval file. |
| [lattice.fenc](basic/lattice.fenc) | Two nonzero maps compose to zero modulo 3. |

## Intervals, directions and exact thresholds

[Radius and density](../guide/grades.md) follows a map from one grade to another on a product of a real interval and an integer interval.

| File | What to check |
| --- | --- |
| [radius.fenc](product/radius.fenc) | The radius increases and the density decreases. The radius cut is exactly $\sqrt{2}$. |
| [roots.fenc](product/roots.fenc) | Two polynomials specify the same root. A nearby rational gives a separate cut on the full real line. |
| [slice.fenc](product/slice.fenc) | Two descending tests isolate $t=1$ for every integer $z$. One writes 1 as a root of a cubic. |
| [levels.fenc](product/levels.fenc) | A descending range divides six integers into three pairs. The second parameter has only one value. |
| [regions.fenc](product/regions.fenc) | One polynomial case holds only at the included endpoint of a descending real interval. |
| [joins.fenc](product/joins.fenc) | An algebraic range on a descending axis and an integer range give nine cells and five labels. |
| [collapse.fenc](product/collapse.fenc) | Decreasing the integer parameter advances the cell index along a contracted step. |

## Finite sources

| File | What to check |
| --- | --- |
| [bridge.fenc](finite/bridge.fenc) | Two disjoint chains generate a comparison with composite 6. |
| [unwitnessed.fenc](finite/unwitnessed.fenc) | The same comparison factors through a zero space. |
| [extra.fenc](finite/extra.fenc) | An extra comparison and an unused vertex belong to the target. |
| [identity.fenc](finite/identity.fenc) | The target inherits the finite source. |
| [pairs.fenc](finite/pairs.fenc) | Two ways to describe the same product of chains. |
| [empty.fenc](finite/empty.fenc) | Both posets are empty. |

## Compression

[From five labels to three](../guide/compression.md) compares the classifiers and maps in these files.

| File | What to check |
| --- | --- |
| [refined.fenc](plane/refined.fenc) | A change of basis between two of the five labels. |
| [diamond.fenc](plane/diamond.fenc) | Two paths between the bottom and top labels give the same column. |
| [compressed.fenc](plane/compressed.fenc) | Two intermediate assignments give a chain of three labels. |
| [direct.fenc](plane/direct.fenc) | The same final classifier can omit a cut. |

## Regions and presentations on the plane

| File | What to check |
| --- | --- |
| [strip.fenc](plane/strip.fenc) | Polynomial cases assign both boundaries of a diagonal strip. |
| [grid.fenc](plane/grid.fenc) | The diagram on nine cells has two generators and one relation. |
| [joins.fenc](plane/joins.fenc) | The same births determine a classifier with five labels. |
| [explicit.fenc](plane/explicit.fenc) | The same five labels and all their maps can be written with lists and matrices. |
| [projected.fenc](plane/projected.fenc) | Two incomparable representatives have comparable labels. |
| [transport.fenc](plane/transport.fenc) | Contracting an invertible step requires division by two. |
| [staircase.fenc](plane/staircase.fenc) | Seven of the nine cells form one connected component with two fully contracted squares. |
| [detour.fenc](plane/detour.fenc) | Omitting one vertical contraction leaves the same labels and maps. |
| [perimeter.fenc](plane/perimeter.fenc) | Nine contracted steps join nine cells into one component without completing a unit square. |

[Counting by intervals](../implementation/intervals.md) explains how the last three files test the assumptions behind a formula for the number of labels.

## Large posets

[Ranges, joins and contractions](../guide/large.md) works through the counts and maps.

| File | What to check |
| --- | --- |
| [chain.fenc](large/chain.fenc) | Two repeated labels cover 20,000 source vertices. |
| [grid.fenc](large/grid.fenc) | A constant diagram on a product of chains with 200 billion vertices. |
| [merge.fenc](large/merge.fenc) | A contraction leaves 200 billion labels, with dimensions one and two. |
