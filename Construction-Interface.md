## General

The input graph can be stored in multiple graph files. Each file must have the same **path length** and contain all paths in a **subgraph** of the input graph. Each subgraph must be a [[valid input graph|Data Model]] in itself. When there are multiple subgraphs, paths will not cross from one into another during prefix-doubling, but they may do so after `merge()`.

There are several approaches to index construction:

1. One graph file, which may be a concatenation of multiple files. This option indexes all possible combinations of the paths.
1. Multiple files containing disjoint subgraphs (e.g. chromosomes). This option uses less memory than option 1.
1. Multiple files containing overlapping subgraphs (e.g. pruned variation graphs and reference paths). This option uses less memory than option 1 but ignores most paths crossing from one subgraph into another. The input graph must be reverse deterministic.

GCSA **samples** (stores explicitly) the **start nodes** of a path node if it cannot derive them from the only predecessor of the path node. On unary paths, we need **additional samples** for performance reasons. We sample the start nodes, if at least one of them is divisible by the **sample period**. The old behavior, where we sampled the **initial offsets** of each original node, can be achieved with sample period 1024.

If GCSA construction encounters an **unrecoverable error**, the program exits with `std::exit(EXIT_SIZE_LIMIT_EXCEEDED)` (temporary disk usage exceeds the configured limit) or `std::exit(EXIT_FAILURE)` (other reasons).

See also [[Data Model]] and [[Graph Formats]].

## Construction program

Using `build_gcsa` is the easiest way to build GCSA indexes.

```
build_gcsa [options] base_name [base_name2 ..]
```
### Input/output options

* `-b`: The graph files are in binary format. This is the default.
* `-t`: The graph files are in text format.
* `-o X`: Use `X` as the base name for the output. Default: base name of the first input.

### Index construction options

* `-d N`: Use `N` doubling steps, where `N` can be 1, 2, 3, or 4. Default: 4.
* `-m X`: Use the node mapping in file `X`.
* `-s N`: Set the sample period to `N`. Default: 64.
* `-B N`: Set the branching factor in the range minimum tree over the LCP array to `N`. Default: 64.
* `-v`: Verify the index by querying it with the kmers in the input graph. This may increase the memory usage of the construction significantly. See [[Algorithms]] for more information.

### Other options

* `-D X`: Use directory `X` for temporary files. Default: the working directory.
* `-l N`: Limit disk space usage for temporary files to `N` gigabytes. Default: 2048.
* `-T N`: Use `N` threads. Alternatively set the environment variable `OMP_NUM_THREADS`. The default depends on the hardware.
* `-V N`: Set verbosity level to `N`. Default: 3.

**Example:** `build_gcsa -d 2 -o 20_22 chr20_e4 chr21_e4 chr22_e4` builds GCSA from graph files `chr20_e4.graph`, `chr21_e4.graph`, and `chr22_e4.graph`. There are two doubling steps, and the output is written to `20_22.gcsa` (GCSA) and `20_22.lcp` (LCP array).

## Global settings

### Verbosity

The construction writes **status information** to `stderr`. There are four possible **verbosity levels**, which can be set using `Verbosity::set(size_type new_level)`:

|Level                |Numerical|Description|
|---------------------|:-------:|-----------|
|`Verbosity::SILENT`  |        0|No status information (default)|
|`Verbosity::BASIC`   |        1|Basic progress information and statistics on the input and the final index|
|`Verbosity::EXTENDED`|        2|Adds intermediate statistics during construction|
|`Verbosity::FULL`    |        3|Adds information on reading/writing/sorting/etc individual files|

### Temporary files

GCSA2 construction uses large **temporary files** in order to save memory. By default, these files are written to the current **working directory**, but the directory can be changed with `TempFile::setDirectory(const std::string& directory)`.

The temporary directory should be on a **fast disk**. Peak **disk space usage** is typically 4-5 times the size of the input in addition to input and output files. The **construction terminates** if space usage exceeds the specified limit.

GCSA2 **deletes** the temporary files under normal circumstances. If the construction **crashes** (e.g. due to invalid input or running out of memory), some files may remain. The **naming scheme** for the temporary files is `gcsa_host_process_counter` (e.g. `gcsa_vr-4-1-14_15606_40`). (The prefix was `.gcsa_` in v0.8 and earlier.)

## Input graph

Input data is handled using `InputGraph`, which is defined in [files.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/files.h).

### Construction

```
InputGraph(const std::vector<std::string>& files, bool binary_format, const Alphabet& alphabet = Alphabet(),  const std::string& mapping_name = "")
InputGraph(size_type file_count, char** base_names, bool binary_format, const Alphabet& alphabet = Alphabet(),  const std::string& mapping_name = "")
```

This creates an **input graph** and determines the number of paths in the graph by reading the graph files. If the files are in binary format, only the headers need to be checked. Graphs in text format must be parsed completely.

* `files`: A list of full file names for the graph files.
* `file_count`: The number of graph files.
* `base_names`: A list of base names for the graph files.
* `binary_format`: Whether the graph files are in binary format or in text format. The extension for binary format is `.graph`, while the extension for text format is `.gcsa2`.
* `alphabet`: The mapping between characters and comp values.
* `mapping_name`: Name of the file containing the node mapping (see below). Use empty string for no mapping.

**Example:**
```
std::vector<std::string> files = { "foo", "bar" };
InputGraph graph(files, true);
```
This creates an input graph from binary graph files `foo` and `bar`.

