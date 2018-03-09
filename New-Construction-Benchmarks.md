## General

This benchmarks with GCSA2 v1.1 follows the [GBWT construction benchmarks](https://github.com/jltsiren/gbwt/wiki/Construction-Benchmarks). It assumes that we already have the per-chromosome VG graphs and GBWT indexes.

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
  GBWT_INDEX=${INDEXES}/${INPUT}.gbwt
  $VG prune -r -p ${INPUT}.vg > ${INPUT}_restored.vg
  $VG prune -u -g $GBWT_INDEX -a -m $OUTPUT_MAPPING -p ${INPUT}.vg > ${INPUT}_unfolded.vg
done
```

The pruning takes several hours. Unfolding creates duplicates of the pruned nodes and stores a mapping from the duplicates to the corresponding original nodes in `~/indexes/node_mapping`.

## Index construction

GCSA construction is much faster than before due to using SSD as temporary disk. By using the node mapping with the unfolded graphs, we create a haplotype-aware index that includes the kmers from all 1000GP haplotypes. 

Run the following in `~/indexes`:

```
#!/bin/bash

VG=~/vg/bin/vg
GRAPHS=~/graphs
LOGS=~/logs
MAPPING=node_mapping

export TMPDIR=/large_disk/tmp

for type in unfolded restored; do
  LOGFILE=${LOGS}/gcsa_${type}.log
  rm -f $LOGFILE

  START=$(date +%s)
  echo "Start time: $START" >> $LOGFILE
  echo >> $LOGFILE

  OUTPUT=${TMPDIR}/${type}.gcsa
  $VG index -g $OUTPUT -f $MAPPING \
      $(for i in $(seq 22; echo X; echo Y); do echo chr${i}_${type}.vg; done) 2>> $LOGFILE
  rm -f ${TMPDIR}/vg-kmers-tmp-*
  rm -f ${TMPDIR}/gcsa_*

  STOP=$(date +%s)
  echo >> $LOGFILE
  echo "Finish time: $STOP" >> $LOGFILE
  echo "Total time: $(($STOP-$START)) seconds" >> $LOGFILE
done
```

The indexes are written to the temporary directory, because they are too large to store on the root disk. Cleaning up the temporary files is a good practice, as failed index construction may leave them behind.

**The following is now obsolete.**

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
