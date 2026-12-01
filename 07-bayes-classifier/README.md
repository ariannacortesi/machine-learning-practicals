# Bayes Classifier

Classify cork stoppers with Gaussian Bayes classifiers: Super and Average using ART and PRT, then all three classes using the three features ranked highest by Kruskal-Wallis.

## Run

Follow the setup in the [main README](../README.md). Start Jupyter, open `bayes_classifier.ipynb` in this directory and run cells from top to bottom. The kernel working directory must be this folder so relative input paths resolve.

## Inputs and scope

`CORK_STOPPERS.XLS`, the same workbook used in PL4, PL5 and PL6. This is university coursework; implementation choices are kept simple and methodological limits are retained.

Densities, scores, predictions, metrics and the quadratic decision boundary are computed explicitly. As suggested in the lesson slides, class means and covariances come from scikit-learn's `GaussianMixture` with one component; the notebook checks them against NumPy for the two-class problem. Each class has its own full covariance matrix, so this is not a naive Bayes classifier. Kruskal-Wallis uses SciPy because PL4 already implements it explicitly. Plots use Matplotlib.

Both errors are training errors; no held-out data is used. The three-class value follows the lesson's definition of Bayes error, but it is not the true Bayes error, which would require the real class distributions.

Saved outputs were produced by running the notebook as committed. Dataset redistribution terms are not supplied; see the root README before public publication.
