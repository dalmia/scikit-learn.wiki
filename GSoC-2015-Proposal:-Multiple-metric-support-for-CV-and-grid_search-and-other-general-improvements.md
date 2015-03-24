**ORGANIZATION:** Python Software Foundation

**SUB-ORGANIZATION:** scikit-learn

**ABSTRACT:**
In this project, I propose to :

1. Make CV iterators data independent and provide a clean API w/adequate deprecations.
2. Group together, cleanup and organize model evaluation and optimization modules.
3. Multiple metric support to enhance scikit-learn's hyper param grid_search/randomized search.
4. 
5. 
6. Extend sample_weight and partial_fit (online learning) support to as many models as possible.
7. Make an extensive Cross Validation tutorial.
8. Participate in project wide bug fixes/code reviews/documentation improvements along the way.

#### Detailed Project Implementation.

#####1. Make CV iterators data independent and provide a clean API w/adequate deprecations.

I have already begun work on this which attempts to build upon Ignacio Rosi's pull request
regarding the same - Refer [#4294](https://github.com/scikit-learn/scikit-learn/pull/4294).

This essentially attempts to separate the data dependent parameters from the `__init__` and
providing a clean API like estimators enjoy, via the `split(X, y=None)` method.

At the end of this all the examples which directly use CV also need to be changed.

#####2. Group together, cleanup and organize model evaluation and optimization modules.

This attempts to fix #1850

This involves moving all the modules of `learning_curve`, `cross_validation` and
`grid_search` into `model_selection` and providing a clean module level import path as discused in
 [#1850](https://github.com/scikit-learn/scikit-learn/pull/1850) and also a clean
 deprecation path for compatibility with older versions.

I am planning to salvage PR [#4254](https://github.com/scikit-learn/scikit-learn/pull/4254), for the same.

The final `model_selection` structure should look somewhat like this (taken from Joel's comment :p)

* partition.py -- `KFold`, `train_test_split`, `check_cv`.
* validate.py -- `cross_val_score`, `permutation_test_score`, `learning_curve`, `validation_curve`
* search.py -- `GridSearchCV`, `RandomizedSearchCV`
* scoring.py -- `make_scorer`, `get_scorer`, `check_scorer`, etc.
* utils.py -- `ParameterGrid` (may be used by `validation_curve`), `ParameterSampler`

This also involves refactoring all the imports to reflect the new module structure, in the examples,
docs as well as sources.

To keep the diff reviewable (as this was a problem previously), I would like to do this, if possible
via 3 different PRs one each for grid_search, learning_curve and cross_validation.

Estimated completion date - April 30th

**SIDENOTE** 

Both of the above works involve touching most of the code of CV objects, which should give me a good understanding of
their design and working. This I belive will help me in adding the multiple metric support as cleanly as possible.

One important note for both of the above works is that, they need to be done in the month of April itself
as quite a few other GSoC projects/PRs involve CV objects and with this as WIP it would be really difficult
to keep all of our works synchronized (since we will be disintegrating the code to multiple files, a
clean git rebase is impossible, only manual updation would work)

#####3. Multiple metric support to enhance scikit-learn's CV objects.

Goal is to provide multiple metric support to grid_search, randomized search, learning_curve and cross_validation.

This is a major work requiring a clean design and a lot of discussions. I would like to 
devote the entire month of May to do this as cleanly as possible.

The main goal in providing multiple metric support is that the the algorithm (grid search, random search etc)
for multiple metrics should run in a single iteration for all the metrics as opposed to
doing the same in one iteration per metric (as is done currently).

Mattheiu Blondel has done most of the work for this at PR 
[#2759](https://github.com/scikit-learn/scikit-learn/pull/2759).
I would be building upon his PR and finishing up what ever needs to be done to fix
[#1850](https://github.com/scikit-learn/scikit-learn/issues/1850) completely.

This would involve 1-3 days to discuss what needs to be done further upon 
Mattheiu's existing work and scavenging the PR ([#2759](https://github.com/scikit-learn/scikit-learn/pull/2759)
and issue [#1850](https://github.com/scikit-learn/scikit-learn/issues/1850)) for comments and discussions to frame a
clear todo.

I belive this can be completed, with full time involvement, by May end.

#####4.`sample_weight` support in `grid_search` `cross_validation`, `learning_curve` and `rfe`.

Noel Dawe (ndawe) has neatly done this and have got the same reviewed with positive feedback from core devs
at PR [#1574](https://github.com/scikit-learn/scikit-learn/pull/1574) and Vlad Niculae (vene) has also made
a few changes to the same at PR [#3524](https://github.com/scikit-learn/scikit-learn/pull/3524).

I will raise a new PR for the same and initiate discussion on whether the following todo by Vlad needs to be completed

* `fit_params` and `scorer_params` starting with `sample_` will be indexed by train-test splits.
* support `fit_params` and `scorer_params` in `learning_curve` and `RFECV`
* Tests and examples for the same.

I would like to allocate 2 weeks, starting from June 1st, for the same as most of the work is already done.

Parallelly I would also be working on :
* Finish up, if not already done, the `sample_weight` support to all the metrics -
(Could have gotten merged before itself)
Refer #4115, #4067, #4087

Estimated completion date: June 15th

#####5.Generalized Cross Validation and Early Stopping.

This idea was raised by Andreas (amueller) in #1626.

The goal is to optimize 

#####6. 

#####8. Participate in project wide bug fixes/code reviews along the way.

I am planning to tackle at the least one bug fix (and if possible one PR review) every
week.

#####7. Make an extensive Cross Validation tutorial.

Make/improve an extensive tutorial on cross validation.

#####8. Improve docstring, examples and documentation.

Work on #3846, #3912
To be done in parallel along with the main work.

For #3846, the 98 examples can be split up into one example per day, starting from may,
which would typically take around 15 minutes max per day.

#### Timeline
I have my exams on April 9th, 22nd and 25th and hence won't be able to fully
devote my time in the month of April alone.

#####Main Timeline -
March 23 - March  31 &

April  9 - April  20:    1. Make CV iterators data independent and provide a clean API w/adequate deprecations.

April 17 - April  30:    2. Group together, cleanup and organize model evaluation and optimization modules.

May    1 - May    31:    3. Multiple metric support to enhance scikit-learn's hyper param grid_search/CV modules.

June   1 - July   15:    4. Extend `sample_weight` and `partial_fit` (online learning) support to as many models as possible.

July  15 - July   20:    

July  20 - July   31:    6. Implement built in abs max scaler, Nesterov's momentum and finish up the Multilayer Perceptron module.

August 1 - August 31:    Finish up any left over work and bring the ML tutorial to a good shape.

#####Auxillary Timeline -
May    1 - Aug   25:     7. Forge a nice tutorial on CV + add more examples.

May    1 - Aug   25:     9. Work on #3912 and 1 example per day for #3846.

#### My availability during GSoC

I will be working full-time on this project, as my undergrad exam gets over by late April.
I will be able to easily devote at least 8 x 7 hours per week.

As long as I am awake I'll be mostly online on gitter / ragvrv@gmail.com and will respond within one day max.

#### References
* Nesterov's momentum - 

  * http://youtu.be/7HZk7kGk5bU?t=9m59s

  * https://github.com/scikit-learn/scikit-learn/pull/www.cs.toronto.edu/~fritz/absps/momentum.pdf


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

01. https://github.com/scikit-learn/scikit-learn/pull/3891 - (merged) - Decision function for the OneVsOneClassifier
02. https://github.com/scikit-learn/scikit-learn/pull/4295 - (merged) - Scaling scores to (-0.5, 0.5) instead of [-0.4, 0.4]
03. https://github.com/scikit-learn/scikit-learn/pull/4023 - (merged) - Fix docstring/signature mismatch
04. https://github.com/scikit-learn/scikit-learn/pull/4029 - (merged) - Add NotFittedError class and fix all modules to raise uniform errors when not fitted
05. https://github.com/scikit-learn/scikit-learn/pull/3907 - (unmerged) - `partial_fit` tests and assert_xmodel helpers;
06. https://github.com/scikit-learn/scikit-learn/pull/4261 - (merged) - Fix broken `L1` deprecations and svm scale C example
07. https://github.com/scikit-learn/scikit-learn/pull/4362 - (unmerged) - Make `PyFuncDistance` (cython) picklable.
08. https://github.com/scikit-learn/scikit-learn/pull/4432 - (unmerged) - docstring --> comments for a cleaner output in nose verbose mode.
09. https://github.com/scikit-learn/scikit-learn/pull/4226 - (merged) - Handle numerical instability in `ElasticNetCV` and `LassoCV`
10. https://github.com/scikit-learn/scikit-learn/pull/4076 - (merged) - Add silhouette analysis plot for KMeans
11. https://github.com/scikit-learn/scikit-learn/pull/4126 - (WIP) - Multilabel Confusion Matrix
12. https://github.com/scikit-learn/scikit-learn/pull/4115 - (WIP - more tests needed) - `sample_weight` support to MCC.
13. https://github.com/scikit-learn/scikit-learn/pull/4294 - (WIP - 20%) - Make CV iterators data independent.
14. https://github.com/scikit-learn/scikit-learn/pull/4288 - (WIP - 80%) - Allow nan for userdefined metric in dbscan et al

Few other minor bug/documentation fixes were not included.