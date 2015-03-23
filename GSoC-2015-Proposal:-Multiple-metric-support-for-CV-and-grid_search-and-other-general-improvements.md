**ORGANIZATION:** Python Software Foundation

**SUB-ORGANIZATION:** scikit-learn

**ABSTRACT:**
In this project, I propose to :

1. Make CV iterators data independent and provide a clean API w/adequate deprecations.
2. Group together, cleanup and organize model evaluation and optimization modules.
3. Multiple metric support to enhance scikit-learn's hyper param grid_search/CV modules.
4. Extend sample_weight and partial_fit (online learning) support to as many models as possible.
5. Mallow's Cp for LASSO / LARS
6. Implement built in abs max scaler, Nesterov's momentum and finish up the Multilayer Perceptron module.
7. Forge a self sufficient ML tutorial based on scikit-learn.
8. Participate in project wide bug fixes/code reviews along the way.
9. Improve docstring, examples and documentation.

#### STUDENT INFORMATION:

**NAME:** RAGHAV RV

**EMAIL:** ragvrv@gmail.com

**TELEPHONE:** +91 9176370278

**TIMEZONE:** GMT + 5:30 [ CHENNAI / INDIA ]

**IRC NICKNAME:** ragv

**GITHUB HANDLE:** ragv

**BLOG:** http://rvraghav93.blogspot.com

**BLOG FEED URL:** http://rvraghav93.blogspot.com/feeds/posts/default

#### UNIVERSITY INFORMATION: 

**UNIVERSITY NAME:** ANNA UNIVERSITY

**COLLEGE NAME:** SRI VENKATESWARA COLLEGE OF ENGINEERING

**DEGREE:** BACHELOR OF ENGINEERING

**MAJOR:** ELECTRONICS AND COMMUNICATIONS

**GRADUATION YEAR:** 2015

#### About me

