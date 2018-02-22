## General

The main GCSA file format consists of a header and a body. The LCP array is stored in a separate file. The default extensions for the files are `.gcsa` and `.lcp`, respectively.

## File format versions

|Index version|LCP version|GCSA2 version|Changes|
|:-----------:|:---------:|:-----------:|:------|
|3            |1          |v0.8         |Faster and smaller GCSA encoding based on compressed suffix arrays. A proper file format for the LCP array.|
|2            |0          |v0.6         |Added counting structures to the body. The first version of the LCP array.|
|1            |-          |v0.5         |Added a proper header to the file.|
|0            |-          |until v0.4   | |

There used to be a tool for converting index files to the new version. It turned out to be inconvenient to maintain, as the new index extensions cannot be efficiently generated from the index itself.

## GCSA header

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
* `version` identifies the **version** of the index file. The current version is `3`.
* `path_nodes` and `edges` store the number of **path nodes** and **edges**, respectively.
* `order` is the **order** of the path graph. Longer queries may result in false positives.
* `flags` is currently unused.

## GCSA body

```
  typedef sdsl::bit_vector      bit_vector;
  typedef sdsl::bit_vector_il<> fast_vector;
  typedef sdsl::sd_vector<>     sparse_vector;

  GCSAHeader                              header;
  Alphabet                                alpha;

  // Indicator bitvectors for characters using fast encoding.
  std::vector<fast_vector>                fast_bwt;
  std::vector<fast_vector::rank_1_type>   fast_rank;

  // Indicator bitvectors for characters using sparse encoding.
  std::vector<sparse_vector>              sparse_bwt;
  std::vector<sparse_vector::rank_1_type> sparse_rank;

  // The last outgoing edge from each path is marked with an 1-bit.
  fast_vector                             edges;
  fast_vector::rank_1_type                edge_rank;

  // Paths containing samples are marked with an 1-bit.
  fast_vector                             sampled_paths;
  fast_vector::rank_1_type                sampled_path_rank;

  // The last sample belonging to the same path is marked with an 1-bit.
  sdsl::int_vector<0>                     stored_samples;
  bit_vector                              samples;
  bit_vector::select_1_type               sample_select;

  // Structures used for counting queries.
  SadaSparse                              extra_pointers;
  SadaCount                               redundant_pointers;
```

* `header` is the **GCSA header** from the previous section.
* `alpha` is an object for mapping between **comp values** and **characters**. It also stores the **cumulative counts** of comp values in the BWT.
* `fast_bwt` and `sparse_bwt` contain the **indicator bitvectors** `Bc` for each comp value `c` in the alphabet. We have `Bc[i] == 1` iff `BWT[i]` contains `c` (if the path node with lexicographic rank `i` has a predecessor with label `c`). By default, we use the fast encoding for the bases (`ACGT`) and the smaller sparse encoding for the technical characters (`$N#`).
* `edges` is a mapping between **path nodes** and **outgoing edges**.
* `sampled_paths` marks the **path nodes** with **sampled start nodes**.
* `stored_samples` contains the **sampled start nodes**.
* `samples` is a mapping between **path nodes** with samples and the **sampled start nodes**.
* `_rank` and `_select` denote structures supporting **rank** and **select** queries on the corresponding bitvector.
* `extra_pointers` stores the number of additional **start nodes** in each **path node**. The encoding supports counting the **sum** of stored values over **lexicographic ranges**.
* `redundant_pointers` stores the number of **start nodes** that become **redundant** at each **internal suffix tree node** in inorder. The encoding is a **less compressed** variant of the one used for `extra_pointers`.

## LCP array header

```
struct LCPHeader
{
  uint32_t tag;
  uint32_t version;
  uint64_t size;
  uint64_t branching;
  uint64_t flags;
};
```

* `tag` identifies the **file format**. Its value must be `0x6C5A7C94`.
* `version` identifies the **version** of the LCP file. The current version is `1`.
* `size` is the **size** of the LCP array (the number of path nodes). It is stored separately to avoid handling empty objects as special cases.
* `branching` is the **branching factor** in the range minimum tree.
* `flags` is currently unused.

## LCP array body

```
  sdsl::int_vector<0>  data;
  sdsl::int_vector<64> offsets;
```

* `data` contains the **LCP array** and the **range minimum tree** in level-wise order, starting from the leaves (level 0).
* `offsets` points to the **starting offset** of each level in `data`. Level `i` is stored as `data[offsets[i]]` to `data[offsets[i + 1] - 1]`.
