## General

The input graph can be stored in multiple graph files. Each file must have the same **path length** and the same identifiers for the **source node** and the **sink node**. Each file must be **self-contained**: there cannot be paths crossing from one file to another.

If GCSA construction encounters an **unrecoverable error** (e.g. a file cannot be opened), the program exits with `std::exit(EXIT_FAILURE)`.

See also [[Data Model]] and [[Graph Formats]].

## Input graph

Input data is handled using `InputGraph`, which is defined in [files.h](https://github.com/jltsiren/gcsa2/blob/master/files.h).

### Construction

```
InputGraph(size_type file_count, char** base_names, bool binary_format)
```

This creates an **input graph** and determines the number of paths in the graph by reading the graph files. If the files are in binary format, only the headers need to be checked. Graphs in text format must be parsed completely.

* `file_count`: The number of graph files.
* `base_names`: A list of base names for the graph files.
* `binary_format`: Whether the graph files are in binary format or in text format. The extension for binary format is `.graph`, while the extension for text format is `.gcsa2`.

**Example:** `InputGraph graph(argc - optind, argv + optind, true)` creates an input graph from the remaining command line arguments after `getopt()` has finished.

### Queries

The following queries are intended for the user:

* `size_type size() const`: The **number of paths** in the graph.
* `size_type k() const`: The **length of the paths** in the graph.
* `size_type files() const`: The **number of graph files**.
* `void read(std::vector<KMer>& kmers) const`: **Reads the graph** into `kmers`. Clears the existing contents of the vector.
* `void read(std::vector<key_type>& keys) const`: **Reads the unique keys** into `keys`. The keys are sorted in lexicographic order. Clears the existing contents of the vector.

## Constructor

The primary GCSA constructor takes up to five parameters:

* `std::vector<KMer>& kmers` contains the **input graph** (see [[Graph Formats]]).
* `size_type kmer_length` is the **length** of the paths.
* `size_type doubling_steps` (optional; default 3) is the number of **doubling steps** to perform. The implementation currently supports 1-3 steps.
* `size_type size_limit` (optional; default 500) is the **size limit** for **path graphs** in gigabytes. The graphs are stored on disk, and there are at most two graphs at once.
* `const Alphabet& _alpha` (optional) is an object that maps **characters** to **comp values** (a contiguous range of small integers).

The constructor writes several large temporary files to disk to save memory. After the index has been built, it can be **serialized** and **loaded** by using the SDSL `serialize()` / `load()` interface.
