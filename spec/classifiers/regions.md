# Polynomial regions

[Grammar](classifier.ebnf) · [Real grades](../domains/real.md) · [Strip example](../../examples/plane/strip.fenc)

After `classifier regions` write `cases` and a nonnegative count, followed by that many records `case` *label* `=` *formula*. Use a separate target and either `fenc` or [`fenc product`](../domains/product.md) with only real parameters. A formula may span lines inside parentheses.

```text
classifier regions
cases 3
case low = x + y < 0
case strip = x + y >= 0 and x + y < 2
case high = x + y >= 2
```

Use the formula syntax and interpretation of [Fringe PolynomialQQ](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/languages/polynomial-qq.md) and its [grammar](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/languages/polynomial-qq.ebnf). The only variables are the source parameters. These are predicates on real tuples even when the diagram uses a prime field. A classifier fiber need not be an upset or downset.

At each grade **in the source** exactly one case must hold. Restrict each predicate to the declared intervals before checking coverage and disjointness. A descending parameter keeps its original value in a formula. Case order has no effect. Distinct cases may give the same label if they are disjoint. Every label used must belong to the target. The union of the cases for a label is its fiber. A label with no case has empty fiber.

For each pair of cases with formulas $F,G$ and labels $a,b$, test whether there exist $x,y$ in the source with $F(x)$, $G(y)$ and $x\le_Q y$. Require $x_i\le y_i$ on ascending axes and $x_i\ge y_i$ on descending axes. A positive answer requires $a\le b$ in a declared order or contributes that comparison to a [generated order](../target.md#2-generated-relations). Reject cycles through distinct labels. This condition is equivalent to monotonicity since every grade belongs to exactly one case.

In the strip example, increasing either coordinate cannot decrease the sum. A comparison can stay in one region or move to a later region in the order `low`, `strip`, `high`. All three strict comparisons occur.

In [regions.fenc](../../examples/product/regions.fenc) the source is $[0,\sqrt{2}]$ in descending order. The predicate `t^2 == 2` picks out $\sqrt{2}$ alone, since the negative root is outside the interval. The remaining cases cover $(1,\sqrt{2})$ and $[0,1]$. Thus the generated order is `rim < inner < rest`. The algebraic endpoint belongs to the source declaration. The predicates still use only rational coefficients.
