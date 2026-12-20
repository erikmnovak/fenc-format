# Testing contracted maps

[Implementation](README.md) · [Quotient coordinates](quotients.md) · [Order and path checks](projection.md)

A contraction needs an isomorphism at every step it selects. Equal dimensions alone miss the failure in [noninvertible.fenc](../conformance/invalid/noninvertible.fenc). Here are two ways to test many steps of a quotient diagram at once. Both work independently of the contact conditions used to [count components](intervals.md).

## Grouping identical tests

Consider horizontal steps from column $i-1$ into column $i$. If no generator or relation is born in column $i$, the records at both ends agree at every height. Every such step is an identity in the quotient coordinates. This settles all the contractions in [merge.fenc](../examples/large/merge.fenc).

Otherwise divide the rows at the second coordinates of all births in columns through $i$. A birth belongs to the interval starting at its row. On each interval both lists of available records are fixed, one list for each endpoint. For each interval meeting a contraction, compute [one matrix](quotients.md#the-quotient-at-one-cell) and test whether its rank equals both dimensions. For vertical steps exchange the axes.

This is often enough when there are few distinct grades. Repeating elimination for many intervals can be expensive. The next method computes all intervals of failure during one sweep per direction.

## Keeping a basis for all row thresholds

Sweep columns in increasing order. Give each relation its second birth coordinate as a weight. At column $i$ and row $j$ we need exactly the relations already encountered with weight at most $j$.

Give a generator higher pivot priority when its **first birth coordinate is larger**. Break ties by larger generator index. This temporary order separates new generators from old ones. Use the [specified index order](../spec/diagrams/quotient.md#2-coordinates-and-grid-maps) when returning matrices to the caller.

Keep at most one normalized relation vector per pivot $u$, with weight $w_u$. An absent pivot has weight $n+1$ on a grid of $n$ rows. Insert each relation in the current column by the following rule.

```text
insert(v, t)
    while v is nonzero
        u = highest priority generator with nonzero coefficient in v
        divide v by its coefficient at u
        if no vector is stored at u
            store (v, t) at u
            return
        if t < w[u]
            exchange (v, t) with the stored pair at u
        v = v - stored vector at u
```

When two vectors have the same pivot, retain the one of smaller weight and carry the larger weight with the difference. At equal weights either vector can be retained. Below the larger threshold the subtraction leaves the available vectors unchanged. At or above it the two original vectors and their replacements span the same space. The pivot priority strictly decreases on every subtraction. Consequently, at **each** row threshold, the stored vectors of weight at most that threshold form a basis for the span of the relations available there. Distinct pivots give independence.

## Locating the failures

Process the first column to initialize the basis. At each subsequent column $i$, compare the pivot weights just before and just after inserting **all** its relations. Call a generator old if its first birth coordinate is less than $i$ and new if it equals $i$.

| Cause | Rows where the step into column $i$ fails |
| --- | --- |
| An old pivot weight falls from $w$ to $w'$ | $w'\le j<w$ |
| A new generator $u$ has second birth coordinate $b_u$ and final pivot weight $w_u$ at this column | $b_u\le j<w_u$ |

Take the union of these intervals and intersect it with the contracted rows $H_{i-1}$. Any intersection gives a failing step. Empty intervals contribute nothing. For vertical steps run the same algorithm with the two birth coordinates exchanged and intersect with the corresponding contracted columns.

### Why the two tests suffice

Fix a row. Let $E$ be the span of the old generators present there and $F$ the span of the new ones present there. Let $R$ and $R'$ be the relation spaces before and after the step. The grid map is induced by inclusion

```math
E/R\longrightarrow (E\oplus F)/R'.
```

Its kernel is $(R'\cap E)/R$. The new generators have priority over every old one. Hence the vectors with old pivots lie in $E$, and no nonzero combination of vectors with new pivots can lie in $E$. The old pivots therefore count the dimension of $R'\cap E$. Pivot weights can only decrease. An additional old pivot at this row is exactly a loss of injectivity.

The cokernel is $F$ modulo the projection of $R'$ onto $F$. Its dimension equals the number of present new generators without a pivot at this row. This gives the second interval. In [transport.fenc](../examples/plane/transport.fenc), the new generator is a pivot immediately and no old pivot appears. In the [invalid variant](../conformance/invalid/noninvertible.fenc) the old generator becomes a pivot and the new one survives.

## Costs and limits

Group records by occupied column and track the old pivots whose weights change during insertion. Save the initial weight on the first change. This avoids scanning all generators at every cut. With $g$ generators and $r$ relations, a dense implementation takes at most $O(rg^2)$ field operations and $O(g^2)$ scalar slots for the basis, in addition to input, sorting and interval processing. Sparse vectors may acquire new nonzero entries during elimination.

This sweep checks invertibility. To establish consistency of the projected diagram, use the [column argument](projection.md) under its hypotheses or [check the paths directly](collapse.md#checking-the-diagram).
