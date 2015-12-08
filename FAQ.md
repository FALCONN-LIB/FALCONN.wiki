# Frequently Asked Questions
- **Q:** You say that FALCONN uses LSH. What is LSH anyway?
- **A:** LSH is locality-sensitive hashing, a way to partition a metric space into nicely-shaped cells. See a brief [[LSH primer|LSH Primer]] for an introduction.
- **Q:** My favorite paper about the nearest neighbor search claims that LSH requires lots of memory and is thus impractical. Is that true?
- **A:** Yes and no. As defined originally, LSH indeed can require lots of memory and for large datasets that may be infeasible. However, in 2007, researchers [came up](http://www.cs.princeton.edu/cass/papers/mplsh_vldb07.pdf) with a simple and incredibly efficient way to reduce the space used by the LSH-based data structure, called _multiprobe LSH_. FALCONN supports multiprobe LSH and works very well with the whole data structure being as small as the dataset itself or even smaller.
- **Q:** FALCONN provides LSH for cosine similarity. How come you claim it can be used for the general Euclidean distance?
- **A:** 