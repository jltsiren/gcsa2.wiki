##  Current version

* More aggressive `prune()` that handles LCPs that are not multiples of the original kmer length. Index size seems to be about 25% smaller, but the construction is too slow at the moment.
* Faster `DeBruijnGraph` using `sdsl::bit_vector_il`.

## Releases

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

### Planned for v0.5 (pre-release)

* Freeze the first version of index format.
  * Provide a tool for converting indexes to the current version.
* Freeze the low-level interface.

### Planned for v0.6 (release)

* Switch from OpenMP to C++ threads.
  * This requires a space-efficient multithreaded replacement to `std::sort()`. Essentially a multiway partition followed by `std::sort()`.
  * We can then move the asynchronous I/O from `PriorityNodeReader` to `ReadBuffer`.
* High-level queries that require new low-level operations
  * Compare the kmer sets between two GCSAs. The algorithm is similar to building the rank array in BWT-merge.
  * Efficient counting queries. A generalization of Sadakane's document counting structure should work.
* Option to keep some/all temporary graphs in memory, improving construction time.

### Other ideas

* Optimizations
  * The size of a `PathNode` can be reduced to 16 bytes with a more efficient encoding for the *(id,offset)* pairs.
  * Determine when nodes have to be prefix-sorted and when we can make them prefix-range-sorted.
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
* Construction parameters
  * Temporary file location.
* Compilation options
  * Use 32-bit or 64-bit node identifiers in `PathNode`.
* "Slow mode"
  * Include optional edges in the graph and find matches that contain exactly one optional edge.
  * Moves some complexity from index construction to queries.
  * Requires a partial index for the reverse graph and an edge matrix with 2d range queries for the optional edges.
  * Chris Thachuk: **Indexing hypertext.**  Journal of Discrete Algorithms 18:113-122, 2013.
* Alternative approaches
  * Full GCSA.
  * Determinize the graph, using the multi-sampling approach to map back to original positions.
* A paper describing the new algorithmic ideas.
