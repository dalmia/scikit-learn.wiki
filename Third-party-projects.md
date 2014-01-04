This page points to useful snippets of code (gists in github-speak) that implement features related
to scikit-learn but that might not be suitable for inclusion (yet):

* [Multi-Layer-Perceptron](https://gist.github.com/2061456) (neural network) classifier, trained with SGD. Could serve as a basis for a Cython-Version for later inclusion.
* Generating data with [non-parametric Gaussian mixture models](https://gist.github.com/2011426). Useful if you need "random" data that should have non-trivial structure.
* [Adaptive Lasso](https://gist.github.com/1610922) (should be added to linear_model)
* [Non-Negative Garotte](https://gist.github.com/2351057) (should be added to linear_model)
* [Kernel SGD](https://gist.github.com/2573392)
* [Fuzzy K-means and K-medians](https://gist.github.com/1451300)
* [Fast svmlight / libsvm file loader](https://github.com/mblondel/svmlight-loader)
* [Kernel k-means](https://gist.github.com/mblondel/6230787)
* [Non-negative Least-Squares](https://gist.github.com/mblondel/4421380)

If you think that some of these snippets are very useful, we encourage you to work on them so that they can be included in scikit-learn. This entails writing tests, documentation, checking for low hanging performance optimization, and making sure that they follow well the scikit-learn API. See the [contributing guide](https://github.com/scikit-learn/scikit-learn/blob/master/CONTRIBUTING.md).