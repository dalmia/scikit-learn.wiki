Name: Issam H. Laradji

Email : issam.laradji@gmail.com

Github : IssamLaradji

Time zone: UTC+03:00

Blog : http://easymachinelearning.blogspot.com/
http://gsoc-2014-neural-networks.blogspot.com/

# University Information

University: King Fahd University of Petroleum & Minerals
Major: Computer Science
Current Year: Fourth semester, Master's degree 
Expected Graduation Date: May 15, 2014
Degree: Master of Science Degree

Proposal Title: Extending the Neural Networks Module for Scikit-learn

Proposal Abstract:
The project has three main objectives,
1) To implement Extreme Learning Machines (ELM), Sequential ELM, and regularized ELM
2) To implement Sparse Auto-encoders
3) To extend Multi-layer Perceptron by supporting more than one hidden layer

Below I will explain the contributions in detail, 

Extreme Learning Machines (ELM): It is a fairly easy algorithm to implement, yet a powerful predictor. It solves the prediction objective function through least-square solutions, therefore it trains quite quickly. It is single hidden-layer feedforward network that randomly generates the input weights and then solves for the hidden weights. The implementation will be based on the work of Huang et al. .

Sequential ELM: One drawback of ELM is the need to process the whole matrix representing the dataset at once, causing problems for computers with small memory. Sequential ELM would counteract this by training on the dataset in batches. Sequential ELM would accurately update its hidden weights for new batches, as it relies on a recursive dynamic programming scheme. The implementation will be based on the work of Huang et al. .

Regularized ELM: In ELM, least-square solutions for the unknown hidden weights are over-determined, as the number of samples far outnumber the number of unknown variables. As a result, the algorithm could overfit when training. Regularized ELM would counteract this overfitting problem by constraining the solutions to be small (This is similar to the regularizer term in Multi-layer Perceptron). The implementation will be based on the work of Huang et al. .

Sparse Auto-encoders (SAE): Feature extraction has long been in the center of the literature. As a common practice for images, SAE would extract suitable, interesting structural information from the input samples. It learns to reconstruct the input samples while constraining its extracted hidden features to be sparse. In addition to the objective function in Multi-layer Perceptron, SAE has the Kull-back Leibler Divergence term that imposes the sparsity constraint. Besides extracting new features, it also provides good initial weights for networks training with backpropagation. The implementation will be based on the work of Huang et al. .

Deep Learning: Implementing this would allow Multi-layer Perceptron to have more than one hidden layer. In addition, with scikit-learn pipelining, the algorithm would support initializing its weights from applying either Sparse Auto-encoders or Restricted Boltzmann Machines.


## Machine Learning and Scikit Learn Experience
I have coded a few key algorithms in Machine Learning that can be seen here, https://github.com/Manoj-Kumar-S/Machine_Learning that are based on Andrew Ng's lectures and a few research papers, I have been quite an active contributor from December. I am in no way an expert in Machine Learning and I look forward to Summer of Code as an opportunity to hone my ML skills. Here a list of my Pull Requests, sorted by date (at the time of writing)

1. https://github.com/scikit-learn/scikit-learn/pull/2493 - (not merged) - First Pull Request. Could not be merged since we could not come to a conclusion as to what is right, macro or micro averaging
2. https://github.com/scikit-learn/scikit-learn/pull/2566 - (merged) - Constant Output Dummy Classifier which provides constant output regardless of the input.
3. https://github.com/scikit-learn/scikit-learn/pull/2590 - (merged) - Simple Error checking when y.ndim > 2, for ElasticNetCV and LassoCV
4. https://github.com/scikit-learn/scikit-learn/pull/2717 - (merged) - Testing LogLoss and HingeLoss under thresholded metrics.
5. https://github.com/scikit-learn/scikit-learn/pull/2598 - (merged) - Added MultiTaskElasticNetCV and MultiTaskLassoCV
6. https://github.com/scikit-learn/scikit-learn/pull/2788 - (merged) - Proper fitting of alpha_grid for sparse matrices.
7. https://github.com/scikit-learn/scikit-learn/pull/2866 - (merged) - Testing fix_intercept = True for RidgeCV using Newtons Method/
8. https://github.com/scikit-learn/scikit-learn/pull/2876 - (merged) - Fixing compute_class_weight for condition="auto"
9. https://github.com/scikit-learn/scikit-learn/pull/2951 - (merged) - Speed up sparse coordinate_descent.

 
**Week 1, 2 (May 19 - May 25)**

**Goal**: Implement and revise Extreme Learning Machines

**Week 2, 3, (May 26 - June 8)**

**Goal**: Implement and revise Sequential Extreme Learning Machines

**Week 4, 5, 6 (June 9 - June 29)**

**Goal**: Implement and revise Regularized Extreme Learning Machines

**Note** - Pass midterm evaluation on June 27

**Week 7, 8, 9 (June 30 - July 20)**

**Goal**: Implement strong rules for ElasticNet and Lasso.

**Week 10, 11, 12 (July 21- August 11)**

**Goal**: L1 + L2 Logistic Regression

**Week 13** - Improve documentation, tests (and maybe tutorials) 

### Notes
* The timeline is tentative. From my experience things can change in a very small period of time. A good example is when I was playing around with the code of Larsmans' PR, I came across a bug in compute_class_weight which had to be fixed before anything more could be done.
* I have no exams, during this period which means I am free to work for a minimum of 40 hours per week. I also have no planned vacations this summer.
* I am enthusiastic about seeing my work merged in master. If by any chance, by the end of Summer of Code, my work does not get merged, I would work towards merging it beyond the summer.

## References
1. http://jmlr.org/papers/v13/yuan12a.html
2. http://www-stat.stanford.edu/~jbien/jrssb2011strong.pdf
3. https://gist.github.com/fabianp/3097107
4. https://github.com/scikit-learn/scikit-learn/pull/2788
5. https://github.com/scikit-learn/scikit-learn/pull/2862
6. https://github.com/scikit-learn/scikit-learn/pull/2814 