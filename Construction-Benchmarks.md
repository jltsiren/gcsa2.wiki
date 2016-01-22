The following benchmarks are from a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory. Temporary files were written to a distributed Lustre file system. GCSA2 v0.5 was used in the benchmarks.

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
  vg mod -pl 16 -t 16 -e ${1} ${i}.vg | vg mod -S -l 100 - > ${i}_e4.vg
  vg kmers -gB -k 16 -F -H 1000000000 -T 1000000001 \
     -t 16 ${i}_e4.vg > chr${i}_e4.graph
  rm -f ${i}_e4.vg
done
```

Now we have the **input graph** in files `chr*_e4.graph`, one file per chromosome. The first `vg mod` command removed the 16-mers crossing more than 4 nontrivial edges, while the second one removed subgraphs shorter than 100 bases.

## GCSA construction

We build a **GCSA index** for the **input graph** using **2 doubling steps**, increasing the path length from 16 to 64:
```
build_gcsa -d 2 -o human_e4_d2 \
           $(for i in $(seq 1 22; echo X; echo Y); do echo chr${i}_e4; done) \
           > log.txt 2> errors.txt
```
The resulting index `human_e4_d2.gcsa` works correctly with patterns of length 64 or less. Longer queries may result in false positives.

There are three phases in index construction:

1. Transforming the **input graph** into an order-64 **pruned de Bruijn graph**. This took **9 hours**, required **44 gigabytes of memory**, and used **424 gigabytes of disk space**. This phase was sometimes CPU-bound, sometimes I/O bound.
1. Building the **index**. This phase was I/O bound and took **2 hours** with a light Lustre load.
1. **Verifying** the index (optional). This phase was again CPU-bound and took a little over **1 hour**. Because the entire input graph had to be loaded into memory, memory usage increased to **121 gigabytes**.

While the index can be built on a system with 64 gigabytes of memory, it is better to have at least 128 gigabytes. Some graph transformations write large files to disk and then read them into memory immediately. This is obviously much faster, if the file is still in disk cache.

Construction log:
```
GCSA builder

Input:           chr1_e4.graph (binary format)
Input:           chr2_e4.graph (binary format)
Input:           chr3_e4.graph (binary format)
Input:           chr4_e4.graph (binary format)
Input:           chr5_e4.graph (binary format)
Input:           chr6_e4.graph (binary format)
Input:           chr7_e4.graph (binary format)
Input:           chr8_e4.graph (binary format)
Input:           chr9_e4.graph (binary format)
Input:           chr10_e4.graph (binary format)
Input:           chr11_e4.graph (binary format)
Input:           chr12_e4.graph (binary format)
Input:           chr13_e4.graph (binary format)
Input:           chr14_e4.graph (binary format)
Input:           chr15_e4.graph (binary format)
Input:           chr16_e4.graph (binary format)
Input:           chr17_e4.graph (binary format)
Input:           chr18_e4.graph (binary format)
Input:           chr19_e4.graph (binary format)
Input:           chr20_e4.graph (binary format)
Input:           chr21_e4.graph (binary format)
Input:           chr22_e4.graph (binary format)
Input:           chrX_e4.graph (binary format)
Input:           chrY_e4.graph (binary format)
Output:          human_e4_d2.gcsa
Doubling steps:  2
Size limit:      500 GB
Threads:         32
Temp directory:  .

Index built in 41065.6 seconds
Memory usage: 43.8248 GB
I/O volume: 2161.86 GB read, 1749.37 GB write

Paths:            5266590144
Edges:            5434553930
Samples:          917929101 (at 518740055 positions, 41 bits each)
Max query:        64
Index size:       9443.61 MB
Without samples:  4957.16 MB

Index verification complete

Final memory usage: 120.982 GB
```

## Results (v0.5)

|Doubling steps   |      1|      2|      3|
|-----------------|:-----:|:-----:|:-----:|
|Path length      |     32|     64|    128|
|Paths            |  4.39G|  5.27G|  5.76G|
|- de Bruijn Graph|  6.23G|  16.9G|   114G|
|Index size       |9.99 GB|9.22 GB|9.23 GB|
|- without samples|4.10 GB|4.84 GB|5.27 GB|
|Construction time| 7.20 h| 11.4 h| 15.5 h|
|Memory usage     |43.8 GB|43.8 GB|43.8 GB|
|Disk usage       | 401 GB| 424 GB| 489 GB|
|Disk I/O: read   |1.43 TB|2.11 TB|2.89 TB|
|Disk I/O: write  |1.05 TB|1.71 TB|2.47 TB|

The number of nodes in the corresponding de Bruijn graph is an estimate for path length 128.

## Old results (v0.4)

|Doubling steps   |      1|      2|      3|
|-----------------|:-----:|:-----:|:-----:|
|Path length      |     32|     64|    128|
|Paths            |  5.84G|  7.42G|  9.07G|
|Index size       |12.6 GB|13.0 GB|14.8 GB|
|Construction time| 9.01 h| 12.5 h| 18.3 h|
|Memory usage     |44.7 GB|44.7 GB|50.9 GB|
|Disk usage       | 450 GB| 559 GB| 737 GB|
|Disk I/O: read   |1.57 TB|2.49 TB|3.75 TB|
|Disk I/O: write  |1.14 TB|2.02 TB|3.19 TB|
