## Different graphs

The **original graph** is the graph that is relevant to the user. It is a directed graph with **string labels** in its nodes. A **position** in the original graph is the combination of information required to specify a single character. In the simple case, the position contains just the **identifier** of a node and the **offset** within the label of the node. The position may contain other information, such as node **orientation** (forward or reverse complement).

The **input graph** is a directed graph with **character labels**. As the name suggests, it is the graph that is given to GCSA as input. It can be useful to think the input graph as a **finite automaton**, encoding information of type "If we are in node *x* and observe character *c*, which nodes we can end up in?". Each **node** of the input graph corresponds to a position in the original graph. Each node must have at least one **incoming edge** and one **outgoing edge**. For best results, nodes on unary paths should have successive identifiers.

GCSA transforms the input graph into a **path graph**, which is then indexed. The nodes of the path graph are called **path nodes**. Each of them corresponds to a set of **paths** in the input graph, and the **label** of the path node is the same as the label of those paths. The set of labels must be **prefix-free**: no label is a prefix of another. The **order** of the path graph is similar to the order of a **de Bruijn graph**. It defines an upper bound for query length in GCSA. Longer queries can be supported, but they may result in **false positives**.

The final path graph is a **maximally pruned de Bruijn graph**. It is a **generalization** of the de Bruijn graph, where node labels may be shorter than the order *k* of the graph. If string *X* is the **shortest common prefix** of labels *Y* in the de Bruijn graph, such that the **set of start nodes** for the corresponding paths in the input graph is identical for all labels *Y*, then we use string *X* as a node label.

## Further constrains

GCSA assumes that each node of the input graph has at least one **incoming edge** and at least one **outgoing edge**. To guarantee this, we must add two sentinels (**source node** and **sink node**) to the graph. If node *v* has no incoming edges, we add an edge from the source node to node *v*. Similarly, if node *v* has no outgoing edges, we add an edge from *v* to the sink node. We also add an edge from the sink node to the source node. Finally, if the source node has no outgoing edges or the sink node has no incoming edges, we add and edge from the source node to the sink node.

The source and the sink must have **unique labels**, which the `Alphabet` object must map to values that are smaller and larger, respectively, than for any real character. At the moment, these comp values are assumed to be `0` and `6`. For convenience, the input graph may have a chain of additional sink nodes after the real sink node, and a chain of additional source nodes before the real source node. In that case, the last sink node is connected to the first source node.

## Construction and queries

GCSA construction sees the input graph as a set of short **paths**, and transforms the graph into an equivalent path graph of higher order, which is then indexed. Each input path has a **label**, a **start node**, and a set of **extension nodes**. If path *B* starts from an extension node of path *A*, path *AB* is a valid path in the input graph.

**Path nodes** are identified by the **ranks** of their labels in **lexicographic order**. All paths having the same label are represented by the same path node. A path node **matches** pattern *P*, if its label **prefix-matches** with the pattern (one of the two strings is a prefix of another). Given the lexicographic rank of a path node, GCSA can find the **identifiers** of the start nodes of the paths corresponding to the path node. The default mapping between node identifiers in the input graph and **positions** in the original graph is handled by `Node`.

GCSA is similar to a **de Bruijn graph** with a **mapping** from path nodes (nodes of the de Bruijn graph) to positions in the original graph. The index works correctly, as long as **query length** does not exceed the **order** of the path graph. Longer queries may produce **false positives**.