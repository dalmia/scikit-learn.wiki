This page references projects and code snippets (gists) which are compatible with the scikit-learn API conventions.

### Projects

#### Different models and algorithms

* [lightning](https://github.com/scikit-learn-contrib/lightning) Large-scale linear classification and regression in Python/Cython
* [libOPF](https://github.com/LibOPF/LibOPF) Optimal path forest classifier
* [pyIPCA](https://github.com/pickle27/pyIPCA) Incremental Principal Component Analysis
* [sklearn_pandas](https://github.com/paulgb/sklearn-pandas/) bridge for scikit-learn pipelines and pandas data frame with dedicated transformers.
* [py-earth](https://github.com/jcrudy/py-earth) Multivariate adaptive regression splines
* [HMMLearn] (https://github.com/hmmlearn/hmmlearn) Hidden Markov Models
* [sklearn-compiledtrees](https://github.com/ajtulloch/sklearn-compiledtrees/) generate a C++ implementation of the predict function for decision trees (and ensembles) trained by sklearn. Useful for latency-sensitive production environments.
* [glm-sklearn](https://github.com/jcrudy/glm-sklearn) scikit-learn compatible wrapper around the GLM module in statsmodel.
* [Fast svmlight / libsvm file loader](https://github.com/mblondel/svmlight-loader)
* [pyensemble](https://github.com/dclambert/pyensemble) An implementation of Caruana et al's Ensemble Selection algorithm in Python, based on scikit-learn
* [seqlearn](https://larsmans.github.io/seqlearn/): sequence classification library (HMMs, structured perceptron)
* [lda](https://pypi.python.org/pypi/lda): fast implementation of Latent Dirichlet Allocation in Cython ([github](https://github.com/ariddell/lda/))
* [random-output-trees](https://github.com/arjoly/random-output-trees) Multi-output random forest on randomised output space
* [nolearn](https://github.com/dnouri/nolearn) scikit-learn compatible wrappers for neural net libraries, and other utilities.
* [sklearn-theano](https://github.com/sklearn-theano/sklearn-theano) Scikit-learn compatible tools using theano
* [Sparse Filtering](https://github.com/jmetzen/sparse-filtering) Unsupervised feature learning based on sparse-filtering
* [Kernel Regression](https://github.com/jmetzen/kernel_regression) Implementation of Nadaraya-Watson kernel regression with automatic bandwidth selection
* [Extreme Learning Machines](https://github.com/dclambert/Python-ELM) Implementation of ELM (random layer + ridge) with a scikit-learn compatible interface.
* [gplearn](https://github.com/trevorstephens/gplearn) Genetic Programming for symbolic regression tasks.
* [auto-sklearn](https://github.com/automl/auto-sklearn) Drop-in replacement for a scikit-learn estimator that performs automatic model and parameter selection
* [fastFM](https://github.com/ibayer/fastFM) Fast factorization machine implementation compatible with scikit-learn
* [pyFM](https://github.com/coreylynch/pyFM) Another implementation of FMs in Python
* [kmodes](https://github.com/nicodv/kmodes) k-modes clustering algorithm for categorical data, and several of its variations
* [sklearn-deap](https://github.com/rsteca/sklearn-deap) Use evolutionary algorithms instead of gridsearch in scikit-learn. 
* [gp-extras](https://github.com/jmetzen/gp_extras) Additional kernels that can be used in scikit-learn's GaussianProcessRegressor

#### Application-specific projects

* [astroML](http://www.astroml.org/) data mining for astronomy
* [nilearn] (http://nilearn.github.io/) NeuroImaging with scikit-learn

### Gists

* [Multi-Layer-Perceptron](https://gist.github.com/2061456) neural network classifier trained by SGD
* [Non-Negative Garotte](https://gist.github.com/2351057)
* [Kernel SGD](https://gist.github.com/2573392)
* [Fuzzy K-means and K-medians](https://gist.github.com/1451300)
* [Kernel k-means](https://gist.github.com/mblondel/6230787)
* [Non-negative Least-Squares](https://gist.github.com/mblondel/4421380)
* [Non-negative Matrix Factorization for I-divergence](https://gist.github.com/omangin/8801846)
* [K-means + RBF transformation](https://gist.github.com/larsmans/5996074), inspired by [The secret of the big guys](http://fastml.com/the-secret-of-the-big-guys/)
* [Multiclass SVMs](https://gist.github.com/mblondel/97cffbea574a5890f0d7)
* [Coordinate descent solver for NMF](https://gist.github.com/mblondel/09648344984565f9477a) (designed for sparse data without missing values)

### Other

Code snippets that do not follow the fit / predict / transform API.

* [Adaptive Lasso](https://gist.github.com/1610922) (no class provided)
* Generating data with [non-parametric Gaussian mixture models](https://gist.github.com/2011426). Useful if you need "random" data that should have non-trivial structure.
* [scikit-protopy](https://github.com/dvro/scikit-protopy) scikit-learn compatible prototype selection and generation algorithms.