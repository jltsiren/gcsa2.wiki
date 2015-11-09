## General

* **Queries** are basic operations working in a **single thread**. They can be called **concurrently** from multiple threads, because they are `const` member functions.
* **Algorithms** are complex operations using **multiple threads**. They work with `const` index objects.

## High-level queries

* `find(P)` returns the **lexicographic range** of path nodes matching **pattern** *P*. The pattern can be a pair of random-access iterators (e.g. those returned by `pattern.begin()` and `pattern.end()`), a container with random-access iterators (e.g. `std::string`, `std::vector`, or `sdsl::int_vector`), or a character pointer with string length.
* `count(sp, ep)` determines the number of distinct **start nodes** in **lexicographic range** *[sp,ep]*.
  * ***This query has not been implemented yet!***
* `locate(i, results)` returns the set of **start nodes** (in the input graph) of the paths corresponding to the path node with **lexicographic rank** *i*. Optional parameter `append` tells what should be done with the existing contents of the result vector (clear the vector or append to the existing results). Optional parameter `sort` tells whether the results should be sorted and any duplicates filtered out after the query.
* `locate(range_type(sp, ep), results)` does the same for **lexicographic range** *[sp,ep]*.

## Low-level queries

### Statistics

* `size()` returns the number of **path nodes**.
* `edge_count()` returns the number of **edges** in the path graph.
* `order()` returns the **order** of the path graph. Queries longer than the order may produce false positives (but no false negatives).

### Searching

* `charRange(comp)` returns the **lexicographic range** of paths starting with **comp value** `comp`.
* `LF(range, comp)` returns the **predecessors** of the given **lexicographic range** of paths starting with **comp value** `comp`.
* `LF(path_node)` returns a **predecessor** of the given **path**.

The remaining queries are subject to change.

## Algorithms

* `GCSA::verifyIndex(kmers, kmer_length)` **verifies** that the index has been built correctly. It **queries** the index for all **kmer labels** in `kmers`. The verification is **successful**, if the set of **start nodes** returned by each query matches the set of start nodes of the kmers having the queried label.
  * The intended use is querying with the **full set of kmers** used for building the index.
  * A failure (or crash) typically indicates an **inconsistent input graph**. For example, some paths may be missing predecessors or successors that should be there.
* `compareKMers(a, b, kmer_length)` compares the **kmer sets** of indexes `a` and `b`. The algorithm returns the **number of kmers** shared by both indexes, as well as the size of both sides of the **symmetric difference** of the kmer sets of the indexes.
  * ***This query has not been implemented yet.***
