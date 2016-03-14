## Benchmarking tool

The performance of GCSA can be benchmarked using the `query_gcsa` tool.

```
query_gcsa base_name patterns
```

The tool reads the index corresponding to **base name** `base_name` and a set of **patterns** (one per line) from `patterns`. It filters out patterns consisting entirely of character `N` and then queries the index with the remaining patterns using a **single thread**. There are four benchmarks at the moment:

* `find()`: Total time for all queries in seconds and query speed in microseconds/query and in megabytes/second.
* `parent()`: Total time for all non-empty queries in seconds and query speed in microseconds/query.
* `count()`: Total time for non-empty queries in seconds and query speed in microseconds/query.
* `locate()`: Total time for non-empty queries in seconds and query speed in microseconds/query and in occurrences/second.

## Benchmarks

The following benchmarks are from a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory. Temporary files were written to a distributed Lustre file system.

### Datasets

We use the order-64 index from the [[construction benchmarks|Construction Benchmarks]]. We extracted 351555 patterns of length 16 and 32 from the original vg files using the following script:

```
OUTPUT=../gcsa/reads_$1
rm -f $OUTPUT

for i in *.vg
do
  vg sim -l $1 -n $(($(stat --printf="%s" $i)/10000)) -f $i >> $OUTPUT
done
```

### Results (v0.6)

