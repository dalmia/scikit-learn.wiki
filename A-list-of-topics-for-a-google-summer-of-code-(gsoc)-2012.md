# A list of topics for a Google summer of code (GSOC) 2012

## Online Low Rank Matrix Completion

Possible mentor: Olivier Grisel

Possible candidate: Vlad Niculae, ?

Goal: Online or Minibatch SGD or similar on a squared l2 reconstruction loss + low rank penalty (nuclear norm) on scipy.sparse matrix: the implicit components of the sparse input representation would be interpreted by the algorithms as missing values rather that zero values.

Application: Build a scalable recommender system example, e.g. on the [movielens dataset](http://www.grouplens.org/node/73).

TODO: find references in the literature.

## Online Non Negative Matrix Factorization

Possible mentor: Olivier Grisel

Possible candidate: Vlad Niculae, ?

Goal: Online or Minibatch NMF using SGD + positive projections (or any other out-of-core algorithms) accepting both dense and sparse matrix as input (decomposition components can be dense array only).

Application: Build a scalable topic model e.g. on million of Wikipedia abstracts for instance [using this script](https://github.com/ogrisel/dbpediakit).

TODO: find references in the literature.

## Robust PCA

Algorithms for decomposing a design matrix into a low rank + sparse components.

Possible mentor: ?

Possible candidate: Kerui Min (Minibio: "I'm a graduate student at UIUC who is currently pursuing the research work related to low-rank matrices recovery & Robust PCA.")

Applications: ?

References:

- http://perception.csl.uiuc.edu/matrix-rank/home.html
- http://www.icml-2011.org/papers/41_icmlpaper.pdf (randomized algorithm supposedly scalable to larg-ish datasets)

## Multilayer Perceptron / Neural Network

Possible mentor: Andreas Mueller

Goal: Implement a stochastic gradient descent algorithm to learn a multi-layer perceptron.

References:

- http://en.wikipedia.org/wiki/Multi-layer_perceptron
- http://www.springerlink.com/content/4w0bab2v3qnqhwyr/

## SVM with low rank kernel approximation

Possible mentor: Andreas Mueller

Goal: Implement a stochastic gradient descent SVM using a low-rank kernel approximation.

References:

- http://pages.cs.wisc.edu/~swright/papers/sncss_tpami.pdf

## Generalized Additive Models 

Possible mentor: Paolo Losi (others?)

Goal: Implement one of the state of art methods for Generalized Additive Models
Sparse Version of it is SpAM

References:
- arxiv.org/pdf/0711.4555
- http://code.google.com/p/google-summer-of-code-2011-r/downloads/detail?name=Juemin_Yang.tar.gz&can=2&q=
- http://en.wikipedia.org/wiki/Generalized_additive_model
- http://arxiv.org/abs/0806.4115
- http://www.stats.ox.ac.uk/~meinshau/liso.pdf