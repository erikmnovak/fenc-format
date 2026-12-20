# Fenc specifications

[File format manual](../FORMAT.md) · [Examples](../examples/README.md) · [Conformance](../conformance/README.md) · [Implementation](../implementation/README.md)

Start with the [four parts and allowed combinations](fenc.md#2-records). The [file grammar](fenc.ebnf) uses the productions linked below. Check the counts, dimensions and mathematical conditions in the text as well as the grammar.

[Core and target](#core-and-target) · [Sources](#source-grading-domains) · [Classifiers](#classifiers) · [Diagrams](#diagrams) · [Extensions](#extensions)

## Core and target

| Specification | Contents | Grammar |
| --- | --- | --- |
| [Finite encoding](fenc.md#1-what-the-encoding-determines) | Classifier, diagram, pullback, fibers and unused labels | [Fenc](fenc.ebnf) |
| [File conventions](fenc.md#lines-and-lists) | Comments, continuation, indexing, names, fields and exact numbers | [Tokens](fenc.ebnf) |
| [Finite orders](target.md) | Named or numbered vertices, chains, grids, paired ranges, generated orders and implicit targets | [Target](target.ebnf) |
| [Validity](fenc.md#3-validity) | Monotonicity, path independence and transport of coordinates | |
| [Equality and interchange](fenc.md#4-equality-and-interchange) | Stored data, isomorphisms of encodings and isomorphisms of pullbacks | |

## Source grading domains

| First record | Grades and order | Grammar | Example |
| --- | --- | --- | --- |
| [`fenc`](domains/real.md) | Real tuples ordered coordinatewise | [Source](domains/source.ebnf) | [Interval](../examples/basic/interval.fenc) |
| [`fenc lattice`](domains/lattice.md) | Integer tuples ordered coordinatewise | [Source](domains/source.ebnf) | [Integer cuts](../examples/basic/lattice.fenc) |
| [`fenc product`](domains/product.md) | Products of real and integer intervals, with a direction for each parameter | [Source](domains/source.ebnf) | [Radius and density](../examples/product/radius.fenc) |
| [`fenc finite`](domains/finite.md) | Any finite poset | [Source](domains/source.ebnf), [order](target.ebnf) | [Two chains](../examples/finite/bridge.fenc) |

See [exact coordinates](domains/coordinates.md) for rational values and indexed roots of integer polynomials in real bounds, cuts and ranges. [Two cuts at the same root](../examples/product/roots.fenc) isolate a single irrational grade.

## Classifiers

| After `classifier` | Assignment | Grammar | Example |
| --- | --- | --- | --- |
| [`identity`](classifiers/table.md#identity) | Keep the finite source | [Classifier](classifiers/classifier.ebnf) | [Six vertices](../examples/finite/identity.fenc) |
| [`table`](classifiers/table.md#table) | One label per finite source vertex | [Classifier](classifiers/classifier.ebnf) | [20,000 vertices](../examples/large/chain.fenc) |
| [`cuts`](classifiers/cuts.md) | Tests and ranges in each axis direction, with optional relabeling | [Classifier](classifiers/classifier.ebnf) | [Descending levels](../examples/product/levels.fenc) |
| [`regions`](classifiers/regions.md) | A partition defined by polynomial conditions on real grades | [Classifier](classifiers/classifier.ebnf) | [Strip](../examples/plane/strip.fenc) |
| [`joins`](classifiers/planar.md#1-joins) | Join of generator and relation grades below a cell, including the bottom | [Planar](classifiers/planar.ebnf) | [Five labels](../examples/plane/joins.fenc) |
| [`collapse`](classifiers/planar.md#2-collapse) | Components of contracted steps in a planar grid | [Planar](classifiers/planar.ebnf) | [Parallel chains](../examples/large/merge.fenc) |

For `table` and `cuts` with assignments, see also [ranges and repetitions](classifiers/table.md#lists) and [composition through intermediate posets](classifiers/table.md#composition).

## Diagrams

| After `diagram` | Spaces and maps | Grammar | Example |
| --- | --- | --- | --- |
| [`matrices`](diagrams/matrices.md) | Dimensions and matrices on covers | [Diagram](diagrams/diagram.ebnf) | [Two paths](../examples/plane/diamond.fenc) |
| [`constant`](diagrams/matrices.md#4-constant-diagrams) | A single dimension and identity maps | [Diagram](diagrams/diagram.ebnf) | [Product of chains](../examples/large/grid.fenc) |
| [`fringe`](diagrams/fringe.md) | Images and projections from a finite Fringe presentation | [Diagram](diagrams/diagram.ebnf), [body](diagrams/fringe.md#1-reading-the-body) | [Three labels](../examples/basic/fringe.fenc) |
| [`quotient`](diagrams/quotient.md) | Generators and relations on a planar grid, with transport to representatives | [Quotient](diagrams/quotient.ebnf) | [Change of coordinates](../examples/plane/transport.fenc) |

The [polynomial formulas](classifiers/regions.md) and [finite Fringe body](diagrams/fringe.md) use the linked revision of [Fringe](https://github.com/erikmnovak/fringe-format/tree/e99499985f6115502cda6dbc9cbaddfaa0c8c617). Later changes there do not change these rules.

## Extensions

Choose a distinct [selector](fenc.md#6-extensions), give the grammar of the complete part and specify its permitted combinations with the other parts. The following questions determine what a reader needs.

| Part | What the specification must determine |
| --- | --- |
| Source | Which grades exist, when two are equal and how to compare them |
| Target | How to enumerate the finite set of labels, test equality and recover the order, including any unused labels |
| Classifier | Which label each grade receives, including boundaries, and when the assignment preserves order |
| Diagram | The space at every label, the map on every comparison, the field and any coordinate choices needed to recover matrices |

If two parts use the same data, identify which part declares them and how the reader recovers both objects without circular dependencies. Specify how to compare stored data. Give complete examples, expected values at selected grades and comparisons, and cases that violate the rules.
