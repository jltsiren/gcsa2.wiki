The following benchmarks are from a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory. Temporary files were written to a distributed Lustre file system.

## Graph construction

See the [vg wiki](https://github.com/ekg/vg/wiki/working-with-a-whole-genome-variation-graph) for obtaining the necessary files.

We start by building **vg graphs** for each of the chromosomes separately:
```
for i in $(seq 1 22; echo X; echo Y)
do
  vg construct -R $i -r hs37d5.fa \
     -v ALL.wgs.phase3_shapeit2_mvncall_integrated_v5b.20130502.sites.vcf.gz \
     -t 32 -m 50 > $i.vg
done

vg ids -j $(for i in $(seq 22; echo X; echo Y); do echo $i.vg; done)
```

Then we create temporary **pruned graphs** and extract all **16-mers** from the forward strand:
```
for i in $(seq 1 22; echo X; echo Y)
do
  vg mod -pl 16 -t 16 -e 4 ${i}.vg | vg mod -S -l 100 - > ${i}_e4.vg
  vg kmers -gB -k 16 -F -H 1000000000 -T 1000000001 \
     -t 16 ${i}_e4.vg > chr${i}_e4.graph
  rm -f ${i}_e4.vg
done
```

Now we have the **input graph** in files `chr*_e4.graph`, one file per chromosome. The first `vg mod` command removed the 16-mers crossing more than 4 nontrivial edges, while the second one removed subgraphs shorter than 100 bases.

## GCSA construction

We build a **GCSA index** for the **input graph** using **2 doubling steps**, increasing the path length from 16 to 64:
```
build_gcsa -d 2 -o human_e4_d2 -v \
           $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}_e4; done) \
           > log.txt 2> errors.txt
```
The resulting index `human_e4_d2.gcsa` works correctly with patterns of length 64 or less. Longer queries may result in false positives.

There are four phases in index construction:

1. **Preprocessing** the input graph and building some supporting data structures. This takes almost **an hour** and requires **48 gigabytes** of memory. Preprocessing is mostly I/O bound.
1. **Transforming** the input graph into an order-64 pruned de Bruijn graph. This requires almost **9 hours** while using less memory than preprocessing. Some parts of this phase are CPU-bound, while others are I/O bound.
1. **Building** the index and the LCP array. This heavily I/O bound phase takes almost **4 hours** and increases memory usage to **56 gigabytes**.
1. **Verifying** the index (optional). This phase is heavily CPU-bound and takes slightly over **1.5 hours**. Because the entire input graph has to be loaded into memory, memory usage increases to **126 gigabytes**.

While the index can be built on a system with 64 gigabytes of memory, it is better to have at least 128 gigabytes. Some graph transformations write large files to disk and then read them into memory immediately. This is obviously much faster, if the file is still in disk cache.

Construction log:
```
GCSA builder

Input:              chr1_e4.graph (binary format)
Input:              chr2_e4.graph (binary format)
Input:              chr3_e4.graph (binary format)
Input:              chr4_e4.graph (binary format)
Input:              chr5_e4.graph (binary format)
Input:              chr6_e4.graph (binary format)
Input:              chr7_e4.graph (binary format)
Input:              chr8_e4.graph (binary format)
Input:              chr9_e4.graph (binary format)
Input:              chr10_e4.graph (binary format)
Input:              chr11_e4.graph (binary format)
Input:              chr12_e4.graph (binary format)
Input:              chr13_e4.graph (binary format)
Input:              chr14_e4.graph (binary format)
Input:              chr15_e4.graph (binary format)
Input:              chr16_e4.graph (binary format)
Input:              chr17_e4.graph (binary format)
Input:              chr18_e4.graph (binary format)
Input:              chr19_e4.graph (binary format)
Input:              chr20_e4.graph (binary format)
Input:              chr21_e4.graph (binary format)
Input:              chr22_e4.graph (binary format)
Input:              chrX_e4.graph (binary format)
Input:              chrY_e4.graph (binary format)
Output:             human_e4_d2.gcsa, human_e4_d2.lcp
Doubling steps:     2
Size limit:         500 GB
Branching factor:   64
Threads:            32
Temp directory:     .

Index built in 48835.5 seconds
Memory usage: 56.1141 GB
I/O volume: 2279.02 GB read, 1754.28 GB write

Paths:            5266590144
Edges:            5434553930
Samples:          917929101 (at 518740055 positions, 41 bits each)
Max query:        64
Index size:       10668.5 MB
Without samples:  6182.01 MB
LCP size:         3826.75 MB

Queried the index with 1531142677 patterns in 5998.17 seconds (255268 patterns / second)
Index verification complete

Final memory usage: 126.148 GB
```

## Results (v0.6)

|Doubling steps        |      1|      2|      3|
|----------------------|:-----:|:-----:|:-----:|
|Path length           |     32|     64|    128|
|Paths                 |  4.39G|  5.27G|  5.76G|
|- de Bruijn Graph     |  6.23G|  16.9G|   118G|
|Index size            |13.7 GB|14.2 GB|       |
|- GCSA only           |11.1 GB|10.4 GB|       |
|- GCSA without samples|5.18 GB|6.04 GB|       |
|- LCP array           |2.60 GB|3.74 GB|       |
|Construction time     | 9.85 h| 13.6 h|       |
|Memory usage          |63.2 GB|56.1 GB|       |
|Disk usage            | 401 GB| 424 GB|       |
|Disk I/O: read        |1.55 TB|2.23 TB|       |
|Disk I/O: write       |1.05 TB|1.71 TB|       |

Construction requires more time and memory than in v0.5 because of the counting structures. With one doubling step, the index requires more samples and hence more memory to build.

## Old results (v0.5)

|Doubling steps   |      1|      2|      3|
|-----------------|:-----:|:-----:|:-----:|
|Path length      |     32|     64|    128|
|Paths            |  4.39G|  5.27G|  5.76G|
|- de Bruijn Graph|  6.23G|  16.9G|   118G|
|Index size       |9.99 GB|9.22 GB|9.23 GB|
|- without samples|4.10 GB|4.84 GB|5.27 GB|
|Construction time| 7.20 h| 11.4 h| 15.5 h|
|Memory usage     |43.8 GB|43.8 GB|43.8 GB|
|Disk usage       | 401 GB| 424 GB| 489 GB|
|Disk I/O: read   |1.43 TB|2.11 TB|2.89 TB|
|Disk I/O: write  |1.05 TB|1.71 TB|2.47 TB|
