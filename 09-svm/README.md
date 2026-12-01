# Support Vector Machines

Train a hard-margin linear SVM on eight 2-D samples with simplified SMO, then compute the weight vector, margin width, support vectors and bias, and classify two new samples.

## Run

Follow the setup in the [main README](../README.md). Start Jupyter, open `svm.ipynb` in this directory and run cells from top to bottom. No input files are needed.

## Inputs and scope

The training data from the assignment is written in the notebook. This is university coursework; implementation choices are kept simple and methodological limits are retained.

The SMO function is adapted from the course's `GivenCode.py`, which credits [CodeProject](https://www.codeproject.com/articles/An-Introduction-to-Support-Vector-Machine-SVM-and) and its authors. It uses NumPy arrays because `np.mat` is not available in NumPy 2. The counter used to stop is updated after each complete pass over the data, not after every sample, because the original rule can stop too early. The notebook reports a separate check of both rules; its code is not included.

SMO selects samples randomly, so a fixed seed is used, and its results are approximate. A very large C approximates the hard margin. The result is compared with scikit-learn's `SVC`. The decision value adds the bias, correcting the formula in the slides. Plots use Matplotlib. The data is linearly separable and very small, so no test error is estimated.

Saved outputs were produced by running the notebook as committed. No licence for the adapted course code is asserted; see the root README before public publication.
