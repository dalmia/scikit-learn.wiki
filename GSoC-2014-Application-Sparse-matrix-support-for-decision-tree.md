**Name**: Kaushik Varanasi

**Email** : kaushik.varanasi1@gmail.com

**IRC** : kaushik94

**Github** : kaushik94


## ABOUT ME
I am Kaushik Varanasi, an Undergraduate student at Dhirubai Ambani Institute of Information and Communication Technology pursuing BTech in ICT(Information and Communication Technology).Python is my primary programming language.I also learnt C, JAVA-each for one semester.I also had learnt C++ for a face, colour detection project in OpenCV. My other projects are tic-tac-toe, pacman. I have done courses in linear algebra, discrete math, probability and statistics.
The project involves good understanding of decision tree structure, I have done a course in Data Structures and algorithms so I am familiar with the tree structures.

## CONTRIBUTIONS:
I am new to the scikit-learn community so i could not submit a lot of patches but I will surely be doing more in future:

1.[issue1](https://github.com/scikit-learn/scikit-learn/pull/2905) - not yet been merged but squashed and cherrypicked.

2.[issue2](https://github.com/scikit-learn/scikit-learn/pull/2895) - a documentation error.

## Why is it needed

Decision trees are used for classification and regression on large datasets and these datasets are sometimes(mostly) sparse so using sparse matrices would reduce the computational time and memory utilization by a large amount. I have seen on the mailing lists [mailing list1](http://sourceforge.net/p/scikit-learn/mailman/scikit-learn-general/thread/1390382460.20378.YahooMailNeo%40web162606.mail.bf1.yahoo.com/#msg31872768), [mailing list2](http://sourceforge.net/p/scikit-learn/mailman/message/32110500/) and Arnaud joly has done some initial [analysis](https://gist.github.com/arjoly/8732555). And I have got this result when I tried the code. And also these issues [1](https://github.com/scikit-learn/scikit-learn/issues/2666), [2](https://github.com/scikit-learn/scikit-learn/issues/655) have motivated me.

Moreover Ensemble methods like ADABoost, random forests, bagging also work with DTs as base and currently none of them support sparse input [1](https://github.com/scikit-learn/scikit-learn/issues/2399)
Adding sparse support to DT would enable us to work with sparse matrices in ensemble methods as well.

## Goals
 
NOTE : Making the DT simply compatible with sparse matrices is not the goal, the goal is to exploit the sparse structure as much as possible to attain best results in terms of computational time and space utilization.

1. Alter the back end Cython code to implement sparse support- Involves rewriting the Splitter classes, Tree Builder classes and some sorting methods for sparse matrices.
2. Extend its support to ensemble methods :-
    1. Random Forests
    2. Bagging
    3. ADABoost
3. Write tests and make documentation

## How it can be implemented

The tree module has already been implemented in scikit-learn so the focus of this project is completely on testing it with various [sparse matrices](http://docs.scipy.org/doc/scipy/reference/sparse.html) to reduce the computation time and space utilisation.

###community bonding(april 22nd - may 18th)
Contribute as many patches as possible to get familiar with the code base.
I would read as much as possible on sparse matrix implementations and work on the PR by Eltermann.

The goal can be implemented in two phases:
### Phase 1

The DT's should accept dense input the convert them to sparse matrix(like for example [CSC](http://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csc_matrix.html#scipy.sparse.csc_matrix)) and work on them as suggested by Arnaud. This allows testing various matrices on DT. Then the goal is to come up with efficient cython implementation of DT like the one done in [coordinate decent](https://github.com/scikit-learn/scikit-learn/blob/master/sklearn/linear_model/cd_fast.pyx#L227).    

**WEEK 1,2,3**

Firstly make changes to _tree.pyx , start with the splitter classes- The [current implementation](https://github.com/scikit-learn/scikit-learn/blob/master/sklearn/tree/_tree.pyx). I have recently come across an implementation by [Eltermann](https://github.com/scikit-learn/scikit-learn/pull/2848) and I would like to start on this PR before anything else. But this implementation does not take advantage of the sparse matrix structure and the get_sparse_item() works at O(n_sample_nodes * n_non-zero_elements), which can be further optimised for example by sorting as said by [glouppe](https://github.com/eltermann/scikit-learn/commit/5ba9c367661446c3eba7e6ea54adc1ff5cdfd39f). references [1](http://facta.junis.ni.ac.rs/mai/mai24/fumi-24_39_51.pdf).
This step involves changing of the following classes:

     1. BaseSplitter
     2. BestSplitter
     3. PresortBestSplitter
     4. RandomSplitter
     5. Implement a sorting on sparse structure.

**WEEK 4,5,6**

Make changes to the following classes to handle sparse input.
    1.Criterion
    2.Impurity
Then make changes to TreeBuilder Class and input DTs with sparse data.
These steps are very easy once the Splitter classes are implemented but I have given it more time because once the final implementation of DT is done, it has to be tested with large data like [20 newsgroups](http://qwone.com/~jason/20Newsgroups/) and it might raise issues. Through Testing and bug fixing might take time.

### PHASE 2

There are ensemble methods that work with DT as base. This method involves implementing support to them as well.

**WEEK 7,8,9**

This involves changing the forest.py code to make it compatible with sparse input, output. then change the following classes:

    1. RandomTreeClassifier
    2. RandomTreeRegressor
    3. ExtraTreeClassifier
    4. ExtraTreeRegressor

These are small enhancements and shouldn't require much time but they have to be tested and optimized to run on large data which might raise issues.

**WEEK 10,11**

implement similar support to ADABoost and Bagging

**WEEK 12, 13**

documentation, tutorials, tests

##NOTES
I have no projects during the summer and I am completely free to work for 40+ hours a week. 

##References
1. http://facta.junis.ni.ac.rs/mai/mai24/fumi-24_39_51.pdf
2. http://docs.scipy.org/doc/scipy/reference/sparse.html
3. http://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csc_matrix.html#scipy.sparse.csc_matrix