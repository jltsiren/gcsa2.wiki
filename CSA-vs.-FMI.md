# Compressed suffix arrays and FM-indexes

This page addresses the terminological confusion regarding compressed suffix arrays, FM-indexes and the Burrows-Wheeler transform. It assumes familiarity with these BWT-based indexes.

## Basic operations

We assume a text *T[1,n]* over alphabet *Σ = [1,σ]*, with *T[n] = $ = 0* not occurring elsewhere in the text. A text index similar to the **suffix array** supports the following operations:

* `find(P)` returns the **lexicographic range** *[sp,ep]* of suffixes of text *T*, which have **pattern** *P* as a prefix.
* `locate(i)` returns a pointer to the **suffix** of text *T* with **lexicographic rank** *i*.
* `extract(i,j)` returns the **substring** *T[i,j]*.

Many of the indexes are based on the following queries on a sequence *S[1,n]*:

* `rank(i,c)` returns the number of **occurrences** of character *c* in the **prefix** *S[1,i]*.
* `select(i,c)` returns the **position** of the *i*th occurrence of character *c* in the sequence.
* `access(i)` returns the **character** *S[i]*.

## Background

Grossi and Vitter originally presented their **compressed suffix array (CSA)** [1] in STOC 2000. It was a **compressed representation** of the suffix array that supported `locate()` in sublogarithmic time. The index was used with the text like the concrete suffix array.

A bit later, Ferragina and Manzini presented the **FM-index (FMI)** [2] in FOCS 2000. They **simulated** the functionality of a suffix array by using the **Burrows-Wheeler transform (BWT)** [3]. `find()` queries were done without the original text by using **backward searching**, which was based on `rank()` queries on the BWT. `locate()` queries were solved by moving backwards in the text until the nearest **sampled pointer** by using `access()` and `rank()` on the BWT. `extract()` queries worked in a similar way as `locate()` queries.

Sadakane proposed a **simplified** version of the **compressed suffix array** that did not require the original text [4] in ISAAC 2000. Later he showed how to use **backward searching** with a CSA [5] in SODA 2002. All later compressed suffix arrays are based on these improvements.

Sadakane's CSA is based on function *Ψ* such that *SA[Ψ(i)] = SA[i]+1*. If *SA[sp,ep]* is the range of suffixes starting with character *c*, then by definition *BWT[Ψ(i)] = c* for all *i* in that range. Therefore Sadakane's compressed suffix array encodes the BWT using **indicator bitvectors** *Bc* such that *Bc[i]=1* iff *BWT[i]=c*. Hence we can interpret it as using `rank()` on BWT for `find()` and `select()` on BWT for `locate()` and `extract()`.

## Terminology

The following is a best attempt in capturing the use of terms "compressed suffix array" and "FM-index" in computer science literature:

* **compressed suffix array (1):** A descriptive term for any space-efficient text index with similar functionality as the suffix array.
* **compressed suffix array (2):** A BWT-based compressed suffix array (1) using `rank()` for `find()` and `select()` for `locate()` and `extract()`.
* **FM-index:** A BWT-based compressed suffix array (1) using `rank()` for `find()` and both `access()` and `rank()` for `locate()` and `extract()`.

The main difference between a compressed suffix array (2) and an FM-index is therefore the **relative performance** of `access()` and `select()` queries on the BWT. We can classify the existing general-purpose BWT-based indexes for graphs as follows:

* **GCSA** [6] is a compressed suffix array (2). (It was originally called Graph CSA.)
* The **Succinct de Bruijn Graph** [7] is an FM-index.
* The **Graph FM-index** in HISAT2 [8] is an FM-index.
* **GCSA2 v0.7** [9] and below was an FM-index.
* **GCSA2 v0.8** [9] and above uses FM-index-like queries in a compressed suffix array (2).

## Performance

A compressed suffix array (2) always has faster `find()` queries than a **wavelet tree-based** FM-index using the same bitvector encoding. This is because `rank()` queries in the wavelet tree require multiple `rank()` queries on bitvectors. The relative performance on `locate()` and `extract()` queries depends on several factors:

* In **plain bitvectors**, `select()` queries are an order of magnitude slower than `rank()` queries. Hence the FM-index will be faster with small alphabets and equally fast with the byte alphabet.
* The difference between `rank()` and `select()` queries on **compressed bitvectors** is generally small. As a result, the compressed suffix array (2) will be faster, regardless of alphabet size.

A compressed suffix array (2) using **plain bitvectors** is much larger than an FM-index, unless the alphabet is small. Both index types use similar space with **compressed bitvectors**.

FM-indexes for small alphabets (e.g. in **BWA**) often use the **original FM-index** encoding instead of wavelet trees. If the BWT is not compressed, such index achieves similar size and performance as a wavelet-tree based FM-index with plain bitvectors. The time/space trade-offs quickly become worse with larger alphabets.

If the alphabet is small, a compressed suffix array (2) using plain bitvectors can be made faster with **FM-index-like** `locate()` and `extract()` queries. While the index has to look at *Bc[i]* for multiple characters *c* to determine *BWT[i]*, `access()` queries are very fast in plain bitvectors. GCSA2 v0.8 improves the time/space trade-off by using plain bitvectors only for the bases (`ACGT`) and compressed bitvectors for the technical characters (`$N#`). It gains an edge over most compressed suffix array (1) implementations by using bitvectors that **interleave** the `rank()` support with the bitvector, improving memory locality.

## References

1. Roberto Grossi and Jeffrey Scott Vitter: **Compressed Suffix Arrays and Suffix Trees with Applications to Text Indexing and String Matching**. SIAM Journal on Computing 35(2):378-407, 2005.
2. Paolo Ferragina and Giovanni Manzini: **Indexing compressed text**. Journal of the ACM 52(4):552-581, 2005.
3. Michael Burrows and David J. Wheeler: **A block sorting lossless data compression algorithm**. Technical report 124, Digital Equipment Corporation, 1994.
4. Kunihiko Sadakane: **New text indexing functionalities of compressed suffix arrays**. Journal of Algorithms 48:294-313, 2003.
5. Kunihiko Sadakane: **Succinct Representations of *lcp* Information and Improvements in the Compressed Suffix Arrays**. Proc. SODA 2002, pp. 225-232, SIAM, 2002.
6. Jouni Sirén, Niko Välimäki, and Veli Mäkinen: **Indexing Graphs for Path Queries with Applications in Genome Research**. IEEE/ACM Transactions on Computational Biology and Bioinformatics 11(2):375-388, 2014.
7. Alexander Bowe, Taku Onodera, Kunihiko Sadakane, and Tetsuo Shibuya: **Succinct de Bruijn Graphs**. Proc. WABI 2012, pp. 225-235, Springer, 2012.
8. Daewhan Kim et al: **HISAT2**. [https://ccb.jhu.edu/software/hisat2/](https://ccb.jhu.edu/software/hisat2/)
9. Jouni Sirén: **Indexing Variation Graphs**. Accepted to ALENEX 2017. arXiv:1604.06605, 2017.
