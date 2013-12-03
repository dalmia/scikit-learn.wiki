This page is to collate issues related to Pipelines and other meta-estimator API design. In general, a meta-estimator `M` with (primary) sub-estimator `S` should be more-or-less usable in place of `S`. Deficiencies in the current models mean this is not always the case; which of these deficiencies should be fixed and how? Other issues related to meta-estimator support (e.g. nested parameter setting) may also be relevant.

## General meta-estimator issues
### Duck-typing and methods
### Accessing fitted attributes

## Pipeline / FeatureUnion issues
### Passing parameters such as `sample_weight` to methods
### `Pipeline.get_feature_names()`