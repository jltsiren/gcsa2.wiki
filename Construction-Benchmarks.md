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

We build a **GCSA index** for the **input graph** using **3 doubling steps**, increasing the path length from 16 to 128:
```
build_gcsa -d 3 -o human_e4_d3 -v \
           $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}_e4; done) \
           > log.txt 2> errors.txt
```
The resulting index `human_e4_d3.gcsa` works correctly with patterns of length 128 or less. Longer queries may result in false positives.

There are four phases in index construction:

1. **Preprocessing** the input graph and building some supporting data structures. This takes **an hour** and requires **48 gigabytes** of memory. Preprocessing is mostly I/O bound.
1. **Transforming** the input graph into an order-128 pruned de Bruijn graph. This requires **9 hours** while using less memory than preprocessing. Some parts of this phase are CPU-bound, while others are I/O bound.
1. **Building** the index and the LCP array. This heavily I/O bound phase takes **4 hours** and increases memory usage to **52 gigabytes**.
1. **Verifying** the index (optional). This phase is heavily CPU-bound and takes slightly over **an hour**. Because the entire input graph has to be loaded into memory, memory usage increases to **128 gigabytes**.

While the index can be built on a system with 64 gigabytes of memory, it is better to have at least 96 gigabytes. Some graph transformations write large files to disk and then read them into memory immediately. This is obviously much faster, if the file is still in disk cache.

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
Output:             human_e4_d3.gcsa, human_e4_d3.lcp
Doubling steps:     3
Size limit:         500 GB
Branching factor:   64
Threads:            32
Temp directory:     .
Verbosity:          full

Index built in 50601.5 seconds
Memory usage: 52.3142 GB
I/O volume: 2842.72 GB read, 2300.21 GB write

Paths:            5728783771
Edges:            5903661943
Samples:          824889654 (at 538785240 positions, 41 bits each)
Max query:        128

Core index:       3870.03 MB
Samples:          4913.03 MB
Counter:          1270.71 MB
LCP array:        4856.35 MB
Total size:       14910.1 MB

Queried the index with 1531142677 patterns in 4199.1 seconds (364636 patterns / second)
Index verification complete

Final memory usage: 127.902 GB
```

## Results (v0.8)

|Doubling steps        |      1|      2|      3|
|----------------------|:-----:|:-----:|:-----:|
|Path length           |     32|     64|    128|
|Kmers                 |  6.20G|  16.7G|   116G|
|Path nodes            |  4.37G|  5.24G|  5.73G|
|Index size            |       |       |       |
|- Graph only          |2.89 GB|3.46 GB|3.78 GB|
|- Basic index         |9.50 GB|8.64 GB|8.58 GB|
|- With extensions     |13.2 GB|13.6 GB|14.6 GB|
|Construction time     | 7.44 h| 10.4 h| 14.1 h|
|Memory usage          |59.8 GB|51.9 GB|52.3 GB|
|Disk usage            | 387 GB| 415 GB| 478 GB|
|Disk I/O: read        |1.37 TB|2.02 TB|2.78 TB|
|Disk I/O: write       |0.88 TB|1.51 TB|2.25 TB|

With more doubling steps, the path graph starts to resemble the input graph better. As a result, the index requires less samples, index construction takes less memory, and the size of the basic index gets smaller. The improvements in construction time over v0.7 come from lower Lustre load during the benchmarks.

## Old results (v0.7)

|Doubling steps        |      1|      2|      3|
|----------------------|:-----:|:-----:|:-----:|
|Path length           |     32|     64|    128|
|Kmers                 |  6.20G|  16.7G|   116G|
|Path nodes            |  4.37G|  5.24G|  5.73G|
|Index size            |       |       |       |
|- Graph only          |3.28 GB|3.93 GB|4.29 GB|
|- Basic index         |9.97 GB|9.19 GB|9.17 GB|
|- With extensions     |13.6 GB|14.1 GB|15.2 GB|
|Construction time     | 8.62 h| 12.1 h| 16.1 h|
|Memory usage          |63.1 GB|55.9 GB|56.6 GB|
|Disk usage            | 387 GB| 415 GB| 478 GB|
|Disk I/O: read        |1.37 TB|2.02 TB|2.78 TB|
|Disk I/O: write       |0.88 TB|1.51 TB|2.25 TB|
