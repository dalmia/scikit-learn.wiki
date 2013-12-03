This page is to collate issues related to Pipelines and other meta-estimator API design. In general, a meta-estimator `M` with (primary) sub-estimator `S` should be more-or-less usable in place of `S`. Deficiencies in the current models mean this is not always the case; which of these deficiencies should be fixed and how? Other issues related to meta-estimator support (e.g. nested parameter setting) may also be relevant.

## General meta-estimator issues
### Duck-typing and methods (#1805, #2019)
### Accessing fitted attributes (cf. #2561, #2568, #2630 in the context of Pipeline)

## Pipeline / FeatureUnion issues
### Passing parameters such as `sample_weight` to methods (cf. #2630)
### `Pipeline.get_feature_names()` (#2007)
### Efficiently reusing partial models/transformations during grid search (#2086)
### Inconsistency between `get_params` and `set_params` treatment of sub-estimators (#1769, #1800)
### Minor functionality and syntax issues:
* constructor verbosity (#2589)
* alternating or disabling components through `set_params()` (#1769)
* retrieving a final model in input feature space (#2561, #2568)
* heterogeneous input in `FeatureUnion` (#2034)
* partitioning the `FeatureUnion` output space by transformer (#1952)