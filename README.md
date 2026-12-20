# Fenc

Fenc (`.fenc`) is a file format for **finite encodings of persistence modules**.

A finite encoding describes a persistence module using a module on a finite partially ordered set and an order-preserving map called the **classifier**. The classifier assigns each original grade to a vertex of the finite poset. To recover the space at a grade, take the space at its vertex. To recover the map between two comparable grades, take the structure map between their vertices.

## Why record the classifier?

Consider the chain `before < inside < after`. The [finite Fringe presentation](https://github.com/erikmnovak/fringe-format/blob/main/examples/finite/interval.fringe) puts a one-dimensional rational vector space at `inside` and the zero space at the other two vertices.

On the real line, send grades below 0 to `before`, grades in `[0, 2)` to `inside` and grades at or above 2 to `after`. This gives the interval module for `[0, 2)`. If we send 2 to `inside` instead, the interval becomes `[0, 2]`. The module on the three vertices stays the same.
