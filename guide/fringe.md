# Fringe and Fenc

[Finite Fringe example](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/examples/finite/interval.fringe) · [Fenc example](../examples/basic/fringe.fenc) · [Diagram rules](../spec/diagrams/fringe.md)

A finite Fringe presentation describes a module on a finite poset. To use that module as an encoding of a module on the real line, we also need to know which vertex to use at each real number. Fenc records that assignment.

## The shared diagram

The [finite Fringe file](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/examples/finite/interval.fringe) starts with the following poset and field.

```text
fringe finite
field Q
vertices before inside after
relations 2
  before inside
  inside after
```

In [fringe.fenc](../examples/basic/fringe.fenc) the field appears with the source and the same three vertices appear under `target`. The diagram starts with `diagram fringe`. The rest of the file is the body of the finite Fringe presentation.

```text
diagram fringe
region born = up(inside)
region alive = down(inside)

columns born
rows alive

matrix dense
  1
```

The column occurs at every label greater than or equal to `inside`. The row occurs at every label less than or equal to `inside`. At each label take the image of the matrix restricted to the rows and columns present there.

| Label | Column present | Row present | Image |
| --- | --- | --- | --- |
| `before` | No | Yes | Zero |
| `inside` | Yes | Yes | $\mathbb Q$ |
| `after` | Yes | No | Zero |

Both strict cover maps are zero. The same diagram can therefore be written as in [interval.fenc](../examples/basic/interval.fenc).

```text
diagram matrices
dimensions 0 1 0
maps 0
```

## Recovering the real grades

The classifier in both Fenc files uses `axis t >= 0 >= 2` and `labels before inside after`. Its middle fiber is $[0,2)$. The interval module on the line follows by pulling back the diagram along that assignment. Changing the second cut can change the module on the line without changing the finite Fringe presentation.

To extract a standalone finite Fringe file from `diagram fringe`, write its field and the **target** poset in the finite Fringe preamble, then copy the body. If the target order was generated, give a set of generators for that order. The extracted file describes the finite diagram alone. Keep the Fenc file to retain the source and classifier.
