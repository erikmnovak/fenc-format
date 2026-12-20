# Projecting one column at a time

[Implementation](README.md) · [Interval method](intervals.md) · [Testing contracted maps](steps.md)

Suppose the [two contact conditions](intervals.md#when-the-method-applies) hold. We can check the projected order by comparing the ends of vertical chains. If every contracted map is also invertible, the commuting rectangles of the grid give agreement on all projected paths. Neither check needs a list of all target arrows.

## The endpoint test

For each matched pair let $[a,b]$ be the rows of its left chain and $[c,d]$ the rows of its right chain. Require

```math
c\le a \qquad\text{and}\qquad d\le b.
```

In words, neither endpoint may rise on moving right. For instance, in [collapse-cycle.fenc](../conformance/invalid/collapse-cycle.fenc) the two intervals are $[1,1]$ and $[1,2]$. The matched label lies below the remaining label in the first column. The top horizontal step returns to the matched label. The file fails even though every grid map is an identity.

The [sweep](intervals.md#sweeping-the-cuts) can check a whole interval $[l,h]$ of consecutive contact rows at once. Compare the bottoms of the chains at $l$ and the tops at $h$. Inside this interval, each break between chains occurs on both sides at the same height. All other bottoms and tops therefore agree.

### Why the test detects every cycle

If $d>b$, ascend on the left from row $b$ to row $d$ and cross right. This leaves the matched label and returns to it. If $c>a$, cross right at row $a$ and ascend to $c$. Again the path passes through a different label. The matching guarantees that two different chains in one column cannot belong to the same component.

Conversely, suppose both inequalities hold throughout. Add one column at a time. The first column is a chain. Adding a column cannot identify two old labels, since the contacts form a matching. The labels shared by the two boundary columns have the same relative order on both sides, as witnessed by their contact rows.

Consider a path that leaves the old columns at a boundary label $X$, uses the new column and first returns to an old label $Y$. It can return only at a shared label. If it starts by ascending from a shared label, it follows the shared order. Otherwise it crosses right at a row $i$ in $X$. Write $[a,b]$ and $[c,d]$ for the left and right chains of $Y$. The path reaches $Y$ by ascending in the new column, so $i\le d$. The endpoint test gives

```math
i\le d\le b.
```

Thus $X$ lies at or below $Y$ on the old boundary. If $X=Y$, then $c\le a\le i$. The crossing lands in $Y$ and the whole excursion stays there. If $X\ne Y$, replace the excursion by a strict ascent on the old boundary. A cycle through distinct labels would give one in the old columns or within the new column. Induction rules out both.

## Transport inside a component

Now assume that the endpoint test passes and [all contracted maps are invertible](steps.md). Keep the vertical chains and one contact for each matched pair. These edges form a tree in each component. Use it to [transport to the representative](quotients.md).

After transport every tree edge has the identity matrix. Consider another horizontal step joining the same two chains, marked or unmarked. The rectangle from its row to the chosen contact commutes in the original grid. Its vertical sides lie inside the chains, so after transport both sides and the chosen contact give identities. The remaining step also gives the identity. This checks all loops and makes transport independent of the route.

## Why parallel paths agree

In two adjacent columns write $A(i,j)$ and $B(i,j)$ for the transported vertical maps from row $i$ to row $j$ on the left and right. Write $h_i$ for the transported horizontal map at row $i$. For $i\le j$ the grid rectangle gives

```math
B(i,j)\,h_i=h_j\,A(i,j).
```

Transport preserves this equation because the changes of basis cancel at intermediate cells. At a contact $h_i$ is the identity.

Assume by induction that all paths between the same endpoints in the old columns agree. Within the new column, maps along its chain already compose. It remains to compare paths that use both parts.

- **Both endpoints old.** Replace each excursion as in the order proof. For a strict excursion crossing at $i$ and returning at $Y$, take a contact $j$ of $Y$. It lies above $i$ in the old column. The rectangle equation with $h_j=I$ gives exactly the old vertical map. An excursion starting at a shared label can use its identity contact as the crossing. An excursion within one label gives the identity.
- **Old to new.** Replace earlier excursions, then compare two last crossings at rows $i\le j$. Entering at a shared label counts as crossing at its contact. The old prefix to row $j$ agrees with the prefix to row $i$ followed by $A(i,j)$. The rectangle equation makes the two paths agree after crossing and ascending to the destination. Vertical travel within a destination chain contributes only identities.
- **New to old.** Compare the first shared labels where the two paths enter the old columns. They occur in the same order on both sides. Between their contacts the rectangle equation has identity horizontal maps at both ends. Travel between these labels therefore gives the same map in either column. The rest follows from the case with both endpoints old.
- **Both endpoints new.** Each detour into the old columns starts at a shared label. The case from old to new compares that detour with staying in the new column, starting at the identity contact. What remains is a vertical path.

This proves agreement for the enlarged diagram, including repeated witnesses of the same arrow. The argument uses both the geometry of the contractions and the fact that the original quotient maps commute on the grid. For arbitrary contractions use the [general path checks](collapse.md#checking-the-diagram).
