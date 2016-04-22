## Benchmarking tool

The performance of GCSA can be benchmarked using the `query_gcsa` tool.

```
query_gcsa base_name patterns
```

The tool reads the index corresponding to **base name** `base_name` and a set of **patterns** (one per line) from `patterns`. It filters out patterns consisting entirely of character `N` and then queries the index with the remaining patterns using a **single thread**. There are four benchmarks at the moment:

* `find()`: Total time for all queries in seconds and query speed in microseconds/query and in megabytes/second.
* `parent()`: Total time for all non-empty queries in seconds and query speed in microseconds/query.
* `count()`: Total time for non-empty queries in seconds and query speed in microseconds/query.
* `locate()`: Total time for non-empty queries in seconds and query speed in microseconds/query and in microseconds/occurrence.

## Benchmarks

The following benchmarks are from a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory.

### Datasets

We use the order-64 index from the [[construction benchmarks|Construction Benchmarks]]. We extracted patterns of length 16, 32, and 64 from the original vg files using the following script:

```
OUTPUT=../gcsa/reads_$1
rm -f $OUTPUT

for i in *.vg
do
  vg sim -l $1 -n $(($(stat --printf="%s" $i)/10000)) -f $i >> $OUTPUT
done
```

### Results (v0.6.1)

|Pattern length   |           16|           32|           64|
|:----------------|:-----------:|:-----------:|:-----------:|
|Patterns         |       351584|       351555|       351567|
|Matching patterns|       347453|       333258|       326101|
|Matching nodes   |   1828744900|     52608886|       326323|
|Occurrences      |    872392294|     34262169|      1345914|
|`find()`         |18.0 µs/query|37.7 µs/query|75.3 µs/query|
|`parent()`       |0.40 µs/query|0.27 µs/query|0.25 µs/query|
|`count()`        |0.93 µs/query|0.44 µs/query|0.33 µs/query|
|`locate()`       |  8.61 µs/occ|  4.52 µs/occ|1.66 µs/query|