**Example:** `InputGraph graph(argc - optind, argv + optind, true);` creates an input graph from the remaining command line arguments after `getopt()` has finished.

### Queries

The following queries are intended for the user:

* `size_type size() const`: The **number of paths** in the graph.
* `size_type k() const`: The **length of the paths** in the graph.
* `size_type files() const`: The **number of graph files**.
* `void read(std::vector<KMer>& kmers) const`: **Reads the graph** into `kmers`. Clears the existing contents of the vector.
* `void readKeys(std::vector<key_type>& keys) const`: **Reads the unique keys** into `keys`. The keys are sorted in lexicographic order. Clears the existing contents of the vector.
* `void readFrom(std::vector<node_type>& from_nodes, bool use_mapping = false) const`: **Reads the unique start nodes** into `from_nodes`. The nodes are sorted in increasing order. Set `use_mapping` to get the node identifiers that would be returned by `locate()` queries. Clears the existing contents of the vector.

### Node mapping

Node mapping maps the node identifiers used during construction to the identifiers returned by `locate()` queries (see [[Data Model]]). It operates on the node identifiers in the **original graph**, as given by `Node::id(node_type node)`. The mapping is implemented in `NodeMapping`, which is defined in [support.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/support.h).

* `NodeMapping()`: Creates an **identity mapping**.
* `explicit NodeMapping(size_type first_node_id)`: Creates an **empty mapping**. Nodes with explicitly stored mappings start from `first_node_id`. It should be larger than any existing node id in the graph.
* `size_type operator() (size_type i) const`: Return the **mapping** for node `i`.
* `size_type insert(size_type node_id)`: Appends a **new mapping** from the return value to `node_id`.

Node mapping uses the **SDSL serialization** interface (see below). It can be used to **append** new mappings to an existing mapping when indexing multiple subgraphs (e.g. chromosomes) in **separate files**.

Function `Node::map(std::vector<node_type>& nodes, const NodeMapping& mapping)` applies the mapping defined in `mapping` to each **input graph node** in `nodes`.

## GCSA

`GCSA` is defined in [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/gcsa.h).

### Construction parameters

`ConstructionParameters` is a structure containing GCSA construction parameters. The default constructor creates a structure with default parameters, which can be changed with the following functions. The functions silently adjust the parameters up or down to guarantee that they are within the acceptable range.

* `void setSteps(size_type steps)`: Sets the number of **doubling steps** to `steps`. Default 4, acceptable values 1 to 4.
* `void setLimit(size_type gigabytes)`: Sets the total **size limit** for all temporary files to `gigabytes` GB per graph. Default 2048, acceptable values 1 to 16384.
* `void setLimitBytes(size_type bytes)`: As above, but in bytes. Acceptable values from 1 byte to 16 terabytes.
* `void reduceLimit(size_type bytes)`: Reduce the size limit by `bytes` bytes.
* `void setSamplePeriod(size_type period)`: Sets the **sample period**. Default 64, minimum 1.
* `void setLCPBranching(size_type factor)`: Sets the **branching factor** in the range minimum tree over the LCP array to `factor`. Default 64, minimum 2.

**Example:**
```
ConstructionParameters parameters;
parameters.setSteps(2);
parameters.setLimit(200);
```
This sets the number of doubling steps to 2 and the size limit for the temporary graphs to 200 gigabytes.

### Constructor

```
GCSA(InputGraph& graph, const ConstructionParameters& parameters = ConstructionParameters())
```

Builds the **index** from the input graph.

* `graph`: Input graph.
* `parameters`: Construction parameters.

**Example:** `GCSA index(graph, parameters);` builds the index from `graph` using the parameters specified in `parameters`.

## LCP array

`LCPArray` is defined in [lcp.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/lcp.h).

```
LCPArray(const InputGraph& graph, const ConstructionParameters& parameters = ConstructionParameters())
```
Builds the **LCP array** and a **range minimum tree** over it from the **input graph**.

* `graph`: Input graph. This must be the same object that was used for GCSA construction.
* `parameters`: Construction parameters.

Most of the work is done inside the `GCSA` constructor, as the LCP array is also needed for the counting structures. The `InputGraph` object is used to pass the relevant structures to the `LCPArray()` constructor.

**Example:** `LCPArray lcp(graph, parameters);` builds the lcp array from `graph` using the parameters specified in `parameters`.

## Serialization

GCSA classes use the [SDSL](https://github.com/simongog/sdsl-lite) standards for serializing and loading structures.
If sanity checks fail during loading, the function will throw `std::runtime_error`.
This makes the behavior of GCSA2 consistent with GBWT and GBWTGraph.

```
size_type serialize(std::ostream& out, sdsl::structure_tree_node* v = nullptr, std::string name = "") const
void load(std::istream& in)
```

* `out`: Any output stream.
* `v`, `name`: These can be ignored by the user.
* `in`: Any input stream.

**Example:** `sdsl::store_to_file(index, filename);` writes `index` to `filename`.

**Example:** `GCSA index; sdsl::load_from_file(index, filename);` loads `index` from `filename`.

**Example:**
```
std::ofstream out(filename.c_str());
sdsl::write_structure<sdsl::HTML_FORMAT>(index, out);
out.close();
```
This writes the size breakdown of `index` in an interactive HTML format to file `filename`. Also available: `sdsl::JSON_FORMAT`.