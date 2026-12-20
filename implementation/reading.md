# Reading and classification

[Implementation](README.md) · [File conventions](../spec/fenc.md#2-records) · [Classifier specifications](../spec/README.md#classifiers)

The records occur in a fixed order. Their mathematical dependencies can run in the other direction. In [joins.fenc](../examples/plane/joins.fenc), even the number of target labels depends on the last part of the file.

## Reading records

1. Read the source, field and target form. Keep source and target identifiers in separate tables. Preserve the declaration order of each.
2. Read the classifier and the diagram according to their selectors. Check the [allowed combinations](../spec/fenc.md#allowed-combinations) as the selectors become available. Record where each block begins so a later error can point back to it.
3. Resolve the classifier, the target order and then the diagram on that order. For `joins`, share the generator and relation records with the diagram. For `diagram fringe`, resolve the order before interpreting regions.
4. Check that the diagram consumed the last record. A count of zero does not authorize a reader to skip the next required header.

A scanner can discard comments and join continuation lines as it reads. Follow the grammar of the current record when interpreting parentheses. A list, a polynomial formula and an embedded Fringe expression have different rules.

Count logical records separately from the elements they describe. For example, `chain 1..20000` is one relation record. A label repeated 20,000 times occupies 20,000 positions. A quotient relation with zero terms occupies one relation block and has a grade.

Keep thresholds exact, independently of the coefficient field. Check primality and interpret scalars in the declared field before testing for zero. Use checked arithmetic for products of axis lengths, offsets, counts and matrix sizes. If the answer exceeds a machine integer, use wider arithmetic or report the limit. A wrapped count can make a truncated list appear complete.

## Finite sources and assignments

With `target source` and `classifier identity`, keep the source order including isolated vertices. With `table`, locate the grade in the source declaration and look up the label at that position.

For a long [assignment](../spec/classifiers/table.md#lists), store the cumulative end position of each item. Find the first end at least as large as the requested position. A repetition returns its label. A range returns its start plus the offset from the first position of the item. For $t$ items this takes $O(t)$ space and $O(\log(t+1))$ comparisons per lookup. Check endpoints and the total expanded length while building the index.

Apply the same lookup at each `through` stage. In [compressed.fenc](../examples/plane/compressed.fenc), position 2 goes to 4, then 3, then `top`. For validation, construct the [generated order](orders.md#generating-an-order) at **each** stage, including every declared intermediate vertex. The following list assigns even the unused vertices. A later identification can hide an earlier [cycle](../conformance/invalid/stage-cycle.fenc). Compute the final generated order from the composite on the original domain.

## Cuts and cell numbers

For explicit [axis tests](../spec/classifiers/cuts.md), check strict nesting once. On a real axis the pair `>= a > a` gives a cell consisting of $a$ alone. On a lattice replace `> a` by `>=` at $a+1$ before comparing thresholds. Two different spellings can then define [the same test](../conformance/invalid/empty-cell.fenc).

The true tests form a prefix. Binary search for its length and add one. For `range` with start $a$, step $h$ and $k$ tests, compute the index directly.

```math
1+\min\!\left(k,\max\!\left(0,1+\left\lfloor\frac{x-a}{h}\right\rfloor\right)\right).
```

Use the floor even for negative arguments. Truncating toward zero would put a point just below the first threshold in the second cell.

Number a cell by processing axes in parameter order. The last index changes fastest.

```text
offset = 0
for each axis with length n and index i
    offset = offset * n + (i - 1)
return offset + 1
```

With `target cells` the result is the label. Otherwise use it as the position in the first assignment. For monotonicity, test unit steps of the grid. Every such step has a witness in the source, and every ordered pair of cells factors into steps.

## Polynomial regions

To classify a grade, evaluate the [case formulas](../spec/classifiers/regions.md) at that grade. To validate the classifier, an exact decision procedure for polynomial conditions over the reals can instead search for witnesses to the following statements.

| Witness | Consequence |
| --- | --- |
| A point satisfying none of the cases | Coverage fails. |
| A point satisfying two distinct cases | Disjointness fails, even if the labels agree. |
| Points $x\le y$ satisfying cases $i,j$ respectively | The corresponding labels must be ordered. |

Use two independent tuples of variables in the last test. Check the comparison in a declared target or contribute the pair to a generated order. For $k$ cases, one coverage test, $\binom{k}{2}$ intersection tests and at most $k^2$ comparison tests suffice. This counts calls, each of which may be expensive. A calculation at rational sample points can miss even an entire region, for example $x^2=2$.

## Joins without listing the image

Include $(1,1)$ and every generator and relation grade in a set $D$. Keep the grades of empty or dependent relations. Removing them can change the classifier while leaving every quotient space unchanged.

At $(x,y)$ the classifier returns the coordinatewise maximum of the points of $D$ below it. The two maxima can come from different records. In [joins.fenc](../examples/plane/joins.fenc), $(2,1)$ and $(1,2)$ give the label $(2,2)$.

For each occupied column $i$ store its smallest row $v_i$. For each occupied row $j$ store its smallest column $h_j$. Then compute the two coordinates independently.

```math
f(x,y)=\left(\max\{i\le x:v_i\le y\},\;\max\{j\le y:h_j\le x\}\right).
```

A balanced tree on occupied columns can store the minimum $v_i$ in each subtree. Decompose the prefix through $x$ into subtrees, examine them from right to left and descend in the first with minimum at most $y$. Search the row tree the same way. With $b$ records including the bottom, sorting and building take $O(b\log(b+1))$ time and $O(b)$ space. A lookup takes $O(\log(b+1))$ comparisons.

The labels are exactly the fixed points of $f$. Indeed, taking the join keeps every record used to form it and admits no new record. A pair $(i,j)$ is fixed exactly when $v_i\le j$ and $h_j\le i$, taking missing minima as infinity. Compare fixed points coordinatewise. Monotonicity gives one direction, and the two fixed points themselves witness the other.

To count labels, sweep occupied columns in increasing order. Keep an ordered set of rows with $h_j\le i$ and store subtree sizes.

```text
total = 0
for each occupied column i in increasing order
    insert every row j with h[j] = i
    total += number of inserted rows j with j ≥ v[i]
return total
```

Each row enters once. The count has the same time and space bounds as building the trees. The three columns in the example contribute 2, 2 and 1 labels.

For `collapse`, the records describe paths through the grid. Use [components and projected paths](collapse.md) or the [interval method](intervals.md) when its hypotheses hold.