I am Raghav R V, a final year undergrad studying in SVCE under Anna University, India.
I have taken up quite a few projects in python, over the past two years.
I have also 
[successfully completed my project in](https://www.google-melange.com/gsoc/project/details/google/gsoc2014/rvraghav93/5676830073815040)
 Google Summer of Code 2014 under Python Software Foundation / BinPy,
where I implemented simulation of [various digital components](https://github.com/BinPy/BinPy/pull/126),
ASCII based [logic visualization tools](https://github.com/BinPy/BinPy/pull/160),
[binary multiplication algorithms](https://github.com/BinPy/BinPy/pull/252) based on the bitstring
library and a few selective analog componenents like the 
[signal generator module](https://github.com/BinPy/BinPy/pull/249),
[analog buffers](https://github.com/BinPy/BinPy/pull/245) etc.

While I would like to note that most of the work that I did in BinPy were no where near
professional standards, I, nevertheless, ended up learning a lot of python / git / boolean algorithms and got the chance to interact with an awesome open source community.

I started with machine learning around september of 2014 and have contributed to scikit-learn from Nov 2014
in the form of minor bug fixes / documentation improvements etc.

I have made bug fixes at quite a few places and hence am quite well versed with our API.

#### My Contributions to scikit-learn (Including only the significant ones)

1. https://github.com/scikit-learn/scikit-learn/pull/3891 - (merged) - Decision function for the OneVsOneClassifier
2. https://github.com/scikit-learn/scikit-learn/pull/4295 - (merged) - Scaling scores to (-0.5, 0.5) instead of [-0.4, 0.4]
3. https://github.com/scikit-learn/scikit-learn/pull/4023 - (merged) - Fix docstring/signature mismatch
4. https://github.com/scikit-learn/scikit-learn/pull/4029 - (merged) - Add NotFittedError class and fix all modules to raise uniform errors when not fitted
5. https://github.com/scikit-learn/scikit-learn/pull/3907 - (unmerged) - `partial_fit` tests and assert_xmodel helpers;
6. https://github.com/scikit-learn/scikit-learn/pull/4261 - (merged) - Fix broken `L1` deprecations and svm scale C example
7. https://github.com/scikit-learn/scikit-learn/pull/4362 - (unmerged) - Make `PyFuncDistance` (cython) picklable.
8. https://github.com/scikit-learn/scikit-learn/pull/4432 - (unmerged) - docstring --> comments for a cleaner output in nose verbose mode.
9. https://github.com/scikit-learn/scikit-learn/pull/4226 - (merged) - Handle numerical instability in `ElasticNetCV` and `LassoCV`
10. https://github.com/scikit-learn/scikit-learn/pull/4076 - (merged) - Add silhouette analysis plot for KMeans
11. https://github.com/scikit-learn/scikit-learn/pull/4126 - (WIP) - Multilabel Confusion Matrix
12. https://github.com/scikit-learn/scikit-learn/pull/4115 - (WIP - more tests needed) - `sample_weight` support to MCC.
13. https://github.com/scikit-learn/scikit-learn/pull/4294 - (WIP - 20%) - Make CV iterators data independent.

Few other minor bug fixes / documentation fixes were not included.

#### Detailed Project Implementation.

#####1. Make CV iterators data independent and provide a clean API w/adequate deprecations.

I have already begun work on this which attempts to build upon Ignacio Rosi's pull request
regarding the same - Refer #4294

This essentially attempts to separate the data dependent parameters from the `__init__` and
providing a clean API like estimators enjoy, via the `split` method.

Estimated completion date - April 17th

#####2. Group together, cleanup and organize model evaluation and optimization modules.

This attempts to fix #1850

This involves moving all the modules of `learning_curve`, `cross_validation` and
`grid_search` into `model_selection` and providing a clean deprecation path.

I am planning to salvage PR #4294, for the same.

Estimated completion date - April 20th

#####3. Multiple metric support to enhance scikit-learn's hyper param grid_search/CV modules.

This is a major PR requiring a clean design and a lot of discussions. I would like to 
devote the entire month of May to do this as cleanly as possible.

Refer #2759.

#####4. Extend `sample_weight` and `partial_fit` (online learning) support to as many models as possible.

This involves extending sample_weight and online learning support to as many estimators as possible.

I would like to devote the full month of June and half of July for this one.

I would start by extending the `sample_weight` support to grid search and cross validation.
This would essentially mean reviving ndawe's PR #1574/#3524 and completing the same.

Parallelly I would also be working on :
* Extending `sample_weight` support to all the clusters and hence fix #3998 completely.
  As on March 22nd, the following clusters do not yet have the `sample_weight` support:
  Birch, Hierarchical --> Ward link, Hierarchical --> Average link, Mean shift, 
  Spectral and Affinity propagation.

* Finish up, if not already done, the `sample_weight` support to all the metrics -
(May be finished before itself)
Refer #4115, #4067, #4087

* Extending `sample_weight` support for LASSO, Elastic etc.
  Refer #3702

* Extending online learning (`partial_fit`) support to meta estimators in 
`multiclass.py` and hence address #4167

* Extending online learning (`partial_fit`) to other estimators.
TODO - List the estimators, that are planned to be supported.

Estimated completion date: July 15th

#####5. Mallow's Cp for LASSO / LARS

Refer #50, http://en.wikipedia.org/wiki/Mallows'_Cp

Include support for mallow's cp based selection of regularization parameter for LARS/LASSO.

Estimated completion date: July 20th

#####6. Implement built in abs max scaler, Nesterov's momentum and finish up the Multilayer Perceptron module.

MLP has been implemented by Issam as his GSoC project. However a few more finishing touches are needed
before it gets merged into scikit-learn.

Refer #3939

Estimated completion date: July 31

#####7. Forge a self sufficient ML tutorial based on scikit-learn.

There is a growing interest among students and professionals in taking up the study of
machine learning. This is evident from the huge interest in online MOOCs which offer
ML tutorials. As a newbie friendly machine learning library, We should revamp our tutorial by framing a
structured and in depth coverage of all the main concepts. We could use a standard book or an online
course like Stanford's CS229 as a reference to base our tutorial upon.

I will do this parallelly along with the rest of the work devoting 1 or 2 hours per day for this.

#####8. Participate in project wide bug fixes/code reviews along the way.

I am planning to tackle at the least one bug fix (and if possible one PR review)
unrelated to my main work that is scheduled for that week.

#####9. Improve docstring, examples and documentation.

Work on #3846, #3912
To be done in parallel along with the main work.

For #3846, the 98 examples can be split up into one example per day, starting from may,
which would typically take around 15 minutes max per day.

#### Timeline
I have my exams on April 9th, 22nd and 25th and hence won't be able to fully
devote my time in the month of April alone.

#####Main Timeline -
March 23 - March  31 &

April  9 - April  17:    1. Make CV iterators data independent and provide a clean API w/adequate deprecations.

April 17 - April  20:    2. Group together, cleanup and organize model evaluation and optimization modules.

May    1 - May    31:    3. Multiple metric support to enhance scikit-learn's hyper param grid_search/CV modules.

June   1 - July   15:    4. Extend `sample_weight` and `partial_fit` (online learning) support to as many models as possible.

July  15 - July   20:    5. Mallow's Cp for LASSO / LARS

July  20 - July   31:    6. Implement built in abs max scaler, Nesterov's momentum and finish up the Multilayer Perceptron module.

August 1 - August 31:    Finish up any left over work and bring the ML tutorial to a good shape.

#####Auxillary Timeline -
May    1 - Aug   25:     7. Forge a self sufficient ML tutorial based on scikit-learn.

May    1 - Aug   25:     9. Work on #3912 and 1 example per day for #3846.

#### My availability during GSoC

I will be working full-time on this project, as my undergrad exam gets over by late April.
I will be able to easily devote at least 8 x 7 hours per week.

As long as I am awake I'll be mostly online on gitter / ragvrv@gmail.com and will respond within one day max.

#### References
* Nesterov's momentum - 

  * http://youtu.be/7HZk7kGk5bU?t=9m59s

  * https://github.com/scikit-learn/scikit-learn/pull/www.cs.toronto.edu/~fritz/absps/momentum.pdf