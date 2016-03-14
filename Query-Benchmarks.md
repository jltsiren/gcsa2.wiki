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

The following benchmarks are from a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory.

### Datasets

We use the order-64 index from the [[construction benchmarks|Construction Benchmarks]]. We extracted patterns of length 16 and 32 from the original vg files using the following script:

```
OUTPUT=../gcsa/reads_$1
rm -f $OUTPUT

for i in *.vg
do
  vg sim -l $1 -n $(($(stat --printf="%s" $i)/10000)) -f $i >> $OUTPUT
done
```

### Results (v0.6)

|Pattern length      |                          16|                          32|
|:-------------------|:--------------------------:|:--------------------------:|
|Patterns            |                      351584|                      351555|
|Matching patterns   |                      347453|                      333258|
|Total occurrences   |                  1828744900|                    52608886|
|Distinct occurrences|                   872392294|                    34262169|
|`find()`            |  18.1 µs/query<br>0.84 MB/s|  37.9 µs/query<br>0.81 MB/s|
|`parent()`          |               0.40 µs/query|               0.28 µs/query|
|`count()`           |               0.94 µs/query|               0.43 µs/query|
|`locate()`          |                            |468 µs/query<br>219755 occ/s|