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

## References

1. Roberto Grossi and Jeffrey Scott Vitter: **Compressed Suffix Arrays and Suffix Trees with Applications to Text Indexing and String Matching**. SIAM Journal on Computing 35(2):378-407, 2005.
2. Paolo Ferragina and Giovanni Manzini: **Indexing compressed text**. Journal of the ACM 52(4):552-581, 2005.
3. Michael Burrows and David J. Wheeler: **A block sorting lossless data compression algorithm**. Technical report 124, Digital Equipment Corporation, 1994.
