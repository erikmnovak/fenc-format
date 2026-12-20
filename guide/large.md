# Ranges, joins and contractions

[File format manual](../FORMAT.md) · [Planar classifiers](../spec/classifiers/planar.md) · [Quotient diagrams](../spec/diagrams/quotient.md)

A long list of vertices is easy to shorten when it follows a pattern. A long list of matrices raises a different question. Can we recover the space at a label and the map on a comparison from a smaller set of data?

## A chain of 20,000 vertices

[chain.fenc](../examples/large/chain.fenc) gives a chain, assigns its two halves to different labels and supplies a single matrix over the field of five elements.

```text
fenc finite
field Fp 5
vertices 20000
relations chain

target
vertices 2
relations chain

classifier table
labels 1*10000 2*10000

diagram matrices
dimensions 2*2
maps 1
map 1 2
matrix diagonal
  1 -1
```

The first 10,000 vertices have label 1 and the remaining 10,000 have label 2. Both spaces have dimension two. Within either half the map is the identity. From the first half to the second, it sends $(u,v)$ to $(u,-v)$. For instance, the map from 10,000 to 10,001 sends $(1,1)$ to $(1,4)$.

The same [finite order conventions](../spec/target.md#1-vertices-and-declared-relations) apply to a target. For example, [pairs.fenc](../examples/finite/pairs.fenc) uses `relations grid 2 3` on one side of the classifier and two chain records and a `pairs` record on the other. They give the same order on six numbered vertices.

## Nine cells and five labels

Consider two generators over the field of two elements. The first appears at cell $(2,1)$ and the second at $(1,2)$. At $(3,3)$ impose $e_1+e_2=0$. A generator or relation remains available at every greater cell. The [full grid](../examples/plane/grid.fenc) keeps all nine cells. The following file [joins.fenc](../examples/plane/joins.fenc) uses the same generator and relation records to determine both the classifier and the diagram.

```text
fenc
field Fp 2
parameters x y

target image
classifier joins
axis x >= 0 >= 1
axis y >= 0 >= 1

diagram quotient
generators 2
  2 1
  1 2
relations 1
  3 3 2
    1 1
    2 1
```

At a cell collect the birth indices of all available generators and relations. Include $(1,1)$. Take the maximum in each coordinate. The resulting pair is the label. It is the least cell with the same available records.

![Nine grid cells have five distinct labels. The two generator labels have dimension one, their join has dimension two and the final relation leaves dimension one.](../diagrams/joins.svg)

For example, $(3,2)$ has both generators and no relation. Their birth indices have join $(2,2)$, so these two cells have the same label. At $(3,3)$ the relation identifies $e_2$ with $e_1$. The map from label $(2,2)$ to label $(3,3)$ sends $(u,v)$ to $u+v$. In these bases the matrix is

```math
\begin{pmatrix}1&1\end{pmatrix}.
```

The [counting rule for joins](../spec/classifiers/planar.md#counting-without-listing-the-labels) uses the first occupied position in each row and column. It can count the distinct labels without constructing the grid.

## Writing the same encoding explicitly

In [explicit.fenc](../examples/plane/explicit.fenc), the five pairs become numbered labels. The numbers follow the order of the columns in this table.

| Pair | $(1,1)$ | $(2,1)$ | $(1,2)$ | $(2,2)$ | $(3,3)$ |
| --- | --- | --- | --- | --- | --- |
| Number | 1 | 2 | 3 | 4 | 5 |
| Dimension | 0 | 1 | 1 | 2 | 1 |

To convert the classifier, visit the nine cells in file order. Replace the join at each cell by its number. For each fixed first index, read the second index from 1 to 3.

```text
labels (
  1 3 3
  2 4 4
  2 4 5
)
```

Projecting grid steps gives the same order under the renaming. To convert the diagram, list the dimensions and compute the maps on covers. The two arrows from label 1 start at a zero space. The two arrows into label 4 are the coordinate inclusions, and the arrow from 4 to 5 adds the coordinates. These three matrices suffice.

The two files describe [isomorphic encodings](../spec/fenc.md#4-equality-and-interchange). The explicit file no longer records which generators and relations produced those matrices. Recovering the original presentation from the matrices would require additional information.

## Contracting a step can change coordinates

A contraction puts the two ends of a grid step in the same fiber. The step must induce an isomorphism. In [transport.fenc](../examples/plane/transport.fenc) a generator $e_2$ is available throughout. A second generator $e_1$ and the relation $e_2=2e_1$ appear at $(3,1)$. Consider the last two cells.

| Cell | Basis in the grid diagram | Label after contraction |
| --- | --- | --- |
| $(2,1)$ | $e_2$ | $(2,1)$ |
| $(3,1)$ | $e_1$ | $(2,1)$ |

The forward step sends the coordinate 1 to 2. To express a vector at $(3,1)$ in the coordinates of the representative $(2,1)$, divide its coordinate by 2. In those coordinates the step is the identity. Simply equating the coordinates at the two cells would change the map.

A file with many contractions must give consistent identifications along all contracted paths. The projected arrows must also compose consistently on the target. The [transport rules](../spec/diagrams/quotient.md#3-transport-and-maps) specify both tests.

## A diagram on 200 billion labels

[grid.fenc](../examples/large/grid.fenc) has a million cells along one axis and 200,000 along the other. It uses `diagram constant 1`. To see how the same number of labels can support changing dimensions and maps, consider [merge.fenc](../examples/large/merge.fenc).

```text
fenc
field Fp 2
parameters x y

target image
classifier collapse
axis x range 0 1 499999
axis y range 0 1 499999
contracts 1
  x 1..100001 1..500000

diagram quotient
generators 2
  1 1
  100002 1
relations 1
  100002 250002 2
    1 1
    2 1
```

Each axis has 499,999 cuts and 500,000 cells. In each row the contraction joins columns 1 through 100,001, replacing those columns by one. The remaining columns keep their indices. Each row therefore has $500{,}000-100{,}000=400{,}000$ labels. Across all rows there are exactly $200{,}000{,}000{,}000$ labels.

The first generator is present everywhere. Every contracted step is to the left of the second birth, so all those steps carry the identity. Since the same columns are contracted in each row, the target is a product of two chains. The remaining births give only three possibilities for the space.

| Source grade | Cell | Label | Basis |
| --- | --- | --- | --- |
| $(99999,0)$ | $(100001,2)$ | $(1,2)$ | $e_1$ |
| $(100000,0)$ | $(100002,2)$ | $(100002,2)$ | $e_1,e_2$ |
| $(100000,250000)$ | $(100002,250002)$ | $(100002,250002)$ | $e_1$ |

Along the first comparison $u$ goes to $(u,0)$. Along the second, $(u,v)$ goes to $u+v$. The composite is the identity. All maps follow from inclusion of generators and passage to the quotient, so the two routes around every grid square agree.

These queries use only the cuts, the one rectangle and the three birth records. For arbitrary overlapping rectangles, determining a component or comparing two labels can require more work. A short file by itself gives no bound on the cost of those operations.

The implementation guide explains how to [index joins](../implementation/reading.md#joins-without-listing-the-image), [count components using intervals](../implementation/intervals.md) and [compare two labels](../implementation/collapse.md#searching-for-one-comparison).
