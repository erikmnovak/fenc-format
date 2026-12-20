# Reading and classification

[Implementation](README.md) · [File conventions](../spec/fenc.md#2-records) · [Classifier specifications](../spec/README.md#classifiers)

The records occur in a fixed order. Their mathematical dependencies can run in the other direction. In [joins.fenc](../examples/plane/joins.fenc), even the number of target labels depends on the last part of the file.

## Reading records

1. Read the source, field and target form. Keep source and target identifiers in separate tables. Preserve the declaration order of each.
2. Read the classifier and the diagram according to their selectors. Check the [allowed combinations](../spec/fenc.md#allowed-combinations) as the selectors become available. Record where each block begins so a later error can point back to it.
3. Resolve the classifier, the target order and then the diagram on that order. For `joins`, share the generator and relation records with the diagram. For `diagram fringe`, resolve the order before interpreting regions.
4. Check that the diagram consumed the last record. A count of zero does not authorize a reader to skip the next required header.

A scanner can discard comments and join continuation lines as it reads. Follow the grammar of the current record when interpreting parentheses. For example, `parameter t real (0,4]` ends on its own line. Read the whole [interval](../spec/domains/product.md#1-parameters-and-intervals) as one token. In `[0,root[2](-2,0,1))` only the first comma separates bounds. Parse each bound in full before looking for the delimiter. Inside an axis list the parentheses of a root belong to that token.

Count logical records separately from the elements they describe. For example, `chain 1..20000` is one relation record. A label repeated 20,000 times occupies 20,000 positions. A quotient relation with zero terms occupies one relation block and has a grade.

Keep thresholds exact, independently of the coefficient field. Check primality and interpret scalars in the declared field before testing for zero. Use checked arithmetic for products of axis lengths, offsets, counts and matrix sizes. If the answer exceeds a machine integer, use wider arithmetic or report the limit. A wrapped count can make a truncated list appear complete.

## Finite sources and assignments

With `fenc finite`, use the declaration order of the source vertices. For `target source` and `classifier identity`, keep the source order including isolated vertices. With `table`, locate the grade in the source declaration and look up the label at that position.

For a long [assignment](../spec/classifiers/table.md#lists), store the cumulative end position of each item. Find the first end at least as large as the requested position. A repetition returns its label. A range returns its start plus the offset from the first position of the item. For $t$ items this takes $O(t)$ space and $O(\log(t+1))$ comparisons per lookup. Check endpoints and the total expanded length while building the index.

Apply the same lookup at each `through` stage. In [compressed.fenc](../examples/plane/compressed.fenc), position 2 goes to 4, then 3, then `top`. For validation, construct the [generated order](orders.md#generating-an-order) at **each** stage, including every declared intermediate vertex. The following list assigns even the unused vertices. A later identification can hide an earlier [cycle](../conformance/invalid/stage-cycle.fenc). Compute the final generated order from the composite on the original domain.

## Exact comparisons

For a [root token](../spec/domains/coordinates.md), check the degree and leading coefficient. Divide the polynomial by its greatest common divisor with its derivative to remove repeated factors. Isolate the real roots of the resulting polynomial in disjoint intervals with rational endpoints, for example by counting roots with a Sturm sequence. Choose endpoints that are not roots. Sort the intervals from left to right, check the index and retain the selected interval and polynomial. The direction of the parameter plays no role in this step.

Disjoint intervals decide a strict comparison. For overlapping intervals, compute the greatest common divisor of the two polynomials. If it has a root in the intersection, that root must be the unique root in each interval, so the values agree. Otherwise refine the intervals until they separate. To compare with a rational, use the same method with the linear polynomial having that root. Perform sums and products for ranges with exact algebraic arithmetic.

The first two tests in [roots.fenc](../examples/product/roots.fenc) use different polynomials for the same threshold. Refining intervals alone would never separate these equal values. The next cut, at `14142135623730951/10000000000000000`, is strictly larger. In the [answer key](../conformance/answer-keys/product.json), the grade `141421356237309505/100000000000000000` lies strictly between the two thresholds. All three numbers round to the same value in binary64.

## Cuts and cell numbers

Check membership before looking up a cell. Test integrality on integer parameters and respect open and closed endpoints. For comparisons and lookup, set $s=1$ on an ascending axis and $s=-1$ on a descending axis. Multiplying the coordinate and thresholds by $s$ gives ascending order on both. For $s=-1$, also exchange the two bounds and their inclusion flags after negating them. For instance, $(0,4]$ becomes $[-4,0)$.

In these coordinates each [axis test](../spec/classifiers/cuts.md) has the form `>= a` or `> a`. On an integer axis move open finite bounds inward by one and replace `> a` with `>=` at $a+1$. Check that the interval still has a point. Two different spellings can now define [the same test](../conformance/invalid/empty-cell.fenc).

For a list of tests, check that the pairs (threshold, strictness) increase strictly in lexicographic order, with inclusive before strict. For a range, a positive step already ensures this. For either form with at least one test, check that some allowed value fails the first test and some allowed value passes the last. Intersect the declared interval with the two corresponding half lines to check this. Together these checks establish [nonempty cells](../spec/classifiers/cuts.md#nonempty-cells). For a range this requires only the first and last thresholds.

The true tests form a prefix. Binary search for its length and add one. For `range` with original start $a$, positive step $h$ and $k$ tests, the index at the original coordinate $x$ is

```math
1+\min\!\left(k,\max\!\left(0,1+\left\lfloor\frac{s(x-a)}{h}\right\rfloor\right)\right).
```

Use the floor even for negative arguments. Truncating toward zero would advance the index too early. Alternatively, binary search the integers $0\le j<k$ using $s(x-a)\ge jh$. This avoids a floor operation on an algebraic number and keeps the range compact.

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

Constrain each tuple to the declared source in every test. An algebraic bound can be represented by a variable satisfying its defining polynomial and lying in its isolating interval. For example, the upper bound in [regions.fenc](../examples/product/regions.fenc) is the unique $b$ with $b^2=2$ and $1<b<2$. Include $0\le t\le b$ when testing the cases. A rational sample would miss the entire case `rim`.

Use two independent tuples in the last test. Compare them by $x_i\le y_i$ or $x_i\ge y_i$ according to the direction of each axis. Evaluate the predicates in the original coordinates. Check the resulting label comparison in a declared target or contribute the pair to a generated order. For $k$ cases, one coverage test, $\binom{k}{2}$ intersection tests and at most $k^2$ comparison tests suffice. This counts calls, each of which may be expensive.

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
