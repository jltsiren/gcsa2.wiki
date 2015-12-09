## New file format

The index file format changed in **GCSA2 v0.5**. The new format has a new header, but the body is still the same as before. See below for converting indexes to the new file format.

### Header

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
* `version` identifies the **version** of the index file. The current version is `1`.
* `path_nodes` and `edges` store the number of **path nodes** and **edges**, respectively.
* `order` is the **order** of the path graph. Longer queries may result in false positives.
* `flags` is currently unused.

### Body

## Conversion tool
