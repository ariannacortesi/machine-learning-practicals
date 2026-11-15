# PCA and LDA

Project two 2-D datasets to one dimension with explicitly implemented PCA and LDA, and apply scikit-learn PCA with the Kaiser and Scree tests to the cork-stopper features.

## Run

Follow the setup in the [main README](../README.md). Start Jupyter, open `pca_lda.ipynb` in this directory and run cells from top to bottom. The kernel working directory must be this folder so relative input paths resolve.

## Inputs and scope

`dataset1.mat` and `dataset2.mat` (two features, two classes of 200 samples each) and `CORK_STOPPERS.XLS`, the same workbook used in PL4 and PL6. This is university coursework; implementation choices are kept simple and methodological limits are retained.

PCA is implemented with the covariance matrix and `numpy.linalg.eig` on standardized features; LDA with the within-class scatter matrix for two classes. Explained variance is the ratio of eigenvalues, not of squared eigenvalues as written in the lesson slides. The Scree test is a visual judgement: two components are chosen in the notebook, and reading the elbow one position earlier would give one. Class separation after projection is summarised with the Fisher ratio and histograms. Plots use Matplotlib rather than the Plotly suggested in the slides.

Directions and separation measures are computed on the full data sets; no classifier is trained and no held-out data is used.

Saved outputs were produced by running the notebook as committed. Dataset redistribution terms are not supplied; see the root README before public publication.
