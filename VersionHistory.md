## Current version

* The order of the graph is no longer a hard limit for query length.

## Releases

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

* Construction steps
  * `joinPaths()` -> `extend()`
  * `mergePaths()` -> `prune()`
  * `mergeByLabel()` -> `merge()`
* Optimizations
  * `bit_vector_il` is faster than `bit_vector` when there are (far) more `rank()` than `select()` queries.
  * Multithreaded `GCSA::build()` and `GCSA::sample()`.
  * The size of a `PathNode` can be reduced to 16 bytes with a more efficient encoding for the *(id,offset)* pairs.
  * Semi-external construction. `joinPaths()` can be done for each chromosome separately. `mergePaths()`, `GCSA::mergeByLabel()`, `GCSA::build()`, and `GCSA::sample()` are all essentially sequential scans.
  * More space-efficient index representation.
  * Sample compression. More efficient encoding for the *(id,offset)* pairs would already help.
  * Determine when nodes have to be prefix-sorted and when we can make them prefix-range-sorted.
* Forward navigation in a de Bruijn graph.
  * Find the successor of node *i* with label ending with character *c*.
  * Just store the successor values from `key_type` for each node and use them to determine which forward edge is the correct one.
* High-level queries that require new low-level operations
  * Compare the kmer sets between two GCSAs. The algorithm is similar to building the rank array in BWT-merge.
  * Efficient counting queries. A generalization of Sadakane's document counting structure should work.
* Generalizations
  * Make index construction work with 0 doubling steps.
  * Support for larger alphabets.
  * Support for inputs other than vg paths.
  * Sampling when starting positions are just node ids without offsets.
* Interface
  * Low-level interface.
  * Graph navigation operations.
* Construction parameters
  * Split the size limit into memory limit and disk space limit.
  * What to do when the limits are exceeded? (Index the previous generation or fail.)
  * Temporary file location.
* Compilation options
  * Use 32-bit or 64-bit node identifiers in `PathNode`.
* Switch from OpenMP to C++11 threads.
  * This requires a space-efficient multithreaded replacement to `std::sort()`.
* "Slow mode"
  * Include optional edges in the graph and find matches that contain exactly one optional edge.
  * Moves some complexity from index construction to queries.
  * Requires a partial index for the reverse graph and an edge matrix with 2d range queries for the optional edges.
  * Chris Thachuk: **Indexing hypertext.**  Journal of Discrete Algorithms 18:113-122, 2013.
* Alternative approaches
  * Full GCSA.
  * Determinize the graph, using the multi-sampling approach to map back to original positions.
* A paper describing the new algorithmic ideas.
