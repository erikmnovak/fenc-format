# Which comparisons need a map?

[Manual](../FORMAT.md) · [Generated orders](../spec/target.md#2-generated-relations) · [Matrix rules](../spec/diagrams/matrices.md)

In [bridge.fenc](../examples/finite/bridge.fenc), `p < q` and `r < s` are the only strict comparisons in the source. Both `q` and `r` have label `b`. They lie on different chains, so the fiber of `b` is disconnected.

![The two middle grades have the same label. The two arrows in the target compose even though the source arrows do not.](../diagrams/bridge.svg)

The first chain requires `a < b`. The second requires `b < c`. Every target order compatible with the assignment must therefore include `a < c`. No pair of comparable source grades has labels `a` and `c`.

The diagram still needs that map. It is multiplication by $3\cdot2=6$. It has no separate block because `a < c` factors through `b`. In [unwitnessed.fenc](../examples/finite/unwitnessed.fenc) the space at `b` is zero, so the same factorization forces the map from `a` to `c` to be zero even though both endpoints have dimension one.

A declared target can contain further comparisons. In [extra.fenc](../examples/finite/extra.fenc) the source has no strict comparisons, but the target declares `a < b`. That comparison is a cover and both spaces have positive dimension. The file must supply its matrix. Replacing the order by `relations generated` would remove this comparison and change the encoding.

## Two ways to reach the same label

In [diamond.fenc](../examples/plane/diamond.fenc), increasing $x$ or $y$ from a negative number to zero crosses one of two cuts. Starting in the lower left region, we can cross either cut first.

![The signs of the two coordinates select four labels. In the diamond the two routes from s to top have composites Lv and Sw.](../diagrams/diamond.svg)

The two maps from `s` are columns $v$ and $w$. The two maps into `top` are $L$ and $S$. Reading the four matrix blocks gives

```math
v=\begin{pmatrix}1\\1\end{pmatrix},\quad
w=\begin{pmatrix}0\\1\end{pmatrix},\quad
L=\begin{pmatrix}1&0\\1&0\end{pmatrix},\quad
S=\begin{pmatrix}1&1\\0&1\end{pmatrix}.
```

Along the path through `east`, the image of 1 is $Lv=(1,1)^{\mathsf T}$. Along the path through `north` it is $Sw=(1,1)^{\mathsf T}$. Thus a single map works for `s < top`.

Now change the upper right entry of $S$ to 2. The second path sends 1 to $(2,1)^{\mathsf T}$. Every dimension and rank stays the same. The [modified file](../conformance/invalid/square.fenc) is invalid because the two maps disagree.

## Why diamonds alone do not suffice

The target in [long-paths.fenc](../conformance/invalid/long-paths.fenc) consists of two chains with common endpoints.

| Chain of covers | Successive scalars | Product |
| --- | --- | --- |
| `a < b < c < f` | 1, 1, 1 | 1 |
| `a < d < e < f` | 1, 1, 2 | 2 |

No two distinct paths of length two have the same endpoints. Checking only such paths would accept the file. The two products from `a` to `f` disagree.

One way to check a finite diagram is to start at each label in turn. Visit its successors in an order that places every predecessor first. At each successor, compare the products obtained along all incoming covers from vertices already reached. Once they agree, keep one product and continue. Every path ends in one of those covers, so this checks all path lengths. See [composition](../spec/diagrams/matrices.md#3-composition).
