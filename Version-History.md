##  Current version

* ...

## Releases

### v0.7 (2016-08-16)

* It is now possible to have overlapping subgraphs (e.g. a pruned variation graph and the reference path) in separate input files without excessive space usage during index construction.
* Faster index construction with simplified disk I/O.
* The index is now based on maximally pruned de Bruijn graphs, which are easier to understand than the former non-maximally pruned graphs.
* Verbosity level can be changed runtime.
* The `Alphabet` object is now given to the constructor of `InputGraph`, not `GCSA`.
* Partial support for compiling with OpenMP-enabled clang. Index construction is slower than with g++, because all sorting is single-threaded.

### v0.6.1 (2016-03-16)

* Bug fix to `STNode::lcp()`, which returned the string depth of the parent instead of that of the node itself.
* Query `LCPArray::depth()` for determining the string depth.

### v0.6 (2016-03-14)

* Counting the number of distinct start nodes in a lexicographic range using a generalization of Sadakane's document counting structure.
* `parent()` queries in the suffix tree to support efficient maximal exact matches queries. The implementation is based on a range minimum tree over the LCP array, which is enough to support the entire suffix tree functionality.
* Counting the kmers in the index to measure the effect of pruning the de Bruijn graph.

### v0.5 (2015-12-14)

* Smaller indexes through a more aggressive `prune()`. The old implementation could only prune labels to multiples of the original kmer length.
* Slightly faster index construction: asynchronous reading of temporary files, using `sdsl::bit_vector_il` in `DeBruijnGraph`.
* Stable construction inteface, high-level interface, and low-level interface.
* A new index file format and a tool for converting indexes to the current format.

### v0.4 (2015-11-22)

* The fourth pre-release.
* A disk-based construction algorithm that is 2x slower and much more memory-efficient than the old one.
* The order of the graph is no longer a hard limit for query length.
* Reorganized the headers into public and internal ones.

### v0.3 (2015-08-20)

* The third pre-release.
* Binary input format with support for multiple input files.
* Support for node orientations.
* Faster construction due to multithreaded `joinPaths()`, `mergePaths()`, and `GCSA::mergeByLabel()`.
* Separate implementation for de Bruijn graphs to speed up edge generation in `GCSA::build()`.

### v0.2 (2015-07-16)

* The second pre-release.
* More space-efficient construction.
* Support for cyclic graphs.
* Switched from prefix-range-sorted graphs to prefix-sorted graphs to fix issue #3.

### v0.1 (2015-05-27)

* The first pre-release.
* Index construction from paths extracted from vg.
* `find()` and `locate()` queries.

## Future work

### Planned for v0.8 (faster queries)

* Use similar CSA encoding for `GCSA` as for `DeBruijnGraph`.
  * Backward searching will be much faster than with the current FM-index encoding, and `locate()` queries should be as fast as before.
  * Index size will probably grow by around n bits (less than 10%).
  * We will lose the potential on more complex operations on the BWT using a wavelet tree.
  * Verify that the maximally pruned de Bruijn graph is really reverse deterministic.
* Avoid `select()` queries, use `bit_vector_il` instead of `bit_vector` when possible, compress only the indicator bitvectors corresponding to bases.
* Speed up `locate()` by checking the bitvectors corresponding to bases first during LF-mapping.
* Switch to a proper LCP array file format when the GCSA format changes again.

### Planned for v0.8 or later

* Integrated tests.
  * Empty graph, chr22, chr20-22.
  * Construction, verification, queries.
* Add support for haplotype-based pruning.
  * When a complex subgraph is found, vg should output paths corresponding to known haplotypes instead of using pruning heuristics.
  * This duplicates vg nodes; use ((node, haplotype), orientation, offset) as input graph nodes.
  * Encode (node, haplotype) as `identifier = (max_node + 1) * haplotype + node`. Now `node == identifier % (max_node + 1)`.
  * Include `max_node` in binary graph headers; add into `ConstructionParameters` for the text format.
  * Map the integers encoding (node, haplotype) to actual vg node identifiers during `merge()` (in `SameFromSet::fromNodes()`).
* Include version information in command line helps.
* Support for more than 3 doubling steps.
* Fast in-memory construction for small graphs.
* Compare the kmers in two indexes and return either the size of the symmetric difference or the kmers in it.

### Other ideas

* Bidirectional BWT using the forward and reverse complement strands in the same index.
  * We need a guarantee that the number of path nodes matching a pattern and its reverse complement is always the same, at least up to the order of the graph.
  * This is trivially true in a de Bruijn graph.
  * We need a symmetric pruning mechanism. If we merge nodes corresponding to prefix X, the mechanism must merge nodes corresponding to the reverse complement of X as well.
  * Note that X and its reverse complement correspond to the same paths in the original graph.
* Handling the edges that were removed when pruning the original graph.
  * Index both strands of the graph.
  * For each removed edge `(u,v)`, create a special edge from each reverse complement path starting at `u` to each forward path starting at `v`.
  * Search for both the pattern and its reverse complement, and combine the partial matches using a 2d range query in the matrix of special edges.
  * Chris Thachuk: **Indexing hypertext.**  Journal of Discrete Algorithms 18:113-122, 2013.
  * Application: Index only the paths matching known haplotypes, while allowing for one unknown recombination.
* New (old) GCSA encoding for maximally pruned de Bruijn graphs.
  * Use indicator bitvectors instead of a wavelet tree for the BWT.
  * No need for the mapping from nodes to BWT ranges, avoiding the select() queries in each LF step.
  * Sampling conditions must change, as there is no fast support for general LF, and we must search for the samples forward (using select() instead of rank()).
* Dynamic GCSA
  * We can easily support updates if we build the index for an ordinary de Bruijn graph instead of a pruned de Bruijn graph.
  * We need the equivalents of `sdsl::bit_vector`, `sdsl::int_vector`, and `sdsl::wt_pc` with support for insertions and updates.
* Optimizations
  * The size of a `PathNode` can be reduced to 16 bytes with a more efficient encoding for the *(id,offset)* pairs.
  * Determine when nodes have to be prefix-sorted and when we can make them prefix-range-sorted.
  * Buffered writing to disk in `PathGraphBuilder` and elsewhere.
* Forward navigation in a de Bruijn graph.
  * Find the successor of node *i* with label ending with character *c*.
  * Just store the successor values from `key_type` for each node and use them to determine which forward edge is the correct one.
* Better time/space trade-offs:
  * Use compressed bitvectors `rrr_vector` and/or `sd_vector` in certain places?
  * Sample compression using `sd_vector`?
  * At the moment the samples are almost incompressible and take up ~50% of the space. As space optimizations will make the index several times slower, they are not worth at the moment.
* Generalizations
  * Make index construction work with 0 doubling steps.
  * Support for larger alphabets.
  * Support for inputs other than vg paths.
  * Sampling when starting positions are just node ids without offsets.
* Interface
  * Graph navigation operations.
* Compilation options
  * Use 32-bit or 64-bit node identifiers in `PathNode`.
* Switch from OpenMP to C++ threads.
  * This requires a space-efficient multithreaded replacement to `std::sort()`. Essentially a multiway partition followed by `std::sort()`.
* Alternative approaches
  * Full GCSA.
  * Determinize the graph, using the multi-sampling approach to map back to original positions.
