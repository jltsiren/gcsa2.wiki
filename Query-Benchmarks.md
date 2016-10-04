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

We use the order-128 index from the [[construction benchmarks|Construction Benchmarks]]. We extracted patterns of length 16, 32, 64, and 128 from the original vg files using the following script:

```
OUTPUT=../gcsa/reads_$1
rm -f $OUTPUT

for i in *.vg
do
  vg sim -l $1 -n $(($(stat --printf="%s" $i)/10000)) -f $i >> $OUTPUT
done
```

### Results (v0.8)

|Pattern length   |           16|           32|           64|          128|
|:----------------|:-----------:|:-----------:|:-----------:|:-----------:|
|Patterns         |       351584|       351555|       351567|       351596|
|Matching patterns|       347453|       333258|       326101|       316500|
|Matching nodes   |   2476958723|    112223394|      2625471|       316500|
|Occurrences      |    872392294|     34262169|      1345914|       374917|
|`find()`         |4.75 µs/query|10.8 µs/query|22.5 µs/query|45.3 µs/query|
|`parent()`       |0.42 µs/query|0.28 µs/query|0.26 µs/query|0.26 µs/query|
|`count()`        |0.87 µs/query|0.38 µs/query|0.29 µs/query|0.26 µs/query|
|`locate()`       |  5.85 µs/occ|  5.44 µs/occ|  2.92 µs/occ|  3.13 µs/occ|

The new encoding that avoids `select()` queries in backward searching improves the performance significantly over v0.7.

### Old results (v0.7)

|Pattern length   |           16|           32|           64|          128|
|:----------------|:-----------:|:-----------:|:-----------:|:-----------:|
|Patterns         |       351584|       351555|       351567|       351596|
|Matching patterns|       347453|       333258|       326101|       316500|
|Matching nodes   |   2476958723|    112223394|      2625471|       316500|
|Occurrences      |    872392294|     34262169|      1345914|       374917|
|`find()`         |18.3 µs/query|37.9 µs/query|76.1 µs/query| 149 µs/query|
|`parent()`       |0.41 µs/query|0.28 µs/query|0.26 µs/query|0.26 µs/query|
|`count()`        |0.87 µs/query|0.38 µs/query|0.28 µs/query|0.26 µs/query|
|`locate()`       |  12.1 µs/occ|  11.1 µs/occ|  5.76 µs/occ|  5.98 µs/occ|
