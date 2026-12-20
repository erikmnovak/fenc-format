# Writing and comparing files

[Implementation](README.md) · [Equality and interchange](../spec/fenc.md#4-equality-and-interchange) · [Conformance](../conformance/README.md)

Before choosing records, decide what a reader should recover. Reformatting a file, changing the coordinates of an encoding and compressing its target have different tests of success.

| Goal | What to check after reading the result |
| --- | --- |
| Preserve stored data | Compare the parsed records by the [rules for stored data](../spec/fenc.md#equality-of-stored-data). |
| Preserve the encoding up to isomorphism | Match all labels, their order, the classifier and the diagram, allowing a consistent change of basis at each label. |
| Preserve the module on the source up to isomorphism | Identify the spaces at every source grade compatibly with all source maps. The target may change. |

For example, [joins.fenc](../examples/plane/joins.fenc) and [explicit.fenc](../examples/plane/explicit.fenc) use different records for the same encoding up to isomorphism. The [compression example](../guide/compression.md) changes the number of labels and preserves the module on the source.

## Choosing records

- Use `target source` for an identity assignment on a finite source. Use `target cells` when every cell has its own label and the target has the grid order.
- For a separate target, retain unused labels. Use `relations generated` only when the projected comparisons generate the intended order. In [extra.fenc](../examples/finite/extra.fenc) the two source grades are incomparable. Generating the order would lose the comparison between their labels.
- Use a table or assignments after cuts when the same label occurs in several disconnected parts of the source. A `collapse` label always comes from a connected component of grid steps.
- Use `joins` when the intended classifier is exactly the join of the prescribed birth grades, including the bottom. Do not discard zero relations or insert redundant ones without rechecking the image. Use `collapse` when the intended labels and maps satisfy the tests below.

Use ranges, repetitions and rectangular records when they reproduce the desired data exactly. For `diagram matrices` compute the [target covers](orders.md#finding-covers) before emitting blocks. Choose the matrix form after reducing coefficients in the field. A sparse matrix with no triples can express a zero map between positive dimensions.

## Writing the source and its cuts

Recover the domain on which the classifier actually assigns labels. For instance, suppose a lookup uses the largest listed value at most $r$ in the list `0 2 5`. It gives no result below 0 and keeps the last label above 5. Write `parameter r real [0,inf)` and `axis r >= 2 >= 5`. The first value is a source bound. Repeating it as a cut would introduce an empty cell. Ending the interval at 5 would lose grades. If the lookup is defined only through 5, use `[0,5]` instead.

If a lookup works internally with the negative of a coordinate, convert the bounds and tests back before writing them. For example, $-d\ge -50$ becomes `<= 50` on a descending parameter `d`. Use increasing cell indices for the label list, generator births and contraction spans. If the original grid numbers cells with the first index changing fastest, permute the assignments into [file order](../spec/target.md#1-vertices-and-declared-relations). When the cells are themselves the labels, carry this permutation through the diagram as well.

Keep counts and thresholds exact. A decimal threshold supplied as the exact value $0.1$ becomes `1/10`. A binary approximation alone does not establish that intended fraction. For an [algebraic root](../spec/domains/coordinates.md), clear rational denominators in the polynomial, list the integer coefficients in increasing degree and count the distinct real roots strictly below the intended value. Add one to obtain the index. Preserve whether the boundary itself passes each test.

## Exporting a partition of a grid

Suppose an algorithm has already assigned a label to each cell of a planar grid. There is a direct way to write the contractions for that partition.

1. Mark a unit step exactly when its endpoints have the same **final label**. Check that every fiber is connected by marked steps. Otherwise the components would split a label.
2. At each cut, group the marked steps in consecutive intervals. Combine an identical interval across successive cuts into one rectangle. For instance, the steps from column 2 to 3 and from 3 to 4 in rows 5 through 8 give `x 2..4 5..8`. Use parameter order for the two spans in both directions.
3. Match each original label with its [lexicographic representative](collapse.md#building-the-components). Check that the projected order agrees in both directions with the original order. In particular, `target image` cannot retain an unused label or a comparison missing from the projected order.
4. Check the [quotient presentation](quotients.md) and the maps in the representative coordinates against the original diagram. The contractions alone say nothing about which vector spaces were intended.

The same construction works on runs of cells if their labels and endpoints are known exactly. Intersect the runs of neighboring columns to find the rows with equal labels. Inside a column, a maximal run gives all vertical steps between its endpoints. Splitting and recombining intervals is safe when the union of the selected steps stays the same.

There is also a useful check for a writer that emits just some of the internal steps. Prove that every emitted step stays in one intended fiber. Each component then lies in a single fiber, and each nonempty fiber contains at least one component. If the number of components equals the number of nonempty fibers, each such fiber contains exactly one component. This proves equality of the partitions. Without the first check, a split in one fiber could conceal a merge elsewhere.

### Two mistakes when producing contractions

An invertible step need not lie inside a fiber. Even an identity can join two different labels. This matters when a writer follows several projections. Two neighbors can project to the same column and land on opposite sides of an intervening run boundary. Compare their final labels or prove that the entire interval between their projected positions lies in one run. Checking only the original map and the projected column can merge distinct labels.

For example, consider the [join classifier](reading.md#joins-without-listing-the-image) with row minima $h_j$. As the input varies in column $i$, the second coordinate of its label can equal $j$ exactly when $h_j\le i$. Between successive attainable rows $r<s$ in that column, store the minimum $h_j$ over $r<j<s$, using infinity for an empty gap. If a later projection moves to a column at least that large, an intermediate row can now occur. Check the resulting run boundaries before grouping the endpoints.

A writer may know more about a partition than a reader can infer from a partial list of steps. For a known monotone classifier, if the lower left and upper right corners of a rectangle have the same label, every cell between them has that label. Thus two successive increasing sides of a square within one fiber justify marking the remaining sides. Two steps leaving the same corner do not give this conclusion. If completing intervals by this rule, check the resulting partition against the intended one. A fixed number of passes provides no general guarantee.

A reader must interpret the actual records. Adding missing sides to [collapse-cycle.fenc](../conformance/invalid/collapse-cycle.fenc) would hide a cycle by changing the partition. In contrast, [staircase.fenc](../examples/plane/staircase.fenc) and [detour.fenc](../examples/plane/detour.fenc) already have identical components. The extra step changes only the recorded contractions.

## Comparing coordinates

Let $h$ match the original labels with the labels read from the file. Check that $h$ is an order isomorphism and that $h\pi=\pi'$ on the source. Include every label, even one with an empty fiber. Let $B_a$ carry the original basis coordinates at $a$ to the file coordinates at $h(a)$. Check invertibility and

```math
B_b N_{ab}=N'_{h(a),h(b)} B_a.
```

For valid diagrams it suffices to check a generating set of target comparisons. The intermediate changes of basis cancel in every composite. If the two constructions chose different representatives, [transport](quotients.md#which-coordinates-does-the-answer-use) can supply the $B_a$. Use the same $B_a$ on every incident arrow. Matching dimensions and ranks does not prove this equation.

## Testing a writer

Check the [source queries](../conformance/answer-keys/product.json) at included and excluded endpoints and at coordinates that fail the declared type. Compare the order of grades even when their labels coincide. For a cut, check the threshold itself and points on each side that lie in the source. On an integer axis use the adjacent integers. On a real axis distinguish equal algebraic values from arbitrarily close distinct values.

On small grids, reconstruct components independently and compare every cell, every increasing step and every target comparison. Test isolated labels, zero spaces, repeated contractions and paths with different witnesses. The [plane answer key](../conformance/answer-keys/plane.json) includes changes of coordinates as well as labels and matrices.

On larger grids, compare whole intervals whenever possible. Two partitions that agree in size can disagree on cells. If only sampling, include the cells on both sides of cuts, generator and relation births, endpoints of contracted runs and steps crossing labels. Record which claims were established globally and which were checked at selected points. An internally valid file can still describe a different encoding from the one the writer was given.
