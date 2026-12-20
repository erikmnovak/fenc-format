# Finite source

[Source grammar](source.ebnf) · [Order grammar](../target.ebnf) · [Core](../fenc.md)

Write `fenc finite`, the [field](../fenc.md#names-and-fields), then the [vertices and declared relations](../target.md#1-vertices-and-declared-relations) of the source. The source order must be given independently of the classifier. Only a target may use `relations generated`.

In [bridge.fenc](../../examples/finite/bridge.fenc) the source is the disjoint union of two chains.

```text
fenc finite
field Q
vertices p q r s
relations 2
  p q
  r s
```

A grade is one declared vertex. The order consists of the identities and all pairs connected by a directed path. Every finite poset admits this description by listing its covers. Isolated vertices remain in the source. In [empty.fenc](../../examples/finite/empty.fenc) there are no vertices and no comparisons.

Use [table](../classifiers/table.md) to assign new labels in source declaration order, or `target source` and `classifier identity` to retain the source unchanged. Source and target indices both start at 1. In [chain.fenc](../../examples/large/chain.fenc) source vertex 2 has target label 1.
