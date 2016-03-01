## Benchmarking tool

The performance of GCSA can be benchmarked using the `query_gcsa` tool.

```
query_gcsa base_name patterns
```

The tool reads the index corresponding to **base name** `base_name` and a set of **patterns** (one per line) from `patterns`. It filters out patterns consisting entirely of character `N` and then queries the index with the remaining patterns using a **single thread**. There are three benchmarks at the moment:

* `find()`: Total time for all queries in seconds and query speed in microseconds/query and in megabytes/second.
* `count()`: Total time for non-empty queries in seconds and query speed in microseconds/query.
* `locate()`: Total time for non-empty queries in seconds and query speed in microseconds/query and in occurrences/second.

## Benchmarks

...
