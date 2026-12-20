# Planar classifiers

[Grammar](planar.ebnf) · [Axes](cuts.md) · [Quotient diagram](../diagrams/quotient.md)

With `target image` give exactly two parameters. Either can be [real or integer, ascending or descending](../domains/product.md). Both classifiers below read [axis records](cuts.md#1-axes) in parameter order. Write $G$ for the resulting finite cell grid. A grade first selects its cell $p=(i,j)$, then the classifier assigns a representative $f(p)$ in $G$. This pair is the label. The target is the image of $f$. A label can be recognized by $f(p)=p$.

All grid comparisons, joins and contractions use **cell indices** in increasing order. In [joins on a descending real axis](../../examples/product/joins.fenc), decreasing $t$ from 4 to $\sqrt{2}$ advances the first index from 1 to 3. In [a contraction on a descending integer axis](../../examples/product/collapse.fenc), the step from $k=5$ to $k=4$ advances the second index from 1 to 2.

Generate the target order by projecting the unit steps of the grid through $f$, omitting loops and taking reflexive and transitive closure. Reject any cycle through distinct labels. The [quotient diagram](../diagrams/quotient.md) supplies the spaces at representatives and the maps. Both classifiers use the same axes as the diagram.

## 1. Joins

Write `classifier joins` and the axes. The [birth records](../diagrams/quotient.md#1-generators-and-relations) of the subsequent `diagram quotient` supply a finite set $B$ consisting of the grades of **all** generators and relations, including any with zero boundary. Set

```math
f(p)=\bigvee\bigl(\{(1,1)\}\cup\{b\in B:b\le p\}\bigr).
```

The join takes the larger coordinate on each axis. It gives the bottom cell $(1,1)$ when no birth has occurred. The result satisfies $f(p)\le p$. Exactly the same birth records lie below $p$ and $f(p)$, so $f(f(p))=f(p)$. The classifier is monotone in the coordinatewise order. Each label is itself a grid point fixed by $f$, so every coordinatewise comparison of labels also has a witness. Here the target order equals the coordinatewise order.

In [joins.fenc](../../examples/plane/joins.fenc) the two generators occur at $(2,1)$ and $(1,2)$. The cell $(2,2)$ is a label even though no birth record names it. Its two coordinates come from different generators.

### Counting without listing the labels

Adjoin $(1,1)$ to $B$. Let $v_i$ be the smallest second index in column $i$ of this set, and $h_j$ the smallest first index in row $j$. Use infinity when there is no such point. Then

```math
f(i,j)=(i,j)\quad\Longleftrightarrow\quad v_i\le j\ \text{and}\ h_j\le i.
```

Each attained coordinate needs a witness below the cell, and the two witnesses suffice. To count labels, visit columns in increasing order. Retain row indices $j$ as soon as $h_j\le i$. Count the retained indices at least $v_i$ and sum over columns. Columns without a witness contribute zero. This calculation needs only the occupied rows and columns.

## 2. Collapse

Write `classifier collapse`, the axes and `contracts` followed by a nonnegative number of records. Each record gives a parameter name and **two spans in parameter order**. The spans describe a closed rectangle of cell indices. Contract every unit step parallel to the named axis whose two endpoints are in the rectangle. All endpoints must be in bounds. A singleton in the chosen direction contributes no steps. Overlap and repetition have no further effect.

For example, with `parameters x y`,

```text
contracts 2
  x 2..4 1..2
  y 4..4 1..3
```

joins cells 2 through 4 horizontally in each of the first two rows. The second record joins the first three rows in column 4. Together these records give one component of seven cells. Every unmentioned cell outside it is a singleton.

Take connected components of the **undirected** graph of contracted steps, including isolated cells. Set $f(p)$ to the lexicographically first cell of its component, comparing the first index first. Each component gives one label. This choice specifies the coordinates in which to read a target map. Compare labels by the projected order above, even if their representatives are incomparable in $G$.

In [projected.fenc](../../examples/plane/projected.fenc) the two cells $(2,1)$ and $(2,2)$ have label $(2,1)$. Project the step from $(1,2)$ to $(2,2)$. It gives the target comparison $(1,2)<(2,1)$ even though the two representative cells are incomparable in the grid. With a constant diagram, [contracting two adjacent sides](../../conformance/invalid/collapse-cycle.fenc) of the square puts the bottom and top in the same component while leaving a fourth corner separate. Projected steps then give a cycle.

A contraction also imposes conditions on the diagram. Every contracted step must induce an isomorphism. Transport around any cycle of contracted steps must be the identity. All projected steps must give a [consistent diagram](../diagrams/quotient.md#3-transport-and-maps), including uncontracted steps whose endpoints have the same label. Equal dimensions alone do not establish these conditions.

The [large merge](../../examples/large/merge.fenc) uses one contraction record for many parallel chains. [Transport](../../examples/plane/transport.fenc) shows an invertible step whose matrix differs from the identity.
