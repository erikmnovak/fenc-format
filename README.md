# Fenc

Fenc (`.fenc`) is a standalone file format for finite encodings of persistence modules. A file describes a module on a finite partially ordered set and specifies how to recover the spaces and maps at the original grades.

[File format manual](FORMAT.md) · [Specifications and grammars](spec/README.md) · [Examples](examples/README.md) · [Guides](#guides) · [Conformance](conformance/README.md) · [Implementation](implementation/README.md)

## A finite encoding of an interval

Consider the interval module for $[0,2)$. At each real number in the interval the space is $\mathbb Q$. Elsewhere it is zero. The map between any two ordered grades in the interval is the identity. Every other map is zero.

We can describe this module with three labels, `before`, `inside` and `after`. The following is the complete file [interval.fenc](examples/basic/interval.fenc).

```text
# 1. Source and field
fenc
field Q
parameters t

# 2. Target
target
vertices before inside after
relations 2
  before inside
  inside after

# 3. Classifier
classifier cuts
axis t >= 0 >= 2
labels before inside after

# 4. Diagram
diagram matrices
dimensions 0 1 0
maps 0
```

### The four parts of the file

| Part | What it specifies | In this file |
| --- | --- | --- |
| [Source and field](spec/README.md#source-grading-domains) | The original grades, their order and the field of coefficients | A real parameter `t` and rational coefficients |
| [Target](spec/target.md) | A finite poset whose vertices we call labels | The chain `before < inside < after` |
| [Classifier](spec/README.md#classifiers) | An order-preserving map from grades to labels | The two cuts divide the line into three intervals. The labels follow in order from left to right. |
| [Diagram](spec/README.md#diagrams) | A vector space at each label and a linear map for each comparison | The dimensions are 0, 1 and 0, in label order. Both successive maps must be zero, so `maps 0` says there are no matrices to read. |

### Reading a space or a map

Start at `before` and move one place along the chain for each test the grade satisfies. Take the space at the resulting label. For a pair of grades $x\le y$, take the map from the label of $x$ to the label of $y$. This gives the **pullback** of the diagram along the classifier.

For example, at $t=1$ just the first test succeeds, so the label is `inside`. At $t=3/2$ the label is the same. The map from 1 to $3/2$ is therefore the identity of $\mathbb Q$. At 2 both tests succeed, so the label is `after` and the map from 1 to 2 is zero.

### Why keep the classifier?

Change the second test from `>= 2` to `> 2`. Now 2 has label `inside`. The same diagram gives the interval module for $[0,2]$.

![The first classifier excludes 2 from the middle interval. The second includes it. Both include 0.](diagrams/interval.svg)

The [closed interval file](examples/basic/closed.fenc) differs from the original by that one test. We can also keep the original classifier and [write the same diagram as a finite Fringe presentation](examples/basic/fringe.fenc). The [Fringe and Fenc guide](guide/fringe.md) shows why this second change preserves every space and map.

## How much must a file list?

A file can give the labels and matrices individually or describe them by rules. For example, [a diagram on the plane](examples/plane/diamond.fenc) gives four matrices. The two products give the same map from the bottom label to the top. In [a larger example](examples/large/merge.fenc), two generators and one relation determine a diagram on 200 billion labels. Neither the classifier nor the diagram needs a record for each label.

For a direct comparison of the two ways to store an encoding, see [the same five labels written with a rule and with explicit matrices](guide/large.md#writing-the-same-encoding-explicitly).

## Guides

| Question | Guide |
| --- | --- |
| How do we specify which grades exist and which way each parameter runs? | [Radius and density](guide/grades.md) |
| How do the maps on a finite poset determine all the other maps? | [Paths and comparisons](guide/paths.md) |
| What does Fenc add to a finite Fringe presentation? | [Fringe and Fenc](guide/fringe.md) |
| How can we remove labels and preserve the module? | [A compression from five labels to three](guide/compression.md) |
| How can a small file describe a large poset? | [Ranges, joins and contractions](guide/large.md) |

For the record syntax, see the [file format manual](FORMAT.md). The [specification index](spec/README.md) collects the mathematical conditions and grammars. The [conformance data](conformance/README.md) give expected results for the examples and explain which files a reader should reject.

The [implementation guide](implementation/README.md) gives algorithms for reading, checking and writing encodings, including how to answer queries without listing the entire target.

## Contributions

To propose a change to the core or a new source, classifier or diagram language, [open an issue](https://github.com/erikmnovak/fenc-format/issues/new) with an example and the spaces and maps it should determine.
