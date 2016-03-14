## Documentation

* Graphs: [[Data model|Data Model]] | [[File formats|Graph Formats]]
* [[GCSA formats|GCSA Formats]]
* Interface: [[Construction|Construction Interface]] | [[Queries|Query Interface]] | [[Algorithms|Algorithms]]
* Benchmarks: [[Construction|Construction Benchmarks]] | [[Queries|Query Benchmarks]]
* [[Version history|Version History]]

## Public interface

* [algorithms.h](https://github.com/jltsiren/gcsa2/blob/master/algorithms.h): Algorithms
  * Includes [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/gcsa.h)
  * Includes [lcp.h](https://github.com/jltsiren/gcsa2/blob/master/lcp.h)
* [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/gcsa.h): GCSA
  * Includes [files.h](https://github.com/jltsiren/gcsa2/blob/master/files.h)
* [lcp.h](https://github.com/jltsiren/gcsa2/blob/master/lcp.h): LCP array
  * Includes [files.h](https://github.com/jltsiren/gcsa2/blob/master/files.h)
* [files.h](https://github.com/jltsiren/gcsa2/blob/master/files.h): Graph files and file formats
  * Includes [support.h](https://github.com/jltsiren/gcsa2/blob/master/support.h)
* [support.h](https://github.com/jltsiren/gcsa2/blob/master/support.h): Support structures
  * Includes [utils.h](https://github.com/jltsiren/gcsa2/blob/master/utils.h)
* [utils.h](https://github.com/jltsiren/gcsa2/blob/master/utils.h): Basic definitions

## Background

* [[Compressed suffix arrays and FM-indexes|CSA vs. FMI]]
