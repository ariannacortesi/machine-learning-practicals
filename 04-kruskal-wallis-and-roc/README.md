# Kruskal-Wallis Test and ROC Curves

Rank the ten cork-stopper features by discriminative power using violin plots, a step-by-step Kruskal-Wallis test and ROC curves, and inspect redundancy with a correlation matrix.

## Run

Follow the setup in the [main README](../README.md). Start Jupyter, open `kruskalwallis_roc.ipynb` in this directory and run cells from top to bottom. The kernel working directory must be this folder so relative input paths resolve.

## Inputs and scope

`CORK_STOPPERS.XLS`, the same workbook used in PL6. This is university coursework; implementation choices are kept simple and methodological limits are retained.

Kruskal-Wallis is implemented explicitly, averaging the ranks of tied values and without the tie correction factor, so H differs slightly from the lesson slides and from `scipy.stats.kruskal`; the feature ordering is the same. The correlation matrix covers the five features ranked highest by H, as in the lesson slides. The ROC analysis uses only Super and Average, with `roc_curve` and `auc` from scikit-learn. Plots use Matplotlib rather than the Plotly suggested in the slides.

Both rankings score one feature at a time on the full data set; no classifier is trained and no held-out data is used.

Saved outputs were produced by running the notebook as committed. Dataset redistribution terms are not supplied; see the root README before public publication.
