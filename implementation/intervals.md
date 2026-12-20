# Intervals of contracted steps

[Implementation](README.md) · [General construction](collapse.md) · [Order and path checks](projection.md)

In [staircase.fenc](../examples/plane/staircase.fenc) seven cells have one label. In [detour.fenc](../examples/plane/detour.fenc) the same cells have that label, although the file omits one contraction. The drawing shows only contracted steps. The letters abbreviate the representatives $a=(1,1)$, $b=(1,2)$ and $c=(3,3)$.

![In the first grid the two lower cells in column 2 are joined directly. In the second a path through column 3 connects them.](../diagrams/staircase.svg)

In the first grid, each label meets each column in at most one chain of vertical contractions. In the second, column 2 contains two such chains for $b$. Both meet the same chain in column 3. The following algorithm detects the difference using intervals of steps.

## When the method applies

Let $H_i$ consist of the rows where the step from column $i$ to column $i+1$ is contracted. Let $V_i$ consist of the lower rows of the contracted vertical steps in column $i$. A **vertical chain** is a maximal interval of cells joined by those vertical steps. Count singleton cells as chains too.

Each row of $H_i$ gives a contact between two chains, one on each side of the cut. Check two conditions at every cut.

1. A chain on either side meets at most one chain across the cut. Several contacts with this same chain are allowed.
2. The contact rows of any one pair form a consecutive interval.

These conditions concern the given contractions. If either fails, use the [general construction](collapse.md) or another method. The second file above is valid.

## Testing whole intervals

Write $H_i$ as disjoint maximal intervals of consecutive rows. For each interval $[l,h]$ require

```math
V_i\cap[l,h-1]=V_{i+1}\cap[l,h-1].
```

For consecutive intervals ending at $r$ and beginning at $s$, require that **neither** $V_i$ nor $V_{i+1}$ contain every level in $[r,s-1]$.

Within an interval, two consecutive contacts lie in the same chain on the left exactly when they do on the right. If that fails, a chain meets two partners. Across a gap, a chain continuing to the next contact would either meet another partner or meet the same partner again after a break. These tests give precisely the two conditions above.

## Counting labels

After contracting the vertical steps there is one vertex per vertical chain. The matched pairs link these vertices into paths, each visiting one chain per column over an interval of columns. A path cannot branch or return to a previous column. Each distinct matched pair therefore removes one label.

Let $H$ and $V$ be the numbers of distinct contracted horizontal and vertical steps. Let $S$ count the unit squares with all four sides contracted. Each contact after the first for the same pair contributes one such square. Thus there are $H-S$ matched pairs. On an $m$ by $n$ grid the count is

```math
\#\text{labels}=mn-V-H+S.
```

For the first drawing the count is $9-4-4+2=3$. For the second, substituting the numbers happens to give the same answer, but the matching argument no longer applies.

In [perimeter.fenc](../examples/plane/perimeter.fenc) the eight boundary steps of the same grid are contracted, along with one step from the boundary to the center. All nine cells belong to one component. No unit square has all four sides contracted. Applying the formula here would give $9-9+0=0$ because it misses the cycle around the boundary.

In [merge.fenc](../examples/large/merge.fenc) the only rectangle contracts 100,000 horizontal steps in each of 500,000 rows. There are no vertical contractions or complete squares. Subtracting 50 billion from 250 billion gives 200 billion labels. This calculation uses just the rectangle bounds.

## Sweeping the cuts

For an `x` record store one interval of rows per horizontal cut it crosses. For a `y` record store one interval of columns per vertical step level it crosses. Sort and merge overlapping or adjacent intervals at each cut or level. Their lengths give $H$ and $V$.

Sweep the columns from left to right. Maintain the set of vertical levels currently present, ordered by height. Each merged vertical interval inserts its level at the first column and removes it after the last column. At cut $i$ obtain three counts on each requested range of levels.

| Time of query | Set being counted |
| --- | --- |
| Before updates | $V_i$ |
| After deleting levels whose intervals end at $i$ | $V_i\cap V_{i+1}$ |
| After inserting levels whose intervals start at $i+1$ | $V_{i+1}$ |

For $[l,h-1]$ the three counts must agree. The middle count adds to $S$. For a gap $[r,s-1]$ both outer counts must be less than $s-r$. Empty ranges have count zero. Skip cuts without horizontal contacts while still applying all changes in vertical levels.

A balanced tree with subtree sizes gives range counts by subtraction. Also maintain maximal consecutive blocks of vertical levels. Inserting a level can join two blocks and deleting a level can split one. At each cut these blocks supply the [endpoint checks](projection.md#the-endpoint-test) for the projected order.

Let $C$ count rectangle records and $L$ count the intervals produced **before** merging. A rectangle contributes its length in the named direction minus one to $L$. Sorting and sweeping take $O(C+L\log(L+2))$ elementary operations and $O(C+L)$ space, assuming constant cost for index arithmetic. A long rectangle can make $L$ much larger than $C$. This bound excludes linear algebra.

## Finding a representative

At $(i,j)$ find the chain $[a,b]$ containing row $j$. A block of consecutive levels $[u,v]$ represents the cells $[u,v+1]$. If neither adjacent level is present, use $[j,j]$.

```text
repeat
    [a, b] = vertical chain of (i, j)
    if i = 1, return (i, a)
    k = first row of H[i - 1] at least a, if any
    if k is absent or k > b, return (i, a)
    record the vertical segment to k and the crossing to the left
    (i, j) = (i - 1, k)
```

The matching gives at most one predecessor chain. This finds the leftmost column of the component and then its lowest cell there, precisely the required lexicographic minimum. For [transport](quotients.md) include the final descent to $a$. A long run of horizontal contractions in a single row can be traversed in one segment if the index also stores runs along rows.

For repeated queries retain the successive versions of the tree of vertical blocks. Copy only the nodes changed by each insertion or deletion. With a balanced tree this takes $O(L\log(L+2))$ additional space. Find the version for a column by binary search on the change positions. Each visited column then takes $O(\log(L+2))$ time. A route can still cross the full width of the grid.
