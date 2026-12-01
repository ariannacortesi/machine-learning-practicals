# k-Nearest Neighbours

Implement kNN training and testing functions, compare them with scikit-learn on the cork stoppers, and choose the number of neighbours with repeated hold-out splits.

## Run

Follow the setup in the [main README](../README.md). Start Jupyter, open `knn.ipynb` in this directory and run cells from top to bottom. The kernel working directory must be this folder so relative input paths resolve.

## Inputs and scope

`CORK_STOPPERS.XLS`, the same workbook used in PL4 to PL7, with the ART and PRM features and all three classes. This is university coursework; implementation choices are kept simple and methodological limits are retained.

The kNN functions use SciPy only to compute distances. If classes receive the same number of votes, the smallest label is chosen. Each 50/50 split keeps the class proportions, and standardization factors come from the training set only. Results differ from the lesson slides because the splits are different. Decision boundaries use scikit-learn, and plots use Matplotlib.

The search tests odd values of k from 1 to 29 on 30 splits and reports the mean and standard deviation of the test error. If mean errors are equal, the smallest k is chosen. The splits overlap and are also used to choose k, so the error for the best k can be optimistic; no separate test set is kept.

Saved outputs were produced by running the notebook as committed. Dataset redistribution terms are not supplied; see the root README before public publication.
