## Graph types

The **original graph** is the graph that is relevant to the user. It is a directed graph with **string labels** in its nodes. A **position** in the original graph is the combination of information required to specify a single character. In the simple case, the position contains just the **identifier** of a node and the **offset** within the label of the node. The position may contain other information, such as node **orientation** (forward or reverse complement) or a **haplotype** identifier.

The **input graph** is a directed graph with **character labels**. As the name suggests, it is the graph that is given to GCSA as input. It can be useful to think the input graph as a **finite automaton**, encoding information of type "If we are in node *x* and observe character *c*, which nodes we can end up in?". Each **node** of the input graph corresponds to a position in the original graph. Each node must have at least one **incoming edge** and one **outgoing edge**. For best results, nodes on unary paths should have successive identifiers.

GCSA transforms the input graph into a **path graph**, which is then indexed. The nodes of the path graph are called **path nodes**. Each of them corresponds to a set of **paths** in the input graph, and the **key** of the path node is the same as the label of those paths. The set of keys must be **prefix-free**: no key is a prefix of another. The **order** of the path graph is similar to the order of a **de Bruijn graph**. It defines an upper bound for query length in GCSA. Longer queries can be supported, but they may result in **false positives**.

The final path graph is a **maximally pruned de Bruijn graph**. It is a **generalization** of the de Bruijn graph, where node keys may be shorter than the order *k* of the graph. If string *X* is the **shortest common prefix** of keys *Y* in the de Bruijn graph, such that the **value set** (the **set of start nodes** for the corresponding paths in the input graph) is identical for all keys *Y*, then we use string *X* as a key.

## Further constrains

GCSA assumes that each node of the input graph has at least one **incoming edge** and at least one **outgoing edge**. To guarantee this, we may have to add two kinds of sentinel nodes to the graph. If sentinel nodes are necessary, we add a chain of *1* to *k* **source nodes** and a chain of *k* **sink nodes**, where *k* is the length of the **input paths** (see below).

If node *v* has no incoming edges, we add an edge from the last source node to node *v*. Similarly, if node *v* has no outgoing edges, we add an edge from *v* to the first sink node. We also add an edge from the last sink node to the first source node. Finally, if the last source node has no outgoing edges or the first sink node has no incoming edges, we add and edge from the last source node to the first sink node.

The source and sink nodes must have **distinct labels** not used in the actual nodes. The `Alphabet` object must map them to values that are smaller and larger, respectively, than for any real character. At the moment, these comp values are assumed to be `0` and `6`.

## Construction and queries

GCSA construction sees the input graph as a set of short **input paths**, and transforms the graph into higher-order path graph using **prefix-doubling**. The higher-order graph is then indexed. Each input path has a **label**, a **start node**, and a set of **extension nodes**. If path *B* starts from an extension node of path *A*, path *AB* is a valid path in the input graph.

**Path nodes** are identified by the **ranks** of their keys in **lexicographic order**. All paths having the same label are represented by the same path node. A path node **matches** pattern *P*, if its key **prefix-matches** the pattern (one of the two strings is a prefix of another). Given the lexicographic rank of a path node, GCSA can find the **identifiers** of the start nodes of the paths corresponding to the path node. The default mapping between node identifiers in the input graph and **positions** in the original graph is handled by `Node`.

GCSA is similar to a **de Bruijn graph** with a **mapping** from path nodes (nodes of the de Bruijn graph) to positions in the original graph. The index works correctly, as long as **query length** does not exceed the **order** of the path graph. Longer queries may produce **false positives**.

## Indexing subgraphs

GCSA2 always indexes a **single graph**. However, it is possible to index **multiple subgraphs**  of the input graph independently at the same time, and combine the subgraphs into a single index. In the general case, the subgraphs must be **disjoint** (e.g. chromosomes), except for the source/sink nodes. Paths will not cross from one subgraph into another during prefix-doubling. Merging the path graphs into a single maximally pruned de Bruijn graph may produce paths that exist in the input graph but not in any of the subgraphs.

Note that it is possible to use the **same node identifiers** for real nodes in one subgraph and for source/sink nodes in another subgraph. This can be useful if the original graph has no source/sink nodes: we can add the source and the sink **independently** to each subgraph.

**Overlapping** subgraphs (e.g. a pruned variation graph and the reference path) can also be indexed, if the input graph is **reverse deterministic**. The input graph is reverse deterministic, if each node has at most one predecessor with a given label. To see why this is necessary, consider the following situation:

* The input graph has a path starting from node *v* with a globally unique label *X*.
* Node *v* has predecessors *u* and *u'* with label *a*.
* The path has a successor *w* with label *b* and a successor *w'* with label *c*, where *b ≠ c*.
* One of the subgraphs contains the path from *u* to *w* and the other contains the path from *u'* to *w'*, but neither subgraph contains the path from *u* to *w'* or the path from *u'* to *w*.

The resulting path graph has a node with key *X* and value *{v}*, a node with key *aXb* and value *{u}*, and a node with key *aXc* and value *{u'}*. The latter two should be a single node in a maximally pruned de Bruijn graph, but we cannot merge them, because their value sets are different. (Note that the old GCSA encoding did not have this issue, as it supported multiple predecessors with the same character.)

## Node mappings

In some cases, we may want to use one set of **node identifiers** for construction and return another set with `locate()` queries. For example, if the original graph has **complex regions** that cannot be fully indexed, we can **unfold** the complex regions into a set of paths (e.g. observed haplotypes). This creates **duplicates** of the original nodes in the input graph. We use the duplicate nodes for **prefix-doubling** and **merging**, and then map the identifiers to the original ones before **building the index**.

The mapping is a **function** *f* from node identifiers in the **original graph** to themselves. Let *M* be an **upper bound** such that *v < M* for all original graph nodes *v*. The mapping is *f(x) = x* for all *x < M*, while *f(x)* is **stored separately** for all *x >= M*.

Note that GCSA construction does not work well with **duplicated paths**. Instead of unfolding complex regions into sets of disjoint paths, it is better to merge the nodes on the paths by **shared suffixes**. When indexing **both orientations**, the paths should be merged by both **prefixes** and **suffixes**.