# Cuts and cells

[Grammar](classifier.ebnf) · [Real grades](../domains/real.md) · [Integer lattice](../domains/lattice.md)

## 1. Axes

After `classifier cuts` give one `axis` record per parameter, in parameter order. The same axes occur in the [planar classifiers](planar.md). Each record begins with `axis` and the parameter name. What follows is one of three forms.

| Form | Meaning |
| --- | --- |
| `axis t` | One cell on the whole axis |
| `axis t >= 0 > 2` | Two successive tests, $t\ge0$ and $t>2$ |
| `axis t range 0 2 4` | Four tests with thresholds 0, 2, 4 and 6, each using `>=` |

Each test consists of `>=` or `>`, a space and an exact threshold. Use rational thresholds on real axes and integer tokens on lattice axes. A nonempty list of tests may continue inside parentheses. For `range` give start, positive step and a positive integer count $m$. Use the tests $t\ge a+jh$ for the given start $a$, step $h$ and $0\le j<m$. The count gives the number of cuts, so the number of cells is $m+1$.

Each successive test must define a **proper subset** of the preceding test's truth set. Compare thresholds in increasing order. On a real axis a tie is allowed only as `>= a > a`, isolating the singleton $a$. On the lattice compare the first included integers, replacing `> a` by `>=` at $a+1$. Repeated or reversed tests are invalid.

## 2. Cell indices

The index on an axis is 1 plus the number of true tests. For `axis t >= 0 >= 2` it is 1 below zero, 2 on $[0,2)$ and 3 at or above 2. Replacing the last test by `> 2` moves 2 to the second cell. The two complete files are [interval.fenc](../../examples/basic/interval.fenc) and [closed.fenc](../../examples/basic/closed.fenc).

The **cell grid** is the product of the axis chains. The tuple of indices locates the grade. Number cells from 1 in [grid order](../target.md#1-vertices-and-declared-relations), with the last index changing fastest. Every cell is nonempty. Increasing a coordinate cannot decrease its index. Conversely, for any two ordered cells choose equal coordinates on axes with equal indices and ordered coordinates on the other axes. This gives a source witness. The grid order therefore captures exactly the comparisons needed to test a map constant on cells.

## 3. Labels

With `target cells` use the cell number as the label. There is no `labels` record. With a separate `target`, follow the axes with an [assignment](table.md#lists) in grid order. The assignment may be [factored](table.md#composition).

In [diamond.fenc](../../examples/plane/diamond.fenc) the two axes each have two cells. Their four labels in order are `s north east top`. The grade $(0,-1)$ has indices $(2,1)$, cell number 3 and label `east`.
