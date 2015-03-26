###SUB-ORGANIZATION: scikit-learn

###Detailed Project Information.

</br>
**NOTE** - I have added descriptive tags to all the links; Reviewers may find it handy to hower over the links instead of actually visiting them.


####1. Make CV iterators data independent and provide a clean API w/ deprecations.
</br>
**Motivation:**

Cross Validation is an important tool to avoid over fitting the model. scikit-learn has a nice set of tools to split the data into train, test set based on various strategies. However, currently the CV iterator objects are data dependent, in the sense that they are initialized with data dependent parameters like `y`, `labels` etc. and restrict usability, especially if one wishes to use the generator objects for multiple datasets.

**Goal:**

The goal here is to make these generator objects data independent and provide a clean API like estimators enjoy currently.

**Implementation:**

I have already started work on the same, building upon Ignacio Rosi's work at [#3340](https://github.com/scikit-learn/scikit-learn/pull/3340 "[WIP] Data independent CV and model_selection module"). Refer PR [#4294](https://github.com/scikit-learn/scikit-learn/issues/4294 "[WIP] Make CV iterators data independent.").

This essentially attempts to separate the data dependent parameters from the `__init__` and providing a clean API using the `split(X, y=None)` method. This needs to be done without breaking the existing functionality to allow backward compatibility with previous version(s).

Also at the end, all the examples which directly use CV also need to be modified to conform to/showcase the new API.

**Tentative date of completion:** April 20th

