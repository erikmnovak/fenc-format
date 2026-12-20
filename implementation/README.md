# Implementing Fenc

[File format manual](../FORMAT.md) · [Specifications](../spec/README.md) · [Examples](../examples/README.md) · [Conformance](../conformance/README.md)

A reader can answer many questions about a finite encoding without listing its labels. For example, [merge.fenc](../examples/large/merge.fenc) has 200 billion labels. To find the label of a grade, compute its cell $(i,j)$. If $i\le 100001$, return $(1,j)$. Otherwise return $(i,j)$. The two axes and one contraction record suffice.

These pages give algorithms for reading, checking and writing encodings. The [specifications](../spec/README.md) determine which files are valid and what each answer means. The algorithms are optional. In particular, a file may be valid even when an algorithm for a special case does not apply.

## Where to start

| Task | Method |
| --- | --- |
| Read records and find the label of a grade | [Reading and classification](reading.md) covers lists, source intervals, exact roots, cuts, regions and joins. |
| Compare labels, recover covers or check a diagram | [Finite orders and diagrams](orders.md) covers declared and generated orders, matrices, constant diagrams and finite Fringe presentations. |
| Compute a quotient space or a map | [Quotient coordinates and transport](quotients.md) gives the elimination order and changes of basis. |
| Interpret any planar contraction | [Components and projected paths](collapse.md) gives a reference algorithm and a search for a single comparison. |
| Count labels or find representatives on a large grid | [Intervals of contracted steps](intervals.md) gives a test for when a sweep suffices. |
| Check the order and all parallel paths in that case | [Projecting one column at a time](projection.md) proves the endpoint test and the rule for maps. |
| Check invertibility across many steps | [Testing contracted maps](steps.md) groups the checks by generator and relation grades. |
| Export an encoding and test a conversion | [Writing and comparing files](writing.md) explains what to preserve and how to check the result. |

## Source queries and target queries

Keep the classifier $\pi:Q\to P$ and the diagram $N$ on $P$ available separately. The following operations suffice to query the module at the original grades.

```text
space_at(x)
    check that x belongs to Q
    return space(π(x))

map_at(x, y)
    check that x and y belong to Q and x ≤ y
    return target_map(π(x), π(y))
```

A request for `target_map(a, b)` has its own conditions. Both arguments must be labels and $a\le b$ must hold in the target. A request outside the order has no structure map. Returning a zero matrix would say something different.

For [products of intervals](../spec/domains/product.md), check every coordinate against its type and bounds. Use the declared directions to compare grades. In [radius.fenc](../examples/product/radius.fenc) the points $(2,25)$ and $(3,50)$ both have label 4, but neither precedes the other. Even a correct target lookup would give the wrong answer to this source query if the comparison were omitted.

In [bridge.fenc](../examples/finite/bridge.fenc), the source consists of $p<q$ and $r<s$. The labels are $a,b,b,c$ respectively. The target map from $a$ to $c$ is $[3][2]=[6]$, even though no ordered source pair has those labels. There is no source map from $p$ to $s$. Looking for two source grades to answer every target query would fail here.

Keep counting and iterating over labels separate from these operations. For instance, a reader can compute a quotient map between ordered cells directly, even if it has never counted the target labels.

For a declared target, membership and size come from the vertex declaration. For `target source` use the source vertices. For `target cells` check the index against the product of the axis lengths. For `target image` first check that the proposed pair is in the grid. It is a label exactly when classifying that cell returns the same pair.

## Checking a large contraction

After checking the records and the quotient presentation, the following procedure gives a complete validation of a `collapse` file when the indicated computations finish.

1. Check the [contacts between vertical chains](intervals.md#when-the-method-applies). If either condition fails, switch to the [general construction](collapse.md) for the remaining work.
2. When both conditions hold, apply the [endpoint test](projection.md#the-endpoint-test). A rising endpoint gives a cycle and hence an invalid file.
3. [Test every contracted map](steps.md) for invertibility. If the endpoint and invertibility checks pass, [the column argument](projection.md#why-parallel-paths-agree) establishes agreement on all paths. No further enumeration of the target is needed.

## What has been checked?

Parsing establishes which records were supplied. Validation also checks the [mathematical conditions](../spec/fenc.md#3-validity) on the entire encoding. An implementation can offer queries before completing those checks if it makes the assumptions behind its answers clear.

A counterexample settles a failed condition. A successful sample settles only the queries in that sample. If a method runs out of memory, lacks an exact decision procedure or fails a preliminary test for a shortcut, say which checks remain open. Distinguish those outcomes from a [malformed file or an unknown selector](../spec/fenc.md#5-implementations).
