# Conformance data

[Core rules](../spec/fenc.md) · [Examples](../examples/README.md) · [Files to reject or report as unsupported](rejections.json)

Use these files to test the operations a reader implements. Each [example](../examples/README.md) is valid. For a reader that evaluates diagrams, compare its answers with the queries below. For a validator, also check the files listed in [rejections.json](rejections.json). Matching the listed queries alone does not establish validity.

## Reading an answer key

| Answer key | Examples |
| --- | --- |
| [basic.json](answer-keys/basic.json) | Intervals, a singleton, a lattice and an embedded Fringe diagram |
| [product.json](answer-keys/product.json) | Interval membership, direction, exact roots, ranges and mixed parameters |
| [finite.json](answer-keys/finite.json) | Finite orders, disconnected fibers and unused labels |
| [plane.json](answer-keys/plane.json) | Compression, polynomial cases, a quotient and coordinate transport |
| [large.json](answer-keys/large.json) | A long chain and two targets with 200 billion labels |

A key such as `finite/bridge` names [examples/finite/bridge.fenc](../examples/finite/bridge.fenc). Each entry contains the following queries. Optional lists give individual tests and need not exhaust the objects they describe.

| Member | Value |
| --- | --- |
| `size` | Number of target vertices, including unused vertices |
| `at` | Triples `[grade, label, dimension]` |
| `outside` | Optional tuples outside the source. Each has no label or space. |
| `order` | Optional triples `[x, y, result]` for grades in the source. The Boolean gives the truth of $x\le_Q y$. |
| `maps` | Tuples `[lower, upper, rank, rows]` for target comparisons |
| `incomparable` | Optional pairs of target labels incomparable in either direction |
| `unwitnessed` | Optional target comparisons for which no ordered pair of source grades has those labels |
| `transport` | Optional pairs `[cell, rows]` for the isomorphism from a grid space to its representative |
| `regions` | Optional lists of target vertices in each named Fringe region, in declaration order |

A grade of `fenc finite` is a vertex. Other grades are arrays in parameter order, even for one parameter. A label is a name, an integer or, for `target image`, a pair of cell indices. Use exact integers and strings for fractions and [algebraic roots](../spec/domains/coordinates.md). Coefficients modulo a prime use their least nonnegative representatives.

In [radius.fenc](../examples/product/radius.fenc), `[2,25]` and `[3,50]` both have label 4. The `order` queries in [product.json](answer-keys/product.json) test both directions and give `false` each time. A reader that checks only the target labels would incorrectly return an identity map.

Matrices are arrays of rows. A map from dimension zero to dimension one has rows `[[]]`. A map in the opposite direction has rows `[]`. Read the column count from the source dimension. The entries use the coordinates of the file or the [quotient basis](../spec/diagrams/quotient.md#2-coordinates-and-grid-maps). For the embedded Fringe example the nonzero image uses its single row coordinate.

For instance, `["a","c",1,[[6]]]` in [finite.json](answer-keys/finite.json) tests the matrix of a composite in the **target**. Its presence alongside `["a","c"]` in `unwitnessed` is intentional. [Paths and comparisons](../guide/paths.md) explains the distinction.

## Invalid files and unsupported selectors

[rejections.json](rejections.json) gives paths relative to this directory and a reason for each case. The categories describe the defect. They do not prescribe how a reader organizes its checks or words its diagnostics.

- `parse_invalid` covers [malformed records](invalid/), including truncated lists and blocks of the wrong shape.
- `semantic_invalid` covers failures of a field, poset, classifier or diagram condition. For instance, [square.fenc](invalid/square.fenc) has correctly shaped matrices but unequal composites.
- `unsupported` contains an [unrecognized selector](unsupported/) in one of the four parts. A reader must distinguish an unknown language from a malformed file in a known language.

A reader that implements only some of the specified languages should report which ones it supports. A reader that stopped after parsing, exceeded a resource limit or checked only selected points must not report full validation. See [implementations](../spec/fenc.md#5-implementations).

## Testing a choice of algorithm

[staircase.fenc](../examples/plane/staircase.fenc) and [detour.fenc](../examples/plane/detour.fenc) have the same labels and maps. Only the first satisfies the assumptions of the [interval method](../implementation/intervals.md). Applying the counting formula without those checks gives the wrong answer for [perimeter.fenc](../examples/plane/perimeter.fenc). The [general construction](../implementation/collapse.md) works on all three files.