####2. Group together, clean up and organize model evaluation and optimization modules.
</br>
This was suggested by [Joel](https://github.com/jnothman) in the issue [#1848](https://github.com/scikit-learn/scikit-learn/issues/1848 "Rename grid_search module").

**Motivation:**

Cross Validation and Model Selection related modules have grown over time via many great contributions. These need a clean up and assembly into a toplevel module `model_selection`, to group together related algorithms which will enhance their usability. For instance, `grid_search.py` contains `RandomizedSearchCV` which is not a quite appropriate structure as pointed out in the above issue.

**Goal:**

The goal is to group together related algorithms / classes / functions into the below structure which is taken from [Joel](https://github.com/jnothman)'s [comment at PR #1848](https://github.com/scikit-learn/scikit-learn/issues/1848#issuecomment-34628680 "Joel's proposed structure of the model_selection module."):

```
sklearn/
  model_selection/
    partition.py -- KFold, train_test_split, check_cv
    validate.py -- cross_val_score, permutation_test_score, learning_curve, validation_curve
    search.py -- GridSearchCV, RandomizedSearchCV
    scoring.py -- make_scorer, get_scorer, check_scorer, etc.
    utils.py -- ParameterGrid (may be used by validation_curve), ParameterSampler
```

**Implementation:**

This should probably be trivial, and would involve moving all the classes/functions of `learning_curve.py`, `cross_validation.py` and `grid_search.py` into the respective files as shown above and providing a clean module level import path as discussed in [#1848](https://github.com/scikit-learn/scikit-learn/issues/1848 "Rename grid_search module") and also support the current import structure, for backward compatibility, while issuing a deprecation warnings for those who attempt to use the same.

I am planning to salvage PR [#4254](https://github.com/scikit-learn/scikit-learn/issues/4254 "[WIP] Clean up of &#96;cross_validation&#96; et al. and &#96;model_selection&#96; refactoring"), for the same.

To keep the diff reviewable (as this was a problem previously), I would like to do this, if possible via 3 different PRs one each for `grid_search.py`, `learning_curve.py` and `cross_validation.py`.

**Tentative date of completion:** April 30th

**SIDE NOTE**:

One important note for this deliverable is that, this needs to be done in the month of April itself as quite a few other GSoC projects/PRs involve touching `cross_validation.py` et al. and with this as WIP it would be really difficult to keep all of our works synchronized (since we will be disintegrating the code to multiple files, a clean git rebase is impossible, as git would be blind to our refactoring. Only manual update would work, which may be error prone.)

Also, both of the above goals involve touching most of the code of grid search, cross validation et al., which should give me a good understanding of their design and working. This, I believe, will help me a little in adding the multiple metric support to grid search as cleanly as possible.

**3. Multiple metric support to enhance scikit-learn's CV objects.**

**Motivation:**

Search algorithms to optimize and fine tune the model, currently work only with a single metric. Including support for multiple metric would be really useful as a diagnostic tool to provide more insight into the parameter exploration.

**Goal:**

The end goal here is to provide a mechanism with a clean API to allow multiple metric support (with the ability to explore the model simultaneously w.r.t mutliple metrics without having to manually repeat the search individually w.r.t every single metric)

**Implementation:**

This is a major work requiring a clean design and a lot of discussions regarding the API structure and backward compatibility as well. I would like to devote the entire month of May to do this as cleanly as possible.

[Mathieu Blondel](https://github.com/mblondel) has done most of the work  here at PR [#2759](https://github.com/scikit-learn/scikit-learn/issues/2759). I would be building upon his PR and finishing up what ever needs to be done based on further discussions.

**NOTE:**

There are a few other things that need to be discussed and consolidated before coding them up. Thanks to [Vlad](https://github.com/vene) for pointing the same out, I should probably allocate enough time for API discussions. 

On the issue of how the output should be handled, people had suggested using [masked arrays](http://docs.scipy.org/doc/numpy/reference/maskedarray.html), Pandas, a better dict of arrays and a dedicated class to handle the output. This needs to be discussed with the other developers and consolidated into a nice solution, now that we would be supporting multiple metrics.

Before such a discussion, I should also acquaint myself well with the current situation, the ideas proposed in [#1020](https://github.com/scikit-learn/scikit-learn/issues/1020 "Better access / visualization of grid search results"), where [Andreas](https://github.com/amueller) explores goals on how to better present the output of search algorithms, [#1034](https://github.com/scikit-learn/scikit-learn/issues/1034 "WIP Grid search convenience class") where he attempts to fix the same by introducing a new class to handle the output and [#1842](https://github.com/scikit-learn/scikit-learn/issues/1842 "ENH method to index ParameterGrid points by parameter values") where [Joel](https://githhub.com/jnothman) explores another way to solve [#1020](https://github.com/scikit-learn/scikit-learn/issues/1020 "Better access / visualization of grid search results") by introducing a method to index the parameter grid.

Probably related issues/ideas to look at are [#2733](https://github.com/scikit-learn/scikit-learn/issues/2733 "CV Attributes") and [#2079](https://github.com/scikit-learn/scikit-learn/issues/2079).

This would involve 1 week to discuss what needs to be done further upon Mathieu's existing work and scavenging the PR ([#2759](https://github.com/scikit-learn/scikit-learn/issues/2759) and issue [#1850](https://github.com/scikit-learn/scikit-learn/issues/1850)) for comments and discussions to frame a clear TODO.

I believe this can be completed, with full time involvement, by May end.

**4. sample_weight support in grid_search cross_validation, learning_curve and rfe.**

**Motivation:**

For scorers that allow a `sample_weight` method, this 

**Goal:**
Support delegating `sample_weight` and related parameters to the scorers.

**Implementation:**

[Noel Dawe](https://github.com/ndawe) has neatly done this and has also got the same reviewed with positive feedback from core devs at PR [#1574](https://github.com/scikit-learn/scikit-learn/issues/1574 "[WIP] sample_weight support") and [Vlad](https://github.com/vene) at PR [#3524](https://github.com/scikit-learn/scikit-learn/issues/3524 "[WIP] scorer_params and sample_weight support") has put forth ideas which provide mechanisms to allow `sample_group` to be used in scorers.

To be frank I am a bit fuzzy with the various options here, as I have not looked into the same very well, but I beleive the following ideas were attempted/suggested :

* Simply supporting `sample_weight` alone at the top level `GridSearchCV` itself.
* Adding `fit_params` and `scorer_params` to allow multiple much more flexibility and also provide a way to support `sample_group`.

Hence I'll start working towards this deliverable by raising a new thread for the same and initiating discussion on the API front and later proceed with the evaluation and implementation.

Since this also involves API discussion, I would take around 3 weeks for the same.

**Estimated completion date:** June 20th

**5a. out-of-core grid search and cross validation**

**Motivation:**
For huge data sets, having such out of core algorithms, wherever `partial_fit` is supported, could be an invaluable tool for a data scientist working with huge data sets.

Though such a goal may not be realized, it is worth exploring options and initiating discussions to perhaps realize the goal in the near future.

**Goal:**
To implement API changes to allow out of the core CV for estimators supporting `partial_fit` method.

**Implmentation:**

So far [Joel](https://www.github.com/jnothman) has [suggested here](https://github.com/scikit-learn/scikit-learn/pull/4294#issuecomment-83269134), that CV iterators be made to return `sample_weights` to help with large mem mapped numpy arrays. This will also help in OOC CV by using `sample_weights` instead of selecting the samples via the indices.

More discussion is needed before deciding on how such OOC CV will be supported in scikit-learn.

**Estimated completion date:** July 31st

**5b. Generalized grid search and early stopping**

There is a detailed discussion here at [#1626]().

I intend to work on the same in parallel with 5a, assuming major part of both 5a and 5b involves discussions. In any case discussions as well as work towards deliverables 5a and 5b, would probably be mutually exclusive.

**Estimated completion date:** July 31st

**6 Introducing additional CV strategies for non trivial cv tasks**

Recently (as on March 27th) `DisjointKFold` was proposed in PR [#4444](https://github.com/scikit-learn/scikit-learn "Added subject independent KFold").

[Olivier](https://github.com/ogrisel) suggests including a similar one that is a blend of `ShuffleSplit` and `LeavePLabelOut`.

I would like to include more such CV strategies that can help in non trivial cv tasks for our advanced users.

**7. Make an extensive Cross Validation tutorial.**

**Motivation:**
Cross Validation is an important tool for every one and our users could benefit from an exhaustive CV tutorial.

**Goal:**
To forge an exhaustive CV tutorial that could help users use scikit-learns CV tools effectively.

**Implementation:**
I need to have a thorough understanding of CV since my entire GSoC proposal revolves around the same. This deliverable, I hope, will help me understand more on cross validation along with its intricasies and all the trivial as well as non trivial CV usecases. Hence I will do this in parallel with the main work, investing 5 hours per week for the same.

The following sections as suggested by [Olivier](https://github.com/ogrisel) should be added along with others that I may frame based on discussions with my mentors on the go.

* Selection of the CV strategy. There is also a [technical paper highlighting the same](http://arxiv.org/abs/0907.4728).
* On using stratified CV iterators for [dichotomous](http://en.wikipedia.org/wiki/Dichotomous) classification tasks.
* How to check if the IID criterion is not broken.

There are just a few of the topics that could be included. I'll add more after an exhaustive survey of available texts on CV.

**8. Improve docstring, examples and contributor documentation.**

**Motivation:**

* The current contributors guide could be more exhaustive and help new contributors who often get stuck with similar git or other minor issues related to conventions / code formatting etc. In general it should serve as a quick reference guide for most version control / convention / code formatting related issues. This should also be helpful in code reviews as core devs can quickly point to this instead of correcting minor mistakes like code formatting etc.
* Docstring is the first place people look for when they get stuck with a particular module, it would definitely be helpful to them if we add a minimal example for each model as a quick reference.

**Goal:**

* I've suggested [at this wiki page](https://github.com/scikit-learn/scikit-learn/wiki/Contributors-Guide) the new structure of the contributors guide. The goal would be to fill up all the sections of the suggested tree of headings. Refer - [#3912](https://github.com/scikit-learn/scikit-learn/issues/3912 "Improve guide to contributing")
* To add `Examples:` section for as many models as possible. - Refer - [#3846](https://github.com/scikit-learn/scikit-learn/pull/3846 "Add examples to class docs")

**Implementation:**

I intend to work on this in parallel with the main work, since this will also help me understand more about contributor best practices as well as about different machine learning models.

For [#3846](https://github.com/scikit-learn/scikit-learn/issues/3846 "Add example to class docs."), the 98 examples can be split up into one example per day, starting from may.

Put together both the goals of this deliverable should take less than 1 hour per day.

**9. Participate in project wide bug fixes/code reviews along the way.**

I am planning to tackle at the least one bug fix, however minor it may be, unrelated to the scheduled work for that week to help bring minor improvements across our codebase.



###Timeline

I have my exams on April 9th, 22nd and 25th and hence won't be able to fully devote my time in the month of April alone.

####<u>Main Timeline</u></br></br>

**April 1 - April 20**: 1. Make CV iterators data independent and provide a clean API w/adequate deprecations.

**April 17 - April 30:** 2. Group together, cleanup and organize model evaluation and optimization modules.

**May 1 - May 31:** 3a. Multiple metric support to enhance scikit-learn's hyper param grid_search/CV modules.

**June 1 - June 10:** 3b. Implement a clean way to present the output of search algorithms

**June 10 - June 20:** 4. Extend `sample_weight` and `sample_group`(?) support to grid search et al.

**June 20 - July 31:** 5a. out-of-core grid search and cross validation.

**July 20 - July 31:** 5b. (In parallel) generalized cross validation and early stopping support.

**August 1 - August 10:** 6. Introduce more CV strategies

**August 10 - August 21:** Complete any left overs, and bring the CV tutorial to a good shape.

####<u>Auxillary Timeline</u></br></br>

**May 1 - Aug 25:** 7. Forge a nice tutorial on CV + add more examples.

**May 1 - Aug 25:** 8. Work on #3912 and 1 example per day for #3846.

####My availability during GSoC

I will be working full-time on this project, as my undergrad exam gets over by late April. I will be able to easily devote at least 8 x 7 hours per week.

As long as I am awake I'll be mostly online on [gitter](https://gitter.im/ragv) / ragvrv@gmail.com and will respond within one day max.

###STUDENT INFORMATION:

####<u>PERSONAL INFORMATION</u>:
</br>
**NAME:** RAGHAV RV</br></br>
**EMAIL:** ragvrv@gmail.com</br></br>
**TELEPHONE:** +91 9176370278</br></br>
**TIME ZONE:** GMT + 5:30 [ CHENNAI / INDIA ]</br></br>
**IRC NICKNAME:** ragv</br></br>
**GITHUB HANDLE:** ragv</br></br>
**BLOG:** http://rvraghav93.blogspot.com</br></br>
**BLOG FEED URL:** http://rvraghav93.blogspot.com/feeds/posts/default</br>

####<u>UNIVERSITY INFORMATION</u>:
</br>
**UNIVERSITY NAME:** ANNA UNIVERSITY</br></br>
**COLLEGE NAME:** SRI VENKATESWARA COLLEGE OF ENGINEERING</br></br>
**DEGREE:** BACHELOR OF ENGINEERING</br></br>
**MAJOR:** ELECTRONICS AND COMMUNICATIONS</br></br>
**GRADUATION YEAR:** 2015</br>

####<u>ABOUT ME</u>:</br></br>

I am [Raghav R V](https://www.linkedin.com/in/rvraghav93), a final year undergrad studying in [SVCE](http://www.svce.ac.in) under [Anna University](http://www.annauniv.edu), India.
I have taken up quite a few projects in Python, over the past two years.
I have also 
[successfully completed my project in](https://www.google-melange.com/gsoc/project/details/google/gsoc2014/rvraghav93/5676830073815040)
 Google Summer of Code 2014 under Python Software Foundation / BinPy,
where I implemented simulation of [various digital components](https://github.com/BinPy/BinPy/pull/126),
ASCII based [logic visualization tools](https://github.com/BinPy/BinPy/pull/160),
[binary multiplication algorithms](https://github.com/BinPy/BinPy/pull/252) based on the bitstring
library and a few selective analog componenents like the 
[signal generator module](https://github.com/BinPy/BinPy/pull/249),
[analog buffers](https://github.com/BinPy/BinPy/pull/245) etc.

While I would like to note that most of the work that I did in BinPy were nowhere near professional standards, I nevertheless, ended up learning a lot of Python / git / boolean algorithms and got the chance to interact with an awesome open source community.

I started with machine learning around September of 2014 and have contributed to scikit-learn from Nov 2014 in the form of minor bug fixes / documentation improvements etc.

I have made bug fixes at quite a few places and hence am quite well versed with our API.

####<u>My Contributions to scikit-learn (Including only the significant ones)</u></br></br>

* [#3891](https://github.com/scikit-learn/scikit-learn/pull/3891 "Decision function for the OneVsOneClassifier") - (merged) - Decision function for the `OneVsOneClassifier`
* [#4295](https://github.com/scikit-learn/scikit-learn/pull/4295 "Scaling scores to (-0.5, 0.5) instead of [-0.4, 0.4]") - (merged) - Scaling scores to `(-0.5, 0.5)` instead of `[-0.4, 0.4]`
* [#4023](https://github.com/scikit-learn/scikit-learn/pull/4023 "Fix docstring/signature mismatch") - (merged) - Fix docstring/signature mismatch
* [#4029](https://github.com/scikit-learn/scikit-learn/pull/4029 "Add NotFittedError class and fix all modules to raise uniform errors when not fitted") - (merged) - Add `NotFittedError` class and fix all modules to raise uniform errors when not fitted
* [#3907](https://github.com/scikit-learn/scikit-learn/pull/3907 "partial_fit tests and assert_xmodel helpers") - (unmerged) - `partial_fit` tests and assert_xmodel helpers;
* [#4261](https://github.com/scikit-learn/scikit-learn/pull/4261 "Fix broken L1 deprecations and svm scale C example") - (merged) - Fix broken `L1` deprecations and `svm` scale `C` example.
* [#4362](https://github.com/scikit-learn/scikit-learn/pull/4362 "Make PyFuncDistance (cython) picklable.") - (unmerged) - Make PyFuncDistance (cython) picklable.
* [#4432](https://github.com/scikit-learn/scikit-learn/pull/4432 "docstring --&gt; comments for a cleaner output in nose verbose mode.") - (unmerged) - docstring --&gt; comments for a cleaner output in nose verbose mode.
* [#4226](https://github.com/scikit-learn/scikit-learn/pull/4226 "Handle numerical instability in ElasticNetCV and LassoCV") - (merged) - Handle numerical instability in ElasticNetCV and LassoCV
* [#4076](https://github.com/scikit-learn/scikit-learn/pull/4076 "Add silhouette analysis plot for KMeans") - (merged) - Add silhouette analysis plot for KMeans
* [#4126](https://github.com/scikit-learn/scikit-learn/pull/4126 "(WIP) - Multilabel Confusion Matrix") - (unmerged) -(WIP) - Multilabel Confusion Matrix
* [#4115](https://github.com/scikit-learn/scikit-learn/pull/4115 "sample_weight support to MCC.") - (WIP - more tests needed) - sample_weight support to MCC.
* [#4294](https://github.com/scikit-learn/scikit-learn/pull/4294 "Make CV iterators data independent.") - (WIP - 20%) - Make CV iterators data independent.
* [#4228](https://github.com/scikit-learn/scikit-learn/pull/4288 "Allow nan for userdefined metric in dbscan et al") - (WIP - 80%) - Allow nan for userdefined metric in dbscan et al

Few other minor bug/documentation fixes were not included.