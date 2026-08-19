##  Current version

* ...

## Releases

### v1.4 (2026-08-19)

* Uses C++17.
* Supports macOS on ARM.
* GCSA2 is now silent by default; adjust with `Verbosity::set()` if necessary.
* `GCSA::load()` and `LCPArray::load()` throw `std::runtime_error` if sanity checks fail.
* General polishing.

### v1.3 (2021-01-22)

* Uses C++14 and the vgteam fork of SDSL.
* Support for Clang.
* Deterministic shuffle in `locate(range, max_positions, results)` to avoid platform-specific behavior.
* Construction, serialization, and statistics fixes for empty indexes.
* Installation script.

### v1.2 (2018-05-10)

* New functionality: `locate(range, max_positions, results)` returns a random subset of the matching positions in the query range.
* Read and write data in smaller blocks to avoid the issue with >2 GB reads in GCC on macOS.
* Delete temporary files when `std::exit()` is called.
* Size limit is now the total for all temporary files. The default was increased to 2048 GB.
* Faster index construction: faster preprocessing, better scheduling in `PathGraph::extend()`.

### v1.1 (2018-02-23)

* Node mappings for using separate sets of node identifiers for graph transformations and `locate()` queries.
  * Intended for graphs pruned with `vg prune --unfold-paths`, which replaces complex subgraphs with subgraphs that only contain specific paths.
  * Build a path graph for the unfolded graph but create an index that maps to the original graph.
* Support for 4 doubling steps (paths of length up to 256).
* Optionally specify a sample period instead of always sampling the initial offsets of the original nodes.

### v1.0 (2017-05-22)

* Temporary file prefix changed from `.gcsa_` to `gcsa_`.
* Abort construction when reading/writing temporary files fails.
* Fixed a buffer overflow in LCP construction.
* Tools display GCSA2 version.

### v0.8 (2016-10-01)

* Faster CSA-based encoding that replaces the earlier FMI-based encoding.
  * 3.5x to 4x faster `find()` queries and 1.5x to 2x faster `locate()` queries, resulting in BWA-like performance.
  * The index is also a bit smaller.
  * Due to this encoding, GCSA2 lost the ability to index overlapping subgraphs, unless the input graph is reverse deterministic.
* Compare the kmers in two indexes (for k <= 64).
  * Report the number of shared kmers and kmers unique to one of the indexes.
  * Optionally output the kmers in the symmetric difference.
  * 32-mer comparison of two whole-genome human indexes takes a few hours on a 32-core server.
* Reorganized the files.
  * Benchmarks are now under `benchmark/`.
  * Headers are now under `include/gcsa/`.
* Added a proper header to the LCP file.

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
* Stable construction interface, high-level interface, and low-level interface.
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

### Planned for v1.2 or later

* Fast in-memory construction for small graphs.
* Multithreaded `prune()` / `merge()` / `build()`.
  * These steps may be the bottleneck, as large SSDs make `extend()` fast.

### Other ideas

* Add a tool for determinizing small non-deterministic graphs.
  * Extract the input graph using `vg kmers -gB -k 1`.
  * Use the determinization code from the old GCSA.
  * Produce a mapping from the nodes of the determinized graph to sets of positions in the variation graph.
  * Use prefix-doubling to generate 16-mers from the determinized graph.
* Faster kmer counting: scan the BWT k times as in the BCR algorithm.
  * Speed this up further by traversing the trie to a certain depth first.
* Integrated tests.
  * Empty graph, chr22, chr20-22.
  * Construction, verification, queries.
* Faster kmer counting etc.
  * We can enumerate the internal nodes of the suffix tree by keeping track of the successor characters of the current substring. An internal node has multiple successors. How does this generalize to graphs?
  * Can we enumerate the kmers in a graph with this approach? Cycles and/or long unary paths might be a problem.
  * Can we find maximal exact matches without the LCP array? Yes, by building BWT for the query and then iterating through the internal nodes of both suffix trees with the above algorithm. This would be slower than the current approach, and we would lose the ability to report non-maximal matches before they get too long.
  * Belazzougui et al: Linear-time string indexing and analysis in small space. arXiv:1609.06378.
* Bidirectional BWT using the forward and reverse complement strands in the same index.
  * We need a guarantee that the number of path nodes matching a pattern and its reverse complement is always the same, at least up to the order of the graph.
  * This is trivially true in a de Bruijn graph.
  * While the paper states that we need to ensure that the set of key contains the reverse complement of each key, this is not enough.
* Handling the edges that were removed when pruning the original graph.
  * Index both strands of the graph.
  * For each removed edge `(u,v)`, create a special edge from each reverse complement path starting at `u` to each forward path starting at `v`.
  * Search for both the pattern and its reverse complement, and combine the partial matches using a 2d range query in the matrix of special edges.
  * Chris Thachuk: **Indexing hypertext.**  Journal of Discrete Algorithms 18:113-122, 2013.
  * Application: Index only the paths matching known haplotypes, while allowing for one unknown recombination.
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
* Generalizations
  * Make index construction work with 0 doubling steps.
  * Support for larger alphabets.
  * Support for inputs other than vg paths.
  * Sampling when starting positions are just node ids without offsets.
* Compilation options
  * Use 32-bit or 64-bit node identifiers in `PathNode`.
* Switch from OpenMP to C++ threads.
  * This requires a space-efficient multithreaded replacement to `std::sort()`. Essentially a multiway partition followed by `std::sort()`.
* Alternative approaches
  * Full GCSA.
  * Determinize the graph, using the multi-sampling approach to map back to original positions.
