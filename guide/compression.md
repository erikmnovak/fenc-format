# From five labels to three

[Examples](../examples/README.md#compression) · [Composing assignments](../spec/classifiers/table.md#composition) · [Equality](../spec/fenc.md#4-equality-and-interchange)

Suppose we want to save the result of two successive reductions of an encoding on the real plane. We need the final assignment of grades to labels and the diagram on those labels. To check that the original and final modules agree, we also need to understand the changes of coordinates made during the reductions.

## The two reductions

In [refined.fenc](../examples/plane/refined.fenc), the cuts $x=0$, $x=1$ and $y=0$ produce six cells. Two already share the label `top`. First combine `east0` and `east1`. Then combine `north` and `top`.

| Cell in file order | Five labels | [Four labels](../examples/plane/diamond.fenc) | [Three labels](../examples/plane/compressed.fenc) |
| --- | --- | --- | --- |
| $x<0$, $y<0$ | `s` | `s` | `s` |
| $x<0$, $y\ge 0$ | `north` | `north` | `top` |
| $0\le x<1$, $y<0$ | `east0` | `east` | `east` |
| $0\le x<1$, $y\ge 0$ | `top` | `top` | `top` |
| $x\ge 1$, $y<0$ | `east1` | `east` | `east` |
| $x\ge 1$, $y\ge 0$ | `top` | `top` | `top` |

In the final encoding the target is the chain `s < east < top`. The following records in [compressed.fenc](../examples/plane/compressed.fenc) retain both intermediate label assignments.

```text
classifier cuts
axis x >= 0 >= 1
axis y >= 0
through 5
labels 1 4 2 5 3 5
through 4
labels 1 2 2 3 4
labels s east top top
```

For example, $(1,-1)$ is in cell 5. The first list sends 5 to 3, the second sends 3 to 2 and the last sends 2 to `east`. Each list acts on the indices produced by the preceding one. The five indices stand for `s east0 east1 north top`. The four stand for `s east north top`.

If only the final assignment matters, the cut at 1 can be dropped. Both sides of it have the same label for each fixed $y$. [direct.fenc](../examples/plane/direct.fenc) uses

```text
classifier cuts
axis x >= 0
axis y >= 0
labels s top east top
```

The two files give the same function on the plane and the same final diagram. They differ as stored data.

## Why the maps agree

Use the [four matrices of the diamond](paths.md#two-ways-to-reach-the-same-label). The maps of the refined diagram on the longer chain are $v,S,LS^{-1}$ in order. On the other chain they are $w,S$. Here

```math
S=\begin{pmatrix}1&1\\0&1\end{pmatrix},\qquad
S^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix},\qquad
LS^{-1}=\begin{pmatrix}1&-1\\1&-1\end{pmatrix}.
```

Use the coordinates of `east0` for the combined `east` space. A vector at `east1` then has to be multiplied by $S^{-1}$. The old arrow from `east0` to `east1` becomes $S^{-1}S=I$. The outgoing map in these coordinates is $(LS^{-1})S=L$.

For the second reduction keep the coordinates of `top`. Multiply a vector from `north` by $S$. This turns the arrow from `north` to `top` into the identity. The old path through `north` contributes $Sw$, which equals $Lv$ by the diamond calculation. Thus the two final cover maps are $v$ and $L$.

More formally, let $h$ send the original labels to the final ones as in the table. Let $T$ be $S^{-1}$ at `east1`, $S$ at `north` and the identity elsewhere. For each original cover $a<b$, with old map $M_{ab}$ and final map $N_{h(a),h(b)}$, we have

```math
T_b M_{ab}=N_{h(a),h(b)}T_a.
```

The equations extend to every comparison by composition. Each $T_a$ is invertible. At each source grade use $T$ at its original label to identify the two pullbacks. This proves that the reductions preserve the module up to isomorphism.

The final file needs neither the old matrices nor the proof. The `through` lists alone would be insufficient to verify the changes of coordinates. An independent check against the original encoding needs the original diagram and a way to recover the identifications.
