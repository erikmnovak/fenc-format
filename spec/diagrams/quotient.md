# Quotient diagrams on a plane

[Grammar](quotient.ebnf) · [Planar classifiers](../classifiers/planar.md) · [Worked examples](../../guide/large.md)

`diagram quotient` uses two [axes](../classifiers/cuts.md) and their cell grid $G$. It determines a module $M$ on that grid. With `target cells` this already gives the diagram. With `target image` the classifier also specifies how to recover a diagram $N$ on a smaller poset. In every form the grid indices in this section start at 1.

## 1. Generators and relations

Write `generators` and a nonnegative count $g$. Follow it with $g$ pairs of cell indices in parameter order, one pair per record. Generator $e_i$ is born at the pair on record $i$. Distinct generators may have the same birth. Both generator and relation records use increasing indices even for a [descending parameter](../classifiers/cuts.md#2-cell-indices).

Next write `relations` with a nonnegative count $r$. Each of the $r$ blocks starts with two cell indices and a nonnegative term count. Each following term gives a generator index and a scalar. Require exactly the stated number of terms. Use distinct indices from 1 through $g$ in any order and coefficients nonzero in the field. Each named generator must be born weakly below the relation grade. An empty sum gives a zero relation. All grades must be in bounds. These relations are linear combinations, separate from the order relations of a poset.

For instance, over the field with two elements,

```text
generators 2
  2 1
  1 2
relations 1
  3 3 2
    1 1
    2 1
```

gives the relation $e_1+e_2=0$ starting at $(3,3)$.

## 2. Coordinates and grid maps

At $p$, take the span of all generators born weakly below $p$, modulo the span of all relations born weakly below $p$. All comparisons here use the product order. For $p\le q$, send each generator to its class with the same name at $q$. Every relation used at $p$ also holds at $q$, so this induces $M_{pq}$ on the quotients.

For matrix output, eliminate the largest available generator index first. More precisely, form the relation space with the present generators in **decreasing** index order as columns. Compute reduced row echelon form. The nonpivot generators, listed in **increasing** index order, supply the quotient basis. Express images by reducing modulo the pivot rows. Zero spaces and empty matrices have their usual dimensions.

## 3. Transport and maps

For a cell $p$ let $a$ be its label and let $r_a$ be the grid point representing that label. Put $N_a=M_{r_a}$. The following rules give $T_p:M_p\to N_a$.

- For `target cells` the representative is $p$ itself. Use the identity.
- For `joins` use the inverse of $M_{r_a,p}$. Both points have the same available generator and relation records. The quotient coordinates agree.
- For `collapse` take a path in the undirected graph of contracted steps from $p$ to $r_a$. Compose forward maps when the index increases and inverse maps when it decreases. Require every contracted map to be invertible and every such path to give the same result. One can choose a spanning tree in each component, assign the identity at its representative and propagate along the tree. Then check $T_q M_{pq}=T_p$ for every contracted step $p\to q$, including steps outside the tree.

For **each** grid step $p\to q$ assign its projected arrow the matrix

```math
N_{f(p),f(q)}=T_q M_{pq}T_p^{-1}.
```

Require the identity for a loop, equality for all witnesses of the same arrow and equal composites for every pair of parallel paths. Check the [target order](../target.md#3-targets-supplied-by-other-records) for cycles through distinct labels. Failure of any condition invalidates the file.

These arrows generate every target comparison. The path condition also compares an arrow with any longer path having the same endpoints. For an arbitrary grid comparison compose unit steps. Adjacent factors $T_p^{-1}T_p$ cancel, giving the same formula for that comparison. The resulting diagram pulls back to a module naturally isomorphic to $M$. To answer a query at two ordered source grades one may use the formula directly on their cells.

For [transport.fenc](../../examples/plane/transport.fenc) the relation at $(3,1)$ reads $e_2=2e_1$. The two contracted cells have bases $e_2$ and $e_1$ respectively. The forward map is $[2]$ and transport from the latter cell to the former uses $[1/2]$. Equating the two coordinate lists without transport would give the wrong map.
