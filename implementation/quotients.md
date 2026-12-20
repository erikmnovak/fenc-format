# Quotient coordinates and transport

[Implementation](README.md) · [Quotient specification](../spec/diagrams/quotient.md) · [Worked examples](../guide/large.md)

A quotient presentation first gives a diagram $M$ on a grid. At a cell $p$ the file specifies coordinates for $M_p$. At a label $a$ it uses the coordinates of the representative cell $r_a$. A grid map may therefore need two changes of coordinates before it answers a target query.

## The quotient at one cell

Check the two indices of each birth against the axes. Within a relation check the term count, distinct generator indices and nonzero coefficients in the field. Every generator in a term must be born weakly below that relation. A [future generator](../conformance/invalid/future-generator.fenc) makes the presentation invalid even if no query uses the affected cell.

At $p$ retain all generators and relations whose two birth indices are at most the corresponding indices of $p$. Form one row per retained relation. The columns are the retained generators in **decreasing order of their original indices**.

```text
coordinates(p)
    put the relation rows into reduced row echelon form
    for each pivot generator u
        store u as minus the remaining terms of its row
    list the nonpivot generators in increasing index order
    return the list and the substitution for each pivot
```

A zero row contributes no pivot. Keep its birth record for [joins](reading.md#joins-without-listing-the-image). With $g$ generators and $r$ relations present at this cell, dense elimination takes $O(rg\min(r,g))$ field operations and $O(rg)$ matrix entries, in addition to the generator list.

For $p\le q$ take the basis generators at $p$ in order. Express each one at $q$ using the substitutions at $q$. The resulting vectors are the columns of $M_{pq}$. This also computes a long composite without visiting intermediate cells. Retain the dimensions when a basis is empty.

## Which coordinates does the answer use?

Write $T_p:M_p\to M_{r_a}$ for the change of coordinates at a cell with label $a$.

| Classifier | How to find $T_p$ |
| --- | --- |
| `cuts` with `target cells` | The representative is $p$. Use the identity. |
| `joins` | The representative and $p$ have the same available records. Their ordered bases agree. |
| `collapse` | Follow contracted steps to the representative. Use the grid map going up or right and its inverse going down or left. |

For ordered cells $p\le q$ with labels $a,b$, the map in the representative coordinates is

```math
N_{ab}=T_q\,M_{pq}\,T_p^{-1}.
```

The right factor returns an input vector to the coordinates at $p$. The left factor expresses the result at the representative of $b$. In code one can solve linear systems instead of forming explicit inverses.

In [transport.fenc](../examples/plane/transport.fenc) the step from $(2,1)$ to $(3,1)$ introduces $e_1$ and the relation $e_2=2e_1$. The basis changes from $e_2$ to $e_1$. The grid map is $[2]$. Both cells have representative $(2,1)$, so transport from $(3,1)$ is $[1/2]$. The resulting loop has matrix $[1/2][2]=[1]$.

In [noninvertible.fenc](../conformance/invalid/noninvertible.fenc) the relation instead kills $e_2$. The dimensions are still one on both sides, but the grid map is zero. No inverse exists.

## Reusing a calculation

Cache the quotient coordinates by the available generator and relation records. For a batch of queries, take the union of the lower sets of all cells needed for the maps and the transport routes. A record outside this union cannot affect any of those calculations. For each individual cell still filter the retained records by its own indices. Preserve the relative order of the generators and translate relation indices consistently.

A straight segment of a contracted path takes one grid map between its endpoints, inverted if necessary. This follows from composition on the grid. Using just the endpoints to evaluate the map assumes that the route and invertibility have already been checked.

A target comparison may have no single ordered pair of cells as a witness. In that case use a [projected path](collapse.md#searching-for-one-comparison) and compose the transported arrows. Changing from one witness to another at a common label needs no extra factor once both use the same representative coordinates.
