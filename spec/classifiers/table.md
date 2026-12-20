# Finite assignments and composition

[Grammar](classifier.ebnf) · [Finite source](../domains/finite.md) · [Generated relations](../target.md#2-generated-relations)

## Identity

With `fenc finite` and `target source` write `classifier identity` with no data. Every grade keeps its own label. The order, including isolated vertices, stays the same.

## Table

For `fenc finite` and a separate `target`, write `classifier table` and supply an assignment. In [bridge.fenc](../../examples/finite/bridge.fenc) the source order of declaration is `p q r s`.

```text
classifier table
labels a b b c
```

The two middle grades receive the same label even though they are incomparable. The assignment has one item per source vertex, including isolated vertices. An empty list is written `labels ()`.

## Lists

The same rules apply to the assignments following [cuts](cuts.md). A `labels` list may span lines inside parentheses. Each item is one label, a repetition such as `a*3`, or an inclusive ascending range of indices such as `2..5`. Repetition requires a positive count. A range requires numbered labels and cannot take a repetition suffix. Use the declared label form throughout. Require that all labels exist, and that the expanded length equal the size of the domain being assigned.

Test monotonicity on every source cover. For cuts use every unit step of the grid. Equal labels pass this test. For a declared target, every remaining projected pair must belong to its order. For a generated target use the [closure rule](../target.md#2-generated-relations).

## Composition

An assignment can pass through one or more intermediate posets. Before the final `labels` record, each `through n` introduces a new numbered poset with $n>0$ vertices. The immediately following `labels` record assigns the current vertices to those indices. Take the generated order on the new poset and reject cycles at **each** stage. The next list uses all $n$ vertices in index order, including unused ones. Its length is $n$.

In [compressed.fenc](../../examples/plane/compressed.fenc) there are six cells.

```text
through 5
labels 1 4 2 5 3 5
through 4
labels 1 2 2 3 4
labels s east top top
```

Cell 2 goes to 4, then 3, then `top`. The final record produces a map into the separately declared target. If its order is generated, generate it from the **composite on the original source**. Require the last stage to preserve the order of its immediate domain as well. Since every nonidentity intermediate comparison is generated from preceding comparisons, the two requirements agree. The diagram is given on the final target only.
