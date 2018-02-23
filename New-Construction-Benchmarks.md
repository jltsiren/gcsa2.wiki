## General

This benchmarks follows the [GBWT construction benchmarks](https://github.com/jltsiren/gbwt/wiki/Construction-Benchmarks). It assumes that we already have the per-chromosome VG graphs and XG/GBWT indexes.

We build a 256-mer index both strands of the 1000GP graph. This is a much more expensive task than building a 128-mer index for the forward strand in the [earlier benchmarks](https://github.com/jltsiren/gcsa2/wiki/Construction-Benchmarks).

## Pruning the graphs

Before we can build the index, we must prune the complex regions of the graph. Otherwise these regions will generate orders of magnitude more kmers than what we can index. We use two pruning modes: `--restore-paths` (restored), which restores the reference path after pruning, and `--unfold-paths` (unfolded), which adds paths corresponding to the reference and the haplotypes stored in the GBWT index.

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
