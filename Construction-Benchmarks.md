The following benchmarks are from a system with two 16-core AMD Opteron 6378 processors and 256 gigabytes of memory. Temporary files were written to a distributed Lustre file system. GCSA2 v0.4 was used in the benchmarks.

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
  vg kmers -gB -k 16 -F -H 1000000000 -T 1000000001 -t 16 ${i}_e4.vg > chr${i}_e4.graph
  rm -f ${i}_e4.vg
done
```

Now we have the **input graph** in files `chr*_e4.graph`, one file per chromosome. The first `vg mod` command removed the 16-mers crossing more than 4 nontrivial edges, while the second one removed subgraphs shorter than 100 bases.