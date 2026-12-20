# A finite Fringe presentation as the diagram

[Grammar](diagram.ebnf) · [Complete example](../../examples/basic/fringe.fenc) · [Fringe and Fenc](../../guide/fringe.md)

Write `diagram fringe`, then the finite Fringe region definitions, column assignments, row assignments and matrix. Use the field and target already defined by Fenc. The body consumes the rest of the file. Do not repeat the header, field, vertices or relations.

## 1. Reading the body

The following rules of Fringe at [revision e994999](https://github.com/erikmnovak/fringe-format/tree/e99499985f6115502cda6dbc9cbaddfaa0c8c617) define this language.

- Use the [finite domain](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/domains/finite.md) with the Fenc **target** as its poset. For a generated order use its full closure. With `target cells` use numbered vertices. With `target source` retain the finite source labels.
- For the grammar symbol `finite_body`, take `named_region*` or `indexed_region*` from the [finite grammar](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/domains/finite.ebnf) according to the target vertex form. Follow it with `columns rows matrix` from the [core grammar](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/fringe.ebnf).
- Apply the [finite region language](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/languages/finite.md), the [core record rules](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/fringe.md#2-syntax) and the [validity conditions](https://github.com/erikmnovak/fringe-format/blob/e99499985f6115502cda6dbc9cbaddfaa0c8c617/spec/fringe.md#4-validity-conditions). In particular a nonzero entry needs an overlapping column and row region.

For a standalone finite Fringe file, supply `fringe finite`, the Fenc field and a finite declaration of this target order before the body. Replace `relations generated` by generators for the resulting order. The choice of generators does not affect the diagram.

## 2. Interpretation

For each label $a$, retain the columns and rows whose regions contain $a$. The space $N_a$ is the image of the retained submatrix in the coordinates of its retained rows. For $a\le b$, project onto the rows retained at $b$. Every column present at $a$ remains at $b$, so the projected vector belongs to $N_b$.

The row coordinates are ambient coordinates. The file need not choose an independent basis of the image. An implementation may compute one. For a comparison, use the same basis at a vertex every time it occurs, or transport between the bases explicitly.

In [fringe.fenc](../../examples/basic/fringe.fenc), `up(inside)` contains `inside` and `after`, while `down(inside)` contains `before` and `inside`. The single nonzero entry survives exactly at `inside`.
