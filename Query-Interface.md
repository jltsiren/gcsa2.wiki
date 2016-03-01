## General

**Queries** are basic operations working in a **single thread**. They can be called **concurrently** from multiple threads, because they are `const` member functions. If something fails, a high-level query returns a **neutral value**. This can be value `0`, an empty range, or an empty vector. A failed low-level query may crash or return an unspecified value.

**Algorithms** are complex operations using **multiple threads**. They work with `const` index objects. Like with high-level queries, a failed call returns a neutral value.

## Utility methods

### Ranges

The methods for handling **integer ranges** are defined in [utils.h](https://github.com/jltsiren/gcsa2/blob/master/utils.h), which is included by all GCSA headers.

```
typedef std::uint64_t size_type;
typedef std::pair<size_type, size_type> range_type;
```

**Closed ranges** are represented as pairs of integers. If `rng` is a range, it denotes the integers from `rng.first` to `rng.second` (inclusive). If `rng.first + 1 > rng.second + 1`, the range is **empty**. This means that `range_type(0, -1)` is empty, even though the integers are unsigned.

`struct Range` defines a number of static functions:

* `size length(range_type range)`: The **length** of `range`.
* `bool empty(range_type range)`: Is `range` **empty**?
* `size_type bound(size_type value, range_type range)`: **Adjusts** `value` up or down until it falls within `range`. If `range` is empty, returns `range.first`.
* `size_type bound(size_type value, size_type low, size_type high)`: As above with `range_type(low, high)` as `range`.
* `range_type empty_range()`: Returns the **empty range** `range_type(1, 0)`.

### Nodes and positions

The mapping between the **nodes** of the **input graph** and the **positions** in the **original graph** is defined in [support.h](https://github.com/jltsiren/gcsa2/blob/master/support.h), which is included by [files.h](https://github.com/jltsiren/gcsa2/blob/master/files.h) and [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/gcsa.h). See [[Graph Formats]] for further details.

```
typedef std::uint64_t node_type;
```

`struct Node` defines the mapping as the following static functions:

* `node_type encode(size_type node_id, size_type node_offset, bool reverse_complement)`: The **node** corresponding to offset `node_offset` in the forward or reverse complement strand (according to `reverse_complement`) of node `node_id` of the original graph.
* `node_type encode(size_type node_id, size_type node_offset)`: As above, but only for the forward strand.
* `size_type id(node_type node)`: The **identifier** of the node of the original graph corresponding to node `node` of the input graph.
* `bool rc(node_type node)`: Does node `node` of the input graph map to the **reverse complement** strand?
* `size_type offset(node_type node)`: The **offset** in the node of the original graph corresponding to node `node` of the input graph.
* `std::string decode(node_type node)`: A **human-readable representation** of the position in the original graph corresponding to node `node` of the input graph.
* `node_type encode(const std::string& token)`: Parses the **human-readable representation** `token` of a position in the original graph and returns the corresponding node of the input graph.

## High-level queries

High-level queries work with **characters** and **lexicographic ranges** of path nodes. They are defined in [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/gcsa.h).

### find(P)

```
template<class Iterator> range_type find(Iterator begin, Iterator end) const
template<class Container> range_type find(const Container& pattern) const
template<class Element> range_type find(const Element* pattern, size_type length) const
```

Returns the **lexicographic range** of path nodes matching the **pattern**. The pattern can be given as a pair of **bidirectional iterators**, as a **container** with such iterators, or as a **pointer** to an array of characters.

**Example:** `std::string p = "GATTACA"; range_type range = index.find(p);` finds the range of paths matching pattern `GATTACA`.

**Example:** `const char* p = "CTAATGT"; range_type range = index.find(p, std::strlen(p));` finds the range of paths matching pattern `CTAATGT`.

### count(sp, ep)

```
size_type count(range_type range) const
```

This query counts the number of **distinct start nodes** in the given **lexicographic range** of path nodes. The query only works on ranges corresponding to **suffix tree nodes**, such as ranges returned by `find()` queries.

**Example:**
```
std::string p = "GATTACA"; range_type range = index.find(p);
size_type count = index.count(range);
```
This counts the number of distinct start nodes of all paths matching pattern `GATTACA`.

### locate(sp, ep)

```
void locate(size_type path, std::vector<node_type>& results, bool append = false, bool sort = true) const
void locate(range_type range, std::vector<node_type>& results, bool append = false, bool sort = true) const
```

This query determines all **start nodes** in the given **lexicographic range** of path nodes.

* `path`: The lexicographic rank of a single path node.
* `range`: A lexicographic range of path nodes.
* `results`: The vector where the results should be written to.
* `append`: Append the results to the existing contents of the vector instead of clearing it first.
* `sort`: Sort the start nodes and remove duplicates.

**Example:**
```
std::string p = "GATTACA"; range_type range = index.find(p);
std::vector<node_type> results; index.locate(range, results);
```
This finds the set of distinct start nodes of all paths matching pattern `GATTACA`.

## Low-level queries

Low-level queries work with **comp values** and **lexicographic ranges** of path nodes. They are defined in [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/gcsa.h). These queries generally do not make any sanity checks for the parameter values.

### Statistics

* `size_type size() const`: Returns the number of **path nodes** in the path graph.
* `size_type edgeCount() const`: Returns the number of **edges** in the path graph.
* `size_type order() const`: Returns the **order** of the path graph. Queries longer than the order may produce false positives (but no false negatives).
* `size_type sampleCount() const`: Returns the number of **sampled nodes** in the index.
* `size_type sampleBits() const`: Returns the **size of a sample** in bits.
* `size_type sampledPositions() const`: Returns the number of path nodes **containing samples**.

### Searching

* `range_type charRange(comp_type comp) const`: Returns the **lexicographic range** of paths starting with **comp value** `comp`.
* `range_type LF(range_type range, comp_type comp) const`: Returns the lexicographic range of **predecessors** of the **lexicographic range** `range` of paths starting with **comp value** `comp`.
* `size_type LF(size_type path_node) const`: Returns the lexicographic range of a **predecessor** of the path node with **lexicographic rank** `path_node`. This should only be used with path nodes with one predecessor (e.g. when `sampled(path_node)` is false).
* `void LF(range_type range, std::vector<range_type>& results) const`: Finds the lexicographic ranges of **predecessors** of the **lexicographic range** `range` of paths as `results[comp] = LF(range, comp)` for **all comp values** `comp > 0`.

### Samples

* `bool sampled(size_type path_node) const`: Tells whether the path node with **lexicographic rank** `path_node` **contains samples**.
* `range_type sampleRange(size_type path_node) const`: Returns the **range of sampled nodes** for the path node with **lexicographic rank** `path_node`, assuming that it contains samples.
* `node_type sample(size_type i) const`: Returns the `i`th **sampled node**.

## Algorithms

These algorithms are defined in [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/gcsa.h).

### Index verification

```
bool verifyIndex(std::vector<KMer>& kmers, size_type kmer_length) const
bool verifyIndex(const InputGraph& graph) const
```

This algorithm determines whether the **index has been built correctly**. It queries the index with all **distict path labels** in `kmers` or `graph`, compares the returned **start nodes** with those found in the input, and compares the number of start nodes with the results of a counting query. Verification should be done with the **entire input graph**, which is loaded into memory. It will also work with a **subset of the paths**, as long as the subset contains either **all paths** or **no paths** with any **given label**.

If the verification **fails**, the error messages are written to `stderr`. Because the number of error messages can be very high, `stderr` should be **redirected** to a file. If the construction has failed badly enough, verification (like any querying) may result in a crash. This is typically caused by **missing predecessors** or **successors** in the input graph.

**Example:**
```
std::vector<KMer> kmers; graph.read(kmers);
index.verifyIndex(kmers, graph.k());
```
This reads `graph` into memory and then verifies `index` with it. (This example is from the implementation of `verifyIndex(const InputGraph& graph)`.)

### Kmer set comparison

***Most of these algorithms have not been implemented yet.*** They should return the size of the **symmetric difference** of the **kmer sets** of two **graphs**, or the kmers themselves.

```
size_type countKMers(size_type k, bool force = false) const
```

Counts the **number of kmers** of length `k` in the index. Fails if `k` is greater than the **order** of the path graph, unless `force` is set to `true`.
