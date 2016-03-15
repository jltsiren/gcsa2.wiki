## General

The main GCSA file format consists of a header and a body. The LCP array is stored in a separate file. The default extensions for the files are `.gcsa` and `.lcp`, respectively.

## File format versions

|Index version|GCSA2 version|Changes|
|:-----------:|:-----------:|:------|
|2            |v0.6         |Added counting structures to the body. The first version of the LCP array.|
|1            |v0.5         |Added a proper header to the file.|
|0            |v0.1 to v0.4 | |

There used to be a tool for converting index files to the new version. It turned out to be inconvenient to maintain, as the new index extensions cannot be efficiently generated from the index itself.

## Header

```
struct GCSAHeader
{
  uint32_t tag;
  uint32_t version;
  uint64_t path_nodes;
  uint64_t edges;
  uint64_t order;
  uint64_t flags;
};
```

* `tag` identifies the **file format**. Its value must be `0x6C5A6C5A`.
* `version` identifies the **version** of the index file. The current version is `2`.
* `path_nodes` and `edges` store the number of **path nodes** and **edges**, respectively.
* `order` is the **order** of the path graph. Longer queries may result in false positives.
* `flags` is currently unused.

## Body

In the following, `bwt_type` is a shorthand for `sdsl::wt_huff<>`, while `bit_vector` is `sdsl::bit_vector`.

```
  bwt_type                  bwt;
  Alphabet                  alpha;

  // The last BWT position in each path is marked with an 1-bit.
  bit_vector                path_nodes;
  bit_vector::rank_1_type   path_rank;
  bit_vector::select_1_type path_select;

  // The last outgoing edge from each path is marked with an 1-bit.
  bit_vector                edges;
  bit_vector::rank_1_type   edge_rank;
  bit_vector::select_1_type edge_select;

  // Paths containing samples are marked with an 1-bit.
  bit_vector                sampled_paths;
  bit_vector::rank_1_type   sampled_path_rank;

  // The last sample belonging to the same path is marked with an 1-bit.
  sdsl::int_vector<0>       stored_samples;
  bit_vector                samples;
  bit_vector::select_1_type sample_select;

  // Structures used for counting queries.
  SadaSparse                extra_pointers;
  SadaCount                 redundant_pointers;
```

* `bwt` is the **Burrows-Wheeler transform**, which encodes the **incoming edges**. For each incoming edge in **lexicographic order**, `bwt` contains the **comp value** of the **label** of the **from node** of the path node at the other end of the edge.
* `alpha` is an object for mapping between **comp values** and **characters**. It also stores the **cumulative counts** of comp values in `bwt`.
* `path_nodes` is a mapping between **path nodes** and **incoming edges**.
* `edges` is a mapping between **path nodes** and **outgoing edges**.
* `sampled_paths` marks the **path nodes** with **sampled from nodes**.
* `stored_samples` contains the **sampled from nodes**.
* `samples` is a mapping between **path nodes** with samples and the **sampled from nodes**.
* `_rank` and `_select` denote structures supporting **rank** and **select** queries on the corresponding bitvector.
* `extra_pointers` stores the number of additional **from nodes** in each **path node**. The encoding supports counting the **sum** of stored values over **lexicographic ranges**.
* `redundant_pointers` stores the number of **from nodes** that become **redundant** at each **internal suffix tree node** in inorder. The encoding is a **less compressed** variant of the one used for `extra_pointers`.

## LCP array

```
  sdsl::int_vector<0>  data;
  sdsl::int_vector<64> offsets;
  size_type            lcp_size, branching_factor;
```

* `data` contains the **LCP array** and the **range minimum tree** in level-wise order, starting from the leaves (level 0).
* `offsets` points to the **starting offset** of each level in `data`. Level `i` is stored as `data[offsets[i]]` to `data[offsets[i + 1] - 1]`.
* `lcp_size` is the **size** of the LCP array (the number of path nodes). It is stored separately to avoid handling empty objects as special cases.
* `branching_factor` is the **branching factor** in the range minimum tree.
