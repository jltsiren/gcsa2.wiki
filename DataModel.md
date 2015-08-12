## Different graphs

The **original graph** is the graph that is relevant to the user. It is a directed graph with **string labels** in its nodes. A **position** in the original graph is the combination of information required to specify a single character. In the simple case, the position contains just the **identifier** of a node and the **offset** within the label of the node. The position may contain other information, such as node **orientation** (forward or reverse complement).

The **input graph** is a directed graph with **character labels**. As the name suggests, it is the graph that is given to GCSA as input. It can be useful to think the input graph as a **finite automaton**, encoding information of type "If we are in node *x* and observe character *c*, which nodes we can end up in?". Each **node** of the input graph corresponds to a position in the original graph. Each node must have at least one incoming edge and one outgoing edge. For best results, nodes on unary paths should have successive identifiers.

GCSA transforms the input graph into a **path graph**, which is then indexed. The path graph is a **prefix-sorted graph**, which is a generalization of **de Bruijn graphs**. The nodes of the path graph are called **path nodes**. Each of them corresponds to a set of **paths** in the input graph, and the **label** of the path node is the same as the label of those paths. The labels do not **intersect**: no label is a prefix of another label. The **order** of the path graph is similar to the order of a de Bruijn graph. It defines an upper bound for query length in GCSA.

## Further constrains

In the current implementation, the input graph must have exactly one **source node** and one **sink** node. There must be an edge from the sink node to the source node. The source node must not have any other incoming edges, and the sink node must not have any other outgoing edges. The source and the sink must have unique labels, which the `Alphabet` object must map to values that are smaller and larger, respectively, than for any real character. These additional restrictions are a matter of convenience. There are no fundamental or performance reasons for having them.

## Construction and queries

GCSA construction sees the input graph as a set of short **paths**, and transforms the graph into an equivalent path graph of higher order, which is then indexed. Each input path has a **label**, a **start node**, and a set of **extension nodes**. If path *B* starts from an extension node of path *A*, path *AB* is a valid path in the input graph.

**Path nodes** are identified by the **ranks** of their labels in **lexicographic order**. All paths having the same label are represented by the same path node. A path node **matches** pattern *P*, if its label intersects with the pattern. Given the lexicographic rank of a path node, GCSA can find the **identifiers** of the start nodes of the paths corresponding to the path node. The default mapping between node identifiers in the input graph and **positions** in the original graph is handled by `Node`.

GCSA is similar to a **de Bruijn graph** with a **mapping** from path nodes (nodes of the de Bruijn graph) to positions in the original graph. The index works correctly, as long as **query length** does not exceed the **order** of the path graph. Longer queries may produce **false positives**.