# Finite orders and diagrams

[Implementation](README.md) · [Target specification](../spec/target.md) · [Paths and comparisons](../guide/paths.md)

The order determines which pairs have maps. A generator for an order, a cover in that order and a comparison obtained by transitivity can require different treatment when reading a diagram.

## Generating an order

Begin with every declared vertex, even if it occurs in no edge or receives no grade. Keep the declaration order for reading lists. A separate topological order puts each vertex before its strict successors.

For a declared order, check bounds and reject explicit loops. Expand `chain` and `pairs` records as needed. Repeated and implied edges are allowed. The declaration `relations chain` specifies the entire order, whereas `chain 1..3` in a list contributes just two edges. A chain or a product of chains admits direct comparison by indices or tuples. No graph allocation is necessary in those cases.

For `relations generated`, project the following pairs through the classifier.

| Domain of the assignment | Pairs to project |
| --- | --- |
| Finite poset | Covers, or any set of edges generating its order |
| Grid of cuts | Increasing unit steps |
| Polynomial cases | [Pairs with comparable witnesses](reading.md#polynomial-regions) |

Discard projected loops when constructing the order. Retain any witnesses needed for [checking maps](collapse.md#checking-the-diagram). A topological sort detects cycles through distinct labels. Reachability in the resulting graph, including paths of length zero, gives the order. For a declared target, check each projected pair against the declared order and keep any additional comparisons.

For a single comparison a graph search costs at most $O(V+E)$ for $V$ vertices and $E$ distinct edges. For many comparisons, process vertices in reverse topological order and take the union of the successor sets of their outgoing neighbors, including the neighbors themselves. Bit sets allow fast unions at a cost of up to $V^2$ bits.

## Finding covers

A strict comparison $a<b$ is a cover if no third vertex lies strictly between them. Each cover must occur among the generating edges, since a longer path would give such a vertex.

For each $a$, examine its distinct outgoing neighbors in topological order. When an unmarked neighbor $b$ appears, emit the cover $(a,b)$ and mark $b$ and all its descendants. Skip already marked vertices during the search. Clear the marks before moving to the next $a$. A marked neighbor is reachable through an earlier neighbor. Conversely, every indirect path starts with an earlier neighbor whose descendants have already been marked.

With sorted adjacency lists this costs $O(V(V+E))$ time and $O(V)$ additional working space. A product of chains has a simpler rule. Increment one coordinate by one, leaving the others fixed.

## Matrices and paths

Match [matrix blocks](../spec/diagrams/matrices.md) by endpoints. Require one block for each cover between positive dimensions, including a zero map between those spaces. For a cover incident to a zero space, supply the forced map internally and reject a block in the file. Preserve the shape, even when the matrix has no entries.

The columns correspond to the source basis and the rows to the destination basis. Test sparse coordinates for duplicates and reduce coefficients in the field. A `matrix constant` record fills a single matrix. A `diagram constant` record gives the same space everywhere with identity maps, so there are no products to check.

For an explicit diagram use the following test. It works on a graph of covers or on any acyclic graph of generating arrows with assigned matrices. In the latter case keep direct arrows even if there is also a longer path.

```text
for each starting vertex s
    mark every vertex unreached
    set F[s] to the identity of dimension d[s]
    mark s reached
    for u in topological order
        if u is unreached, continue
        for each arrow u → v with matrix A
            candidate = A F[u]
            if v is reached, require candidate = F[v]
            otherwise set F[v] = candidate and mark v reached
```

Each path to $v$ ends with an incoming arrow. By the time the search uses $v$, it has compared the products for all possible last arrows. Induction gives agreement on all paths. A zero map must count as reached. In [long-paths.fenc](../conformance/invalid/long-paths.fenc) the two paths from `a` to `f` give $[1]$ and $[2]$. They have the same rank and there is no diamond of covers.

For maximum dimension $d$, this uses $O(V(V+E))$ graph operations and at most $O(VE d^3)$ field operations with ordinary dense multiplication. Reuse the $O(V)$ marks and $O(Vd^2)$ scalar slots between starts. These bounds count exact field operations. Rational numerators and denominators can grow. For the [empty target](../examples/finite/empty.fenc) there are no starts.

## Finite Fringe diagrams

Interpret the [Fringe body](../spec/diagrams/fringe.md) on the resolved target order. Check the column upsets, row downsets and overlap for every nonzero entry. An [empty overlap](../conformance/invalid/fringe-overlap.fenc) can make an entry invisible at every grade.

At label $a$, retain the columns and rows whose regions contain $a$. Select independent columns spanning the image of this submatrix and put them in a matrix $B_a$. Keep their order and the indices of the retained rows. The number of columns of $B_a$ is the dimension at $a$.

For $a\le b$ let $P_{ab}$ keep only the rows at $b$ in their original order. Solve for $X$ in

```math
B_b X=P_{ab}B_a.
```

Each column present at $a$ remains present at $b$, so a solution exists. Independence of the columns of $B_b$ gives uniqueness. The rank of the map is the rank of $P_{ab}B_a$. Row projections compose, so these maps agree along every path as long as the same basis is used at each occurrence of a label.
