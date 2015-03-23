**Name**: Artem Sobolev

**Email**: [github login with dash replaced by dot]@gmail.com

**Github**: Barmaley-exe

**Blog**: http://barmaley.exe.name/

## Background
I’m a MSc-level student in Computer Science and Software Engineering student at Saint-Petersburg State University, Russia. Also I study Data Minig at Computer Science Center and Yandex School of Data Analysis. I’ve completed several Machine Learning classes, and did a project on recommendation systems. I also did several SWE internships with one of them being a research-oriented ML internship.

## Proposal
My proposal is to introduce a new module designed for Metric Learning. This is an established area of research whose methods would be nice to have implemented in scikit-learn. Those metrics could be used in KNN classifier, and KMeans once (and if) such support is added.

Most of metric learning models learn a positive-semidefinite matrix A, which corresponds to a [Mahalanobis distance](http://en.wikipedia.org/wiki/Mahalanobis_distance). It can be shown (`x^T A y = x^T L^T L y = (L x)^T (L y)` where `A = L^T L` is a Cholesky decomposition) that this is equivalent to (linear) mapping of the data into a new space and then taking the Euclidean distance. Thus, all of so to say linear metric learners can be implemented as transformers: we just apply `L` from the Cholesky decomposition to our data.
 
When it comes to nonlinear metrics, there's an interesting trick, named [KernelPCA trick](http://arxiv.org/abs/0804.1441). Basically, one can just `Pipeline` the kernel PCA and a (linear) metric learning algorithm to get the same effect as if trained kernelized version of the later one. Unfortunately, it doesn't work with all the algorithms, but out of those I'm proposing (LMNN, NCA and ITML, more on that later) several (LMNN and NCA) do work in that way. ITML should not be mixed with the Kernel PCA.

It's worth notion that there's a nonlinear version of NCA, which uses multilayer neural networks (a stack of RBMs) to find a nonlinear transformation `f(x)`. The method seems quite heavy, and it's not clear how easy it'd be to reuse current RBM implementation (they speak about fine-tuning by backpropagation). Therefore I decided it's not worth implementing.

### API
Core contribution of this project would be a `metric_learning` (all names are preliminary) module with several different algorithms. Each of them would be a transformer that utilizes `y` during `fit`, where `y` is a usual vector of labels of training samples. So each transformer does supervised dimensional reduction.

Each transformer will also have a `metric_` attribute to get an instance of `DistanceMetric`, that can be used in KNN (and possibly KMeans).

A flaw of such a design is that we have a bunch of transformers in a module that's supposed to do metric learning. I think, the module should also ship some metric factories. A metric factory is something like an combination of an estimator and a `DistanceMetric`: once fitted it can be used just like a regular `DistanceMetric`. `predict` of a single value doesn't make sense in that case, but if needed can be set to the distance from 0.

### Details
I propose to implement several highly recognized and most cited algorithms:
* LMNN — [Distance Metric Learning for Large Margin Nearest Neighbor Classification](http://papers.nips.cc/paper/2795-distance-metric-learning-for-large-margin-nearest-neighbor-classification.pdf)
* ITML — [Information-Theoretic Metric Learning](http://www.cs.utexas.edu/users/pjain/pubs/metriclearning_icml.pdf)
* NCA — [Neighbourhood Components Analysis](http://papers.nips.cc/paper/2566-neighbourhood-components-analysis.pdf).
 There is an [issue](https://github.com/scikit-learn/scikit-learn/issues/3213) to add it, but it didn't turn into a pull-request.


## Timeline (preliminary)

Weeks …, 0: Get a clear understanding of all algorithms, design all of them.

Weeks 1, 2: Add custom distance function to KMeans and other distance-based (clustering) methods?

Weeks 3, 4: Implement NCA

Weeks 5, 6: Implement LMNN

Weeks 7, 8: Implement ITML

Weeks 9, 10: Kernelized ITML

Weeks 11, 12, 13: Clean-up. Write a tutorial, add more tests, fix documentation.

## Prior contributions
* https://github.com/scikit-learn/scikit-learn/pull/4390 — merged
* https://github.com/scikit-learn/scikit-learn/pull/4326 — merged
* https://github.com/scikit-learn/scikit-learn/pull/4388 — merged
* https://github.com/scikit-learn/scikit-learn/pull/4237 — hold out until post-GSoC?

