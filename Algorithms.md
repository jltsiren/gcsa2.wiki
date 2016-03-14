## General

**Algorithms** are complex operations using **multiple threads**. They work with `const` index objects. Like with high-level queries, a failed call returns a neutral value. The following algorithms are defined in [algorithms.h](https://github.com/jltsiren/gcsa2/blob/master/algorithms.h) and in [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/algorithms.h).

## Index verification

```
// In algorithms.h
bool verifyIndex(const GCSA& index, const LCPArray* lcp, std::vector<KMer>& kmers, size_type kmer_length)
bool verifyIndex(const GCSA& index, const LCPArray* lcp, const InputGraph& graph)

// In gcsa.h
bool GCSA::verifyIndex(std::vector<KMer>& kmers, size_type kmer_length) const
bool GCSA::verifyIndex(const InputGraph& graph) const
```

This algorithm determines whether the **index has been built correctly**. It queries the index with all **distict path labels** in `kmers` or `graph`, compares the returned **start nodes** with those found in the input, and compares the number of start nodes with the results of a counting query. Verification should be done with the **entire input graph**, which is loaded into memory. It will also work with a **subset of the paths**, as long as the subset contains either **all paths** or **no paths** with any **given label**.

The versions in [algorithms.h](https://github.com/jltsiren/gcsa2/blob/master/algorithms.h) also take an optional `LCPArray` object. If it is specified (`lcp != 0`), the algorithm also verifies the correctness of `parent()` queries. This is done by searching for **prefixes** of the pattern, until one of them returns a different **lexicographic range** than the **full pattern**. This range should be the same as the result of the `parent()` query.

If the verification **fails**, the error messages are written to `stderr`. If there are too many errors, further error messages will be suppressed. If the construction has failed badly enough, verification (like any querying) may result in a crash. This is typically caused by **missing predecessors** or **successors** in the input graph.

**Example:**
```
std::vector<KMer> kmers; graph.read(kmers);
index.verifyIndex(kmers, graph.k());
```
This reads `graph` into memory and then verifies `index` with it. (This example is from the implementation of `verifyIndex(const InputGraph& graph)`.)

###Kmer set comparison

***Most of these algorithms have not been implemented yet.*** They should return the size of the **symmetric difference** of the **kmer sets** of two **graphs**, or the kmers themselves.

```
// In algorithms.h
size_type countKMers(const GCSA& index, size_type k, bool force = false)

// In gcsa.h
size_type GCSA::countKMers(size_type k, bool force = false) const
```

Counts the **number of kmers** of length `k` in the index. Fails if `k` is greater than the **order** of the path graph, unless `force` is set to `true`.
