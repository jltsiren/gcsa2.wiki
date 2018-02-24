## General

This benchmarks with GCSA2 v1.1 follows the [GBWT construction benchmarks](https://github.com/jltsiren/gbwt/wiki/Construction-Benchmarks). It assumes that we already have the per-chromosome VG graphs and XG/GBWT indexes.

We build a 256-mer index both strands of the 1000GP graph. This is a much more expensive task than building a 128-mer index for the forward strand in the [earlier benchmarks](https://github.com/jltsiren/gcsa2/wiki/Construction-Benchmarks).

## Pruning the graphs

Before we can build the index, we must prune the complex regions of the graph. Otherwise these regions will generate orders of magnitude more kmers than what we can index. We use two pruning modes:

* `-r` (restored) restores the reference path after pruning.
* `-u` (unfolded) adds paths corresponding to the reference and the haplotypes stored in the GBWT index. With this option, pruning only removes unobserved recombinations from the graph.

In order to build the pruned graphs, run the following in `~/graphs`:

```
#!/bin/bash

VG=~/vg/bin/vg
INDEXES=~/indexes
MAPPING=node_mapping
OUTPUT_MAPPING=${INDEXES}/${MAPPING}

cp $MAPPING $OUTPUT_MAPPING
for i in $(seq 1 22; echo X; echo Y)
do
  INPUT=chr${i}
  XG_INDEX=${INDEXES}/${INPUT}.xg
  GBWT_INDEX=${INDEXES}/${INPUT}.gbwt
  $VG prune -r -x $XG_INDEX -p ${INPUT}.vg > ${INPUT}_restored.vg
  $VG prune -u -x $XG_INDEX -g $GBWT_INDEX -a -m $OUTPUT_MAPPING -p ${INPUT}.vg > ${INPUT}_unfolded.vg
done
```

The pruning takes several hours. Unfolding creates duplicates of the pruned nodes and stores a mapping from the duplicates to the corresponding original nodes in `~/indexes/node_mapping`.

## Index construction

Instead of using `vg index`, we first output the input kmers using `vg kmers` and then build the indexes with `build_gcsa`. This gives use more control over the placement of temporary files. By using the node mapping with the unfolded graphs, we create a haplotype-aware index that includes the kmers from all 1000GP haplotypes. 

Run the following in `~/indexes`:

```
#!/bin/bash

VG=~/vg/bin/vg
BUILD_GCSA=~/vg/deps/gcsa2/build_gcsa
GRAPHS=~/graphs
LOGS=~/logs
MAPPING=node_mapping
KMER_DIR=/disk1/tmp
INDEX_DIR=/disk2/tmp

export TMPDIR=/large_disk/tmp

for type in unfolded restored; do
  for i in $(seq 1 22; echo X; echo Y); do
    $VG kmers -k 16 -g -B -p ${GRAPHS}/chr${i}_${type}.vg > ${KMER_DIR}/chr${i}.graph
  done
  LOGFILE=${LOGS}/gcsa_${type}.log
  ERRFILE=${LOGS}/gcsa_${type}.err
  OUTPUT=${INDEX_DIR}/${type}
  rm -f $LOGFILE $ERRFILE
  ${BUILD_GCSA} -l 2048 -o $OUTPUT -m $MAPPING -D $TMPDIR $(for i in $(seq 1 22; echo X; echo Y); do echo ${KMER_DIR}/chr${i}; done) >> $LOGFILE 2>> $ERRFILE
  rm -f ${TMPDIR}/gcsa*
  rm -f ${KMER_DIR}/*.graph
done
```

The indexes are written to a temporary directory `/disk2/tmp`, because they are too large to store on the root disk. Cleaning up the temporary files `${TMPDIR}/gcsa*` is a good practice, as failed index construction may leave them behind.

The following results only consider the actual GCSA2 construction. Generating the input kmers takes a few hours for each index, and the kmers take 209 GB (restored

|Mode                   |     Restored|     Unfolded|
|-----------------------|:-----------:|:-----------:|
|**Construction time**  |   **37.4 h**|   **43.6 h**|
|- Preprocessing        |        3.2 h|        2.9 h|
|- Prefix-doubling      |       24.6 h|       28.2 h|
|- Merging              |        3.1 h|        4.1 h|
|- Construction         |        6.5 h|        8.5 h|
|**Memory usage**       |   **102 GB**|   **108 GB**|
|**Disk usage**         | **1,220 GB**| **1,622 GB**|
|- Kmers                |       209 GB|       221 GB|
|- Temporary files      |     1,010 GB|     1,401 GB|
|**Disk I/O**           |**13,203 GB**|**15,852 GB**|
|- Read                 |     7,153 GB|     8,538 GB|
|- Write                |     6,050 GB|     7,314 GB|
|**Index size**         |  **30.4 GB**|  **34.0 GB**|
|- Core index           |       7.7 GB|       8.5 GB|
|- Samples              |       9.3 GB|      10.4 GB|
|- Counter              |       2.5 GB|       2.9 GB|
|– LCP array            |      10.9 GB|      12.2 GB|
|**Kmers**              |             |             |
|- k = 32               |        11.2G|        11.9G|
|- k = 48               |        17.2G|        19.4G|
|- k = 64               |        26.9G|        30.4G|

The kmer counts do not include kmers containing character N, unlike in the earlier benchmarks.
