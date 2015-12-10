# Hyperplane and Cross-polytope

Currently, FALCONN supports two LSH families:
hyperplane LSH and cross-polytope LSH. In general,
hyperplane LSH is simpler to tune (since it has fewer parameters) and preprocessing the dataset
when setting up the table is somewhat faster.
On the other hand, cross-polytope LSH offers better query times and can be 4 - 10x faster than hyperplane LSH
on medium to large data sets. 

Formally, hyperplane and cross-polytope LSH have theoretical guarantees for the
cosine similarity (angular distance). In practice, both hyperplane and cross-polytope LSH are
often still useful for the Euclidean distance (in all of R<sup>d</sup>) or a maximum inner product search,
despite being designed for cosine similarity.

At their core, both hyperplane LSH and cross-polytope LSH are randomized space partitions of a
d-dimensional unit sphere centered at the origin. The two hash families differ in how granular
these partitions are.

## Hyperplane LSH

Hyperplane LSH is fairly simple: to partition a sphere, we sample a _random
hyperplane_ through the center of the sphere and cut the sphere across it in order to get two parts of equal size.
An alternative way of thinking about it is as follows: we sample
a random d-dimensional vector r whose coordinates are i.i.d. standard Gaussians.
To hash a point v, we then compute the sign of the dot product &lt;r, v&gt;.

For two points with angle &alpha; between then, the probability of collision is
exactly equal to 1 - &alpha;/&pi;.

## Cross-polytope LSH
First, we quickly review the what a d-dimensional cross-polytope is.
Let e<sub>1</sub>, ..., e<sub>2d</sub> be the set of signed standard basis vectors, i.e., each e<sub>i</sub>
has exactly one nonzero coordinate that is either +1 or -1.
The d-dimensional cross-polytope is the convex hull of these signed standard basis vectors.
So in 2 dimensions, the cross-polytope is a rotated square; and in 3 dimensions, the cross-polytope is the octahedron.
The cross-polytope is also known as the l<sub>1</sub>-unit ball, i.e., all points on the surface of the cross-polytope have l<sub>1</sub>-norm 1).

First, we describe a simplified version of cross-polytope LSH, which is easier to describe but slow to compute.
We start with sampling a random rotation S. Then, for a point v, we
set its hash to the plus-minus standard basis vector that is the closest to Sv.
That is, we partition the sphere into 2d buckets. Another way of saying the same
is: we inscribe a randomly rotated
[cross-polytope](https://en.wikipedia.org/wiki/Cross-polytope) into the sphere,
and then partition the sphere according to the Voronoi cells of the vertices
of the cross-polytope.

The reason why the above simple version is impractical is that truly random
rotations are expensive: computing Sv given v takes time O(d<sup>2</sup>). To
deal with this issue, we use _pseudo-random_ rotations instead. The underlying
primitive here is the
[Fast Hadamard Transform](https://github.com/FALCONN-LIB/FFHT). Unlike truly
random rotations, we might need _more than one_ pseudo-random rotation to get
enough randomness. This brings the evaluation time down to O(d log d).

For extremely high-dimensional sparse data (think bag of words), we
apply feature hashing to some intermediate dimension d', and then apply the
cross-polytope LSH, which speeds-up the hash computation. The smaller d' is,
the faster hashing becomes, but at a cost of worsening the quality.

Finally, instead of inscribing a fully-dimensional cross-polytope we can
inscribe a d'-dimensional cross-polytope with 2d' vertices. This allows for
better granularity. For instance, when d' = 1, this simply becomes the
Hyperplane LSH family.