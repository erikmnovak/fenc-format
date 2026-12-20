# Components and projected paths

[Implementation](README.md) · [Collapse specification](../spec/classifiers/planar.md#2-collapse) · [Quotient maps](quotients.md)

For `classifier collapse` the contracted steps determine which cells have the same label. All increasing steps determine which labels are comparable. The following construction works for arbitrary rectangles. It also gives a reference for testing algorithms that avoid listing the cells.

## Building the components

Let the axes be `x y`, with $m$ columns and $n$ rows. Both spans in a contraction record follow parameter order, even when the named direction is `y`.

| Record | Steps included |
| --- | --- |
| `x l..r b..t` | $(i,j)\to(i+1,j)$ for $l\le i<r$ and $b\le j\le t$ |
| `y l..r b..t` | $(i,j)\to(i,j+1)$ for $l\le i\le r$ and $b\le j<t$ |

Check both spans before dropping a rectangle that contributes no steps. Take unions, so overlaps and repeated records count once.

If the grid fits in memory, use one array of horizontal steps and one of vertical steps. Each row in the table describes a rectangle in the corresponding array. A difference array handles $C$ records in $O(C+mn)$ time. For each nonempty rectangle of step indices, add one at the lower left, subtract one just beyond each upper bound separately and add one just beyond both bounds. Allow a border for those updates. Take prefix sums along both axes. A positive count marks a contracted step.

Visit every cell. Starting at each unvisited cell, traverse the marked steps in **both** directions. Record the smallest pair in lexicographic order, comparing the first index first. Assign it to every member of the component. This includes isolated cells. A disjoint set data structure also works if it tracks the minimum pair separately from the root used to balance each tree.

## Checking the diagram

1. For every contracted step, compute the grid map and check invertibility. In each component choose a spanning tree rooted at the representative. Set its transport to the identity. Propagate [transports](quotients.md) along the tree.
2. For every contracted step $p\to q$, including those outside the tree, check $T_qM_{pq}=T_p$. These equations make transport along any contracted path independent of the route.
3. Visit **every increasing grid step** $p\to q$. Compute $T_qM_{pq}T_p^{-1}$. For equal labels require the identity, even on an unmarked step. Otherwise keep the arrow between the labels. Require identical matrices for all occurrences of each ordered pair.
4. Reject cycles through distinct labels. Apply the [path test](orders.md#matrices-and-paths) to the remaining arrows. Include comparisons with paths longer than one step before discarding any redundant arrows.

Component traversal and constructing the list of projected steps take $O(mn)$ time and space. Matrix calculations and comparing paths have separate costs. On a large grid, first check whether the [interval method](intervals.md) and the [test for contracted maps](steps.md) apply.

## Searching for one comparison

In [projected.fenc](../examples/plane/projected.fenc) the step $(1,2)\to(2,2)$ gives $(1,2)<(2,1)$ in the target. Comparing the representatives coordinatewise would miss it.

An exact search can stay on the grid. Allow every upward and rightward step. Allow a downward or leftward step precisely when the corresponding step is contracted. Start at the first representative and search for the second. Every such route projects to a target path, since backward steps stay in a label. Conversely, between successive witnesses of a target path one can walk inside their common component. This lifts any target path to a route between its representatives.

### One threshold per column

Once row $j$ is reachable in column $i$, every higher row there is reachable. Store the smallest reachable row $s_i$, initially $n+1$ for an unreached column. Write $H_i$ for the rows of horizontal contractions between columns $i$ and $i+1$. The bottom of a vertical chain is the lowest row reachable by consecutive contracted downward steps.

```text
lower(i, j)
    if j < s[i]
        s[i] = j
        enqueue i unless already queued

lower(start column, start row)
while the queue is nonempty
    remove a column i
    j = bottom of the vertical chain containing (i, s[i])
    s[i] = j
    if i < m, lower(i + 1, j)
    if i > 1 and H[i - 1] contains a row at least j
        k = first such row
        lower(i - 1, k)
```

The destination $(u,v)$ is reachable exactly when $s_u\le v$. Lowering a threshold always follows allowed steps. At termination each reachable suffix is closed under downward steps, since its bottom cannot descend further. Its lowest row can move right. The first possible crossing to the left reaches all rows obtainable by later crossings. Thus the suffixes contain the entire search result.

This uses $O(m)$ thresholds and queue entries in addition to the step index. Each column can improve at most $n$ times. The worst case still allows $mn$ improvements. The [interval index](intervals.md#finding-a-representative) supplies the two lookups even when the matching test fails.

For a matrix query, retain a predecessor and the intervening segments for each improvement, or repeat the search with paths. A backward step uses the inverse grid map. Compose along the recovered route from representative to representative. Saving all route information can cost more than saving just the thresholds.
