***WARNING: The construction interface is going to change completely!***

The primary GCSA constructor takes up to five parameters:

* `std::vector<KMer>& kmers` contains the **input graph** (see [[GraphFormat]]).
* `size_type kmer_length` is the **length** of the paths.
* `size_type doubling_steps` (optional; default 3) is the number of **doubling steps** to perform. The implementation currently supports 1-3 steps.
* `size_type size_limit` (optional; default 200) is the **size limit** in gigabytes for **path graphs**. This limits the size of temporary files, while peak memory usage can be somewhat higher.
* `const Alphabet& _alpha` (optional) is an object that maps **characters** to **comp values** (a contiguous range of small integers).

The constructor writes several large temporary files to disk to save memory. After the index has been built, it can be **serialized** and **loaded** by using the SDSL `serialize()` / `load()` interface.
