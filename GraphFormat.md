## Both formats

* All **paths** must have the **same length**. Paths ending at the sink node must be **padded** with `$`s.
* Using excessively large node identifiers is probably a bad idea. The identifiers of different nodes do not have to form a contiguous range.
* GCSA does not use node orientations, so they can also be encoded in ndoe identifiers. It is probably a bad idea to use the reverse complement orientation for the source node and the sink node.
* Node **offsets** can be from 0 to 1023. The offsets must start from 0 and be **contiguous** for the same node of the original graph.

## Binary format (default)

### General

* Every field is an **unsigned 64-bit integer**. The bulk of the file is in native GCSA input format.
* Each input file consists of one or more **sections**. Each section starts with a **header**, followed by **data**. Multiple files with the same kmer length can be **concatenated** into a single file.

### Header

* One field for **future use**. In the current version, its value must be 0.
* The **number of paths** in the section.
* The **length** of the paths.

### Data

* The **paths** as `KMer` structures in an arbitrary order.
* Each structure consists of **three fields**: `key`, `from`, and `to`.

### `key`

* Created by `Key::encode(const Alphabet& alpha, const std::string& kmer, byte_type pred, byte_type succ)`.
* `alpha` is an object that maps between **character values** and **comp values** (the internal alphabet of GCSA). The default constructor of `Alphabet` creates an object that maps `$ACGTN#` to 0-6.
* `kmer` is the fixed-length **label** of the path.
* `pred` encodes the **labels** of the nodes **preceding the path**. `pred & (1 << comp)` is true iff `comp` is a comp value for one of the labels.
* `succ` encodes the set of character **labels** at the **extension nodes** of the path.

### `from`

* Encodes the **start node** of the path.
* Created by `Node::encode(size_type node_id, size_type node_offset)` or `Node::encode(size_type node_id, size_type node_offset, bool reverse_complement)`.
* `node_id` is the **identifier** of the corresponding node in the original graph. The identifier uses the **highest 53 bits**.
* `reverse_complement` tells the **orientation** of the node. **Bit 10** is used to store the orientation, with **forward** orientation encoded as `0` and **reverse complement** encoded as `1`.
* `node_offset` is the **start offset** (in the label of the node of the original graph) for the path. We use the **lower 10 bits**.

### `to`

* Encodes an **extension node** of the path in the same way as `from`.
* If the path has **multiple extension nodes**, **separate** `KMer` objects with different `to` fields must be created for each of them. The `succ` field of the `key` may encode all extension node labels or just the one corresponding to this object, whichever is more convenient.

## Text format (for debugging purposes)
