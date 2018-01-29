## General

**Algorithms** are complex operations using **multiple threads**. They work with `const` index objects. Like with high-level queries, a failed call returns a neutral value. The following algorithms are defined in [algorithms.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/algorithms.h).

## Index verification

```
bool verifyIndex(const GCSA& index, const LCPArray* lcp, std::vector<KMer>& kmers, size_type kmer_length, const NodeMapping& mapping = NodeMapping())
bool verifyIndex(const GCSA& index, const LCPArray* lcp, const InputGraph& graph)
```

This algorithm determines whether the **index has been built correctly**. It queries the index with all **distict path labels** in `kmers` or `graph`, compares the returned **start nodes** with those found in the input, and compares the number of start nodes with the results of a counting query. Verification should be done with the **entire input graph**, which is loaded into memory. It will also work with a **subset of the paths**, as long as the subset contains either **all paths** or **no paths** with any **given label**.

The pointer to an `LCPArray` object is optional. If it is specified (`lcp != 0`), the algorithm also verifies the correctness of `parent()` queries. This is done by searching for **prefixes** of the pattern, until one of them returns a different **lexicographic range** than the **full pattern**. This range should be the same as the result of the `parent()` query.

If a **node mapping** is given, either as `mapping` or in `graph`, the algorithm uses it for verifying `count()` and `locate()` queries. By default, the mapping is an **identity mapping**.

If the verification **fails**, the error messages are written to `stderr`. If there are too many errors, further error messages will be suppressed. If the construction has failed badly enough, verification (like any querying) may result in a crash. This is typically caused by **missing predecessors** or **successors** in the input graph.

## Kmer set comparison

```
size_type countKMers(const GCSA& index, size_type k,
  const KMerSearchParameters& parameters = KMerSearchParameters());
```

Counts the **number of kmers** of length `k` in the index.

```
std::array<size_type, 3> compareKMers(const GCSA& left, const GCSA& right, size_type k,
  const KMerSearchParameters& parameters = KMerSearchParameters());
```

Compares the **sets of kmers** of length `k <= 64` in the two indexes. Returns the number of **shared** kmers, the number of kmers **unique** to `left`, and the number of kmers unique to `right`.

### Search parameters

`KMerSearchParameters` is a structure containing the parameters for traversing the **reverse prefix tries** in kmer counting and comparison. At the moment the variables must be changed directly.

* `size_type seed_length`: The length of the **seed kmers** used for **parallelizing** the search. The algorithm assigns the seeds dynamically to search threads, and each thread traverses the corresponding subtree of the trie. Default 5, which is reasonable for 32 threads.
* `bool include_Ns`: By default, the search only considers kmers consisting of **bases** `ACGT`. This can be set to also consider kmers containing character `N`. Default `false`.
* `bool force`: Perform the search even if `k` exceeds the order of the index. Such searches fail otherwise. Default `false`.
* `std::string output`: Use `output` as **base name** for the **symmetric difference**. Write kmers unique to `left` into `output.left` and kmers unique to `right`into `output.right`. Default empty, which corresponds to no output.

**Example:**

```
KMerComparisonParameters parameters;
parameters.force = true;
parameters.output = "kmers";
```
This forces the search to consider kmers longer than the order of the index, and sets output to `kmers.left` and `kmers.right`. These parameters can be used e.g. for comparing a low-order index to a high-order index of the same graph and determining the false positives in the low-order index.

### Output format

The output files store the kmers in binary format taking **64 bytes/kmer**:

```
struct KMerComparisonState
{
  range_type               left, right;
  size_type                k;
  std::array<size_type, 3> kmer;
};
```

* `left` and `right`: **Lexicographic ranges** in the two indexes.
* `k`: The **length** of the kmer.
* `kmer`: The **kmer** stored using **3 bits/character**.
