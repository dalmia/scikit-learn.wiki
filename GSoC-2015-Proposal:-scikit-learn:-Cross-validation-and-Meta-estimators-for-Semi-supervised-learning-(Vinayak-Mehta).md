## Student Information

Name: Vinayak Mehta

E-mail: [vmehta94@gmail.com](mailto:vmehta94@gmail.com)

Telephone: +91-9868525444

Time Zone: GMT+5.5 (New Delhi, India)

IRC: vortex_ape

GitHub: vortex-ape

Twitter: vortex_ape

Blog: http://vinayakmehta.me

GSoC Blog RSS feed: http://vinayakmehta.me/feeds/all.rss.xml

My background and programming experience:

I am a third year undergraduate student of computer science and engineering at Bharati Vidyapeeth’s College of Engineering, Delhi. I started programming with C++ in class 11th in which I made a couple of projects. In the second semester of college, I took an Introduction to programming course in which I learned C followed by a Java based programming course in fifth semester. I also have experience in MATLAB (for my Digital Signal Processing assignments). I’m a MOOC fan and have taken a number of online courses some of which include [Algorithms: Design and Analysis](http://vinayakmehta.me/files/algos_SoA.pdf) (in addition to an algorithms course taught at my college), Introduction to Machine Learning (Udacity) and the Machine Learning course offered by Georgia Tech at Udacity for their Online MS CS program. At the starting of my fifth semester, I was introduced to Python, and it was love at first sight. I have coded a couple of projects in Python using scikit-learn for the latter two courses which are displayed in the Additional Information section of this proposal. Currently, I’m taking Prof Ng’s Machine Learning course at Coursera in addition to an Artificial Intelligence course at edX which are scheduled to finish in April 2015. I like to take part in programming contests and have qualified for the onsite rounds of ACM ICPC multiple times. Programming contests have given me experience in implementing complex algorithms.

## University Information

University: Guru Gobind Singh Indraprastha University

College: Bharati Vidyapeeth’s College of Engineering, Delhi

Major: Computer Science and Engineering

Current Year and Expected Graduation Date: Third year, 1 August, 2016

Degree: Bachelor of Technology

## Project Proposal Information

### Title: scikit-learn: Cross-validation and Meta-estimators for Semi-supervised learning

### Abstract: 

This project aims to make semi-supervised learning easier in scikit-learn, by improving API for cross-validation. Cross-validation objects need to be aware of which samples are labeled and which are not, to produce meaningful test errors. In addition to this, a meta-estimator for semi-supervised learning<sup>[1]</sup> will be implemented using self-taught learning<sup>[2][5]</sup>.

### Motivation:

I have a decent knowledge of the codebase as I have worked on a number of pull requests. I am familiar with the coding guidelines and other tools used for testing etc. I have used scikit-learn for a couple of projects. I am excited by the idea of how my code will have an impact on a large number of users, making their life easier as they won’t have to waste their resources on obtaining large amount of labeled data.

The current implementation of semi-supervised classifier in label_propagation assumes that label for unlabeled data is -1 and they are mixed together with labeled data. If cross-validation is used for this classifier, it splits the whole dataset, thus also splitting the unlabeled data. This causes problems because the labels for unlabeled data do not make sense for scoring.<sup>[4]</sup>

Semi-supervised learning is a class of supervised learning tasks and techniques that make use of unlabeled data for training, typically a small amount of labeled data with a large amount of unlabeled data. This is awesome as large amount of labeled data is typically “expensive” to obtain. Unlabeled data is often cheaper and easier to obtain as compared to labeled data belonging to the classes we want to classify. For example, by downloading random unlabeled images/audio clips/text documents off the internet. Additionally, the data from other classes often shares characteristics with data belonging to the desired classes which can be useful in supervised learning. For example, in image classification, unlabeled data can be used to learn edges so that labeled images can be constructed as a linear combination of these edges. Classification of sound and text are also applications that self-taught learning can be applied to. I am excited about the similarity of this method with the learning process of humans.

### Milestones:

* Find an efficient way to improve the cross-validation API to accommodate semi-supervised learning better.
* Implement the Self-taught learning algorithm.
* Complete tests, documentation for the newly added components.
* Add a recommender system example which will use genre classification, based on a subset of the Million Song dataset.

### Implementation:

The self-taught learning algorithm can be summarized as follows: 

Use unlabeled data to construct a new representation (typically a sparse high-dimensional one) 
Express labeled data in this new representation
Use existing classification methods in this new space 

The sparse coding algorithm by Olshausen and Field<sup>[6]</sup> will be used for constructing bases from unlabeled data. The labeled data will be projected in the new bases. Once the data is in the new representation, standard supervised methods can be used to classify the data. A natural first comparison can be made against PCA on unlabeled data to construct the new bases. PCA differs in two different ways: it looks for linear structure and requires that new bases be orthogonal, limiting the number of dimensions in the new space to atmost, the number of dimensions in the original data. So, it is hard for PCA to form bases that represent the basic patterns that underlie the data; however, this is not a problem for sparse-coding<sup>[7][8]</sup>.

The implementation of the new API for cross-validation will be done after discussing the best design with the members of the community. Thus, changes will be made to the`sklearn/cross_validation.py` which will be accompanied by appropriate tests and changes in the documentation.

A new module will be added to the `semi_supervised` directory, possibly named `self_taught.py` which will be accompanied by tests and changes in the documentation with a recommender system example.

### Timeline:

* Pre GSoC (Today to April 27th)

In this period, I will ascertain how cross-validation API for semi-supervised learning can be enhanced, by discussing it with members of the community who are willing to assist. I will continue fixing as many issues as possible to get more familiar with the codebase.

    Milestone: Getting more familiar with the codebase.

* Community Bonding Period, Week 1 (April 27th to May 31st)

During this period, I will read about about the implementations of the algorithms highlighted in this proposal. I will continue fixing issues and try to merge any open PRs. I will start on fixing the cross-validation API for unlabeled data and make sure that the improvements in cross-validation play well with rest of the scikit-learn modules.

    Milestone: Complete most of the work on cross-validation due to end term exams in  Week 2, 3

* Week 2, 3 (June 1st to June 14th)
    
I have my university end term exams during this period. They should not pose a problem as I will study for them beforehand. My contribution rate may be slow during this period. I will try to fix any issues which arise with the improved cross-validation API and write tests.

    Milestone: Make the work on cross-validation mergeable for the mid term evaluation.

* Week 4 (June 15th to June 21st)

In this period, I will further study the implementation details of the discussed algorithms while fixing any issues which might arise with the improved cross-validation API. The priority would be to make the work mergeable for mid term evaluation.

    Milestone: Draw a battle plan for the algorithm implementation and new modules

* Week 5 (June 22nd to June 28th) Mid Term Evaluation

In this period, I will start implementing the Self-taught learning algorithm.

    Milestone: Implementation of algorithm while fixing issues.

* Week 6, 7, 8 (June 29th to July 19th)

Continue implementing the algorithms.

    Milestone: Finish implementing the Self-taught learning algorithm.

* Week 9 (July 20th to July 26th)

Start with the recommender systems example.

    Milestone: Finish the recommender system example.

* Week 10 (July 27th to August 2nd)

Add tests.

    Milestone: Complete tests

* Week 11 (August 3rd to August 9th)

Add documentation.

    Milestone: Complete documentation

* Week 12 (August 10th to August 16th)

Add more examples if possible, complete the recommender systems example.

    Milestone: Complete examples

August 17th (Suggested ‘pencils down’ date.) 

In this week, I will finalize the tests, documentation and examples.

August 21th - (Firm ‘pencils down’ date.) 

### Links to a patch/code sample (sorted by date):

* https://github.com/scikit-learn/scikit-learn/pull/4313 - SpectralClustering should be explicit about include_self (Merged)

* https://github.com/scikit-learn/scikit-learn/pull/4314 - Make clear that RBFSampler implements a variant of Random Kitchen Sinks (Merged)

* https://github.com/scikit-learn/scikit-learn/pull/4350 - Running tests should not print anything on stdout / stderr or warnings (Open)

* https://github.com/scikit-learn/scikit-learn/pull/4356 - DictVectorizer.restrict docstring unclear (Open)

* https://github.com/scikit-learn/scikit-learn/pull/4377 - LinearSVC(intercept_scaling=0) breaks (Merged)

* https://github.com/scikit-learn/scikit-learn/pull/4389 - Move newton_cg test out of optimize (Merged)

* https://github.com/scikit-learn/scikit-learn/pull/4416 - SVC (and SVR) docstring not informative for kernel=”precomputed” (Merged)

* https://github.com/scikit-learn/scikit-learn/pull/4421 - renaming LDA and QDA to LinearDiscriminantAnalysis and QuadraticDiscriminantAnalysis (Open)

* https://github.com/scikit-learn/scikit-learn/pull/4423 - Raising an error when n_clusters <= 0 in AgglomerativeClustering (Open)

* https://github.com/scikit-learn/scikit-learn/pull/4431 - Deprecates load_lfw_pairs and load_lfw_people (Open)

### Additional Information

* Apart from my two weeks of end term exams, I have no other commitments during the GSoC period. I will try to cover for these two weeks by starting early in the community bonding period.
If by any chance, by the end of GSoC, my work does not get merged, I would work towards merging it beyond the summer.

* I have the done the following projects which are related to machine learning:

    * Person of Interest identifier: https://github.com/vortex-ape/POI-Identifier
    * Movie Recommender System: https://github.com/vortex-ape/Movie-Recommender-System

* [Curriculum Vitae](http://vinayakmehta.me/files/vinayakmehta_cv.pdf)

### References

[1] http://en.wikipedia.org/wiki/Semi-supervised_learning 

[2] http://www.cs.stanford.edu/people/ang//papers/icml07-selftaughtlearning.pdf

[3] https://github.com/scikit-learn/scikit-learn/issues/1243

[4] https://github.com/scikit-learn/scikit-learn/issues/2593

[5] http://wikicoursenote.com/wiki/Self-Taught_Learning

[6] https://courses.cs.washington.edu/courses/cse528/11sp/Olshausen-nature-paper.pdf

[7] http://papers.nips.cc/paper/2979-efficient-sparse-coding-algorithms.pdf

[8] http://www.di.ens.fr/willow/pdfs/icml09.pdf



