# Cuts and cells

[Grammar](classifier.ebnf) · [Real grades](../domains/real.md) · [Integer lattice](../domains/lattice.md) · [Products of intervals](../domains/product.md)

## 1. Axes

After `classifier cuts` give one `axis` record per parameter, in parameter order. The same axes occur in the [planar classifiers](planar.md). Each record begins with `axis` and the parameter name. What follows is one of three forms.

| Form | Meaning |
| --- | --- |
| `axis t` | One cell containing the whole declared interval |
| `axis t >= 0 > 2` | Two tests on an ascending axis, $t\ge0$ and $t>2$ |
| `axis t range 6 2 3` | Three inclusive tests, starting at 6 and advancing by 2 in the direction of the axis |

Each test gives a comparison operator followed by whitespace and a threshold. A nonempty list of tests may continue inside parentheses. For `range` give a start $a$, a positive step $h$ and a positive integer count $m$. Use [rationals or indexed roots](../domains/coordinates.md) for thresholds, starts and steps on real axes. Use integer tokens for all three on integer axes.

| Direction | Allowed operators | Test for `range` at $j=0,\ldots,m-1$ | `range 6 2 3` |
| --- | --- | --- | --- |
| Ascending | `>=`, `>` | $t\ge a+jh$ | `>= 6 >= 8 >= 10` |
| Descending | `<=`, `<` | $t\le a-jh$ | `<= 6 <= 4 <= 2` |

The [source](../domains/product.md#2-grades-and-comparisons) determines the direction. The tests use the original coordinates. A range gives $m$ cuts and $m+1$ cells.

### Nonempty cells

Let $I$ be the declared set of values on the axis. For each of the $m$ tests let $T_j$ be the subset of $I$ satisfying test $j$, starting at $j=1$. Set $T_0=I$ and $T_{m+1}=\varnothing$. Require

```math
T_j\subsetneq T_{j-1}\qquad (1\le j\le m+1).
```

Cell $j$ consists of $T_{j-1}\setminus T_j$. The strict inclusions ensure that every cell is nonempty, including the first and last. On $[0,1]$, `>= 0` would leave the first cell empty, while `> 0` leaves the singleton 0 in the first cell. On $(0,1]$ even `> 0` is true everywhere.

On a real axis, two tests with the same threshold $a$ can isolate the singleton $a$. Use `>= a > a` for ascending and `<= a < a` for descending. In [slice.fenc](../../examples/product/slice.fenc) the first test uses the unique real root of $t^3-1$ and the second uses 1. The middle cell consists of $t=1$ alone.

On an integer axis, `> a` is equivalent to `>=` at $a+1$ and `< a` to `<=` at $a-1$. Thus `< 5 <= 4` on descending integers would leave an empty cell. These rules also apply to the tests obtained by expanding a range.

## 2. Cell indices

First check that the grade belongs to the source. Its index on an axis is 1 plus the number of true tests. For `axis t >= 0 >= 2` it is 1 below zero, 2 on $[0,2)$ and 3 at or above 2. Replacing the last test by `> 2` moves 2 to the second cell. The two complete files are [interval.fenc](../../examples/basic/interval.fenc) and [closed.fenc](../../examples/basic/closed.fenc).

In [levels.fenc](../../examples/product/levels.fenc) the descending integer axis runs from 6 down to 1. The tests `<= 4 <= 2` give index 1 at 6 and 5, index 2 at 4 and 3, and index 3 at 2 and 1. The value 0 satisfies both tests but has no index because it lies outside the source.

The **cell grid** is the product of the axis chains. The tuple of indices locates the grade. Number cells from 1 in [grid order](../target.md#1-vertices-and-declared-relations), with the last index changing fastest. Moving forward in the source order cannot decrease an index, even when the coordinate decreases numerically. Conversely, for any two ordered cells choose equal coordinates on axes with equal indices and ordered coordinates on the other axes. Each cell is nonempty, so this gives a source witness. The grid order therefore captures exactly the comparisons needed to test a map constant on cells.

## 3. Labels

With `target cells` use the cell number as the label. There is no `labels` record. With a separate `target`, follow the axes with an [assignment](table.md#lists) in grid order. The assignment may be [factored](table.md#composition).

In [diamond.fenc](../../examples/plane/diamond.fenc) the two axes each have two cells. Their four labels in order are `s north east top`. The grade $(0,-1)$ has indices $(2,1)$, cell number 3 and label `east`.
