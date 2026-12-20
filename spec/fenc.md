# Fenc core

[Specification index](README.md) · [Grammar](fenc.ebnf) · [File format manual](../FORMAT.md)

A Fenc file determines a source poset $Q$, a finite target poset $P$, an order-preserving map $\pi:Q\to P$ and a diagram $N$ of finite dimensional vector spaces over a field $k$ on $P$. We call $\pi$ the **classifier** and the vertices of $P$ **labels**. The definition allows any source poset. A particular file uses one of the [source grading domains](README.md#source-grading-domains) with a finite description. Only the target must be finite.

## 1. What the encoding determines

For a comparison $a\le b$ in the target write $N_{ab}:N_a\to N_b$ for its linear map. The diagram satisfies

```math
N_{aa}=\mathrm{id}_{N_a},\qquad N_{bc}N_{ab}=N_{ac}\quad(a\le b\le c).
```

The **pullback** is the persistence module on $Q$ given by

```math
(\pi^*N)_x=N_{\pi(x)},\qquad (\pi^*N)_{xy}=N_{\pi(x),\pi(y)}\quad(x\le y).
```

Monotonicity gives the required target comparison. The two identities above then hold on the source as well. If $\pi(x)=\pi(y)$, the map for $x\le y$ is the identity, even at a zero space. For incomparable grades the file specifies no source map, even when their labels are comparable.

Every source grade has exactly one label. A label may have no preimage unless the target form specifies otherwise. Give a space at every label, including unused labels, and a map for every target comparison. No condition of minimality applies.

The **fiber** of $a$ is the set of grades with label $a$. It may be disconnected. It is order convex since $x\le y\le z$ and $\pi(x)=\pi(z)$ force $\pi(y)$ to equal both. [Two disjoint chains](../examples/finite/bridge.fenc) give a disconnected fiber and a target comparison with no direct source witness.

## 2. Records

Read the following four parts in order. There is one source, one target, one classifier and one diagram. Each consumes exactly the records its rules prescribe. A file ends after the diagram. Only whitespace and comments may follow.

| Part | Opening record | What follows |
| --- | --- | --- |
| [Source and field](README.md#source-grading-domains) | `fenc`, `fenc lattice`, `fenc product` or `fenc finite` | `field Q` or `field Fp` *p*, then parameters or a finite order |
| [Target](target.md) | `target`, `target source`, `target cells` or `target image` | Only plain `target` takes a vertex declaration and a relations record |
| [Classifier](README.md#classifiers) | `classifier` and a language name | The rule for assigning labels to grades |
| [Diagram](README.md#diagrams) | `diagram` and a language name | The spaces and structure maps on the target |

The target may use data written later. For example, in [joins.fenc](../examples/plane/joins.fenc), read the axes and the list of generator and relation grades first. These give the classifier and its image. Compute the diagram from the same presentation. Shared data have one declaration and one interpretation.

### Allowed combinations

| Target | Source and classifier | Diagram |
| --- | --- | --- |
| `target` with declared or generated relations | `fenc finite` with `table`, any parameters with `cuts` and assignments, or only real parameters with `regions` | `matrices`, `constant` or `fringe` |
| `target source` | `fenc finite` with `identity` | `matrices`, `constant` or `fringe` |
| `target cells` | Any parameters with `cuts` and no assignments | `matrices`, `constant` or `fringe`. For two parameters also `quotient` |
| `target image` | Two parameters with `joins` or `collapse` | `quotient` |

The table lists all combinations of the languages defined here. Parameters come from `fenc`, `fenc lattice` or [`fenc product`](domains/product.md). The last form allows real and integer parameters in the same file. See the [index](README.md) for each grammar. Language names are case sensitive.

### Lines and lists

Use UTF-8 without a byte order mark or NUL. End lines with LF or CRLF. The final line ending is optional. Discard the first `#` on each line and everything after it. Outside comments use printable ASCII, spaces, tabs and the stated line endings. Trim spaces and tabs at each end and ignore empty lines.

A nonempty line gives one record. In a parenthesized list or `case` formula, join subsequent lines with one space while parentheses remain open. Open the parentheses on the first line of the record and close each opening parenthesis. Lists have one pair around the whole list. Separate items by whitespace and do not nest lists. An [interval](domains/product.md) or a [root](domains/coordinates.md) is a single token. Its punctuation never opens or closes a list or continues a record. The expression language of a formula and the [Fringe body](diagrams/fringe.md) have their own parentheses.

Separate consecutive fields with spaces or tabs. Keep a number, an identifier, a range such as `2..7` and a repetition such as `a*3` each in one token. Counts refer to logical records before any ranges or repetitions expand unless the record defines a list length. Count list elements after expansion. All indices start at 1.

### Names and fields

A name begins with an ASCII letter or underscore and continues with ASCII letters, digits or underscores. Reserve `true`, `false`, `and`, `or` and `not`. Other keywords are special only where the grammar calls for them. Source and target names have separate scopes. In a final `labels` list use target names, even if the same names occur in the source.

Unsigned numbers use decimal digits. Leading zeros are allowed. A signed integer may begin with `+` or `-`. A rational is a signed integer or a signed numerator followed by `/` and a positive unsigned denominator. Use exact values. For example, `1/10` is rational and `0.1` is invalid. No fixed machine word size limits the meaning of an integer.

`field Q` uses rational coefficients. In `field Fp` *p*, require a prime $p$ and integer coefficients. Reduce them modulo $p$ before testing zero, invertibility or equality. The field controls linear algebra only. Evaluate [real coordinates](domains/coordinates.md) and polynomial tests over the reals. In particular, never reduce the coefficients of a root polynomial modulo $p$.

## 3. Validity

The [source](README.md#source-grading-domains) and [target](target.md) must be posets. The target must be finite. A classifier must be total, single valued and monotone on its entire source. In particular, checking selected grades cannot establish that a collection of predicates partitions the source.

A diagram must determine all spaces, all maps between comparable labels and their common field. Check dimensions and the two diagram laws in section 1. With generating arrows, require that they generate the whole target order and that any two paths with the same endpoints have equal composites. Include paths of length zero. These conditions give exactly one map for each comparison. Every path has the prescribed endpoints, and concatenation gives the composition law.

### When source maps define target maps

Some diagrams start with a module $M$ on a source or on a finite subdivision of it. For each point $x$ they specify or derive an isomorphism $T_x:M_x\to N_{\pi(x)}$. A **witness** for $a\le b$ is a pair $x\le y$ with $\pi(x)=a$ and $\pi(y)=b$. The arrow it supplies is

```math
T_y M_{xy} T_x^{-1}:N_a\longrightarrow N_b.
```

Require identities within a fiber, equal maps for repeated witnesses and equal composites along all paths with the same endpoints. If the witnesses generate the target order, these tests are necessary and sufficient to define the target maps with the stated identifications. Indeed, compose along any path. The path condition makes the result unique and the witness formula gives $N_{\pi(x),\pi(y)}T_x=T_yM_{xy}$. For a larger declared order, the other comparisons need maps as well.

[Why paths matter](../guide/paths.md) gives an example where checking each witness separately misses an inconsistency. [Quotient diagrams](diagrams/quotient.md) specify the isomorphisms used in the planar languages.

## 4. Equality and interchange

There are three different comparisons one can make between files.

### Equality of stored data

Compare the selected forms and their data after parsing, expanding list shorthand and interpreting scalars. Ignore comments, layout and equivalent spellings of numbers. Preserve names, declaration order, intermediate assignments and the selected source, target, classifier and diagram forms. Compare declared orders by their closures, axes by their expanded tests, maps by endpoints and matrices by entries.

For `fenc product` fill in omitted intervals and directions with their [defaults](domains/product.md#1-parameters-and-intervals). Preserve each parameter type, direction, endpoint and inclusion flag. Compare finite bounds and thresholds by exact value. Preserve the comparison operator of each test. Thus `> 2` and `>= 3` on integers give the same subset but different stored tests.

Compare formulas as parsed expressions. Preserve the sequence of cases, contractions, generators and relations. Within a linear relation compare coefficients by generator index. Within an embedded Fringe body use its presentation equality. Identical bytes are sufficient but unnecessary.

### Isomorphism of encodings

Fix a source and a field. For $(P,\pi,N)$ and $(P',\pi',N')$ require an order isomorphism $h:P\to P'$ with $h\pi=\pi'$. At every label $a$, including unused labels, require a linear isomorphism $B_a$ compatible with every comparison. In symbols,

```math
B_a:N_a\longrightarrow N'_{h(a)},\qquad
B_bN_{ab}=N'_{h(a),h(b)}B_a\quad(a\le b).
```

The source here consists of the grades and their order. For instance, `fenc` with `parameters t` and `fenc product` with `parameter t real` give the same source, though their stored forms differ. Restricting the line to a ray changes the set of grades. Reversing the whole line changes its order.

For example, the [implicit](../examples/plane/joins.fenc) and [explicit](../examples/plane/explicit.fenc) descriptions of a diagram on five labels give isomorphic encodings. Their classifier and diagram forms differ, so their stored data differ. The [conversion](../guide/large.md#writing-the-same-encoding-explicitly) identifies each label and matrix.

### Isomorphism of pullbacks

Require a natural isomorphism of the two diagrams on $Q$. It need not arise from any correspondence between the target vertices. [Removing two labels](../guide/compression.md) changes the encoding while preserving its pullback up to isomorphism.

### What a writer preserves

A writer preserving stored data retains the supplied coordinates and choices. A conversion that changes bases must transport all incident maps consistently. An encoding need not name an external module, the algorithm that computed it or a certificate of optimality. Claiming that it encodes a particular external module requires justification of the pullback identification.

## 5. Implementations

Distinguish parsing, mathematical validation and evaluation. State which forms and operations a program supports. A reader may answer selected queries without constructing every vertex or map. A proof from the defining rules may establish a condition for all grades at once. Sampling alone cannot certify universal conditions.

Report an unrecognized selector of the [specified form](#6-extensions) as unsupported. Reject an illegal combination of known selectors, a malformed record of a known form or a failed mathematical condition as invalid. A program that has not established validity must not report the file as fully validated. A resource limit or an unsupported operation does not make an encoding invalid. See [conformance](../conformance/README.md).

## 6. Extensions

The selector after `fenc`, `target`, `classifier` or `diagram` chooses the form of that part. Only `fenc` and `target` may appear alone, with the meanings given in [section 2](#2-records). For a known selector, apply the grammar of the selected form. Neither an unknown selector nor a missing required selector permits a reader to assume a default.

A selector is one or more words separated by dots. Each word begins with a lowercase ASCII letter and continues with lowercase ASCII letters, digits or hyphens. A malformed selector is invalid. Single words and the prefix `fenc.` are reserved for specifications defined here. An independent specification can use a prefix under a domain name its publisher controls, as in the [examples of unsupported selectors](../conformance/unsupported/). Selectors are identifiers. They never direct a reader to download data or execute code.

A new form must leave the meaning of existing files unchanged. An incompatible change to a form requires a distinct selector. An incompatible change to the four parts or the pullback rule requires a distinct initial keyword. Corrections that preserve the validity and meaning of existing files keep the same selectors. See [defining a new form](README.md#extensions).
