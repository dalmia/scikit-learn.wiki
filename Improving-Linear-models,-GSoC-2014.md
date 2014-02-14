Things that need to be achieved.

1. Random / Cyclic co-ordinate descent
2. Strong rules
3. Finishing Gael's Logistic Regression CV PR
4. Finishing Larsman's Multinomial Regression PR

Some points.

1. Fitting a better grid for LassoCV using "strong rules".
Basically the hope is to fit a better path for Lasso according this gist, https://gist.github.com/fabianp/3097107 and http://arxiv.org/pdf/1011.2234 . 

The algorithm can be described as follows.

1. The path would return a array of size (n_alphas, n_features). There are a set of rules to disregard certain predictors.

2. Scale alphas according to the n_samples.

3. Loop through alphas and determine a strong active set index (feature) vector for each alpha according to the following criteria.

    a]. y (actual value) - (X * (coef_corresponding to previous alpha)) --> Residual

    b] Absolute value (X.T * Residual --> This gives a 1D vector of size n_features 

    c] Check for indices where this is greater than 2 * alphas_scaled[k] - alphas_scaled[k - 1]

4. Initialize an active_set, This is used to determine the coefficients.

5. Loop through the strong_active set, and check if KKT conditions are satisfied
If not add the indices to the active_set and find coefficients again, if they are, your new active set is where the coefficients are non zero. 

6. After doing this loop through the range(n_features) and repeat the same procedure.

Comments:

1. As far as I have researched, strong rules for Lasso only exist, we will have to change the existing lasso_path (it just passes l1_ratio = 1 currently to enet_path) and it might need to have a separate coordinate_descent since we have to provide the active set vector, as an argument to the shrinkage function as an argument (I shall think a bit about this)