## Documentation

* Graphs: [[Data model|Data Model]] | [[File formats|Graph Formats]]
* [[GCSA formats|GCSA Formats]]
* Interface: [[Construction|Construction Interface]] | [[Queries|Query Interface]] | [[Algorithms|Algorithms]]
* Benchmarks (v1.2): [[Construction|New Construction Benchmarks]]
* Benchmarks (v0.8): [[Construction|Construction Benchmarks]] | [[Queries|Query Benchmarks]]
* [[Version history|Version History]]

## Public interface

Everything is in namespace `gcsa`. Use linker option `-lgcsa2` to link against the GCSA2 library.

* [algorithms.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/algorithms.h): Algorithms
  * Includes [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/gcsa.h)
  * Includes [lcp.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/lcp.h)
* [gcsa.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/gcsa.h): GCSA
  * Includes [files.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/files.h)
* [lcp.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/lcp.h): LCP array
  * Includes [files.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/files.h)
* [files.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/files.h): Graph files and file formats
  * Includes [support.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/support.h)
* [support.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/support.h): Support structures
  * Includes [utils.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/utils.h)
* [utils.h](https://github.com/jltsiren/gcsa2/blob/master/include/gcsa/utils.h): Basic definitions

## Background

* [[Compressed suffix arrays and FM-indexes|CSA vs. FMI]]
